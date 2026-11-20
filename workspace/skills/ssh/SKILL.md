---
name: ssh
description: Run read-only commands on a fleet host over SSH — load, memory, disks, processes, journals and /var/log, network interfaces and sockets, firewall rules, SMART and RAID. Use it when metrics cannot answer what is happening on one host.
---

# SSH to a host (read-only)

Every host has a read-only account for this agent (here: `aiops`). It reads
journals and `/var/log` through its groups (`adm`, `systemd-journal`) and runs
a short list of commands as root through `sudo -n` — nothing else. Use it after
metrics have pointed at a host, not instead of them.

## Connect

Resolve the name to its address from the inventory **every time** — never from
memory, an old report or DNS. The inventory is the list that is kept up to
date.

```bash
h=<host>
ip=$(python3 - "$h" <<'EOF'
import sys, yaml
hosts = yaml.safe_load(open('/home/<agent user>/infra/<path to inventory>/hosts.yml'))['all']['hosts']
print((hosts.get(sys.argv[1]) or {}).get('ansible_host', ''))
EOF
)
[ -n "$ip" ] || echo "no such host in the inventory: $h"

ssh "$ip" 'hostname; uptime'
```

Plain `ssh <ip>` is all it takes: `~/.ssh/config` sets the account, the key,
batch mode, a connect timeout, and keeps one connection per host open for two
minutes, so later commands reuse it (see `examples/ssh_config`). Do not pass
`-i`, `-o` or `user@`.

Check that `hostname` matches the host you meant before you quote anything. A
name that is not in the inventory is not a host you can reach: say so.

Group related commands in one call (`ssh "$ip" 'a; b; c'`). Always bound the
output (`| head`, `| tail`, `--since`, `-n`).

## Without sudo

| Question | Command |
|---|---|
| Load, uptime, kernel | `uptime; uname -r; nproc` |
| Memory, swap, OOM pressure | `free -m; cat /proc/pressure/memory` |
| Top consumers | `ps -eo pid,user,pcpu,pmem,rss,etime,comm --sort=-pcpu \| head -15` (or `--sort=-rss`) |
| Disks, inodes | `df -hT -x tmpfs -x overlay; df -i -x tmpfs -x overlay` |
| Software RAID | `cat /proc/mdstat` |
| Disk I/O counters | `cat /proc/diskstats`, twice, a few seconds apart |
| Failed units | `systemctl --failed --no-pager` |
| A unit | `systemctl status <unit> --no-pager -n 30` |
| Journal of a unit | `journalctl -u <unit> --since '-1h' --no-pager \| tail -100` |
| Kernel log | `journalctl -k --since '-2h' --no-pager \| tail -100` |
| Errors of the whole boot | `journalctl -p err -b --no-pager \| tail -100` |
| Log files | `ls -lt /var/log \| head`; `tail -200 /var/log/syslog` |
| Interfaces, addresses | `ip -br addr; ip -s link` |
| Routes, neighbours | `ip route; ip neigh` |
| Link speed and duplex | `cat /sys/class/net/<iface>/speed /sys/class/net/<iface>/duplex` |
| Driver | `ethtool -i <iface>` |
| Bonding | `cat /proc/net/bonding/*` |
| Network counters (drops, retransmits) | `nstat -az \| grep -Ei 'retrans\|drop\|overflow\|listen'` |
| Socket summary | `ss -s` |
| Time sync | `timedatectl` |

## With sudo — exactly these commands

Each must be typed as written here; anything else is refused. Always
`sudo -n` (it fails instead of waiting for a password). The list is in
`examples/sudoers-readonly`.

| Command | For |
|---|---|
| `sudo -n dmesg -T` | kernel ring buffer with readable times |
| `sudo -n dmesg -T --level=err,warn` | only errors and warnings |
| `sudo -n smartctl --scan` | which disks and with which `-d` type |
| `sudo -n smartctl -a <dev> [-d <type>]` | SMART health and attributes |
| `sudo -n smartctl -x <dev> [-d <type>]` | extended, with the error log |
| `sudo -n mdadm --detail /dev/mdN` | software RAID state, which member failed |
| `sudo -n lsof -nP +L1` | deleted files still held open (disk full but `du` finds nothing) |
| `sudo -n du -xh --max-depth=1 <dir>` | what takes the space under a directory |
| `sudo -n ss -tlnp` | listening TCP sockets with their processes |
| `sudo -n ss -tanp` | all TCP connections with processes — pipe through `head`/`awk` |
| `sudo -n ethtool -S <iface>` | NIC counters (rx/tx errors, drops, missed) |
| `sudo -n conntrack -S` / `sudo -n conntrack -C` | conntrack per-CPU stats / entry count |
| `sudo -n ufw status verbose` | UFW rules |
| `sudo -n iptables -S` / `sudo -n iptables -L -n -v` | iptables rules / with counters |
| `sudo -n nft list ruleset` | nftables rules |
| `sudo -n docker ps -a` | containers and their state |

`smartctl --scan` can report SATA disks behind a SAS HBA as `-d scsi`, with
which smartctl shows no health and no attributes; retry with `-d auto`.

A command missing from a host (`mdadm`, `conntrack`, `docker`, `nft` are not
everywhere) is an answer, not an error. Check with `command -v <cmd>` first:
on Ubuntu 26.04 sudo is sudo-rs, and it answers a missing binary with the same
"I'm sorry … I'm afraid I can't do that" as a refused command. If you need a
command that is not in this list, name it and why in the report — a human
will run it.

## Do not

- Write anything: no files, no `kill`, no `systemctl restart`, no package
  commands. The account is there to look.
- Print secrets: do not `cat` configs that may hold passwords (`.env` files,
  container environment). Read the line you need with `grep` and leave
  credentials out of what you quote.
- Run something heavy on a struggling host: no `find /`, no `du` across `/`
  without `-x` and a depth, no long `tcpdump`. Narrow first.
