# Terraform Module Block

Reusable Terraform modules for provisioning cloud infrastructure.

## Structure

```
├── main/       # Root module — orchestrates child modules
├── module/     # Reusable sub-modules (compute, network, storage, etc.)
└── README.md
```

## Usage

```hcl
module "example" {
  source = "./module"
  # ... configuration variables
}
```

## Planned Modules

- VPC / Networking
- EC2 / Compute
- S3 / Storage
- IAM / Security
- RDS / Databases

## Prerequisites

- Terraform >= 1.5
- Cloud provider credentials (AWS, GCP, or Azure)
