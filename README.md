# workstation

- Ansible playbook library for configuring hosts
- Dotfiles managed separately in [dotfiles](https://github.com/robertheenanj/dotfiles)

## layout

| path | purpose |
| ------ | --------- |
| `site.yml` | Entry point, one play per layer |
| `inventory/hosts.yml` | Machines grouped as `workstations` > `laptops` / `desktops` |
| `roles/` | One role per subject area (i.e. `shell-tools`) |

- Roles are applied shrinking domains, workstations down

## usage

```bash
sudo dnf install -y git Ansible
git clone https://github.com/robertheenanj/workstation
cd ~/Projects/github.com/robertheenanj/workstation

ansible-playbook site.yml -K --check --diff --limit "$(hostname -s)" #dry run
ansible-playbook site.yml -K --limit "$(hostname -s)"                #apply
```

- The Machine's short hostname must match a host in `inventory/hosts.yml`
