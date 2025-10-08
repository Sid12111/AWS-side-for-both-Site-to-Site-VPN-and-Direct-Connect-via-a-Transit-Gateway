# AWS Site‑to‑Site VPN + Direct Connect (Transit Gateway) — Terraform

This project deploys:
- VPC with public/private subnets (2 AZs)
- Transit Gateway (TGW) and VPC attachment
- Site‑to‑Site VPN (BGP) to your on‑prem router
- Direct Connect Gateway + Private VIF, associated to TGW (requires existing DX connection)

Design
- Hub-and-spoke with AWS Transit Gateway as the hub
- VPC routes to on‑prem networks go via the TGW
- BGP for both VPN and DX for dynamic routing
- TGW default route table used, with association/propagation enabled

Prerequisites
- Terraform >= 1.5
- AWS credentials (env vars or profile)
- For VPN:
  - Public IP of your on‑prem VPN device (Customer Gateway)
  - Your on‑prem BGP ASN
- For Direct Connect:
  - An active DX connection (connection_id from AWS Console/CLI)
  - A VLAN ID for the Private VIF
  - BGP IPs for the VIF peer (use a /30, e.g. 169.254.200.1/30 and 169.254.200.2/30)
  - Optional BGP MD5 key (bgp_auth_key)

Quick start
1) Fill terraform.tfvars
- Copy terraform.tfvars.example to terraform.tfvars and edit values.

2) Init and apply
```bash
cd terraform
terraform init
terraform plan
terraform apply

3) Outputs to configure on‑prem
The apply will print:
-VPN outside IPs (tunnel1/2)
-VPN tunnel inside CIDRs
-Pre-shared keys (if auto-generated)
-TGW ID, VPC CIDR, on‑prem CIDRs

4) Configure your on‑prem device
Establish two IPsec tunnels to AWS using the outside IPs and PSKs
Configure BGP to the tunnel inside IPs (169.254.x.x/30) with your ASN
Advertise your on‑prem prefixes (on_prem_cidrs)
Accept AWS VPC prefixes (e.g., 10.100.0.0/16)
5) Direct Connect notes
-You cannot create a physical DX connection with Terraform; you must have a live connection_id first.
-This project will:
-Create a Direct Connect Gateway (DXGW)
-Create a Private VIF on the existing connection
-Associate the DXGW to your Transit Gateway
-BGP will come up when your provider has provisioned the circuit, you’ve set the VLAN, BGP IPs, and --(optionally) MD5 key on your router.

## Routing behavior

TGW default route table has both association and propagation enabled; VPC, VPN, and DX attachments propagate routes.
VPC private route table adds routes to on_prem_cidrs via TGW.
Use your on‑prem router policy to prefer DX over VPN (e.g., adjust BGP LOCAL_PREF).
Security tips

Restrict on_prem_cidrs to exactly the prefixes you own.
Consider setting bgp_auth_key for DX and using strong PSKs for VPN.
Add Security Group/NACL rules as needed for your workloads.

Clean up

Bash

cd terraform
terraform destroy