# AGENTS.md

Guidance for AI coding assistants working in this repository.

## What this repo is
Ansible playbooks that automate Cisco Secure Firewall Management Center (FMC) with the `cisco.fmcansible` collection (`fmc_configuration` module, httpapi connection), with a step-by-step lab guide (Part 3 of a Python / Terraform / Ansible series).

## Layout
- `ansible/inventory.yml` – localhost only.
- `ansible/group_vars/all.yml` – FMC settings from environment variables; `allow_changes: false`.
- `ansible/vars/fmc_connection.yml` – httpapi connection settings, loaded by every playbook.
- `ansible/playbooks/get_*.yml` – read-only (7A–7C); `create_network_objects.yml` – write (7D).
- `ansible/playbooks/tasks/preflight.yml` – settings checks.
- `docs/lab-guide.md` – step-by-step lab; keep it in sync.

## Rules
- Never add credentials. Keep `fmc_verify_ssl` defaulting to true.
- Write playbooks: plan → `-e allow_changes=true` → apply, skipping existing objects.
- Operation names come from the FMC API (e.g. `getAllNetworkObject`, `createMultipleNetworkObject`).
- Run `yamllint .`, `--syntax-check`, `ansible-lint`; update README, the guide and CHANGELOG.md with behavior changes.
