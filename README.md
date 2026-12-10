# DevOps Lab

A reproducible infrastructure lab based on RED OS 8.

## Hosts

| Inventory name | Address | Purpose |
|---|---|---|
| stl | 10.211.55.10 | Automation controller |
| node1 | 10.211.55.11 | Future Kubernetes control plane |
| node2 | 10.211.55.12 | Future Kubernetes worker |
| node3 | 10.211.55.13 | Future Kubernetes worker |

## Connectivity checks

Run from the repository root:

```sh
ansible-inventory --graph
ansible all -m ansible.builtin.ping
ansible all -b -m ansible.builtin.command -a whoami
```
