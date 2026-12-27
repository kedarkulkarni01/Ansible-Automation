# Ansible Automation Portfolio

Infrastructure configuration examples using Ansible inventories, reusable roles, variables, handlers and idempotent tasks.

## Included

- Linux baseline configuration role.
- Nginx web-server role.
- Example inventory and playbook.
- Syntax-check and dry-run workflow.

## Prerequisites

- Ansible Core installed on the control node.
- SSH connectivity to a disposable Linux test VM.
- A non-root SSH user with sudo privileges.

## Run

```bash
ansible --version
ansible-inventory -i inventory.ini --list
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check --diff
```

After reviewing the dry run, apply only to hosts you own or are authorized to administer:

```bash
ansible-playbook -i inventory.ini site.yml --ask-become-pass
```

## Important

Replace example host addresses and usernames in the inventory. Keep private keys outside this repository. Test against a disposable VM before using any playbook on important systems.

## Concepts

Inventory, ad-hoc commands, playbooks, roles, handlers, variables, privilege escalation, idempotency and check mode.
