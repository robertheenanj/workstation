# workstation

- Ansible playbook library for configuring hosts
- Dotfiles managed separately in [dotfiles](https://github.com/robertheenanj/dotfiles)

## layout

| path | purpose |
| ------ | --------- |
| `site.yml` | Entry point, one play per layer |
| `inventory/hosts.yml` | Machines grouped as `workstations` > `laptops` / `desktops` |
| `roles/` | One role per subject area (e.g. `shell-tools`) |
| roles/repos/ | adds GPG keys for rpm fusion and flathub |

- Roles are applied shrinking domains, workstations down

## usage

```bash
sudo dnf install -y git ansible pre-commit
git clone https://github.com/robertheenanj/workstation ~/Projects/github.com/robertheenanj/workstation
cd ~/Projects/github.com/robertheenanj/workstation
pre-commit install

ansible-playbook site.yml -K --check --diff --limit "$(hostname -s)" #dry run
ansible-playbook site.yml -K --limit "$(hostname -s)"                #apply
```

- The Machine's short hostname must match a host in `inventory/hosts.yml`
