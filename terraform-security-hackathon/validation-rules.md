# Terraform Validation Rules

Formatting and `terraform validate` pass. Public S3 block flags are true and public ACL removed. IAM contains no `Action = "*"` or `Resource = "*"`. No unrestricted 22/3389/5432 ingress. EC2 root encrypted, monitoring true, IMDSv2 required. Required tags exist. Dummy access/secret values absent. Logging resources configured.
