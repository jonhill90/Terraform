# Terraform: agent orientation

*(`CLAUDE.md` is a symlink to this file; edit `AGENTS.md` only.)*

**What this is:** public repository of Terraform/OpenTofu examples and planned centralized reusable modules (`central-hub STD-0009`, `library` archetype).

## Hard Rules

1. **Public repository hygiene (`central-hub D-0013`).** Never commit secrets, real cloud tenant/subscription/account IDs, internal hostnames, private IP addresses, real domain names, or `.tfstate` files. Parameterize all environment-specific values as variables with no private defaults.
2. **Module conventions for new code.** Place new reusable modules under `modules/<provider>/<name>/` with `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`, and `examples/`. Never share Terraform state across module folders.
3. **Preserve existing examples unless explicitly tasked.** Do not delete or rewrite `AWS/Examples/` or `VMWare/Examples/` without explicit scope.
4. **No empty placeholder directories.** Create `docs/` or `modules/` directories only when real files arrive.
5. **Branch + PR discipline.** Work on a short-lived branch off `master`, keep commits SSH-signed with zero `Co-authored-by` trailers, and run formatting/validation checks before merging.

## Where to Look

| Need | Location |
|---|---|
| Human overview and layout | [README.md](README.md) |
| AWS Windows EC2 deployment example | [AWS/Examples/README.md](AWS/Examples/README.md) |
| VMware Windows deployment example | `VMWare/Examples/` |

## Validation

```bash
terraform fmt -check -recursive
```
