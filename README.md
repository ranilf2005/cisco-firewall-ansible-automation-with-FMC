# Secure Firewall Ansible Automation with FMC: read and create FMC objects with the cisco.fmcansible collection

[![CI](https://github.com/ranilf2005/cisco-firewall-ansible-automation-with-FMC/actions/workflows/ci.yml/badge.svg)](https://github.com/ranilf2005/cisco-firewall-ansible-automation-with-FMC/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Ansible](https://img.shields.io/badge/ansible--core-2.15%2B-EE0000?logo=ansible)](https://docs.ansible.com/)
[![cisco.fmcansible](https://img.shields.io/badge/collection-cisco.fmcansible-049fd9?logo=cisco)](https://galaxy.ansible.com/ui/repo/published/cisco/fmcansible/)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](./CODE_OF_CONDUCT.md)

Ansible playbooks that automate **Cisco Secure Firewall Management Center (FMC)** with the **`cisco.fmcansible`** collection: read domains, network objects and security zones, then create network objects safely. Everything you need is in this repository: the playbooks in [`ansible/`](./ansible), a settings template ([`.env.example`](./.env.example)) and a step-by-step [lab guide](./docs/lab-guide.md). This is **Part 3** of a three-part series ([Python](https://github.com/ranilf2005/cisco-firewall-automation-with-python), [Terraform](https://github.com/ranilf2005/cisco-firewall-managing-FMC-objects-with-terraform), Ansible).

> [!WARNING]
> **Lab and learning use only.** Run this against a lab FMC. Review the plan output before applying changes, and follow your change-control process.

```mermaid
flowchart LR
  pb[/"Ansible playbook<br/>(YAML)"/] --> mod["cisco.fmcansible<br/>fmc_configuration module"]
  mod -- "httpapi connection<br/>HTTPS REST API" --> fmc[("FMC")]
  fmc -->|Deploy (manual)| ftd["FTD"]
  inv["inventory.yml<br/>localhost"] -.-> pb
  gv["group_vars/all.yml<br/>settings from env"] -.-> pb
```

**Status:** `1.2.0` · Beta · for labs, demos and workshops — not production. Tested with FMC 7.6.

## Use Case

**Problem.** Teams that already use Ansible for routers and switches often still manage the firewall by hand in the FMC GUI.

**Solution.** Use the same tool for FMC. The `fmc_configuration` module can call **any** FMC REST API operation by name, so read and write tasks become short, readable playbooks.

| Playbook | Use case | Type |
|---|---|---|
| `get_domain.yml` | 7A — list domains and their UUIDs | Read-only |
| `get_network_objects.yml` | 7B — list network objects | Read-only |
| `get_security_zones.yml` | 7C — list security zones | Read-only |
| `create_network_objects.yml` | 7D — create network objects (skips existing) | Write |

**Benefits to the organisation**
- One automation tool for the whole network, firewall included.
- Task-based playbooks that are easy to read, review and extend.

**Challenges solved during development**
- Running locally (no SSH) while switching to the httpapi connection only for FMC calls. The connection settings live once in `vars/fmc_connection.yml` instead of being repeated in every task.
- Making the create playbook safe to re-run: it looks up existing network and host objects and skips them, instead of failing with a duplicate error.
- Keeping credentials out of the repository: `group_vars/all.yml` reads them from environment variables.

**Ideas that would extend this**
- Port objects, object groups and access rules (`createMultipleAccessRule`).
- Reading objects from a CSV or YAML data file.
- Deployment with `getDeployableDevice` / `createDeploymentRequest` behind its own opt-in flag.

## Installation

### Prerequisites

| Requirement | Notes |
|---|---|
| Cisco Secure Firewall Management Center | 7.x with REST API enabled (tested with 7.6) |
| FMC API user | Dedicated account with rights to read and create objects |
| Python | 3.10 or later |
| ansible-core | 2.15 or later |
| Collections | `cisco.fmcansible`, `ansible.netcommon` |

### 1. Clone the repository

```bash
git clone https://github.com/ranilf2005/cisco-firewall-ansible-automation-with-FMC.git
cd cisco-firewall-ansible-automation-with-FMC
```

### 2. Create a virtual environment and install Ansible

```bash
python3 -m venv fw
source fw/bin/activate
pip install -r requirements.txt
```

### 3. Install the collections

```bash
ansible-galaxy collection install -r requirements.yml
```

### 4. Provide your FMC settings

```bash
cp .env.example .env
# edit .env: FMC_HOST, FMC_USERNAME, FMC_PASSWORD (FMC_VERIFY_SSL=false only for a lab FMC)
set -a; source .env; set +a
```

### 5. Test Ansible and FMC (read-only)

```bash
ansible all -i ansible/inventory.yml -m ping
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_domain.yml
export FMC_DOMAIN_UUID=<uuid printed by get_domain.yml>
```

## Configuration

| Variable (environment) | Ansible variable | Default | Purpose |
|---|---|---|---|
| `FMC_HOST` | `fmc_hostname` | — (required) | Your FMC URL, `https://<your-fmc-address>` |
| `FMC_USERNAME` | `fmc_username` | — (required) | API user |
| `FMC_PASSWORD` | `fmc_password` | — (required) | API password |
| `FMC_VERIFY_SSL` | `fmc_verify_ssl` | `true` | Certificate checks (set `false` for a lab FMC only) |
| `FMC_DOMAIN_UUID` | `domain_uuid` | — (required for 7B–7D) | Domain from `get_domain.yml` |
| — | `allow_changes` | `false` | Must be `true` for `create_network_objects.yml` to apply |

The objects to create are in the `objects_payload` list at the top of `create_network_objects.yml`.

## Usage

```bash
# Read-only
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_domain.yml
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_network_objects.yml
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_security_zones.yml

# Write: plan first, then apply
ansible-playbook -i ansible/inventory.yml ansible/playbooks/create_network_objects.yml
ansible-playbook -i ansible/inventory.yml ansible/playbooks/create_network_objects.yml -e allow_changes=true
```

**Rollback (lab):** delete the test object (for example `ANSIBLE_TEST_NET_02`) in **Objects ▸ Object Management ▸ Network**. It is not used by any rule, so no deployment is needed.

Reading the output: **`ok`** (green) means nothing changed; **`changed`** (yellow) means FMC was modified. The objects are not used by any rule, so no deployment is needed.

### Running the checks

```bash
pip install -r requirements-dev.txt
yamllint .
for p in ansible/playbooks/*.yml; do ansible-playbook -i ansible/inventory.yml --syntax-check "$p"; done
ansible-lint ansible/playbooks/
```

## Project structure

```
.github/                    CI workflow and issue templates
LICENSES/                   License texts (REUSE/SPDX)
ansible/
  inventory.yml             localhost, local connection
  group_vars/all.yml        FMC settings from environment variables
  vars/fmc_connection.yml   httpapi connection to FMC
  playbooks/
    get_domain.yml          7A read-only
    get_network_objects.yml 7B read-only
    get_security_zones.yml  7C read-only
    create_network_objects.yml  7D write (plan / apply)
    tasks/preflight.yml     settings checks
docs/
  lab-guide.md              Step-by-step lab
  REFERENCES.md             Cisco and collection documentation
  images/                   Screenshots for the guide
ansible.cfg, requirements.txt, requirements.yml, .env.example, .yamllint
AGENTS.md, CHANGELOG.md, CODE_OF_CONDUCT.md, CONTRIBUTING.md,
LICENSE, NOTICE, SECURITY.md
```

## Documentation

- [Lab guide](./docs/lab-guide.md) — full walkthrough with expected output
- [References](./docs/REFERENCES.md)
- [cisco.fmcansible on Ansible Galaxy](https://galaxy.ansible.com/ui/repo/published/cisco/fmcansible/) and [source](https://github.com/CiscoDevNet/FMCAnsible)
- [Security](./SECURITY.md)

## Related Sandbox

- [Cisco DevNet Sandbox](https://developer.cisco.com/site/sandbox/) — search for "Secure Firewall" / "FMC".
- [Cisco Modeling Labs](https://developer.cisco.com/modeling-labs/) — build your own FMC/FTD lab.
- Companion repos: [Python](https://github.com/ranilf2005/cisco-firewall-automation-with-python) (Part 1) and [Terraform](https://github.com/ranilf2005/cisco-firewall-managing-FMC-objects-with-terraform) (Part 2).

## Links to DevNet Learning Labs

- [Cisco Secure Firewall on DevNet](https://developer.cisco.com/secure-firewall/)
- [DevNet Learning Labs](https://developer.cisco.com/learning/)

## Known issues

- Name matching for "already exists" is exact (case-sensitive).
- The collection may print a harmless `ansible.module_utils.six` deprecation warning; set `deprecation_warnings = False` in `ansible.cfg` to hide it.
- `fmc_hostname` port is ignored; the connection uses HTTPS on 443.
- Bulk create sends all new objects in one call; if FMC rejects one, the whole call fails — check the error, fix the payload and re-run (existing ones are skipped).

## Getting help

- Bugs and questions: [GitHub Issues](https://github.com/ranilf2005/cisco-firewall-ansible-automation-with-FMC/issues/new/choose)
- Collection issues: [CiscoDevNet/FMCAnsible](https://github.com/CiscoDevNet/FMCAnsible/issues)

## Getting involved

Contributions are welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md). All participants are expected to follow the [Code of Conduct](./CODE_OF_CONDUCT.md).

## Credits and references

- **Author:** Ranil Fernando
- Inspired by the [Code Exchange repo template](https://github.com/CiscoDevNet/code-exchange-repo-template)
- Built on [CiscoDevNet/FMCAnsible](https://github.com/CiscoDevNet/FMCAnsible)

## Licensing info

This code is licensed under the Apache License, Version 2.0. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE).

Copyright 2026 Cisco Systems, Inc. and its affiliates.

Third-party tools are invoked, not redistributed: Ansible / ansible-core, `cisco.fmcansible` and `ansible.netcommon` (GPL-3.0-or-later); ansible-lint and yamllint for development.

## Disclaimer

This is an independent community project. It is **not** an official Cisco product, is **not** supported by Cisco TAC, and comes with no Cisco warranty. It is intended for lab, demo and enablement use. Review [SECURITY.md](./SECURITY.md) before running it against any FMC.

Cisco, Cisco Secure Firewall, Firewall Management Center, Firepower Threat Defense and Cisco Modeling Labs are trademarks or registered trademarks of Cisco Systems, Inc.
