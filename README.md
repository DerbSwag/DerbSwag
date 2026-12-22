# Natthawat (DerbSwag)

IT/System Infrastructure Engineer in Chonburi, Thailand, preparing for Cloud/DevOps roles. I support infrastructure and more than 100 users in a manufacturing environment, with hands-on work in networking, monitoring, automation, and incident response.

**Operational impact:** endpoint onboarding reduced from about 45 to 5 minutes per device; a Python ETL workflow reduced a recurring 3-hour weekly task to under 10 minutes. [Impact and evidence](#operational-impact) below explains the work and the scope of these internal estimates.

[Email](mailto:natthawat.derb@gmail.com) · [Infrastructure lab](https://github.com/DerbSwag/proxmox-k8s-infra) · [DevOps application lab](https://github.com/DerbSwag/Devops-fastapi-lab) · [Docker Compose lab](https://github.com/DerbSwag/fullstack-docker-compose)

## Selected Cloud/DevOps Projects

| Project | What it demonstrates | Evidence |
| --- | --- | --- |
| [Proxmox k3s Infrastructure Lab](https://github.com/DerbSwag/proxmox-k8s-infra) | Virtualization, Kubernetes, GitOps, monitoring, backup, and recovery practice in a public-safe lab. | [Architecture](https://github.com/DerbSwag/proxmox-k8s-infra/blob/master/docs/architecture.md) · [Disaster recovery](https://github.com/DerbSwag/proxmox-k8s-infra/blob/master/docs/disaster-recovery.md) · [Runbooks](https://github.com/DerbSwag/proxmox-k8s-infra/tree/master/docs/runbooks) |
| [DevOps FastAPI Lab](https://github.com/DerbSwag/Devops-fastapi-lab) | Containerized FastAPI, Kubernetes/Helm, CI, and observability practice. | [CI workflow](https://github.com/DerbSwag/Devops-fastapi-lab/blob/main/.github/workflows/ci.yml) · [Tests](https://github.com/DerbSwag/Devops-fastapi-lab/tree/main/tests) · [Project README](https://github.com/DerbSwag/Devops-fastapi-lab/blob/main/README.md) |
| [Fullstack Docker Compose](https://github.com/DerbSwag/fullstack-docker-compose) | React, Express and MySQL in Docker Compose with health checks. Real MySQL CRUD integration and Playwright browser E2E tests cover persistence, validation and database failure/recovery. CI #44 passed all three jobs (validate, integration, E2E). Local lab; no active server deployment. | [Passing CI #44](https://github.com/DerbSwag/fullstack-docker-compose/actions/runs/50990945790) · [CI workflow](https://github.com/DerbSwag/fullstack-docker-compose/blob/main/.github/workflows/ci.yml) · [Validation guide](https://github.com/DerbSwag/fullstack-docker-compose/blob/main/docs/PR_CI_VALIDATION.md) · [Project README](https://github.com/DerbSwag/fullstack-docker-compose/blob/main/README.md) |

The three selected projects are public-safe learning labs. Production experience and related demos are described below.

---

## Production Experience

### IT Support - Scope: IT/System Infrastructure Operations

PJ Chonburi Parawood Co., Ltd. | Jun 2025 - Present

Primary hands-on IT engineer for a manufacturing facility with 100+ users.

- Maintained FortiGate firewall, VLAN segmentation, SSL VPN, NAT, and network troubleshooting
- Supported Windows/Linux servers, factory systems, endpoints, printers, CCTV, and user operations
- Deployed Zabbix v7 monitoring for servers, Kubernetes nodes, Windows hosts, and CCTV/SNMP devices
- Automated recurring operational workflows using Python, PowerShell, and Batch, including Zabbix Agent deployment (see [Operational impact](#operational-impact))
- Created SOP, runbook, handover, and incident documentation for recurring IT operations
- Managed backup operations and basic restore checks; currently strengthening DR planning and restore-test process

### IT Infrastructure Support Engineer

Yuan Lin (Thailand) Co., Ltd. | Oct 2024 - May 2025

- Administered MikroTik network, VLAN segmentation, and QNAP NAS operations
- Managed GLPI helpdesk, remote support, endpoint support, and user troubleshooting
- Maintained company website, SEO updates, and Google Business Profile

### Operational impact

| Internal workflow | Change and scope | Public evidence |
| --- | --- | --- |
| Windows endpoint onboarding | Replaced manual inventory collection, agent installation, and device registration steps with scripted workflows. The estimate above is per device. | [Toolkit impact and architecture](https://github.com/DerbSwag/IT-Automation-Toolkit/blob/main/README.md) · [Inventory script](https://github.com/DerbSwag/IT-Automation-Toolkit/blob/main/inventory/Get-PCInfo.ps1) · [GLPI agent installer](https://github.com/DerbSwag/IT-Automation-Toolkit/blob/main/glpi/install_glpi.bat) |
| Weekly OT/HR reporting | Automated the SQL Server to Google Sheets ETL workflow using Python. The estimate above compares the recurring manual task with the automated workflow. | [Factory attendance demo](https://github.com/DerbSwag/factory_demo/blob/main/README.md) illustrates related attendance and OT logic using mock data. The original ETL implementation is outside the scope of this demo. |

The timing figures are approximate results reported from internal work. Public demos illustrate related implementations. Original company data and timing records are not published here, so the exact production timings cannot be independently verified from the public repositories.

---

## Technical Skills and Labs

- **Production operations:** FortiGate, MikroTik, VLAN/VPN/NAT, Windows Server, Linux, Zabbix, GLPI, QNAP NAS, Python, PowerShell, Bash, SQL Server, Google Workspace.
- **Infrastructure and DevOps labs:** Proxmox VE, k3s, Docker, Helm, ArgoCD, GitHub Actions, GHCR, Terraform, Ansible, Prometheus, Grafana, Loki, Alertmanager, cert-manager, and PostgreSQL. Practice spans company and home lab environments.
- **Additional IaC and provisioning practice:** [AWS Terraform](https://github.com/DerbSwag/aws-terraform-lab) and [Ansible playbooks](https://github.com/DerbSwag/ansible-playbooks).
- **Learning next:** AWS, Veeam, AD/GPO, SRE and DevSecOps fundamentals.

Historical lab: [Google Cloud DevOps Assistant](https://github.com/DerbSwag/devops-assistant-agent) explored RAG with Google Cloud Agent Builder and Gemini. The GCP environment is retired and the assistant is not currently deployed or running.

---

## Education & Certifications

Diploma - Digital Business Technology  
Bangkok Technical Business Administration Vocational College | GPA: 3.36

Certifications:

- Google AI Essentials - Google
- Google Prompting Essentials - Google
- Python Programming - FutureSkill
- GitHub for Developers - BorntoDev
- Google UX Design - Google

---

## Contact

- Email: natthawat.derb@gmail.com
- Location: Chonburi, Thailand
- GitHub: [github.com/DerbSwag](https://github.com/DerbSwag)

Open to: System / Infrastructure Engineer roles, network/system implementation, junior Cloud/DevOps opportunities, and automation-focused IT operations.

Building infrastructure, automation, and realistic hands-on labs one practical step at a time.
