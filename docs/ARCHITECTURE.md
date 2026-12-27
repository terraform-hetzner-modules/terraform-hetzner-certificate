# `terraform-hetzner-certificate` Architecture

One call manages two independent collections of TLS certificates. The collection and its caller-supplied key
identify a certificate in Terraform. The name in Hetzner can change without changing that address.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource                      | Where | Purpose                                                            |
| ----------------------------- | ----- | ------------------------------------------------------------------ |
| `hcloud_managed_certificate`  | Root  | Ask Hetzner to issue and renew a certificate for a set of domains. |
| `hcloud_uploaded_certificate` | Root  | Register a certificate chain and its matching private key.         |

### Left out

- The deprecated `hcloud_certificate` alias adds no capabilities beyond the two dedicated resources.
- Callers generate keys and arrange issuance and renewal for uploaded certificates because the module receives existing PEM files or values.
- DNS zones and challenge delegation belong to the domain owner. Hetzner needs that delegation or a Hetzner DNS zone for managed issuance.
- Private keys stay out of outputs to limit disclosure. The provider still stores them in Terraform state.

## Replacement names

Both resources use `create_before_destroy`, so two names must coexist while consumers switch certificate IDs.
The default name combines the collection, map key and a 12-character SHA-256 suffix. The suffix uses the revision
and either the sorted domain set or the trimmed public certificate. Private keys never contribute to the name.
