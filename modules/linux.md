# Linux

[Course index](../README.md)

Read the concepts first, then follow the lab in order. Use the verification section to check your result and narrow down failures.

Use a disposable Linux VM with a non-root account and sudo access. Commands assume Bash. Keep working files under your home directory.

## Sessions

| Session | Topic |
| ---: | --- |
| 1 | [Linux essentials](#session-1--linux-essentials) |
| 2 | [Filesystem hierarchy](#session-2--filesystem-hierarchy) |
| 3 | [Text editors](#session-3--text-editors) |
| 4 | [Text processing](#session-4--text-processing) |
| 5 | [Users and groups](#session-5--users-and-groups) |
| 6 | [Permissions and ACLs](#session-6--permissions-and-acls) |
| 7 | [Bash fundamentals](#session-7--bash-fundamentals) |
| 8 | [Bash control flow](#session-8--bash-control-flow) |
| 9 | [System administration](#session-9--system-administration) |
| 10 | [IPv4 and CIDR](#session-10--ipv4-and-cidr) |
| 11 | [Subnetting and IPv6](#session-11--subnetting-and-ipv6) |
| 12 | [Networking and firewalls](#session-12--networking-and-firewalls) |

## Session 1 · Linux essentials

### Points to remember

- **Kernel and shell.** The kernel manages hardware and processes. The shell interprets commands. Ubuntu, RHEL and Amazon Linux are distributions with different package ecosystems.
- A command such as `ls -la` consists of a program name and two short options. Bash parses that command and starts the program, which asks the kernel for directory entries.
- Amazon Linux 2023 and RHEL typically use `dnf`, while Ubuntu uses `apt`. Windows commonly uses drive letters, while Linux mounts storage into a single directory tree rooted at `/`.

### Lab steps

1. Launch an Amazon Linux EC2 instance and restrict inbound SSH to your IP.
2. Protect the private key locally, then connect with SSH.
3. Identify the OS and the logged-in user.

### Commands

```bash
chmod 400 lab.pem
HOST='replace-with-ec2-public-dns'
ssh -i lab.pem "ec2-user@$HOST"
pwd; ls -la; whoami; uname -r; cat /etc/os-release
```

### Verify your result

> **Check.** Compare `whoami`, `uname -r`, and `/etc/os-release`. They identify the current user, kernel release, and distribution respectively.

## Session 2 · Filesystem hierarchy

### Points to remember

- **Filesystem layout.** /etc stores configuration, /var stores changing data, /usr contains installed software, and /home contains user homes. Absolute paths start at /.
- `$HOME` is the default personal directory and remains the same when you run `cd`. `pwd` prints the current working directory, which changes with navigation.
- `.` means the current directory, `..` means its parent, and `~` expands to the current user’s home directory at the start of an unquoted word. Mount points such as `/mnt` fit into the same directory tree as ordinary folders.

### Common directories

| Path | Purpose |
| --- | --- |
| `/home` | Personal directories |
| `/etc` | System and application configuration |
| `/var` | Logs and other changing data |
| `/usr` | Installed programs and shared resources |

### Lab steps

1. Make a practice directory, enter it using an absolute path, then use relative navigation.
2. Compare the working directory to your home.

### Commands

```bash
mkdir -p "$HOME/iit-lab/files"
cd "$HOME/iit-lab/files"
pwd
printf '%s\n' "$HOME"
cd ..; ls -la
cd -
```

### Verify your result

> **Check.** After `cd ..`, `pwd` should end in `iit-lab`. `cd -` returns you to the previous directory, `iit-lab/files`.

## Session 3 · Text editors

### Points to remember

- **Editor modes.** Vim starts in Normal mode. Insert mode writes text, Visual mode selects text, and colon commands save or quit. Nano shows shortcuts on screen.
- Vim starts in Normal mode, where `dd` deletes a line, `yy` copies one, `p` pastes, and `u` undoes the previous change. Use `v` to enter Visual mode and `Esc` to return to Normal mode.
- `:w` writes, `:q` quits, and `:q!` discards unsaved changes. In Nano, `^` denotes Ctrl. Use Ctrl+W to search.

### Lab steps

1. Create notes.txt in Vim using i, type two lines, press Esc, search with /, and save with :wq.
2. Open it in Nano, edit, save with Ctrl+O then Enter, and exit with Ctrl+X.

### Commands

```bash
vim notes.txt
nano notes.txt
cat notes.txt
```

### Verify your result

> **Check.** Reopen `notes.txt` and check both lines. In Vim, type `/keyword` then Enter and press `n` to find the next match.

## Session 4 · Text processing

### Points to remember

- **Pipes and redirection.** A pipe passes stdout. > overwrites, >> appends, and 2>&1 sends stderr to the current stdout destination. uniq groups adjacent duplicates.
- File descriptor `1` is stdout and `2` is stderr. In `command >all.log 2>&1`, the shell first redirects stdout to `all.log` and then sends stderr to that same destination. Redirection order matters.
- `grep -n` reports matching line numbers. `cut -d, -f2` extracts the second comma-delimited field from simple records. Quoted commas in CSV require a CSV parser.

### Lab steps

1. Create a small file with duplicate records and inspect its contents.
2. Extract the team field after skipping the header.
3. Sort the values, count the duplicates, and search for the Ops records.

### Commands

```bash
printf 'name,team\nAsha,ops\nRavi,ops\nMira,dev\n' > teams.csv
cat teams.csv
head -n 2 teams.csv; tail -n 2 teams.csv
less teams.csv
more teams.csv
wc -l teams.csv
tail -n +2 teams.csv | cut -d, -f2 | sort | uniq -c
grep -n ',ops$' teams.csv && printf 'Found Ops\n'
```

### Verify your result

> **Check.** The sample file contains four lines including its header. After excluding the header, the pipeline should print `1 dev` and `2 ops`.

## Session 5 · Users and groups

### Points to remember

- **Account types.** Root has UID 0. System accounts run services and regular accounts represent people. /etc/passwd stores identity, /etc/group stores groups, and /etc/shadow stores restricted password metadata.
- Each user has a UID, a primary group, and optional supplementary groups. `usermod -aG` appends membership. Without `-a`, `-G` replaces the supplementary group list.
- `sudo -iu learner` starts a login environment for the target user. `su - learner` switches to that user through `su`, typically using the target account’s password when called by a regular user.

### Lab steps

1. Create a lab user and supplementary group on a disposable VM.
2. Verify membership and run a command as that user.

### Commands

```bash
sudo groupadd iitlab
sudo useradd -m learner
sudo usermod -aG iitlab learner
getent passwd learner
getent group iitlab
sudo -iu learner id
```

### Verify your result

> **Check.** Run `id` as `learner` and check the `iitlab` supplementary group. Existing login sessions may need to be restarted to see added memberships.

## Session 6 · Permissions and ACLs

### Points to remember

- **Permission bits.** Read, write, and execute are 4, 2, and 1. On directories execute enables traversal. ACL entries and the ACL mask determine effective access.
- `640` gives the owner read/write, the group read, and others no access. On a directory, read lists names, write changes entries when traversal is allowed, and execute traverses the directory.
- A named ACL adds access for an explicit user or group. `getfacl` shows the mask and any effective permissions it limits. Access also requires traversal permission on every parent directory.

### Permission bits

| Bit | File | Directory |
| --- | --- | --- |
| `r` · 4 | Read contents | List entry names |
| `w` · 2 | Change contents | Change entries when traversal is permitted |
| `x` · 1 | Execute | Traverse |

### Lab steps

1. Create a file, restrict it to the owner and group, then grant the Session 5 user read access.
2. Install your distro’s acl package if the ACL tools are missing.

### Commands

```bash
touch private.txt
sudo chown "$(id -un)" private.txt
sudo chgrp iitlab private.txt
chmod 640 private.txt
chmod g-w private.txt
setfacl -m u:learner:r-- private.txt
getfacl private.txt
ls -l private.txt
```

### Verify your result

> **Check.** Look for `user:learner:r--` in `getfacl`. An actual read also depends on the path to the file, so use a traversable lab directory when testing `sudo -u learner cat`.

## Session 7 · Bash fundamentals

### Points to remember

- **Script execution.** A shebang selects an interpreter when the file is executed directly. Exported variables are inherited by child processes. Quote expanded user input.
- `read -r` preserves backslashes. `[[ -n "$name" ]]` tests for a nonempty string, and `-eq` compares integers. `$(( ... ))` expands an arithmetic expression to a value.
- A command exits with status 0 for success. `&&` runs its right side only when its left side succeeds. Inside `[[ ... ]]`, it combines conditional tests.

### Lab steps

1. Save the block as greet.sh, run bash -n greet.sh, and execute bash greet.sh.
2. To run it directly, use chmod u+x greet.sh and ./greet.sh.

### Commands

```bash
#!/usr/bin/env bash
read -r -p 'Enter your name: ' name
export COURSE=Linux
sessions=$(( 6 + 6 ))
if [[ -n "$name" && "$sessions" -eq 12 ]]; then
  printf 'Hello %s. %s has %d sessions.\n' "$name" "$COURSE" "$sessions"
fi
```

### Verify your result

> **Check.** Enter `Asha` and confirm the script prints `Hello Asha. Linux has 12 sessions.` Repeat with an empty name to see how the condition behaves.

## Session 8 · Bash control flow

### Points to remember

- **Control flow.** Use if for conditions, case for matching patterns, and functions for reusable operations. break exits the current loop and continue skips an iteration.
- `for` processes a list. `while` repeats while a condition succeeds, and `until` repeats until one succeeds. Check that the loop updates the variable used in its condition.
- Functions receive their own positional arguments such as `$1`. In nested loops, `break` exits the innermost loop by default, and `continue` advances that loop to its next iteration.

### Lab steps

1. Save as flow.sh, run bash -n flow.sh, then bash flow.sh dev and bash flow.sh prod.
2. Compare the results.

### Commands

```bash
#!/usr/bin/env bash
report() { printf '%s\n' "$1"; }
case "${1:-dev}" in
  dev|test) report 'Lab environment' ;;
  *) report 'Unsupported environment'; exit 1 ;;
esac
for n in 1 2 3; do
  if (( n == 2 )); then continue; fi
  report "$n"
done
n=0
while (( n < 2 )); do n=$(( n + 1 )); done
until (( n == 0 )); do n=$(( n - 1 )); done
```

### Verify your result

> **Check.** `dev` should print the lab message followed by 1 and 3. `prod` should stop with exit code 1. Run `echo $?` immediately after the second invocation.

## Session 9 · System administration

### Points to remember

- **Services and scheduling.** systemd manages services and journald collects logs. Cron runs with a limited environment. A tar listing verifies archive contents before extraction.
- `ps` inspects processes and `kill` sends a signal. The default is SIGTERM, which lets most processes shut down cleanly. `systemctl` inspects or changes service state and `journalctl` reads service logs.
- A cron entry uses minute, hour, day of month, month, and day of week before its command. Use absolute paths for binaries since cron’s environment can differ from your shell.

### Lab steps

1. Start a test process, inspect and terminate it, check SSH service logs, archive your lab directory, and schedule a timestamp using crontab -e.
2. Remove the entry after verification.

### Commands

```bash
sleep 300 & pid=$!
ps -p "$pid"; kill "$pid"
systemctl status sshd  # Use ssh on Ubuntu
sudo journalctl -u sshd -n 20
tar -czf "$HOME/iit-lab.tar.gz" -C "$HOME" iit-lab
tar -tzf "$HOME/iit-lab.tar.gz"
# Add in crontab -e, then check ~/iit-cron.log
# * * * * * /usr/bin/date >> "$HOME/iit-cron.log"
crontab -l
```

### Verify your result

> **Check.** List the archive before extracting. For a stronger check, extract it into a new scratch directory and compare a restored file with the original. After a minute, check that the cron log contains a timestamp.

## Session 10 · IPv4 and CIDR

### Points to remember

- **Address structure.** IPv4 has 32 bits. CIDR prefix length gives the network portion. Historical classes A/B/C used /8, /16 and /24, D is multicast, and E is reserved. Private ranges are 10/8, 172.16/12 and 192.168/16.
- `/26` leaves 6 host bits, so each block contains `2^6 = 64` addresses. Its mask is `255.255.255.192` and block boundaries in the final octet are 0, 64, 128 and 192.
- For a traditional IPv4 subnet such as this one, the first address identifies the network and the last is broadcast. RFC 1918 private space typically uses NAT or routing through another service for public internet access.

### Lab steps

1. Calculate the network, broadcast, and usable range for 192.168.10.42/26.
2. Expect .0, .63, and .1–.62 respectively.

### Commands

```bash
python3 -c 'import ipaddress; n=ipaddress.ip_interface("192.168.10.42/26").network; print(n, n.netmask, n.broadcast_address, n.num_addresses)'
```

### Verify your result

> **Check.** Check that `.42` lies in `.0–.63`. Repeat with `.130` and confirm it lies in the `.128–.191` block.

## Session 11 · Subnetting and IPv6

### Points to remember

- **Subnet size and IPv6.** Borrowing two prefix bits yields four subnets. IPv6 uses 128 bits, supports unicast, multicast and anycast, and has no broadcast. EUI-64 inserts ff:fe and flips the U/L bit. Dual stack runs both protocols.
- Splitting a `/24` into `/26` borrows two bits, producing four blocks. For IPv6, `::` compresses one contiguous run of zero groups and can appear once in an address.
- Link-local IPv6 addresses are useful on the local link. Multicast reaches a group. Anycast routes a shared address toward an instance selected by routing. EUI-64 is one interface-ID method alongside privacy and stable address generation.

### IPv4 subnet boundaries

A `/24` divides into four `/26` blocks of 64 addresses. The labels show the full address span, including each block’s network and broadcast addresses.

```mermaid
flowchart TD
  Net["192.168.10.0/24"]
  Net --> A[".0/26 · .0–.63"]
  Net --> B[".64/26 · .64–.127"]
  Net --> C[".128/26 · .128–.191"]
  Net --> D[".192/26 · .192–.255"]
```

### Lab steps

1. Split a /24 into /26s, inspect IPv6 addresses, and expand an IPv6 documentation address.
2. Compare traditional host counts with cloud subnet reservations.

### Commands

```bash
python3 -c 'import ipaddress as i; print(*i.ip_network("192.168.10.0/24").subnets(new_prefix=26), sep="\n"); print(i.ip_address("2001:db8::1").exploded)'
ip -6 address show
```

### Verify your result

> **Check.** Expect IPv4 networks ending in `.0/26`, `.64/26`, `.128/26`, and `.192/26`. Expand `2001:db8::1` and count eight groups.

## Session 12 · Networking and firewalls

### Points to remember

- **Troubleshooting order.** Check interface, route, DNS, listening socket, and firewall in order. ip and ss are current alternatives to ifconfig and netstat.
- `ip route` shows how the machine selects a path. `dig` tests name resolution. `ss -lntup` identifies listening sockets. `ping` and `traceroute` can be filtered even when a TCP application works.
- A service bound to `127.0.0.1` accepts local connections. A service bound to an externally reachable interface can accept remote connections if host and cloud firewalls allow it.

### Lab steps

1. Inspect the route and interface, resolve an address, trace its path, then review whichever firewall backend is active.
2. Install missing diagnostics through your package manager.

### Commands

```bash
ip -br address; ip route
ping -c 3 example.com
traceroute example.com
dig +short example.com
nslookup example.com
ss -lntup
sudo firewall-cmd --list-all  # firewalld systems
sudo iptables -S              # iptables systems
```

### Verify your result

> **Check.** If HTTP fails, check the resolved IP, then the route, then the listening address and port. Use `curl -v` from the client to separate a connection failure from an HTTP response.
