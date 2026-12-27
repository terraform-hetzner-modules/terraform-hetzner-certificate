# Upgrading `terraform-hetzner-certificate`

This module requires Terraform or OpenTofu `>= 1.7` and `hetznercloud/hcloud ~> 1.70`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep the keys in `managed` and `uploaded` stable. Check [replacement names](../README.md#replacement-behavior)
before rotating a private key or forcing replacement of a certificate.

No release has required a migration so far. The upgrade steps have not been tested in a live Hetzner project.
