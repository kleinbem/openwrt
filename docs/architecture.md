# Architecture

High-level conductor structure for the `openwrt` router infrastructure workspace.

## System Overview

```mermaid
flowchart LR
  Just["justfile + .just/"] --> Builder["../openwrt-builder (Containerized ImageBuilder)"]
  Just --> Config["../openwrt-config (Ansible Provisioning & Router Inventory)"]
  Tools["tools/bootstrap.sh"] --> Hub["../kleinbem (repos.nix + shared .just/)"]
```

## Layout & Key Entry Points

| Path | Role | Key Entry Points |
|---|---|---|
| `justfile` | Interactive workspace hub for firmware builds (`just build`), Ansible provisioning (`just provision`), and offline validation. | `justfile` |
| `tools/` | Fresh-clone bootstrap helper (`tools/bootstrap.sh`) and router tooling scripts. | `tools/bootstrap.sh` |
| `docs/` | Router architecture, VLAN, and provisioning documentation. | `docs/` |

## Invariants

1. **Conductor only (no root flake):** `.envrc` loads `../nix-devshells#openwrt`; firmware builds live in `openwrt-builder` and router state lives in `openwrt-config`.
2. **Offline-first validation:** Linting and syntax checks run offline without touching live routers.
