# Hi, I'm Akthar Barvees 👋

Cloud operations engineer based in **Dubai, UAE**. I have 3+ years of hands-on work running Linux servers, cloud platforms and monitoring for enterprise and banking workloads.

- Automated OS patching with **Ansible** across a 1,000+ server Linux estate. This cut effort by 75% (from 8 hours to 2 hours per cycle) with zero failed patches.
- Supported **AWS** and **Azure** workloads for a banking and payments client (Fiserv).
- Built monitoring and alerting with **Prometheus**, **Grafana** and **Zabbix**.
- BSc in Cybersecurity and Networks, Teesside University.

## 🔧 Featured project: [cloud-ops-lab](https://github.com/aktharbarvees09-crypto/cloud-ops-lab)

[![CI](https://github.com/aktharbarvees09-crypto/cloud-ops-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/aktharbarvees09-crypto/cloud-ops-lab/actions/workflows/ci.yml)

Thirteen hands-on labs with runbooks, tested by GitHub Actions on every commit:

| Lab | What it shows |
|-----|---------------|
| 01 – Observability | Prometheus, Grafana and Alertmanager behind Nginx with TLS, with SLO burn-rate alerts |
| 02 – Kubernetes | Self-healing, zero-downtime rolling updates, rollback, PodDisruptionBudget, HPA and NetworkPolicy |
| 03 – Terraform on AWS | VPC, EC2 web tier, encrypted S3 backups and CloudWatch alarms, built from reusable modules |
| 04 – Ansible patching | Rolling OS patches with VMware snapshots, health checks and a snapshot rollback playbook |
| 05 – Ops scripts | Bash health checks and Python backup verification, with pytest tests |
| 06 – LLM log summarizer | Python tool that redacts secrets from logs, asks a local LLM (Ollama) for an incident summary and validates the JSON |
| 07 – GPU monitoring | NVIDIA GPU health check and Prometheus exporter, 8 tested alerts, Grafana dashboard and runbook |
| 08 – Zabbix monitoring | Zabbix 7.0 set up through its API: Linux template, application health check and an alert proven to fire and clear |
| 09 – Backup and DR | Encrypted PostgreSQL backups with checksums, restore drills that verify every row, RTO/RPO, disaster recovery tests |
| 10 – Linux storage | LVM online growth while in use, snapshot rollback, NFS with root_squash, iSCSI with CHAP, storage health check |
| 11 – Windows Server | PowerShell for Active Directory, Group Policy, DFS, WSUS update rings and a Hyper-V cluster; DFS and WSUS built for real on Windows Server 2025 in CI |
| 12 – Azure DevOps | Azure Pipelines with approvals and blue-green slot swaps (0 failed requests in tests), Azure Policy, ARM template, KQL alerts |
| 13 – ELK logging | Elasticsearch, Logstash, Kibana and Filebeat 9.6: Nginx and Linux logs parsed into fields, dashboard, error-spike alert |

## 🗂️ More projects

| Project | What it shows | CI |
|---|---|---|
| [azure-terraform-lab](https://github.com/aktharbarvees09-crypto/azure-terraform-lab) | Azure infrastructure as code: VNet, Linux VM, backup storage, monitoring and AKS modules, tested with `terraform test` and TFLint | [![CI](https://github.com/aktharbarvees09-crypto/azure-terraform-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/aktharbarvees09-crypto/azure-terraform-lab/actions/workflows/ci.yml) |
| [helm-argocd-gitops](https://github.com/aktharbarvees09-crypto/helm-argocd-gitops) | GitOps delivery: Helm chart and Argo CD ApplicationSet, staging syncs automatically, production is promoted by hand; CI deploys to a kind cluster | [![CI](https://github.com/aktharbarvees09-crypto/helm-argocd-gitops/actions/workflows/ci.yml/badge.svg)](https://github.com/aktharbarvees09-crypto/helm-argocd-gitops/actions/workflows/ci.yml) |
| [jenkins-cicd-pipeline](https://github.com/aktharbarvees09-crypto/jenkins-cicd-pipeline) | Jenkins configured as code: 8-stage pipeline with tests, image scan, staging and production deploys, and automatic rollback when the smoke test fails | [![CI](https://github.com/aktharbarvees09-crypto/jenkins-cicd-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/aktharbarvees09-crypto/jenkins-cicd-pipeline/actions/workflows/ci.yml) |
| [linux-hardening-ansible](https://github.com/aktharbarvees09-crypto/linux-hardening-ansible) | Ansible hardening for Rocky Linux 9 and Ubuntu 24.04 (SSH, sudo, kernel, auditd, firewall, SELinux) with a PASS/FAIL compliance checker | [![CI](https://github.com/aktharbarvees09-crypto/linux-hardening-ansible/actions/workflows/ci.yml/badge.svg)](https://github.com/aktharbarvees09-crypto/linux-hardening-ansible/actions/workflows/ci.yml) |
| [rke2-platform-lab](https://github.com/aktharbarvees09-crypto/rke2-platform-lab) | Kubernetes platform on RKE2: Rancher, Istio strict mTLS, Flux GitOps, Velero backup and restore, air-gapped install with Harbor; each tested on a real RKE2 cluster | [![CI](https://github.com/aktharbarvees09-crypto/rke2-platform-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/aktharbarvees09-crypto/rke2-platform-lab/actions/workflows/ci.yml) |
| [gpu-k8s-lab](https://github.com/aktharbarvees09-crypto/gpu-k8s-lab) | GPUs on Kubernetes: NVIDIA GPU Operator on RKE2 for an RTX 3070, time-slicing (1 GPU shared by 4 pods), vLLM through its own Helm chart, DCGM metrics and alerts | [![CI](https://github.com/aktharbarvees09-crypto/gpu-k8s-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/aktharbarvees09-crypto/gpu-k8s-lab/actions/workflows/ci.yml) |
| [devsecops-pipeline-lab](https://github.com/aktharbarvees09-crypto/devsecops-pipeline-lab) | DevSecOps pipeline: SonarQube quality gate (SAST), OWASP ZAP API scan (DAST), HashiCorp Vault secrets through CI OIDC identity; GitHub Actions and GitLab CI | [![CI](https://github.com/aktharbarvees09-crypto/devsecops-pipeline-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/aktharbarvees09-crypto/devsecops-pipeline-lab/actions/workflows/ci.yml) |

## 🧰 Skills

**Linux:** RHEL, CentOS, SUSE, Ubuntu · **Scripting:** Bash, Python, PowerShell
**Cloud:** AWS, Azure, VMware vSphere · **Containers:** Docker, Kubernetes, OpenShift
**Automation:** Ansible, Terraform · **CI/CD:** GitHub Actions, Jenkins, Git
**Monitoring:** Prometheus, Grafana, Zabbix, CloudWatch · **Web:** Nginx (reverse proxy, TLS)

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/akthar-barvees-648b48434). I'm open to cloud operations, Linux and DevOps roles in the UAE.
