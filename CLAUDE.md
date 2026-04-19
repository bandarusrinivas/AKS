# CLAUDE.md — AI Assistant Guide for Azure Kubernetes Service (AKS) Repository

## Repository Overview

This is **Microsoft's official Azure Kubernetes Service (AKS) public repository** for issue tracking, feature requests, and documentation. It is **not a source code repository** — it contains no application code, build systems, or test suites. Its purpose is:

- Community engagement and issue tracking for the AKS managed service
- Official release notes and changelog
- Preview feature documentation and opt-in guides
- ARM template examples for common configurations
- VHD (Virtual Hard Drive) release notes for AKS node images

## Repository Structure

```
/
├── CHANGELOG.md              # Full AKS release history with features, fixes, component updates
├── README.md                 # Project overview, support policy, bug reporting guidelines
├── previews.md               # How to enable AKS preview features via azure-cli
├── .gitignore                # Excludes only .DS_Store
├── .github/
│   ├── CONTRIBUTING.md       # Security disclosure policy (secure@microsoft.com)
│   ├── config.yml            # Sentiment bot configuration (toxicity threshold: 0.7)
│   ├── issue_template.md     # Bug report template requiring repro steps
│   ├── lock.yaml             # Auto-locks closed issues after 365 days of inactivity
│   ├── move.yml              # Issue routing to other repos (aks-engine, azure-cli, etc.)
│   └── stale.yml             # Auto-marks issues stale after 180 days, closes after 14 more
├── examples/
│   └── vnet/
│       ├── 00-README.md      # VNet example walkthrough
│       ├── 01-aks-vnet.json  # ARM template: create a custom VNet
│       └── 02-aks-custom-vnet.json  # ARM template: deploy AKS cluster on custom VNet
└── vhd-notes/
    └── aks-ubuntu/           # Node image release notes (Ubuntu 16.04 and 18.04)
        ├── AKSUbuntu-1604-*.txt
        └── AKSUbuntu-1804-*.txt
```

## Key Documents

### CHANGELOG.md
- Documents all AKS service releases (weekly cadence)
- Each entry is structured as: `## Release YYYY-MM-DD` with subsections:
  - **Important Service Updates** — breaking changes or deprecation notices
  - **Features** — new generally-available capabilities
  - **Preview Features** — opt-in early-access capabilities
  - **Bug Fixes** — resolved issues
  - **Behavior Changes** — changes in default behavior
  - **Component Updates** — version bumps for Azure CNI, NPM, node images, etc.

### previews.md
- Explains the AKS preview feature opt-in process
- References the [AKS roadmap](https://github.com/Azure/AKS/projects/1#column-5273286)
- Commands to manage preview features:
  ```bash
  az extension add --name aks-preview
  az extension remove --name aks-preview
  az feature register --name <FEATURE_NAME> --namespace Microsoft.ContainerService
  az provider register --namespace Microsoft.ContainerService
  ```

### examples/vnet/
- ARM templates demonstrate deploying AKS with Azure CNI on a pre-existing VNet
- Key environment variables used in examples:
  ```
  SPN_PW, SPN_CLIENT_ID     # Service Principal credentials
  AKS_SUB                   # Azure Subscription ID
  AKS_RG, AKS_NAME          # AKS cluster resource group and name
  AKS_VNET_RG, AKS_VNET_NAME, AKS_VNET_RANGE   # VNet configuration
  AKS_SUBNET1/2_NAME, AKS_SUBNET1/2_RANGE       # Subnet configuration
  AKS_SVC_RANGE, AKS_DNS_IP, AKS_BRIDGE_IP      # Kubernetes networking
  ```

### vhd-notes/
- Text files documenting each AKS node image build
- Contents include: kernel versions, pre-installed packages, container runtime versions, CNI plugin versions, pre-pulled container images

## GitHub Automation

This repository uses several Probot apps configured in `.github/`:

| App | Config | Behavior |
|-----|--------|----------|
| **probot-stale** | `stale.yml` | Marks issues stale after 180 days; closes them 14 days later. Exempt labels: `pinned`, `security`, `feature`, `roadmap`, `enhancement`, `known-issue`, `bug`, `triage` |
| **sentiment-bot** | `config.yml` | Flags toxic comments above threshold 0.7 |
| **move-issues** | `move.yml` | Routes issues to: `Azure/aks-engine`, `virtual-kubelet/virtual-kubelet`, `Azure/azure-cli`, `Azure/azure-cli-extensions` |
| **lock-threads** | `lock.yaml` | Auto-locks issues/PRs after 365 days of inactivity post-close |

## Conventions for AI Assistants

### What to do in this repository

1. **Update CHANGELOG.md** — When adding release notes, follow the established format exactly:
   - Header: `## Release YYYY-MM-DD`
   - Subheader: `**This release is rolling out to all regions**`
   - Sections: `Features`, `Preview Features`, `Bug Fixes`, `Behavior Changes`, `Component Updates`
   - Use bullet points with links where applicable

2. **Update previews.md** — When adding or removing preview features, follow the existing format and link to feature documentation

3. **ARM templates** — Keep JSON ARM templates consistent with the existing examples; use parameters rather than hard-coded values

4. **VHD release notes** — Add new `.txt` files in `vhd-notes/aks-ubuntu/` using the naming convention `AKSUbuntu-{OS_VERSION}-{YYYY.MM.DD}.txt`

### What NOT to do

- **Do not create source code files** — This is not a code repository
- **Do not create CI/CD pipelines** — This repo uses only GitHub automation via Probot apps
- **Do not add test frameworks or package manifests** — No build tooling belongs here
- **Do not include sensitive data** — No subscription IDs, cluster names, or credentials in any file; the issue template explicitly warns against this

### Issue Template Compliance

Bug reports filed here must include:
- Clear, reproducible steps outside the user's specific cluster
- Kubernetes version (`kubectl version` output)
- Cluster size and workload description
- Relevant YAML, scripts, or commands

Security issues must **not** be filed here — they go to `secure@microsoft.com`.

### Commit Message Style

Based on the repository history:
- Use short, descriptive present-tense commit messages
- Focus on what changed (e.g., `Add release notes for 2020-05-04`, `Update VHD notes for Ubuntu 18.04`)

## Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| Cloud | Microsoft Azure |
| Orchestration | Kubernetes (managed via AKS) |
| Node OS | Ubuntu 16.04 LTS, Ubuntu 18.04 LTS |
| Container Runtime | Moby, containerd, Docker |
| Networking | Azure CNI, Azure Network Policy Manager (NPM) |
| Infrastructure as Code | ARM Templates (JSON) |
| CLI | Azure CLI (`az`) with `aks-preview` extension |
| GPU | NVIDIA Docker, NVIDIA Container Runtime |

## Support Channels

- **Bugs/Features**: File issues in this repository (best-effort support)
- **Urgent/Production issues**: [Azure Support](https://azure.microsoft.com/support/options/) — NOT this repository
- **Security vulnerabilities**: Email `secure@microsoft.com` — NOT this repository
- **AKS-Engine issues**: [Azure/aks-engine](https://github.com/Azure/aks-engine)
- **Azure CLI issues**: [Azure/azure-cli](https://github.com/Azure/azure-cli)
- **Official docs**: [AKS Support Policies](https://docs.microsoft.com/en-us/azure/aks/support-policies)
