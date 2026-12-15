# EpicBook on Azure — Infrastructure Repository (Terraform + Azure DevOps)

> **DMI Cohort 3 · Week 10 Assignment 4** — one of two repos: this one owns the infrastructure, the application repo owns configuration and deployment (Ansible)

![Architecture](architecture.png)

## The problem
Split infrastructure and application delivery into two repositories with two pipelines, so infrastructure changes are reviewed and approved before they touch Azure, and the application pipeline only receives the few non-secret values it needs.

## What this repo creates (austriaeast)
| Layer | Resources |
|---|---|
| Network | Resource group · VNet 10.0.0.0/16 · subnets frontend 10.0.1.0/24, backend 10.0.2.0/24, db 10.0.3.0/24 (**delegated** to MySQL Flexible Server) |
| Security | One NSG per subnet: frontend 80 from the internet, 22 from admin IPs only · backend 8080 from the frontend subnet only · db 3306 from the backend subnet only (all other inbound denied) |
| Compute | 2 × Ubuntu 22.04 VMs (frontend, backend), SSH-key auth only, static public IPs for Ansible |
| Database | Azure Database for MySQL Flexible Server 8.0 with **private access** through a VNet-linked private DNS zone |
| State | Remote state in an Azure Storage account (`azurerm` backend) |

## Pipeline (`azure-pipelines.yml`, self-hosted agent)
1. **Validate** — `terraform fmt -check`, `init -backend=false`, `validate`
2. **Plan** — `terraform plan -out=tfplan`, published as a **private pipeline artifact**
3. **Manual approval** — review the plan in the log
4. **Apply** — applies **exactly the approved plan file**, then prints the 4 non-sensitive outputs (app public IP, backend Ansible host, backend private IP, MySQL FQDN) for the application pipeline

Secrets: the Azure service principal comes from the service connection; MySQL admin credentials come from a secret variable group. Nothing sensitive is stored in this repo.

## What I learned / fixed
- The Azure for Students subscription only allows a few regions and has tight vCPU and public-IP quotas, so VM sizes and region were chosen around those limits.
- Dv2 (non-"s") VM sizes cannot use Premium disks, hence StandardSSD_LRS.
- Azure picks the MySQL availability zone itself; `ignore_changes = [zone]` stops Terraform from trying to "fix" it on every run.

## Cost and teardown
Two small VMs, two public IPs and a Burstable MySQL server. Run `terraform destroy` (or a destroy pipeline run) after testing.

---
**Christian Aryee** · Cloud & DevOps Engineer · [Portfolio](https://chrispok18.github.io) · [LinkedIn](https://linkedin.com/in/caryee) · [Medium](https://medium.com/@chrispok18)
