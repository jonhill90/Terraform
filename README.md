# Terraform

Reusable Terraform and OpenTofu examples and future shared module catalog (`central-hub STD-0009`, `library` archetype).

## Current Layout

| Path | What it holds |
|---|---|
| `AWS/Examples/` | Windows EC2 deployment example with PowerShell bootstrap and configuration scripts ([AWS/Examples/README.md](AWS/Examples/README.md)) |
| `VMWare/Examples/` | Windows VMware deployment example with PowerShell configuration scripts |
| [AGENTS.md](AGENTS.md) | Agent rules, hygiene constraints, and validation commands |

## Planned Direction

Reusable Terraform/OpenTofu modules consumed across platform and cloud hubs will land under `modules/<provider>/<name>/` with semantic version tags (`vX.Y.Z`), per-module `README.md`, `examples/`, and automated validation CI. Existing examples remain intact until refactored or retired.

## Validation

```bash
terraform fmt -check -recursive
```
