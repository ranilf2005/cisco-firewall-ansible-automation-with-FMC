# Lab Guide — Ansible Automation with FMC

Lab 2 · Part 3 of the Cisco dCloud **Secure Firewall Automation** lab (USE CASE 7). The published version with screenshots is at <https://ranilf2005.github.io/dcloud_automation/lab2-ansible/>.

**Time:** about 40 minutes · **Level:** beginner

You will start with **read-only** playbooks (domains, network objects, security zones) and then **create one network object**.

| Part | Tool | Style |
|------|------|-------|
| [Part 1 — Python](https://github.com/ranilf2005/cisco-firewall-automation-with-python) | Python + REST API | *Imperative* |
| [Part 2 — Terraform](https://github.com/ranilf2005/cisco-firewall-managing-FMC-objects-with-terraform) | Terraform | *Declarative* |
| **Part 3 — this repo** | Ansible | *Task-based* |

---

## How it works

Ansible runs on your workstation (`localhost`, no SSH). Each FMC playbook loads `vars/fmc_connection.yml`, which switches the play to the **httpapi** connection from the `cisco.fmcansible` collection. The **`fmc_configuration`** module then calls an FMC REST API operation by name — for example `getAllDomain` or `createMultipleNetworkObject`.

---

## Before you start

You need the Part 1 environment: the **Ubuntu 26.04 (Code Server & GitLab)** workstation at `198.18.1.18` and **FMC 7.6** at `198.18.1.10`. Credentials are in your dCloud session details and the published lab guide (not stored here). Part 1 USE CASE 1 also gives you the **Global** domain UUID.

---

## Step 1 — Go to the project and activate the venv

```bash
cd cisco-firewall-ansible-automation-with-FMC          # in dCloud: cd ~/secure-firewall-automation-starter
python3 -m venv fw                      # first time only
source fw/bin/activate                  # prompt starts with (fw)
```

## Step 2 — Check that Ansible is installed

```bash
pip install -r requirements.txt         # first time only
ansible --version
```

If you see `ansible: command not found`, the venv is not active.

## Step 3 — Install the collections

```bash
ansible-galaxy collection install -r requirements.yml
```

A **collection** is a vendor package of modules. `cisco.fmcansible` provides `cisco.fmcansible.fmc_configuration`; `ansible.netcommon` provides the httpapi connection it uses.

## Step 4 — Check the file structure

```bash
find ansible -maxdepth 3 -type f | sort
```

```text
ansible/
├── inventory.yml                     # WHERE Ansible runs (localhost)
├── group_vars/
│   └── all.yml                       # FMC settings (from environment variables)
├── vars/
│   └── fmc_connection.yml            # httpapi connection settings
└── playbooks/
    ├── get_domain.yml                # 7A: read domains          (read-only)
    ├── get_network_objects.yml       # 7B: read network objects  (read-only)
    ├── get_security_zones.yml        # 7C: read security zones   (read-only)
    ├── create_network_objects.yml    # 7D: create network object (WRITE)
    └── tasks/preflight.yml           # settings checks
```

> **Coming from the dCloud starter kit?** The playbook names and FMC operations are the same. Two differences: the FMC connection settings live once in `vars/fmc_connection.yml` (the starter repeated them in every task), and the settings come from environment variables instead of being typed into `group_vars/all.yml`.

## Step 5 — Verify the inventory

```bash
cat ansible/inventory.yml
```

One host, `localhost`, with `ansible_connection: local`. FMC is not in the inventory; the module reaches it over HTTPS.

## Step 6 — Set your FMC settings

`ansible/group_vars/all.yml` reads the settings from environment variables, so no password is stored in the repository.

```bash
cp .env.example .env
```

Edit `.env`: `FMC_HOST=https://198.18.1.10`, `FMC_USERNAME`, `FMC_PASSWORD`, and — because the lab FMC uses a self-signed certificate — `FMC_VERIFY_SSL=false`. Then load it into your shell:

```bash
set -a; source .env; set +a
```

> Run `set -a; source .env; set +a` again in every new terminal. In production, use `ansible-vault` or your CI/CD secret store.

## Step 7 — First test: Ansible ping

```bash
ansible all -i ansible/inventory.yml -m ping
```

Expected: `localhost | SUCCESS => { "ping": "pong" }`. This tests **Ansible only** (not an ICMP ping, and not FMC).

## Step 8 — USE CASE 7A: Get domains

```bash
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_domain.yml
```

The playbook lists every domain with its UUID and prints the command for the next step:

```text
"msg": "export FMC_DOMAIN_UUID=e276abec-e0f2-11e3-8169-6d9ed49b625f"
```

Run that `export` (and add the value to `.env`). Compare it with `outputs/reports/domains.json` from Part 1 or the FMC API Explorer (`https://198.18.1.10/api/api-explorer`).

> A pink `DEPRECATION WARNING` about `ansible.module_utils.six` comes from the collection, not your playbook. It is harmless.

## Step 9 — USE CASE 7B: Get network objects

```bash
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_network_objects.yml
```

Compare with **Objects ▸ Object Management ▸ Network**. You should find `APP1_NET` from Part 1.

## Step 10 — USE CASE 7C: Get security zones

```bash
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_security_zones.yml
```

The zones (`inside`, `outside`) must match FMC and Part 1's `security_zones.json`.

## Step 11 — USE CASE 7D: Create one test network object

Look at the playbook first:

```bash
cat ansible/playbooks/create_network_objects.yml
```

Change the payload to a **brand-new name** if you like:

```yaml
objects_payload:
  - name: ANSIBLE_TEST_NET_02
    value: 10.99.98.0/24
    type: Network
    description: Test object created by Ansible
```

**Plan** (changes nothing):

```bash
ansible-playbook -i ansible/inventory.yml ansible/playbooks/create_network_objects.yml
```

```text
"Already exist (skipped): []"
"To create: ['ANSIBLE_TEST_NET_02']"
"No changes made. Review the plan above, then re-run with -e allow_changes=true."
```

**Apply:**

```bash
ansible-playbook -i ansible/inventory.yml ansible/playbooks/create_network_objects.yml -e allow_changes=true
```

The `Create objects` task shows **`changed`** and the recap shows **`changed=1 failed=0`**.

| Playbook line | Meaning |
|---------------|---------|
| `vars_files: ../vars/fmc_connection.yml` | Switch to the FMC httpapi connection |
| `operation: getAllNetworkObject` / `getAllHostObject` | Look up existing objects to avoid duplicates |
| `operation: createMultipleNetworkObject` | POST `/object/networks` |
| `path_params: domainUUID` | Fills `{domainUUID}` in the API URL |
| `query_params: bulk: true` | Send a list of objects in one call |
| `register_as: result` | Save the API response as `ansible_facts["result"]` |

**Re-run is safe:** the object is now listed under "Already exist (skipped)" and nothing is sent.

## Step 12 — Verify

- **Ansible output:** `changed=1 failed=0` on the apply run.
- **FMC GUI:** **Objects ▸ Object Management ▸ Network** shows `ANSIBLE_TEST_NET_02`.
- **Python inventory (Part 1):** run `get_inventory.py` and find the object in `network_objects.json` — one object, seen by two tools.

---

## Safe test sequence

```bash
set -a; source .env; set +a
ansible --version
ansible-galaxy collection install -r requirements.yml
ansible all -i ansible/inventory.yml -m ping
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_domain.yml
export FMC_DOMAIN_UUID=<uuid>
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_network_objects.yml
ansible-playbook -i ansible/inventory.yml ansible/playbooks/get_security_zones.yml
ansible-playbook -i ansible/inventory.yml ansible/playbooks/create_network_objects.yml
ansible-playbook -i ansible/inventory.yml ansible/playbooks/create_network_objects.yml -e allow_changes=true
```

### Checklist

- [ ] Ansible and both collections installed
- [ ] `.env` loaded (FMC settings, `FMC_DOMAIN_UUID`)
- [ ] Ping to localhost works
- [ ] `get_domain.yml`, `get_network_objects.yml`, `get_security_zones.yml` work
- [ ] `create_network_objects.yml` plan and apply work
- [ ] Object visible in FMC

---

## Key concepts

- **`ok` vs `changed`** — green `ok` means nothing changed; yellow `changed` means FMC was modified.
- **Collection** — a vendor package of modules (`cisco.fmcansible`).
- **`group_vars/all.yml`** — variables for every host in the built-in `all` group.

## Which tool when?

- **Python** — full control and custom logic such as validation and reporting.
- **Terraform** — long-lived configuration that must always match the code (state and drift).
- **Ansible** — task-oriented workflows, and teams that already use Ansible for the network.

Many teams combine them: for example Terraform for objects and policy, plus Python for audit reports.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| `couldn't resolve module/action 'cisco.fmcansible.fmc_configuration'` | `ansible-galaxy collection install -r requirements.yml` |
| `Set FMC_HOST (https://...), FMC_USERNAME and FMC_PASSWORD` | Load `.env`: `set -a; source .env; set +a` |
| Authentication failure | Check `FMC_HOST`, `FMC_USERNAME`, `FMC_PASSWORD` |
| `domain_uuid is empty` | Run `get_domain.yml`, then `export FMC_DOMAIN_UUID=<uuid>` |
| SSL certificate validation failure | `FMC_VERIFY_SSL=false` (lab only) |
| `ansible: command not found` | `source fw/bin/activate`, then `pip install -r requirements.txt` |
| Create fails with an FMC error | Read the message near the end; check YAML indentation, `type: Network`, a unique name and a valid subnet such as `10.99.98.0/24` |
| Python interpreter warning | Already silenced in `inventory.yml` / `ansible.cfg` |
