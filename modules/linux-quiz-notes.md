# Linux Administration Assessment • Revision notes

**Before you start** — Review the 12 topics below. Practise in a Linux lab using Bash. Commands involving accounts, services or firewall changes are examples for an authorised lab administrator.

Enter your **Full Name** and **Email** first. The next 60 questions are worth one point each. Choose one option per question. After submission, select **View results** to review your score and the correct answers.

## 1. Linux and the command line

The **kernel** schedules processes and manages memory and devices. A **shell** such as Bash interprets commands. A **distribution** combines the kernel with utilities and software packages. Ubuntu, Fedora and RHEL are distributions.

After connecting to a Linux EC2 instance, use these read-only checks.

| Command | What to look for |
|---|---|
| `whoami` | Effective username in this session |
| `uname -r` | Running kernel release |
| `pwd` | Current working directory |
| `ls -a` | Entries including hidden names |

On a typical case-sensitive Linux filesystem, `Lab.txt` and `lab.txt` can coexist.

## 2. Paths and filesystem hierarchy

An absolute path starts at `/`. A relative path starts in your current directory. A bare `cd` returns to your home directory when HOME is set. Use `cd -` to return to the previous directory.

| Path | Purpose |
|---|---|
| `/etc` | System configuration |
| `/home` | Typical home directories for regular users |
| `/var/log` | System and application logs |
| `/dev` | Device files |

**Trace a path.** From `/srv/app/bin`, the path `../logs/run.log` goes up one level to `/srv/app` and then into `logs`. It resolves to `/srv/app/logs/run.log`.

## 3. Editing files

| Goal | vi or Vim | nano |
|---|---|---|
| Enter text | Press `i` in normal mode | Type directly |
| Remove the current line | Press Esc, then `dd` | Ctrl+K with default settings |
| Save | Esc, then `:w` and Enter | Ctrl+O, then Enter |
| Save and exit | Esc, then `:wq` and Enter | Save, then Ctrl+X |
| Discard edits and exit | Esc, then `:q!` and Enter | Ctrl+X, then N if prompted |

In Vim, lowercase `v` starts character selection. Uppercase `V` selects whole lines. Press Esc to return to normal mode.

## 4. Text processing

Try this exercise in a new, empty practice directory.

```bash
printf '%s\n' 'INFO ready' 'WARN disk' 'INFO ready' 'WARN disk disk' > lab.log
grep -c disk lab.log
grep -o disk lab.log | wc -l
sort lab.log | uniq -c
date >> lab.log
tail -n 2 lab.log
```

The first count is **2 matching lines**. The second is **3 occurrences**. A pipe sends output to the next command. `uniq` compares adjacent lines, so sort first for a whole-file count. Use `sort -u` for just the distinct lines.

- `>` replaces file contents. `>>` appends.
- `head -n 5 lab.log` shows the first five lines. `tail -n 20 -f lab.log` follows new entries until Ctrl+C.
- `cut -d: -f1 /etc/passwd` extracts field 1 using a colon delimiter. `cut -c1` extracts only the first character.

## 5. Users and groups

| File | Local information |
|---|---|
| `/etc/passwd` | Username, UID, primary GID, home and shell |
| `/etc/shadow` | Protected password hashes and ageing information |
| `/etc/group` | Group names, GIDs and explicit member lists |

On RHEL, `useradd -m learner` creates an account with a home directory. For an existing group, `usermod -aG lab learner` appends a supplementary membership. Omitting `-a` can replace existing supplementary memberships. Lowercase `-g` sets the primary group. Check with `id learner`.

Use `sudo` for a specific permitted operation such as `sudo systemctl restart httpd`. A login shell opened by `su -` changes the entire shell context.

## 6. Permissions, ownership and ACLs

Read the three permission groups from left to right as **owner, group, others**. Add read (4), write (2) and execute (1) separately for each group.

| Mode | Symbolic form | Meaning |
|---|---|---|
| 600 | `rw-------` | Private writable file |
| 640 | `rw-r-----` | Group may read |
| 750 | `rwxr-x---` | Owner has full access, group can read and execute |

- `chmod u+x run.sh` adds the owner's execute bit while preserving other permission bits.
- `chown learner:lab report.txt` changes owner and group. `chgrp lab report.txt` changes the group alone.
- `setfacl -m u:alex:r-- report.txt` adds a named read-only entry. Inspect effective permissions and the ACL mask with `getfacl report.txt`.

## 7. Bash fundamentals

```bash
#!/bin/bash
read -r -p "Enter a city: " city
export CITY="$city"
n=11
echo "$CITY"
echo $((n % 4))
```

The shebang specifies the interpreter for direct execution. The remainder printed here is **3**. Exported variables pass to child processes. Running `bash lab.sh` uses a child shell. Running `source lab.sh` executes commands in your current shell, so variable changes persist. Only source trusted scripts.

## 8. Control flow and functions

```bash
check_count() {
  if [ "$1" -gt 5 ]; then
    echo "Above limit"
  else
    echo "Within limit"
  fi
}
for count in 3 5 7; do
  [ "$count" -eq 5 ] && continue
  check_count "$count"
done
```

The function receives its first argument as `$1`. The loop skips 5, so you see **Within limit** followed by **Above limit**. `break` exits the loop. `continue` skips one iteration.

Use `case ... esac` to match patterns, `while` to repeat while a condition succeeds and `until` to repeat until it succeeds. Two complete nested loops with 4 and 3 iterations run the inner body 12 times.

## 9. System administration

| Task | Command or example |
|---|---|
| Inspect process IDs and parent IDs | `ps -ef` |
| Inspect service logs | `journalctl -u sshd -n 20` |
| Install a package on RHEL 9 | `sudo dnf install httpd` |
| Start now and enable at boot | `sudo systemctl enable --now httpd` |
| Create a gzip-compressed archive | `tar -czf lab.tar.gz lab/` |
| List the archive without extracting | `tar -tzf lab.tar.gz` |

In tar, `c` creates, `t` lists, `x` extracts, `z` selects gzip and `f` introduces the archive filename. In systemd, `start` affects the current session and `enable` configures startup.

**Cron** uses minute, hour, day of month, month and day of week. In a user crontab, `15 6 * * 1-5 /home/learner/backup.sh` runs at 06:15 Monday through Friday.

## 10. IPv4 addressing

An IPv4 address has four 8-bit octets. A CIDR prefix counts network bits. Historical Class D covers multicast addresses from 224.0.0.0 through 239.255.255.255. Modern routing uses CIDR.

Private IPv4 ranges are `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. In the 172 range, only second octets **16 through 31** are private under RFC 1918.

| Prefix | Mask | Addresses | Conventional usable hosts |
|---|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |

## 11. Subnetting and IPv6

**Worked example.** Find the subnet containing `192.168.5.141/27`.

1. Five host bits give 2⁵ = 32 addresses per block.
2. Block boundaries are 0, 32, 64, 96, 128, 160, 192 and 224.
3. The address 141 falls in 128–159. The network is `192.168.5.128` and the broadcast is `192.168.5.159`.
4. Hosts range from `.129` through `.158`. Splitting a /24 into /27s borrows three bits, so there are 2³ = 8 subnets.

IPv6 uses 128 bits in eight hexadecimal groups. Remove leading zeros within groups and use `::` at most once for consecutive all-zero groups. For example, `2001:0db8:0000:0000:0000:0000:0000:002a` becomes `2001:db8::2a`.

- **Unicast** reaches one interface. **Multicast** reaches group members. **Anycast** reaches one instance selected by routing cost.
- **Modified EUI-64** inserts `FF:FE` between the two halves of a 48-bit MAC address and flips the universal/local bit of the first octet.
- **Dual stack** runs IPv4 and IPv6 together.

## 12. Network troubleshooting

For an unreachable application, work through each layer.

| Question | Check |
|---|---|
| Does the interface have an address? | `ip addr show` or `ip addr show dev eth0` if the interface is eth0 |
| Is there a default route? | `ip route show default` |
| Is the destination responding to ICMP? | `ping -c 4 example.org` |
| Which hops respond along the route? | `traceroute example.org` |
| Does DNS return an IPv4 address? | `dig example.org A` or `nslookup example.org` |
| Is a TCP service listening locally? | `ss -ltnp` |
| What does the active firewall allow? | `sudo firewall-cmd --list-all` |

In `ss -ltnp`, the flags mean listening, TCP, numeric and process details. Process visibility depends on privileges. A failed ping alone cannot establish that a web service is down.

With firewalld, permanent changes take effect after `sudo firewall-cmd --reload`. Review runtime-only rules first because a reload can discard them.

## Final self-check

Before opening the quiz, explain these without looking back.

1. Why might a file have three matching words but only two matching lines?
2. What permissions does mode 750 give the group?
3. What changes when a script is sourced instead of launched in a child shell?
4. Which /27 subnet contains 192.168.5.141?
5. How would you distinguish a DNS problem from a service that is not listening?

<details>
<summary>Check your reasoning</summary>

1. One line can contain more than one match.
2. Read and execute, with no write permission.
3. Sourcing runs in the current shell, so changes such as variable assignments can remain there.
4. 192.168.5.128/27.
5. Query the DNS record with dig and inspect listening sockets on the server with ss.

</details>
