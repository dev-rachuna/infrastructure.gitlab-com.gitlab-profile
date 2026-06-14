# <img src=".gitlab/gitlab.png" alt="gitlab" height="30"/> Gitlab

::include{file=.gitlab/badges.md}

::include{file=repositories.md}

---

## 📋 Opis biznesowy

Projekt `gitlab-com` stanowi kompletną infrastrukturę-jako-kod (IaC) dla przestrzeni organizacyjnej **dev.rachuna** na platformie GitLab.com. Obejmuje dwa główne obszary:

1. **Zarządzanie strukturą GitLab** (`iac-gitlab`) – deklaratywna definicja całej hierarchii grup, projektów, zmiennych CI/CD, etykiet, odznak i uprawnień dla organizacji `dev.rachuna` przy użyciu OpenTofu (Terraform-compatible).

2. **Automatyzacja GitLab Runnerów** (`gitlab-runner-deployment`) – konfiguracja i hardening trzech dedykowanych maszyn CI/CD runner, które realizują pipelines dla projektów w ramach organizacji.

### Cel projektu

- Zarządzanie strukturą organizacji `dev.rachuna` na GitLab.com w sposób deklaratywny i wersjonowany
- Standaryzacja środowiska CI/CD poprzez dedykowane self-hosted runnery
- Centralizacja zarządzania sekretami przez integrację z HashiCorp Vault
- Automatyzacja aktualizacji zależności przez Renovate

### Założenia architektoniczne

- **Infrastructure-as-Code** – każdy zasób GitLab i każda konfiguracja serwera opisana w kodzie (OpenTofu / Ansible)
- **Modularność** – reużywalne moduły OpenTofu oraz role Ansible przechowywane w dedykowanych repozytoriach `artifacts/`
- **Sekrety z Vault** – żadne hasła ani tokeny nie trafiają do repozytorium; wszystkie pobierane z HashiCorp Vault w runtime
- **GitOps** – zmiany infrastruktury wdrażane przez pipeline CI/CD na gałęzi `main`
- **Conventional Commits + Semantic Versioning** – spójne konwencje commitów i wersjonowania we wszystkich repozytoriach

---

## 🌐 Architektura sieciowa klastra

![Architektura sieciowa klastra](docs/network-architecture.drawio.svg)

---

## Topologia fizyczna

Infrastruktura składa się z trzech dedykowanych maszyn GitLab Runner zlokalizowanych w sieci wewnętrznej `rachuna.dev`:

| Hostname | IP Address | Rola |
|---|---|---|
| `gitlab-runner-1002` | `10.3.1.2` | GitLab Runner Node |
| `gitlab-runner-1003` | `10.3.1.3` | GitLab Runner Node |
| `gitlab-runner-1004` | `10.3.1.4` | GitLab Runner Node |
| `vault.rachuna.dev` | `10.3.1.254` | HashiCorp Vault (sekret management) |
| `storage` | `storage.rachuna.dev` | NFS – cache dla runnerów |

**Cache NFS:**

```bash
storage.rachuna.dev:/volume1/GITLAB_RUNNER_CACHE → /cache (nfs4, rw, soft)
```

Wszystkie trzy runnery współdzielą wspólny cache NFS, co eliminuje pobieranie tych samych artefaktów przy kolejnych uruchomieniach pipeline.

---

## 🏗️ Architektura logiczna

### Hierarchia GitLab (zarządzana przez `iac-gitlab`)

```bash
dev.rachuna/                         [Main Group – visibility: public]
│
├── gitlab-profile                       [Project – dokumentacja przestrzeni]
├── platform-policies                    [Project – polityki jako kod (Policy as Code)]
│
├── devtools/                            [Group – narzędzia dla deweloperów]
│   └── vagrant                          [Project – środowisko lokalne VirtualBox]
│
├── infrastructure/                      [Group – zarządzanie infrastrukturą IaC]
│   ├── gitlab-com/                      [Subgroup – infrastruktura GitLab.com]
│   │   ├── gitlab-profile               [Project – ten projekt]
│   │   ├── gitlab-runner-deployment     [Project – konfiguracja runnerów]
│   │   └── iac-gitlab                   [Project – IaC struktury GitLab]
│   ├── vault-rachuna-dev/               [Subgroup – IaC dla HashiCorp Vault]
│   └── pve-rachuna-dev/                 [Subgroup – IaC dla Proxmox VE]
│
├── artifacts/                           [Group – centralne repozytorium artefaktów]
│   ├── ansible-roles/                   [Subgroup – reużywalne role Ansible]
│   ├── containers/                      [Subgroup – obrazy kontenerów Docker]
│   └── opentofu/                        [Subgroup – reużywalne moduły OpenTofu]
│
├── apps/                                [Group – aplikacje i usługi]
│   ├── vault-scrapper                   [Project – Node.js/Astro scraper dla Vault]
│   └── docs                             [Project – dokumentacja projektu (Astro)]
│
├── flows/                               [Group – współdzielone workflow CI/CD]
│   └── gitlab                           [Project – szablony pipeline GitLab CI]
│
├── ai/                                  [Group – infrastruktura AI]
│   └── openclaw/                        [Subgroup – agenci AI (OpenClaw platform)]
│
└── cicd/                                [Group – centralne CI/CD]
    └── gitlab-ci                        [Project – centralne procesy CI/CD]
```

### Stack technologiczny

| Warstwa | Technologia | Zastosowanie |
|---|---|---|
| IaC GitLab | OpenTofu 1.10.5+ / GitLab provider 18.8.2 | Zarządzanie obiektami GitLab |
| Automatyzacja | Ansible 2.11+ | Konfiguracja runner machines |
| Sekrety | HashiCorp Vault 5.6.0 (provider) | Tokeny, certyfikaty TLS |
| Cache CI/CD | NFS4 | Współdzielony cache runnerów |
| Deps updates | Renovate | Automatyczne aktualizacje zależności |
| Konteneryzacja | Docker (devcontainer) | Środowisko developerskie |

### Integracja z HashiCorp Vault

Wszystkie wrażliwe dane (tokeny, klucze SSH, certyfikaty TLS) pobierane są z Vault w czasie wykonania:

```bash
vault-1005.rachuna.dev:8200
  └── dev.rachuna/
      ├── auth/gitlab.com          → GITLAB_TOKEN, GITLAB_SSH_KEY
      └── auth/vault.rachuna.dev → VAULT_TOKEN
```

### Ansible Role Stack (kolejność wykonania)

| # | Role | Typ | Opis |
|---|---|---|---|
| 1 | `set-timezone` | External | Timezone, locale, język |
| 2 | `users-management` | External | Konta użytkowników, klucze SSH |
| 3 | `sudo` | External | Polityki sudo |
| 4 | `set-hostname` | External | FQDN hostname |
| 5 | `install-packages` | External | Pakiety systemowe (APT) |
| 6 | `certificates` | Local | Certyfikaty TLS z Vault |
| 7 | `gitlab-runner` | Local | Instalacja i rejestracja runnera |

External roles pobierane z `gitlab.com/dev.rachuna/artifacts/ansible-roles/` (wersja `1.0.0`).

---

## 📁 Struktura repozytorium

```bash
gitlab-com/
├── gitlab-profile/          # Ten projekt – dokumentacja i portfolio
│   ├── README.md            # Ten plik
│   ├── docs/
│   │   ├── gitlab.png
│   │   └── logo.png
│   ├── CONTRIBUTING.md
│   └── LICENCE
│
├── gitlab-runner-deployment/    # Automatyzacja konfiguracji GitLab Runner
│   ├── playbooks/
│   │   ├── install.yml          # Główny playbook
│   │   ├── test_connection.yml
│   │   └── roles/
│   │       ├── gitlab-runner/   # Local role
│   │       └── certificates/    # Local role
│   ├── inventory/
│   │   ├── hosts.yml            # gitlab-runner-1002/1003/1004
│   │   ├── group_vars/all/      # Zmienne globalne
│   │   └── host_vars/           # Zmienne per-host
│   ├── requirements.yml         # External roles (versioned)
│   └── README.md
│
└── iac-gitlab/              # IaC zarządzania strukturą GitLab
    ├── _providers.tf.json   # GitLab + Vault providers
    ├── _locals.tf.json
    ├── _data.tf.json        # Data sources z Vault
    ├── dev.rachuna.tf.json
    ├── dev.rachuna/      # Główny moduł OpenTofu
    │   ├── gitlab-profile.tf.json
    │   ├── devtools.tf
    │   ├── infrastructure.tf
    │   ├── artifacts.tf
    │   ├── apps.tf
    │   ├── flows.tf
    │   ├── ai.tf
    │   ├── cicd.tf
    │   ├── platform-policies.tf
    │   ├── devtools/        # Nested module
    │   ├── infrastructure/  # Nested module
    │   ├── artifacts/       # Nested module
    │   ├── apps/            # Nested module
    │   ├── flows/           # Nested module
    │   ├── ai/              # Nested module
    │   └── cicd/            # Nested module
    ├── data/                # Dane konfiguracyjne (labels, badges)
    ├── .devcontainer/       # DevContainer (OpenTofu + zsh)
    └── README.md
```

---

## 📚 External References

| Zasób | URL |
|---|---|
| GitLab – dev.rachuna | [gitlab.com/dev.rachuna](https://gitlab.com/dev.rachuna) |
| OpenTofu module – gitlab-group | [artifacts/opentofu/gitlab-group](https://gitlab.com/dev.rachuna/artifacts/opentofu/gitlab-group) |
| OpenTofu module – gitlab-project | [artifacts/opentofu/gitlab-project](https://gitlab.com/dev.rachuna/artifacts/opentofu/gitlab-project) |
| Ansible roles – zestaw ról | [artifacts/ansible-roles](https://gitlab.com/dev.rachuna/artifacts/ansible-roles) |
| GitLab Terraform Provider | [registry.terraform.io/providers/gitlabhq/gitlab](https://registry.terraform.io/providers/gitlabhq/gitlab/latest) |
| HashiCorp Vault Provider | [registry.terraform.io/providers/hashicorp/vault](https://registry.terraform.io/providers/hashicorp/vault/latest) |
| OpenTofu | [opentofu.org](https://opentofu.org) |
| Ansible Docs | [docs.ansible.com](https://docs.ansible.com) |

---

::include{file=.gitlab/footer.md}
