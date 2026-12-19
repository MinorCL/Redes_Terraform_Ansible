# Azure Linux IaC & NGINX Automation (EIF-208 — UNA)

Infrastructure-as-Code and configuration-management implementation for the Linux web tier of the **EIF-208 Comunicaciones y Redes** course project (Universidad Nacional de Costa Rica, I Ciclo 2026). Provisioned two Ubuntu 22.04 LTS virtual machines on Microsoft Azure with Terraform and configured NGINX, Let's Encrypt TLS, and UFW with Ansible.

> **Environment status:** Azure resources were torn down after grading to avoid ongoing student-subscription charges. Historical IPs in `ansible/inventory.ini` (`40.70.188.172`, `20.69.255.109`) are kept only as an artifact of the original run.

## Scope vs. Full Course Specification
- **Included in this repository:** Azure provider setup (`azurerm ~> 3.0`), resource group (`redesProyecto`, `East US 2`), VNet (`10.0.0.0/16`) and subnet (`10.0.1.0/24`), network security group (`nsg-web` allowing `22/tcp` and `443/tcp` inbound) associated with the subnet, Static Standard Public IPs (`pip-linux1`, `pip-linux2`) with Terraform outputs, two `Standard_D2s_v3` Ubuntu 22.04 VMs, automated `inventory.ini` generation, and Ansible provisioning for NGINX, Certbot, and UFW.
- **Outside this repository:** Windows Server 2016 Active Directory domain controller, Azure Load Balancer rule configuration, and Part 2 of the syllabus (containerized app, registry, CI/CD, and Kubernetes deployment).

## Architecture & Provisioning Flow
- **Terraform (`azurerm ~> 3.0` — `East US 2`):**
  - `azurerm_resource_group` (`redesProyecto`)
  - `azurerm_virtual_network` (`10.0.0.0/16`) → `subnet-principal` (`nsg-web`: `22/tcp`, `443/tcp`)
  - `azurerm_public_ip` (`pip-linux1`, `pip-linux2`) + NICs + outputs (`ip_vm_linux1`, `ip_vm_linux2`)
  - `azurerm_linux_virtual_machine` (`vm-linux1`, `vm-linux2` — Ubuntu 22.04 LTS)
  - `local_file` (`inventory_gen.tf` + `inventory.tpl`) → `../ansible/inventory.ini`
- **Ansible (`playbook.yml` → `webservers`):**
  - `apt` cache + `nginx`, `certbot`, `python3-certbot-nginx`
  - Certbot (`--nginx`, non-interactive) for `redes.eastus2.cloudapp.azure.com`
  - Template `nginx.conf.j2` (HTTP → 301 HTTPS, TLSv1.2/TLSv1.3, `/var/www/html`)
  - Cron job: `certbot renew --quiet && systemctl reload nginx` (every 15 days, 03:00)
  - UFW: default deny, allow `22/tcp`, `80/tcp`, `443/tcp`

## Repository Layout
- `terraform/provider.tf` — Provider configuration (`hashicorp/azurerm` `~> 3.0`).
- `terraform/main.tf` — Resource group (`redesProyecto`) and quick-run notes.
- `terraform/network.tf` — VNet and subnet definitions.
- `terraform/nsg.tf` — Network security group (`nsg-web`), inbound rules for SSH/HTTPS, and subnet association.
- `terraform/linux_vms.tf` — Public IPs, NICs, and Ubuntu 22.04 VMs.
- `terraform/outputs.tf` — Outputs for `ip_vm_linux1` and `ip_vm_linux2`.
- `terraform/inventory_gen.tf` & `terraform/inventory.tpl` — Renders `ansible/inventory.ini` from Terraform outputs.
- `terraform/.terraform.lock.hcl` — Locked provider hashes (`3.117.1`).
- `ansible/playbook.yml` — Idempotent server setup, TLS issuance, cron renewal, and UFW.
- `ansible/nginx.conf.j2` — NGINX virtual host with HTTPS redirect and TLS 1.2/1.3 baseline.
- `ansible/inventory.ini` — Generated host inventory from the lab deployment.

## How to Reproduce (With Active Azure Subscription)
1. Authenticate with Azure CLI (`az login`) and ensure your SSH key exists.
2. Review `linux_vms.tf` (currently points `public_key` to `C:/Users/Usuario/.ssh/id_rsa.pub`; parameterize before reuse).
3. Provision infrastructure and generate the Ansible inventory: `cd terraform && terraform init && terraform apply`.
4. Wait for cloud-init/SSH readiness, then configure both nodes: `cd ../ansible && ansible-playbook -i inventory.ini playbook.yml`.

## Engineering Notes & Hardening Follow-ups
- **NSG vs. UFW discrepancy:** `nsg-web` currently allows `22/tcp` and `443/tcp` (not `80/tcp`), whereas `playbook.yml` opens `80/tcp` in UFW for Certbot/HTTP-to-HTTPS redirect; align both layers before re-running Certbot HTTP-01 challenges.
- **Least privilege & hygiene:** Restrict SSH source CIDRs instead of `*`, parameterize the SSH key path via Terraform variables, and avoid committing stale IP inventories when rotating environments.
