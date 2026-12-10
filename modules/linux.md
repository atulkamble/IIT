# Linux

[Course index](../README.md)

Use a disposable Linux VM with a non-root account and sudo access. Commands assume Bash. Keep working files under your home directory.

## Session 1 · Linux essentials

### Points to remember

The kernel manages hardware and processes. The shell interprets commands. Ubuntu, RHEL and Amazon Linux are distributions with different package ecosystems.

### Lab steps

Launch an Amazon Linux EC2 instance, restrict inbound SSH to your IP, protect the key locally, then connect and identify the OS and logged-in user.

### Commands

```bash
chmod 400 lab.pem
HOST='replace-with-ec2-public-dns'
ssh -i lab.pem "ec2-user@$HOST"
pwd; ls -la; whoami; uname -r; cat /etc/os-release
```

## Session 2 · Filesystem hierarchy

### Points to remember

/etc stores configuration, /var stores changing data, /usr contains installed software, and /home contains user homes. Absolute paths start at /.

### Lab steps

Make a practice directory, enter it using an absolute path, then use relative navigation. Compare the working directory to your home.

### Commands

```bash
mkdir -p "$HOME/iit-lab/files"
cd "$HOME/iit-lab/files"
pwd
printf '%s\n' "$HOME"
cd ..; ls -la
cd -
```

## Session 3 · Text editors

### Points to remember

Vim starts in Normal mode. Insert mode writes text, Visual mode selects text, and colon commands save or quit. Nano shows shortcuts on screen.

### Lab steps

Create notes.txt in Vim using i, type two lines, press Esc, search with /, and save with :wq. Open it in Nano, edit, save with Ctrl+O then Enter, and exit with Ctrl+X.

### Commands

```bash
vim notes.txt
nano notes.txt
cat notes.txt
```

## Session 4 · Text processing

### Points to remember

A pipe passes stdout. > overwrites, >> appends, and 2>&1 sends stderr to the current stdout destination. uniq groups adjacent duplicates.

### Lab steps

Create duplicate records, inspect the file, filter a field, and count matching values.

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

## Session 5 · Users and groups

### Points to remember

Root has UID 0. System accounts run services and regular accounts represent people. /etc/passwd stores identity, /etc/group stores groups, and /etc/shadow stores restricted password metadata.

### Lab steps

Create a lab user and supplementary group on a disposable VM. Verify membership and run a command as that user.

### Commands

```bash
sudo groupadd iitlab
sudo useradd -m learner
sudo usermod -aG iitlab learner
getent passwd learner
getent group iitlab
sudo -iu learner id
```

## Session 6 · Permissions and ACLs

### Points to remember

Read, write, and execute are 4, 2, and 1. On directories execute enables traversal. ACL entries and the ACL mask determine effective access.

### Lab steps

Create a file, restrict it to the owner and group, then grant the Session 5 user read access. Install your distro’s acl package if the ACL tools are missing.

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

## Session 7 · Bash fundamentals

### Points to remember

A shebang selects an interpreter when the file is executed directly. Exported variables are inherited by child processes. Quote expanded user input.

### Lab steps

Save the block as greet.sh, run bash -n greet.sh, and execute bash greet.sh. To run it directly, use chmod u+x greet.sh and ./greet.sh.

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

## Session 8 · Bash control flow

### Points to remember

Use if for conditions, case for matching patterns, and functions for reusable operations. break exits the current loop and continue skips an iteration.

### Lab steps

Save as flow.sh, run bash -n flow.sh, then bash flow.sh dev and bash flow.sh prod. Compare the results.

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

## Session 9 · System administration

### Points to remember

systemd manages services and journald collects logs. Cron runs with a limited environment. A tar listing verifies archive contents before extraction.

### Lab steps

Start a test process, inspect and terminate it, check SSH service logs, archive your lab directory, and schedule a timestamp using crontab -e. Remove the entry after verification.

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

## Session 10 · IPv4 and CIDR

### Points to remember

IPv4 has 32 bits. CIDR prefix length gives the network portion. Historical classes A/B/C used /8, /16 and /24, D is multicast, and E is reserved. Private ranges are 10/8, 172.16/12 and 192.168/16.

### Lab steps

Calculate the network, broadcast, and usable range for 192.168.10.42/26. Expect .0, .63, and .1–.62 respectively.

### Commands

```bash
python3 -c 'import ipaddress; n=ipaddress.ip_interface("192.168.10.42/26").network; print(n, n.netmask, n.broadcast_address, n.num_addresses)'
```

## Session 11 · Subnetting and IPv6

### Points to remember

Borrowing two prefix bits yields four subnets. IPv6 uses 128 bits, supports unicast, multicast and anycast, and has no broadcast. EUI-64 inserts ff:fe and flips the U/L bit. Dual stack runs both protocols.

### Lab steps

Split a /24 into /26s, inspect IPv6 addresses, and expand an IPv6 documentation address. Compare traditional host counts with cloud subnet reservations.

### Commands

```bash
python3 -c 'import ipaddress as i; print(*i.ip_network("192.168.10.0/24").subnets(new_prefix=26), sep="\n"); print(i.ip_address("2001:db8::1").exploded)'
ip -6 address show
```

## Session 12 · Networking and firewalls

### Points to remember

Check interface, route, DNS, listening socket, and firewall in order. ip and ss are current alternatives to ifconfig and netstat.

### Lab steps

Inspect the route and interface, resolve an address, trace its path, then review whichever firewall backend is active. Install missing diagnostics through your package manager.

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
