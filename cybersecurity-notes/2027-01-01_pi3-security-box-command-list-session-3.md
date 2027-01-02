# Pi 3 Security Box Lab: Command List, Session 3

**Date:** 31 December 2026 and 1 January 2027, times in ET
Goes with the Session 3 lab note. No real passwords or passphrases appear in any command. The login fakeadmin / letmein123 is made up for honeypot tests.

## Dell: PowerShell, 31 December

### Test that passwords are refused (09:00)

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password harold-pi@192.168.XXX.XXX
```

- **Does:** tries to log in without a key.
- **Result:** reported as refused.

### Make a new key (11:07, repeated by 14:28 on 1 January)

```powershell
ssh-keygen -t ed25519 -f .ssh\id_harold -C harold
```

- **Does:** makes a new key pair just for the Pi 3.
- **Result:** made. The final version has a fingerprint starting [redacted].

### Test the passphrase (11:08 and 14:29)

```powershell
ssh-keygen -y -f .ssh\id_harold
```

- **Does:** opens the key and prints its public half. Changes nothing.
- **Result:** worked both times.

## Pi 3: its own keyboard, 1 January

### Open a one-connection SSH (14:34)

```bash
sudo /usr/sbin/sshd -d -p 2222 -o PasswordAuthentication=yes
```

- **Does:** starts a temporary SSH on port 2222 that takes a password for one connection, then closes.
- **Result:** listening after two typos were fixed. Confirmed closed at 14:39.

## Dell: PowerShell, 1 January

### Send the new key (14:36)

```powershell
Get-Content .ssh\id_harold.pub | ssh -p 2222 -o HostKeyAlias=192.168.XXX.XXX -o PubkeyAuthentication=no harold-pi@192.168.XXX.XXX "umask 077; mkdir -p ~/.ssh && tr -d '\r' >> ~/.ssh/authorized_keys"
```

- **Does:** adds the public key to the Pi's allowed list through the temporary SSH.
- **Result:** done.

### Log in to the Pi (14:38)

```powershell
ssh -i .ssh\id_harold harold-pi@192.168.XXX.XXX
```

- **Does:** logs in with the new key.
- **Result:** worked. **This is now the normal way to log in.**

### Test one port before the firewall (14:45)

```powershell
Test-NetConnection 192.168.XXX.XXX -Port 8888
```

- **Does:** tries to connect to a port no rule mentions.
- **Result:** True, which proved the weakness.

### Test five ports after the firewall (14:48)

```powershell
22,53,80,443,8888 | ForEach-Object { Test-NetConnection 192.168.XXX.XXX -Port $_ } | Select-Object RemotePort, TcpTestSucceeded
```

- **Does:** repeats the test on five ports.
- **Result:** 22, 53, 80 and 443 True. 8888 False.

### Test DNS through the firewall (14:48)

```powershell
nslookup ad.doubleclick.net
```

- **Does:** looks up a known ad domain.
- **Result:** answered by pi.hole and blocked.

### Attack the honeypot (15:23 and 15:46)

```powershell
curl.exe --max-time 15 -u fakeadmin:letmein123 ftp://192.168.XXX.XXX/
```

- **Does:** tries a made-up login on the fake FTP server.
- **Result:** refused with error 530 both times. The second one sent a phone alert.

### Read the router log safely (16:38)

```powershell
$L = Get-Content "$HOME\Downloads\syslog-2027-01-01.log" | ForEach-Object { $_ -replace '(?i)\b([0-9a-f]{2}[:-]){5}[0-9a-f]{2}\b','MAC' -replace '(?i)\b[0-9a-f]{12}\b','MAC' -replace '\S+@\S+','EMAIL' -replace '(?i)\b([0-9a-f]{0,4}:){3,}[0-9a-f]{0,4}\b','IPV6' -replace '\b(?!(10|127|0|255)\.|192\.168\.|172\.(1[6-9]|2\d|3[01])\.)\d{1,3}(\.\d{1,3}){3}\b','PUBLIC' }; "lines: $($L.Count)"; $L | Select-Object -First 3; '...'; $L | Select-Object -Last 2; '== logins'; $L | Select-String 'login|logged|auth|password|remote|admin' | Select-Object -Last 30 | ForEach-Object { $_.Line }; '== summary'; $L -replace '\d+','#' | Group-Object | Sort-Object Count -Descending | Select-Object -First 20 | ForEach-Object { "$($_.Count) x $($_.Name)" }
```

- **Does:** hides MAC, email and public addresses, then summarizes the log. Read-only.
- **Result:** 2,106 lines, no login records kept.

### Check free space (16:56)

```powershell
"{0:N1} GB free" -f ((Get-PSDrive C).Free / 1GB)
```

- **Does:** shows free space on drive C.
- **Result:** 615.0 GB free.

### Install the card backup tool (17:17)

```powershell
winget install --id Win32diskimager.win32diskimager -e --source winget
```

- **Does:** installs Win32 Disk Imager and checks the installer's hash first.
- **Result:** installed, hash verified.

### Shut the Pi down (17:19)

```powershell
ssh -t -i .ssh\id_harold harold-pi@192.168.XXX.XXX "sudo shutdown -h now"
```

- **Does:** turns the Pi off safely from the Dell.
- **Result:** connection closed, as expected.

### Find the SD card (17:21)

```powershell
Get-Disk | Format-Table Number, FriendlyName, BusType, @{n='GB';e={[math]::Round($_.Size/1GB,1)}}; Get-Partition | Format-Table DiskNumber, PartitionNumber, DriveLetter, @{n='GB';e={[math]::Round($_.Size/1GB,2)}}
```

- **Does:** lists disks and drive letters. Read-only.
- **Result:** card is Disk 1, drive letters E and F.

### Check the backup size (17:37)

```powershell
Get-Item "$HOME\harold-pi-*.img" | Select-Object Name, Length; "card: $((Get-Disk -Number 1).Size)"
```

- **Does:** compares the image file's size with the card's.
- **Result:** both 15,485,370,368 bytes.

### Check services after the restart (17:40)

```powershell
ssh -i .ssh\id_harold harold-pi@192.168.XXX.XXX 'for s in ssh ufw pihole-FTL opencanary honeypot-alert; do echo $s $(systemctl is-active $s); done; uptime -p'
```

- **Does:** asks whether each service is running.
- **Result:** all five active.

## Pi 3: over SSH, 1 January

### Check SSH ports and passwords (14:39)

```bash
sudo ss -tlnp | grep sshd; sudo sshd -T | grep -i '^passwordauth'
```

- **Does:** shows where SSH listens and whether it takes passwords. Read-only.
- **Result:** port 22 only, passwords no.

### Remove the old key (14:40)

```bash
sed -i.bak '/dell-to-harold-pi$/d' ~/.ssh/authorized_keys && cut -d' ' -f1,3 ~/.ssh/authorized_keys
```

- **Does:** backs up the key list, deletes the old key, and lists what is left.
- **Result:** only harold is left.

### Install the firewall (14:41)

```bash
sudo apt update && sudo apt install ufw
```

- **Does:** refreshes the software list and installs UFW, turned off.
- **Result:** 4 packages installed, 0 removed.

### Add the firewall rules (14:42)

```bash
for p in 22/tcp 53/tcp 53/udp 80/tcp 443/tcp; do sudo ufw allow from 192.168.XXX.0/24 to any port ${p%/*} proto ${p#*/}; done; sudo ufw show added
```

- **Does:** allows SSH and Pi-hole from the home network only.
- **Result:** five rules added.

### Open a harmless test port (14:43)

```bash
mkdir -p ~/fwtest && nohup python3 -m http.server 8888 -d ~/fwtest >/dev/null 2>&1 &
```

- **Does:** shares an empty folder on port 8888 for the before and after test.
- **Result:** started.

### Set the undo timer (14:45)

```bash
sudo systemd-run --on-active=20min --unit=ufw-rollback /usr/sbin/ufw disable
```

- **Does:** turns the firewall off after 20 minutes unless cancelled.
- **Result:** started.

### Turn the firewall on (14:46)

```bash
sudo ufw enable
```

- **Does:** turns UFW on now and at every start.
- **Result:** active and enabled at startup.

### Cancel the timer and clean up (14:50)

```bash
sudo systemctl stop ufw-rollback.timer; systemctl is-active ufw-rollback.timer; pkill -f 'http.server 8888'; sudo ufw status verbose
```

- **Does:** makes the firewall permanent, stops the test server and shows the rules.
- **Result:** timer inactive, firewall active.

### Make a folder for the honeypot (14:58)

```bash
sudo apt install python3-venv && sudo python3 -m venv /opt/opencanary && ls /opt/opencanary/bin
```

- **Does:** makes a separate Python environment owned by root.
- **Result:** created.

### Install OpenCanary (15:03)

```bash
sudo /opt/opencanary/bin/pip install opencanary==0.9.10 && /opt/opencanary/bin/pip show opencanary | head -2
```

- **Does:** installs the honeypot into its own folder.
- **Result:** version 0.9.10 installed.

### Configure the honeypot (15:07)

```bash
sudo env PATH=/opt/opencanary/bin:$PATH opencanaryd --copyconfig && sudo python3 -c 'import json; p="/etc/opencanaryd/opencanary.conf"; c=json.load(open(p)); c.update({"device.node_id":"harold-pi","telnet.enabled":True}); c["logger"]["kwargs"]["handlers"]["file"]={"class":"logging.handlers.RotatingFileHandler","filename":"/var/log/opencanary/opencanary.log","maxBytes":5000000,"backupCount":3}; json.dump(c,open(p,"w"),indent=4); print("ON:",[(k[:-8],c[k[:-8]+".port"]) for k in c if k.endswith(".enabled") and c[k]])'
```

- **Does:** turns on fake FTP and Telnet only, and caps the log size.
- **Result:** ftp 21 and telnet 23 on.

### Write the honeypot's service file (15:09)

```bash
printf '%s\n' '[Unit]' 'Description=OpenCanary honeypot' 'Wants=network-online.target' 'After=network-online.target' '' '[Service]' 'DynamicUser=yes' 'LogsDirectory=opencanary' 'AmbientCapabilities=CAP_NET_BIND_SERVICE' 'CapabilityBoundingSet=CAP_NET_BIND_SERVICE' 'ProtectHome=yes' 'ExecStart=/opt/opencanary/bin/twistd -noy /opt/opencanary/bin/opencanary.tac --pidfile=' 'Restart=on-failure' '' '[Install]' 'WantedBy=multi-user.target' | sudo tee /etc/systemd/system/opencanary.service && sudo systemd-analyze verify /etc/systemd/system/opencanary.service && echo "FILE OK"
```

- **Does:** tells the Pi how to run the honeypot with very limited rights.
- **Result:** FILE OK.

### Start the honeypot (15:10)

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now opencanary; sleep 15; systemctl is-active opencanary; ps -eo user,args | grep '[o]pencanary.tac'; sudo ss -tlnp | grep -E ':(21|23) '
```

- **Does:** starts it, sets it to start with the Pi, and shows its account and ports.
- **Result:** active, not root, ports 21 and 23 only.

### Let the home network reach the honeypot (15:22)

```bash
for p in 21 23; do sudo ufw allow from 192.168.XXX.0/24 to any port $p proto tcp; done; sudo ufw status
```

- **Does:** adds two firewall rules, home network only.
- **Result:** seven rules in total.

### Read the honeypot's log (15:27)

```bash
sudo grep '"logtype": 2000' /var/log/opencanary/opencanary.log | tail -n 1 | python3 -m json.tool
```

- **Does:** shows the latest fake FTP login attempt. Read-only.
- **Result:** found the 15:23:07 attack.

### Make the secret alert channel (15:35)

```bash
sudo sh -c 'umask 077; echo "harold-$(openssl rand -hex 8)" > /etc/honeypot-topic; cat /etc/honeypot-topic'
```

- **Does:** makes a random channel name that only root can read.
- **Result:** made. The name is not recorded in my notes.

### Save the alert program (15:38)

Saved as /usr/local/bin/honeypot-alert. The full program is in the lab note's appendix.

- **Does:** watches the honeypot's log and sends the service, source address and time to my phone. Never sends typed logins.
- **Result:** checksum matched.

### Check it and write its service file (15:41)

```bash
echo '597a561a458e24b7bb173b357f1792b49cfaef061c5e961958a315dd9c49d874  /usr/local/bin/honeypot-alert' | sha256sum -c && printf '%s\n' '[Unit]' 'Description=Honeypot phone alerts' 'Wants=network-online.target' 'After=network-online.target opencanary.service' '' '[Service]' 'DynamicUser=yes' 'LoadCredential=topic:/etc/honeypot-topic' 'BindReadOnlyPaths=/var/log/private/opencanary:/run/oclog' 'ProtectHome=yes' 'ExecStart=/usr/bin/python3 /usr/local/bin/honeypot-alert' 'Restart=always' 'RestartSec=10' '' '[Install]' 'WantedBy=multi-user.target' | sudo tee /etc/systemd/system/honeypot-alert.service >/dev/null && sudo systemd-analyze verify /etc/systemd/system/honeypot-alert.service && echo "FILE OK"
```

- **Does:** confirms the program is intact, then writes and checks its service file.
- **Result:** OK and FILE OK.

### Start the alerts (15:41)

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now honeypot-alert; sleep 5; systemctl is-active honeypot-alert; sudo journalctl -u honeypot-alert -n 5 --no-pager
```

- **Does:** starts the alerts and sets them to start with the Pi.
- **Result:** active and watching.

### Find out why no alert came (15:45 and 15:46)

```bash
date; sudo ls -li /var/log/opencanary/; sudo grep -c '"logtype": 2000' /var/log/opencanary/opencanary.log; sudo tail -n 2 /var/log/opencanary/opencanary.log; curl -sS -m 15 -w ' HTTP %{http_code}\n' https://ntfy.sh/v1/health; sudo journalctl -u honeypot-alert -n 8 --no-pager
```

- **Does:** checks the log, the connection to ntfy and the alert program. Read-only.
- **Result:** first run showed the attack had not been run. Second run showed it detected and sent.

## iPhone: iSH

### Save my home address without showing it (15:49)

```sh
home=$(wget -qO- http://api.ipify.org); echo "saved, ${#home} characters"
```

- **Does:** keeps the address in memory and prints only its length.
- **Result:** 13 characters. The test that followed was not valid, because the phone was on Wi-Fi.

## Android: Termux

### Add the tools (16:13 to 16:19)

```bash
pkg upgrade && pkg install openssh curl
```

- **Does:** updates Termux and adds SSH and curl.
- **Result:** done.

### Check the connection (16:22)

```bash
for u in https://api.ipify.org http://api.ipify.org https://ntfy.sh/v1/health; do echo "== $u"; curl -4 -sS -m 15 -o /dev/null -w "HTTP %{http_code}\n" $u; done
```

- **Does:** tests three addresses without showing my own.
- **Result:** HTTP 200 on all three.

### Save my home address (16:23)

```bash
home=$(curl -4 -sS -m 15 --retry 3 https://api.ipify.org); echo "saved, ${#home} characters"; command -v ssh
```

- **Does:** saves the address in memory and prints only its length.
- **Result:** 13 characters. An earlier version at 16:20 returned 0.

### Test my home from outside (16:25, mobile data)

```bash
command -v ssh; t() { ssh -F /dev/null -o BatchMode=yes -o ConnectTimeout=6 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -p $2 test@$1 2>&1 | grep -qE 'connect to host|resolve' && echo "$3 blocked" || echo "$3 OPEN"; }; echo "address: ${#home} characters"; now=$(curl -4 -sS -m 15 --retry 3 https://api.ipify.org); [ -n "$now" ] && [ "$now" != "$home" ] && echo "outside: yes" || echo "outside: NO"; t ntfy.sh 443 control; for p in 21 22 23 53 80 443; do t $home $p "port $p"; done
```

- **Does:** tries six ports on my own home address from the internet. Never logs in.
- **Result:** 21, 22, 23 and 53 blocked. 80 and 443 open.

### Find out what is answering (16:26)

```bash
now=$(curl -4 -sS -m 15 --retry 3 https://api.ipify.org); [ -n "$now" ] && [ "$now" != "$home" ] && echo "outside: yes" || echo "outside: NO"; t 192.0.2.1 80 "dummy 80"; t 192.0.2.1 443 "dummy 443"; for u in http https; do echo "== $u"; curl -4 -skSv -m 15 $u://$home/ 2>&1 | grep -aoiE '(^< (HTTP|server|location|via).*|subject:.*|issuer:.*|<title>[^<]*|^curl: .*)' | sed "s/$home/HOME/g"; done
```

- **Does:** rules out the carrier with a dummy address, then reads the certificate name.
- **Result:** my TP-Link router was answering.

### Re-test after the fix (16:32)

```bash
now=$(curl -4 -sS -m 15 --retry 3 https://api.ipify.org); [ -n "$now" ] && [ "$now" != "$home" ] && echo "outside: yes" || echo "outside: NO"; echo "address: ${#home} characters"; t ntfy.sh 443 control; for p in 80 443; do t $home $p "port $p"; done
```

- **Does:** repeats the outside test on the two open ports.
- **Result:** both blocked, control still open.

## Steps done with the mouse

| Time | Where | What | Result |
|---|---|---|---|
| 16:28 | Router: Advanced, System Tools, Administration | Turned off Remote Management | Closed from outside |
| 16:36 | Router: Advanced, System Tools, System Log | Saved the log | Saved to the Dell |
| 16:47 | Router: Advanced, System Tools, Administration | Changed the login password | Logged back in |
| 16:54 | Router: Advanced, Network, DHCP Server and Internet | Checked DNS, changed nothing | Blank, and provider's own |
| 17:25 to 17:37 | Dell: Win32 Disk Imager, device E, **Read** | Copied the card to a file | Complete |

## Ready but not run yet

### Trigger both honeypot ports

Run in: Dell, PowerShell

```powershell
$c = New-Object Net.Sockets.TcpClient('192.168.XXX.XXX', 23); $s = $c.GetStream(); foreach ($t in 'fakeadmin', 'letmein123') { Start-Sleep 1; $b = [Text.Encoding]::ASCII.GetBytes("$t`r`n"); $s.Write($b, 0, $b.Length) }; Start-Sleep 1; $c.Close(); 'telnet sent'; curl.exe --max-time 15 -u fakeadmin:letmein123 ftp://192.168.XXX.XXX/
```

- **Does:** tries a made-up login on the fake Telnet, then the fake FTP.
- **Expect:** two phone alerts, one for each.
