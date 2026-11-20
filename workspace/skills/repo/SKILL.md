---
name: repo
description: Look up hosts (IP to name, role, region), service groups, configuration and the operators' documentation in the read-only clone of the infrastructure repository. Also shows recent infrastructure changes via git log.
---

# Repository (read-only)

`~/infra` is a clone of the infrastructure repository, branch `main`,
refreshed every few minutes by a timer. Read it, never modify it.

## Hosts

<!-- Adapt to your inventory. The example assumes an Ansible YAML inventory
     with hosts under all.hosts and groups under all.children. -->

```bash
INV=~/infra/<path to inventory>
# a host: its address
grep -n -A3 '^    <host>:$' $INV/hosts.yml | head
# an IP: which host
grep -rn '<ip>' $INV/ | head
# the groups a host is in (service, region, env, provider)
python3 - <<'EOF'
import yaml
inv = yaml.safe_load(open('/home/<agent user>/infra/<path to inventory>/hosts.yml'))
host = '<host>'
def walk(name, node, path):
    if not isinstance(node, dict): return
    if host in (node.get('hosts') or {}): print('/'.join(path + [name]))
    for c, v in (node.get('children') or {}).items(): walk(c, v, path + [name])
walk('all', inv['all'], [])
EOF
```

## Where things are

<!-- A short table of where the agent finds what. It saves many searches. -->

| Need | Path |
|---|---|
| Alert rules | `<path>` |
| Alert routing | `<path>` |
| Workloads per cluster | `<path>` |
| Host configuration roles | `<path>` |
| Operators' notes, pitfalls, measured facts | `<path>` |
| Guides and explanations | `<path>` |

Search before you read: `grep -rn -i '<word>' ~/infra --include=*.md | head -30`.

## Recent changes

```bash
git -C ~/infra log --since='3 days ago' --format='%h %ad %an %s' --date=iso-strict | head -40
git -C ~/infra log --since='7 days ago' --format='%h %ad %s' --date=iso-strict -- <path>
git -C ~/infra show --stat <sha>
```

A commit time is when the change was merged, **not** when it reached the
hosts; say so when you use it.
