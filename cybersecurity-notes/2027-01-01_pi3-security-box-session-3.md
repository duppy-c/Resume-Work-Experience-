# Pi 3 Security Box Lab: Session 3

**Date:** Thursday, 31 December 2026, and Friday, 1 January 2027
**Timezone:** America/New_York (ET)
**Student:** Devin, University of Phoenix
**Scope:** my own equipment on my home network only

---

## Session Time

| Block | Start | End | Elapsed | Active |
|---|---|---|---|---|
| A: login repair | 08:40, 31 Dec | 11:08, 31 Dec | 2 h 28 min | No break reported. No messages from 09:16 to 11:07. |
| B: firewall, honeypot, outside test, backup | 14:15, 1 Jan | 17:40, 1 Jan | 3 h 25 min | 3 h 25 min (no breaks reported) |
| **Total** | | | **5 h 53 min** | |

This note was requested at 19:14 on 1 January. The time between 17:40 and 19:14 is not counted as lab work.

---

## Goal

Finish the security box: repair key login, add a firewall, build a honeypot that alerts my phone, prove nothing is reachable from the internet, and back up the card.

**Hard rule:** no router port forwarding, ever.

**Result:** all of those were done. The outside test also found a real problem on my router, which was fixed and re-tested. One test is left: the Telnet alert.

---

## Setup

| Item | Detail |
|---|---|
| Security box | Raspberry Pi 3, hostname Harold-pi, user harold-pi, 192.168.XXX.XXX (Ethernet) |
| System | Raspberry Pi OS Lite 32-bit, Debian 13 (Trixie) |
| Main computer | Dell desktop, Windows, 192.168.XXX.XXX |
| DNS on the Dell | Pi-hole, on Ethernet and Wi-Fi |
| Remote login | SSH with key only, key id_harold, protected by a passphrase |
| Firewall | UFW 7 rules, home network only: 21, 22, 23, 53 (TCP and UDP), 80, 443 |
| Honeypot | OpenCanary 0.9.10, fake FTP on 21 and fake Telnet on 23 |
| Alerts | My own small Python program, sending to ntfy on my iPhone |
| Router | TP-Link Archer AX50 v1.0, firmware 1.1.2 Build 20251022 |
| Outside test device | Android phone on mobile data, Termux |

OpenCanary's documentation lists 64-bit systems only. It installed and ran on this 32-bit Pi, but that is not officially supported.

---

## Timeline

### 31 December

| Time (ET) | Event |
|---|---|
| 08:40 | Session started. |
| 08:46 | Pi console password refused. |
| 08:52 | Console login worked. Cause was a typo. |
| 08:53 | Undo-timer command run on the Dell by mistake. No effect. |
| 09:00 | Password-only SSH login reported refused. |
| 09:02, 09:04 | Old error text pasted into PowerShell. No effect. |
| 09:13 | Key passphrase refused three times. |
| 09:16 | Decided to replace the key. A planned passphrase was typed into the chat, so it was ruled out. |
| 11:07 | New key id_harold reported made. |
| 11:08 | New passphrase tested and working. |

### 1 January

| Time (ET) | Event |
|---|---|
| 14:15 | Session resumed. |
| 14:28 | Output showed id_harold had been made again. |
| 14:29 | Passphrase tested again. Working. |
| 14:30 | Temporary SSH command run on the Dell by mistake. No effect. |
| 14:32 | Two typos in the same command at the Pi. No effect. |
| 14:34 | Temporary one-connection SSH listening on port 2222. |
| 14:36 | New public key sent to the Pi. |
| 14:38 | Logged in with the new key. |
| 14:39 | Confirmed SSH on port 22 only, passwords off. |
| 14:40 | Old key removed from the Pi. |
| 14:41 | UFW installed. |
| 14:42 | Five firewall rules added, firewall still off. |
| 14:43 | Test web server started on port 8888. |
| 14:45 | Dell reached port 8888, proving there was no firewall. 20-minute undo timer started. |
| 14:46 | Firewall turned on. |
| 14:48 | Port 8888 blocked. SSH and Pi-hole still reachable. Ad blocking still working. |
| 14:50 | Undo timer cancelled and confirmed inactive. |
| 14:58 | Separate folder made for the honeypot. |
| 15:03 | OpenCanary 0.9.10 installed. |
| 15:07 | Honeypot configured: FTP and Telnet only. |
| 15:09 | Honeypot service file written and checked. |
| 15:10 | Honeypot running as a non-root account on 21 and 23 only. |
| 15:22 | Firewall opened for 21 and 23, home network only. |
| 15:23 | First simulated FTP attack from the Dell. Refused. |
| 15:27 | Attack found in the honeypot's log. |
| 15:35 | iPhone subscribed to a secret ntfy channel. |
| 15:38 to 15:41 | Alert program and its service installed and checked. |
| 15:41 | Alert service running. |
| 15:43 to 15:45 | No alert seen. Cause: the second attack had not been run. |
| 15:46 | Second attack detected at 15:46:14, alert sent at 15:46:15. |
| 15:47 | Alert shown on the iPhone. |
| 15:51 | First outside test not valid. iPhone was on home Wi-Fi. |
| 16:02 | iPhone has no cellular service. Switched to the Android. |
| 16:07 | F-Droid installed on the Android. |
| 16:10 | Play Protect blocked Termux because it targets an older Android version. |
| 16:13 | Termux installed, update started. |
| 16:19 | Update finished, OpenSSH and curl installed. |
| 16:20 | Saving the home address returned 0 characters. |
| 16:22 | Three connection checks all returned HTTP 200. |
| 16:23 | Home address saved on the phone, not displayed. |
| 16:25 | Outside test: 21, 22, 23 and 53 blocked. **80 and 443 open.** |
| 16:26 | Cause found: my router's own login page was reachable from the internet. |
| 16:28 to 16:29 | Remote Management found on and turned off. |
| 16:32 | Re-test from outside: 80 and 443 blocked. |
| 16:36 | Router log saved to the Dell. |
| 16:38 | Router log checked. It does not record logins. |
| 16:47 | Router login password changed. |
| 16:54 | Router DNS checked. |
| 16:55 | Breezeline confirmed as my provider, so the DNS addresses are expected. |
| 16:56 | 615.0 GB free on the Dell. |
| 17:17 | Win32 Disk Imager installed, installer hash verified. |
| 17:19 | Pi 3 shut down cleanly. |
| 17:21 | SD card identified as Disk 1. |
| 17:26 | Card copy at 7%. |
| 17:37 | Copy finished. File size matches the card exactly. |
| 17:40 | Pi restarted. All five services came back without help. |

---

## Problem Log

| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 1 | Pi console password refused | 08:46, 31 Dec | 08:52 | 6 min | Typing mistake. |
| 2 | "sudo" not recognized | 08:53 | 08:53 | under 1 min | Pi command run on the Dell. |
| 3 | Old error text run as commands | 09:02 | 09:13 | 11 min | Copying on the phone does not change the Dell's clipboard. |
| 4 | Passphrase for id_ed25519_pi3 refused | 09:13, 31 Dec | 14:38, 1 Jan | next day | Not confirmed. Replaced the key. |
| 5 | "sudo" not recognized again | 14:30, 1 Jan | 14:34 | 4 min | Pi command run on the Dell. |
| 6 | sshd "command not found" | 14:32 | 14:34 | 2 min | Two typos in a hand-typed command. |
| 7 | "Broken pipe" after installing OpenCanary | 15:03 | none needed | none | Harmless. My display command stopped reading early. |
| 8 | Alert program paste looked stuck | 15:38 | 15:41 | 3 min | The last line was waiting for Enter. Checksum then matched. |
| 9 | No phone alert | 15:43 | 15:46 | 3 min | The attack command was pasted but not run, and old output was read as new. |
| 10 | Outside test said "outside: NO" | 15:51 | 16:25 | 34 min | iPhone was on Wi-Fi and has no cellular service. Used the Android. |
| 11 | Play Protect blocked Termux | 16:10 | 16:13 | 3 min | App targets an older Android version. |
| 12 | Home address saved as 0 characters | 16:20 | 16:23 | 3 min | Not confirmed. Most likely a brief connection failure. |
| 13 | Router login page open to the internet | 16:25 | 16:32 | 7 min | Remote Management was on. |
| 14 | Backup file name has a stray space | 17:26 | open | open | Typing. Harmless. |

---

## Security Findings / Hardening Done

### 1. Router login page reachable from the internet
- **Found:** the outside test showed ports 80 and 443 open on my home address.
- **Proof test:** from mobile data, a dummy address was blocked on both ports, so my carrier was not answering. The certificate on port 443 named tplinkwifi.net, which is TP-Link.
- **Fix:** turned off Remote Management. Changed the router login password.
- **Re-test:** both ports blocked from outside, with the control site still reachable. **Closed.**
- **Limit:** the router's log does not record logins, so I can't rule out that someone logged in before the fix. Router DNS showed no sign of tampering.
- **Note:** an earlier check covered port forwarding, DMZ and UPnP, but missed this separate setting.

### 2. No firewall on the Pi 3
- **Found:** any port opened by a program could be reached from the home network.
- **Proof test:** a test web server on port 8888 was reachable from the Dell (True).
- **Fix:** UFW on, incoming denied by default, rules for needed ports from the home network only. A 20-minute undo timer was set first and cancelled after testing.
- **Re-test:** port 8888 False. SSH, DNS and web still True. **Closed.**

### 3. Login key with an unusable passphrase
- **Found:** the passphrase for the first Pi key was refused, but the Pi still accepted that key.
- **Proof test:** three refused attempts.
- **Fix:** made a new key, sent it through a temporary one-connection SSH on port 2222, then removed the old key.
- **Re-test:** new key logs in, only "harold" is listed, and SSH listens on port 22 only. **Closed.**

### 4. Passphrase typed into a chat
- **Found:** a planned passphrase was typed where it could be read later.
- **Fix:** a different passphrase was chosen. The exposed one is not recorded here.
- **Re-test:** the passphrase on my paper opens the final key. **Closed.**

### 5. SSH password login (left open in Session 2)
- **Re-test:** passwordauthentication no, checked on 1 January. **Closed with proof.**

### 6. Honeypot boxed in
- Runs under a temporary non-root account.
- Only special power it has is opening low port numbers.
- Cannot see my home folder.
- Log size is capped so it can't fill the card.
- Alerts never include typed usernames or passwords.
- The honeypot log stores what attackers type in plain text, so only made-up logins are used for testing.

### Lab tests

| Test | Result |
|---|---|
| Key login works | Pass |
| Password-only login off | Pass |
| Firewall blocks an unlisted port | Pass |
| Pi-hole works through the firewall | Pass |
| Honeypot detects an FTP login from the Dell | Pass |
| Alert reaches my phone | Pass |
| Pi 3 service ports 21, 22, 23 and 53 from the internet | Pass, all blocked |
| Ports 80 and 443 from the internet | Failed first, pass after the router fix |
| Router DNS | Pass |
| SD card image | Pass, same size as the card |
| All services restart after a power-off | Pass |
| Honeypot alert for Telnet | **Not tested yet** |
| Alert after the restart | **Not tested yet** |

The outside test covered six TCP ports, not every possible port.

---

## Key Lessons

- "No port forwarding" is not the whole check. Routers have a separate remote management setting.
- Test from outside. Every check from inside had looked fine.
- A control makes a test trustworthy. Without it, "blocked" might only mean the test is broken.
- An "open" result needs an owner. Find out what is answering before fixing anything.
- Being on home Wi-Fi makes an outside test invalid.
- No record is not proof. The router log could not show whether anyone had logged in.
- Read whether the output is new. A command that was pasted is not a command that ran.
- Test a new passphrase before relying on the key.
- Read and Write are side by side in the disk imager. Write erases the card.

---

## Future Assignment Ideas (my own systems only)

1. Write an incident report on the exposed router page, including what the evidence can't show.
2. Compare a scan of the Pi 3 from inside and outside my network.
3. Restore the card image to a spare card and time the recovery.
4. Explain how a low-privilege service account limits a break-in.
5. Collect a month of honeypot alerts and sort real events from false ones.

---

## Open Items

- [ ] Trigger the Telnet honeypot and confirm the phone alert. This also proves alerts after the restart.
- [ ] Confirm the old Pi-hole web password is refused.
- [ ] Copy the card image to my file server. See the separate handoff file.
- [ ] Rename the image file to remove the stray space.
- [ ] Switch the whole house to Pi-hole, after telling the people I live with.
- [ ] Optional: delete the disabled WireGuard rule on the router.
- [ ] Optional: encrypt Pi-hole's upstream lookups.
- [ ] Optional: give the iPhone (iSH) or the Android its own SSH key.
- [ ] Optional: add ntfy to the Android.
- [ ] Optional: change the ntfy channel name, because part of it appears in a photo.
- [ ] Optional: remove the empty fwtest folder from the Pi.

**Closed from Session 2:** SSH undo timer, firewall, outside test, SD card image.

---

## Next Steps

1. Run the Telnet and FTP honeypot test from the Dell.
2. Test the old Pi-hole password.
3. Move the card image to the file server and verify its SHA256.
4. Decide on the whole-house Pi-hole switch.

**Leave the Pi 3 on.** The Dell uses it to look up websites.

---

## Screenshots

| Time | What it shows | Before sharing |
|---|---|---|
| 14:32, 1 Jan | Typos at the Pi console | No blur needed |
| 15:47 | ntfy alert on the iPhone | **Blur the top line** (channel name) |
| 15:51 | iSH outside test, not valid | No blur needed |
| 16:07 to 16:10 | F-Droid and Play Protect | No blur needed |
| 16:29 | Router, Remote Management off | No blur needed |
| 16:54 | Router internet page | **Blur IP Address and Default Gateway** |
| 17:26 | Card copy at 7% | No blur needed |

---

## Sources

- sshd: https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html
- ssh-keygen: https://manpages.debian.org/trixie/openssh-client/ssh-keygen.1.en.html
- UFW: https://manpages.debian.org/trixie/ufw/ufw.8.en.html
- Pi-hole ports and firewall: https://docs.pi-hole.net/main/prerequisites/
- Test-NetConnection: https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection
- OpenCanary: https://github.com/thinkst/opencanary
- piwheels: https://www.piwheels.org/project/opencanary/
- systemd service settings: https://manpages.debian.org/trixie/systemd/systemd.exec.5.en.html
- curl: https://curl.se/docs/manpage.html
- ntfy: https://docs.ntfy.sh/publish/ and https://docs.ntfy.sh/faq/
- Termux: https://github.com/termux/termux-app
- Play Protect warnings: https://developers.google.com/android/play-protect/warning-dev-guidance
- Archer AX50 guide, managing the router: https://tp-link.com/us/user-guides/archer-ax50_v1/chapter-13-manage-the-router
- Archer AX50 Remote Management: https://manualowl.com/m/TP-Link/Archer-AX50/Manual/531431?page=90
- DNS address owner (ARIN): https://rdap.arin.net/registry/ip/[redacted]
- Win32 Disk Imager: https://sourceforge.net/projects/win32diskimager/
- winget install: https://learn.microsoft.com/windows/package-manager/winget/install

---

## Appendix: Terminal Output

Everything below is pasted output, word for word, except where a label says otherwise. Some pastes started partway through, so the start of the command is missing. Steps I only reported as "done" have no output here. My secret channel name was never pasted.

### 08:53, 31 December, Dell PowerShell (wrong machine)

```text
S C:\Users\USERNAME> sudo systemctl stop ssh-rollback.timer
sudo : The term 'sudo' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the
path is correct and try again.
At line:1 char:1
+ sudo systemctl stop ssh-rollback.timer
+ ~~~~
    + CategoryInfo          : ObjectNotFound: (sudo:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\USERNAME>
```

### 09:02, Dell PowerShell

Old error text run as commands by mistake. This paste could not be recovered word for word, so it is not shown.

### 09:04, Dell PowerShell (pasted by mistake)

```text
PS C:\Users\USERNAME>
PS C:\Users\USERNAME> Missing expression after unary operator '+'.
```

### 09:13, Dell PowerShell

```text
PS C:\Users\USERNAME> ssh -i "$HOME\.ssh\id_ed25519_pi3" harold-pi@192.168.XXX.XXX
Enter passphrase for key 'C:\Users\USERNAME\.ssh\id_ed25519_pi3':
Enter passphrase for key 'C:\Users\USERNAME\.ssh\id_ed25519_pi3':
Enter passphrase for key 'C:\Users\USERNAME\.ssh\id_ed25519_pi3':
```

### 14:28, 1 January, Dell PowerShell

```text
PS C:\Users\USERNAME> ssh-keygen -t ed25519 -f .ssh\id_harold -C harold
Generating public/private ed25519 key pair.
.ssh\id_harold already exists.
Overwrite (y/n)? y
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in .ssh\id_harold
Your public key has been saved in .ssh\id_harold.pub
The key fingerprint is:
SHA256:[redacted] harold
The key's randomart image is:
+--[ED25519 256]--+
| [redacted] |
| [redacted] |
| [redacted] |
| [redacted] |
| [redacted] |
| [redacted] |
| [redacted] |
| [redacted] |
| [redacted] |
+----[SHA256]-----+
PS C:\Users\USERNAME>
```

### 14:30, Dell PowerShell (wrong machine)

```text
PS C:\Users\USERNAME> sudo /usr/sbin/sshd -d -p 2222 -o PasswordAuthentication=yes
sudo : The term 'sudo' is not recognized as the name of a cmdlet, function, script file, or operable program. Check
the spelling of the name, or if a path was included, verify that the path is correct and try again.
At line:1 char:1
+ sudo /usr/sbin/sshd -d -p 2222 -o PasswordAuthentication=yes
+ ~~~~
    + CategoryInfo          : ObjectNotFound: (sudo:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
```

### 14:39, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo ss -tlnp | grep sshd; sudo sshd -T | grep -i '^passwordauth'
LISTEN 0      128          0.0.0.0:22        0.0.0.0:*    users:(("sshd",pid=727,fd=6))
LISTEN 0      128             [::]:22           [::]:*    users:(("sshd",pid=727,fd=7))
passwordauthentication no
harold-pi@Harold-pi:~ $
```

### 14:40 and 14:41, Pi 3

```text
harold-pi@Harold-pi:~ $ sed -i.bak '/dell-to-harold-pi$/d' ~/.ssh/authorized_keys && cut -d' ' -f1,3 ~/.ssh/authorized_keys
ssh-ed25519 harold
harold-pi@Harold-pi:~ $ sudo apt update && sudo apt install ufw
Get:1 http://raspbian.raspberrypi.com/raspbian trixie InRelease [15.0 kB]
Hit:2 http://archive.raspberrypi.com/debian trixie InRelease
Get:3 http://raspbian.raspberrypi.com/raspbian trixie/main armhf Packages [15.7 MB]
Fetched 15.7 MB in 13s (1,245 kB/s)
All packages are up to date.
Installing:
  ufw

Installing dependencies:
  iptables  libip4tc2  libip6tc2

Suggested packages:
  firewalld  rsyslog

Summary:
  Upgrading: 0, Installing: 4, Removing: 0, Not Upgrading: 0
  Download size: 512 kB
  Space needed: 2,517 kB / 11.1 GB available

Continue? [Y/n]
```

### 14:42, Pi 3

```text
harold-pi@Harold-pi:~ $ for p in 22/tcp 53/tcp 53/udp 80/tcp 443/tcp; do sudo ufw allow from 192.168.XXX.0/24 to any port ${p%/*} proto ${p#*/}; done; sudo ufw show added
Rules updated
Rules updated
Rules updated
Rules updated
Rules updated
Added user rules (see 'ufw status' for running firewall):
ufw allow from 192.168.XXX.0/24 to any port 22 proto tcp
ufw allow from 192.168.XXX.0/24 to any port 53 proto tcp
ufw allow from 192.168.XXX.0/24 to any port 53 proto udp
ufw allow from 192.168.XXX.0/24 to any port 80 proto tcp
ufw allow from 192.168.XXX.0/24 to any port 443 proto tcp
harold-pi@Harold-pi:~ $
```

### 14:43, Pi 3

```text
[1] 1581
```

### 14:45, Dell PowerShell (before the firewall)

```text
ComputerName     : 192.168.XXX.XXX
RemoteAddress    : 192.168.XXX.XXX
RemotePort       : 8888
InterfaceAlias   : Ethernet
SourceAddress    : 192.168.XXX.XXX
TcpTestSucceeded : True
```

### 14:45, Pi 3

```text
Running timer as unit: ufw-rollback.timer
Will run service as unit: ufw-rollback.service
harold-pi@Harold-pi:~ $
```

### 14:46, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
harold-pi@Harold-pi:~ $
```

### 14:48, Dell PowerShell (after the firewall; spacing tidied, words unchanged)

```text
RemotePort TcpTestSucceeded
---------- ----------------
        22             True
        53             True
        80             True
       443             True
WARNING: TCP connect to (192.168.XXX.XXX : 8888) failed
      8888            False
```

### 14:48, Dell PowerShell

```text
PS C:\Users\USERNAME> nslookup ad.doubleclick.net
Server:  pi.hole
Address:  192.168.XXX.XXX

Name:    ad.doubleclick.net
Addresses:  ::
          0.0.0.0
```

### 14:50, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo systemctl stop ufw-rollback.timer; systemctl is-active ufw-rollback.timer; pkill -f 'http.server 8888'; sudo ufw status verbose
inactive
Terminated
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.XXX.0/24
53/tcp                     ALLOW IN    192.168.XXX.0/24
53/udp                     ALLOW IN    192.168.XXX.0/24
80/tcp                     ALLOW IN    192.168.XXX.0/24
443/tcp                    ALLOW IN    192.168.XXX.0/24

[1]+  Exit 143                mkdir -p ~/fwtest && nohup python3 -m http.server 8888 -d ~/fwtest > /dev/null 2>&1
harold-pi@Harold-pi:~ $
```

### 14:58, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo apt install python3-venv && sudo python3 -m venv /opt/opencanary && ls /opt/opencanary/bin
python3-venv is already the newest version (3.13.5-1).
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 0
activate  activate.csh  activate.fish  Activate.ps1  pip  pip3  pip3.13  python  python3  python3.13
harold-pi@Harold-pi:~ $
```

### 15:03, Pi 3

```text
Successfully installed Jinja2-3.1.6 MarkupSafe-3.0.4 attrs-26.2.0 automat-25.4.16 bcrypt-3.2.0 certifi-2026.11.20 cffi-2.1.1 charset_normalizer-3.5.3 constantly-23.10.4 cryptography-51.0.1 gitdb-4.0.12 gitpython-3.2.1 hpfeeds-3.0.0 hyperlink-21.0.0 idna-3.22 incremental-24.11.0 ntlmlib-0.72 opencanary-0.9.10 ordereddict-1.1 packaging-26.4 passlib-1.7.1 pyasn1-0.6.4 pyasn1-modules-0.4.2 pycparser-3.13 pyopenssl-26.5.1 redis-7.4.0 requests-2.33.0 service-identity-21.1.0 setuptools-83.0.0 simplejson-3.16.0 six-1.17.0 smmap-5.0.3 twisted-26.4.0 typing-extensions-4.16.0 urllib3-2.7.0 zope.interface-7.2
Name: opencanary
Version: 0.9.10
ERROR: Pipe to stdout was broken
Exception ignored on flushing sys.stdout:
BrokenPipeError: [Errno 32] Broken pipe
```

### 15:07, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo env PATH=/opt/opencanary/bin:$PATH opencanaryd --copyconfig && sudo python3 -c 'import json; p="/etc/opencanaryd/opencanary.conf"; c=json.load(open(p)); c.update({"device.node_id":"harold-pi","telnet.enabled":True}); c["logger"]["kwargs"]["handlers"]["file"]={"class":"logging.handlers.RotatingFileHandler","filename":"/var/log/opencanary/opencanary.log","maxBytes":5000000,"backupCount":3}; json.dump(c,open(p,"w"),indent=4); print("ON:",[(k[:-8],c[k[:-8]+".port"]) for k in c if k.endswith(".enabled") and c[k]])'
[*] A sample config file is ready /etc/opencanaryd/opencanary.conf

[*] Edit your configuration, then launch with "opencanaryd --start"
ON: [('ftp', 21), ('telnet', 23)]
harold-pi@Harold-pi:~ $
```

### 15:09, Pi 3

```text
[Service]
DynamicUser=yes
LogsDirectory=opencanary
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
ProtectHome=yes
ExecStart=/opt/opencanary/bin/twistd -noy /opt/opencanary/bin/opencanary.tac --pidfile=
Restart=on-failure

[Install]
WantedBy=multi-user.target
\FILE OK
```

### 15:10, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo systemctl daemon-reload && sudo systemctl enable --now opencanary; sleep 15; systemctl is-active opencanary; ps -eo user,args | grep '[o]pencanary.tac'; sudo ss -tlnp | grep -E ':(21|23) '
Created symlink '/etc/systemd/system/multi-user.target.wants/opencanary.service' → '/etc/systemd/system/opencanary.service'.
active
65085    /opt/opencanary/bin/python3 /opt/opencanary/bin/twistd -noy /opt/opencanary/bin/opencanary.tac --pidfile=
LISTEN 0      50           0.0.0.0:23        0.0.0.0:*    users:(("twistd",pid=2082,fd=9))
LISTEN 0      50           0.0.0.0:21        0.0.0.0:*    users:(("twistd",pid=2082,fd=8))
harold-pi@Harold-pi:~ $ sudo systemctl daemon-reload && sudo systemctl enable --now opencanary; sleep 15; systemctl is-active opencanary; ps -eo user,args | grep '[o]pencanary.tac'; sudo ss -tlnp | grep -E ':(21|23) '
active
65085    /opt/opencanary/bin/python3 /opt/opencanary/bin/twistd -noy /opt/opencanary/bin/opencanary.tac --pidfile=
LISTEN 0      50           0.0.0.0:23        0.0.0.0:*    users:(("twistd",pid=2082,fd=9))
LISTEN 0      50           0.0.0.0:21        0.0.0.0:*    users:(("twistd",pid=2082,fd=8))
harold-pi@Harold-pi:~ $
```

### 15:22, Pi 3

```text
To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       192.168.XXX.0/24
53/tcp                     ALLOW       192.168.XXX.0/24
53/udp                     ALLOW       192.168.XXX.0/24
80/tcp                     ALLOW       192.168.XXX.0/24
443/tcp                    ALLOW       192.168.XXX.0/24
21/tcp                     ALLOW       192.168.XXX.0/24
23/tcp                     ALLOW       192.168.XXX.0/24

harold-pi@Harold-pi:~ $
```

### 15:23, Dell PowerShell (made-up login)

```text
PS C:\Users\USERNAME> curl.exe --max-time 15 -u fakeadmin:letmein123 ftp://192.168.XXX.XXX/
curl: (67) Access denied: 530
PS C:\Users\USERNAME>
```

### 15:27, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo grep '"logtype": 2000' /var/log/opencanary/opencanary.log | tail -n 1 | python3 -m json.tool
[sudo] password for harold-pi:
{
    "dst_host": "192.168.XXX.XXX",
    "dst_port": 21,
    "local_time": "2027-01-01 20:23:07.576004",
    "local_time_adjusted": "2027-01-01 15:23:07.576232",
    "logdata": {
        "PASSWORD": "letmein123",
        "USERNAME": "fakeadmin"
    },
    "logtype": 2000,
    "node_id": "harold-pi",
    "src_host": "192.168.XXX.XXX",
    "src_port": 57249,
    "utc_time": "2027-01-01 20:23:07.576164"
}
harold-pi@Harold-pi:~ $
```

### 15:38, Pi 3: the alert program

The paste on screen had a few display glitches. This is the program itself. Its checksum matched on the Pi.

```python
# Watches the OpenCanary log and sends a short alert to ntfy.
# Typed usernames and passwords are never sent.
import json, os, time, urllib.request

LOG = os.environ.get("ALERT_LOG", "/run/oclog/opencanary.log")
SERVER = os.environ.get("ALERT_SERVER", "https://ntfy.sh")
TOPIC = open(os.environ["CREDENTIALS_DIRECTORY"] + "/topic").read().strip()
NAMES = {21: "FTP (port 21)", 23: "Telnet (port 23)"}
QUIET = 60  # seconds between alerts for the same address and port
last = {}

def send(text):
    req = urllib.request.Request(SERVER + "/" + TOPIC, data=text.encode(),
        headers={"Title": "Honeypot alert", "Priority": "high"})
    for wait in (0, 5, 30):
        time.sleep(wait)
        try:
            urllib.request.urlopen(req, timeout=15).close()
            print("sent:", text, flush=True)
            return
        except Exception as err:
            print("send failed:", type(err).__name__, flush=True)

def handle(line):
    try:
        e = json.loads(line)
    except ValueError:
        return
    port, src = e.get("dst_port"), e.get("src_host")
    if e.get("logtype", 0) < 2000 or not src:
        return
    now = time.monotonic()
    if now - last.get((src, port), -QUIET) < QUIET:
        return
    last[(src, port)] = now
    when = e.get("local_time_adjusted", "")[11:19]
    send(f"{NAMES.get(port, f'Port {port}')} login attempt from {src} at {when}")

f = open(LOG)
f.seek(0, os.SEEK_END)
print("watching", LOG, flush=True)
while True:
    line = f.readline()
    if line:
        handle(line)
        continue
    time.sleep(1)
    try:
        if os.stat(LOG).st_ino != os.fstat(f.fileno()).st_ino:
            f = open(LOG)  # the log was rotated
    except FileNotFoundError:
        pass
```

### 15:41, Pi 3

The checksum step was run three times with the same result. It is shown once.

```text
harold-pi@Harold-pi:~ $ echo '597a561a458e24b7bb173b357f1792b49cfaef061c5e961958a315dd9c49d874  /usr/local/bin/honeypot-alert' | sha256sum -c && printf '%s\n' '[Unit]' 'Description=Honeypot phone alerts' 'Wants=network-online.target' 'After=network-online.target opencanary.service' '' '[Service]' 'DynamicUser=yes' 'LoadCredential=topic:/etc/honeypot-topic' 'BindReadOnlyPaths=/var/log/private/opencanary:/run/oclog' 'ProtectHome=yes' 'ExecStart=/usr/bin/python3 /usr/local/bin/honeypot-alert' 'Restart=always' 'RestartSec=10' '' '[Install]' 'WantedBy=multi-user.target' | sudo tee /etc/systemd/system/honeypot-alert.service >/dev/null && sudo systemd-analyze verify /etc/systemd/system/honeypot-alert.service && echo "FILE OK"
/usr/local/bin/honeypot-alert: OK
FILE OK
harold-pi@Harold-pi:~ $ sudo systemctl daemon-reload && sudo systemctl enable --now honeypot-alert; sleep 5; systemctl is-active honeypot-alert; sudo journalctl -u honeypot-alert -n 5 --no-pager
Created symlink '/etc/systemd/system/multi-user.target.wants/honeypot-alert.service' → '/etc/systemd/system/honeypot-alert.service'.
active
Jan 01 15:41:26 Harold-pi systemd[1]: Starting honeypot-alert.service - Honeypot phone alerts...
Jan 01 15:41:26 Harold-pi systemd[1]: Started honeypot-alert.service - Honeypot phone alerts.
Jan 01 15:41:26 Harold-pi python3[2601]: watching /run/oclog/opencanary.log
harold-pi@Harold-pi:~ $
```

### 15:43, Dell PowerShell (the second line had not been run)

```text
PS C:\Users\USERNAME> curl.exe --max-time 15 -u fakeadmin:letmein123 ftp://192.168.XXX.XXX/
curl: (67) Access denied: 530
PS C:\Users\USERNAME> curl.exe --max-time 15 -u fakeadmin:letmein123 ftp://192.168.XXX.XXX/
```

### 15:44, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo journalctl -u honeypot-alert -n 5 --no-pager
Jan 01 15:41:26 Harold-pi systemd[1]: Starting honeypot-alert.service - Honeypot phone alerts...
Jan 01 15:41:26 Harold-pi systemd[1]: Started honeypot-alert.service - Honeypot phone alerts.
Jan 01 15:41:26 Harold-pi python3[2601]: watching /run/oclog/opencanary.log
harold-pi@Harold-pi:~ $
```

### 15:45, Pi 3

```text
harold-pi@Harold-pi:~ $ date; sudo ls -li /var/log/opencanary/; sudo grep -c '"logtype": 2000' /var/log/opencanary/opencanary.log; sudo tail -n 2 /var/log/opencanary/opencanary.log; curl -sS -m 15 -w ' HTTP %{http_code}\n' https://ntfy.sh/v1/health; sudo journalctl -u honeypot-alert -n 8 --no-pager
Fri  1 Jan 15:45:14 EST 2027
total 4
270915 -rw-r--r-- 1 nobody nogroup 1337 Jan  1 15:23 opencanary.log
1
{"dst_host": "", "dst_port": -1, "local_time": "2027-01-01 20:09:30.140812", "local_time_adjusted": "2027-01-01 15:09:30.140947", "logdata": {"msg": {"logdata": "Canary running!!!"}}, "logtype": 1001, "node_id": "harold-pi", "src_host": "", "src_port": -1, "utc_time": "2027-01-01 20:09:30.140906"}
{"dst_host": "192.168.XXX.XXX", "dst_port": 21, "local_time": "2027-01-01 20:23:07.576004", "local_time_adjusted": "2027-01-01 15:23:07.576232", "logdata": {"PASSWORD": "letmein123", "USERNAME": "fakeadmin"}, "logtype": 2000, "node_id": "harold-pi", "src_host": "192.168.XXX.XXX", "src_port": 57249, "utc_time": "2027-01-01 20:23:07.576164"}
{"healthy":true,"role":"active"}
 HTTP 200
Jan 01 15:41:26 Harold-pi systemd[1]: Starting honeypot-alert.service - Honeypot phone alerts...
Jan 01 15:41:26 Harold-pi systemd[1]: Started honeypot-alert.service - Honeypot phone alerts.
Jan 01 15:41:26 Harold-pi python3[2601]: watching /run/oclog/opencanary.log
harold-pi@Harold-pi:~ $
```

### 15:46, Dell PowerShell, then the Pi 3

```text
PS C:\Users\USERNAME> curl.exe --max-time 15 -u fakeadmin:letmein123 ftp://192.168.XXX.XXX/
curl: (67) Access denied: 530
PS C:\Users\USERNAME>
harold-pi@Harold-pi:~ $ date; sudo ls -li /var/log/opencanary/; sudo grep -c '"logtype": 2000' /var/log/opencanary/opencanary.log; sudo tail -n 2 /var/log/opencanary/opencanary.log; curl -sS -m 15 -w ' HTTP %{http_code}\n' https://ntfy.sh/v1/health; sudo journalctl -u honeypot-alert -n 8 --no-pager
Fri  1 Jan 15:46:37 EST 2027
total 4
270915 -rw-r--r-- 1 nobody nogroup 1675 Jan  1 15:46 opencanary.log
2
{"dst_host": "192.168.XXX.XXX", "dst_port": 21, "local_time": "2027-01-01 20:23:07.576004", "local_time_adjusted": "2027-01-01 15:23:07.576232", "logdata": {"PASSWORD": "letmein123", "USERNAME": "fakeadmin"}, "logtype": 2000, "node_id": "harold-pi", "src_host": "192.168.XXX.XXX", "src_port": 57249, "utc_time": "2027-01-01 20:23:07.576164"}
{"dst_host": "192.168.XXX.XXX", "dst_port": 21, "local_time": "2027-01-01 20:46:14.939093", "local_time_adjusted": "2027-01-01 15:46:14.939347", "logdata": {"PASSWORD": "letmein123", "USERNAME": "fakeadmin"}, "logtype": 2000, "node_id": "harold-pi", "src_host": "192.168.XXX.XXX", "src_port": 59924, "utc_time": "2027-01-01 20:46:14.939268"}
{"healthy":true,"role":"active"}
 HTTP 200
Jan 01 15:41:26 Harold-pi systemd[1]: Starting honeypot-alert.service - Honeypot phone alerts...
Jan 01 15:41:26 Harold-pi systemd[1]: Started honeypot-alert.service - Honeypot phone alerts.
Jan 01 15:41:26 Harold-pi python3[2601]: watching /run/oclog/opencanary.log
Jan 01 15:46:15 Harold-pi python3[2601]: sent: FTP (port 21) login attempt from 192.168.XXX.XXX at 15:46:14
harold-pi@Harold-pi:~ $
```

### 15:49, iPhone iSH

```text
ocalhost:~# home=$(wget -qO- http://api.ipify.org); ec
ho "saved, ${#home} characters"
saved, 13 characters
localhost:~#
```

### 15:51, iPhone iSH (not valid, phone was on Wi-Fi; summarized from a screenshot, not word for word)

"outside: NO", control OPEN, ports 21, 22 and 23 blocked, ports 53, 80 and 443 OPEN.

### 16:13, Android Termux

```text
util-linux xxhash xz-utils zlib zstd
75 upgraded, 11 newly installed, 0 to remove and 0 not upgraded.
Need to get 25.5 MB of archives.
After this operation, 33.0 MB of additional disk space will be used.
Do you want to continue? [Y/n]
```

### 16:17, Android Termux

```text
s
      Z     : start a shell to examine the situation
 The default action is to keep your current version.
*** openssl.cnf (Y/I/N/O/D/Z) [default=N] ?
Progress: [  4%] [#...............................]
```

### 16:20, Android Termux (reported in words)

"Zero characters"

### 16:22, Android Termux

```text
~ $ for u in https://api.ipify.org http://api.ipify.org https://ntfy.sh/v1/health; do echo "== $u"; curl -4 -sS -m 15 -o /dev/null -w "HTTP %{http_code}\n" $u; done
== https://api.ipify.org
HTTP 200
== http://api.ipify.org
HTTP 200
== https://ntfy.sh/v1/health
HTTP 200
```

### 16:23, Android Termux (reported in words)

"13 characters"

### 16:25, Android Termux, mobile data (spacing tidied; the first lines were not pasted)

```text
port 21 blocked
port 22 blocked
port 23 blocked
port 53 blocked
port 80 OPEN
port 443 OPEN
```

### 16:26, Android Termux, mobile data

The command replaces my home address with HOME before printing.

```text
~ $ now=$(curl -4 -sS -m 15 --retry 3 https://api.ipify.org); [ -n "$now" ] && [ "$now" != "$home" ] && echo "outside: yes" || echo "outside: NO"; t 192.0.2.1 80 "dummy 80"; t 192.0.2.1 443 "dummy 443"; for u in http https; do echo "== $u"; curl -4 -skSv -m 15 $u://$home/ 2>&1 | grep -aoiE '(^< (HTTP|server|location|via).*|subject:.*|issuer:.*|<title>[^<]*|^curl: .*)' | sed "s/$home/HOME/g"; done
outside: yes
dummy 80 blocked
dummy 443 blocked
== http
< HTTP/1.1 302 Found
< Location: https://HOME:443/
== https
subject: C=CN; CN=tplinkwifi.net
issuer: C=CN; CN=tplinkwifi.net
< HTTP/1.1 200 OK
~ $
```

### 16:32, Android Termux, mobile data (spacing tidied, words unchanged)

```text
~ $ now=$(curl -4 -sS -m 15 --retry 3 https://api.ipify.org); [ -n "$now" ] && [ "$now" != "$home" ] && echo "outside: yes" || echo "outside: NO"; echo "address: ${#home} characters"; t ntfy.sh 443 control; for p in 80 443; do t $home $p "port $p"; done
outside: yes
address: 13 characters
control OPEN
port 80 blocked
port 443 blocked
~ $
```

### 16:38, Dell PowerShell: router log, private details hidden by the command

```text
-Last 30 | ForEach-Object { $_.Line }; '== summary'; $L -replace '\d+','#' | Group-Object | Sort-Object Count -Descending | Select-Object -First 20 | ForEach-Object { "$($_.Count) x $($_.Name)" }
lines: 2106
####################################################################
#                  Archer AX50 System Log
# Time = 2027-01-01 16:35:28
...
2025-10-22 00:00:00 time-settings[1488]: <6> 279504 Service start
1970-01-01 00:00:27 led-controller[1418]: <6> 288504 Service start
== logins
2027-01-01 16:29:18 remote-management[20954]: <6> 282505 Service stop
2027-01-01 16:28:44 remote-management[17743]: <6> 282505 Service stop
2025-10-22 00:01:46 remote-management[11344]: <6> 282504 Service start
2025-10-22 00:01:45 remote-management[11344]: <6> 282505 Service stop
2025-10-22 00:00:37 remote-management[5885]: <6> 282504 Service start
2025-10-22 00:00:21 remote-management[4238]: <6> 282504 Service start
2025-10-22 00:00:20 remote-management[4238]: <6> 282505 Service stop
== summary
685 x #-#-# #:#:# led-controller[#]: <#> # Start to run WAN#_OFF
681 x #-#-# #:#:# led-controller[#]: <#> # Start to run WAN#_ON
343 x #-#-# #:#:# led-controller[#]: <#> # Start to run LAN_ON
340 x #-#-# #:#:# led-controller[#]: <#> # Start to run LAN_OFF
4 x #-#-# #:#:# remote-management[#]: <#> # Service stop
4 x #-#-# #:#:# nat[#]: <#> # Initialization succeeded
3 x #-#-# #:#:# remote-management[#]: <#> # Service start
2 x #-#-# #:#:# upnp[#]: <#> # Service stop
2 x ####################################################################
2 x #-#-# #:#:# led-controller[#]: <#> # Start to run WIFI#G_ON
1 x #-#-# #:#:# led-controller[#]: <#> # Service start
1 x #-#-# #:#:# nat[#]: <#> # Flush conntrack
1 x #-#-# #:#:# nat[#]: <#> # Create NAT chain succeeded
1 x #-#-# #:#:# nat[#]: <#> # Function enabled
1 x #-#-# #:#:# access-control[#]: <#> # Function disabled
1 x #-#-# #:#:# parental-control[#]: <#> # Service start
1 x #-#-# #:#:# factory-reset[#]: <#> # Service start
1 x #-#-# #:#:# access-control[#]: <#> # Service start
1 x #-#-# #:#:# parental-control[#]: <#> # Function enabled
1 x #-#-# #:#:# basic-security[#]: <#> # Service start
PS C:\Users\USERNAME>
```

### 16:56, Dell PowerShell

```text
PS C:\Users\USERNAME> "{0:N1} GB free" -f ((Get-PSDrive C).Free / 1GB)
615.0 GB free
PS C:\Users\USERNAME>
```

### 17:17, Dell PowerShell

```text
PS C:\Users\USERNAME> winget install --id Win32diskimager.win32diskimager -e --source winget
Found Win32DiskImager [Win32diskimager.win32diskimager] Version 1.0.0
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Downloading https://sourceforge.net/projects/win32diskimager/files/Archive/win32diskimager-1.0.0-install.exe/download
  ██████████████████████████████  11.9 MB / 11.9 MB
Successfully verified installer hash
Starting package install...
Successfully installed
PS C:\Users\USERNAME>
```

### 17:19, Dell PowerShell

```text
Connection to 192.168.XXX.XXX closed.
PS C:\Users\USERNAME>
```

### 17:21, Dell PowerShell (pasted again at 17:23, same result)

```text
PS C:\Users\USERNAME> Get-Disk | Format-Table Number, FriendlyName, BusType, @{n='GB';e={[math]::Round($_.Size/1GB,1)}}; Get-Partition | Format-Table DiskNumber, PartitionNumber, DriveLetter, @{n='GB';e={[math]::Round($_.Size/1GB,2)}}

Number FriendlyName         BusType    GB
------ ------------         -------    --
     0 WDC WD10EZEX-75WN4A0 SATA    931.5
     1 Generic- xD/SD/M.S.  USB      14.4



DiskNumber PartitionNumber DriveLetter     GB
---------- --------------- -----------     --
         0               1              0.49
         0               2              0.12
         0               3           C 918.99
         0               4              0.51
         0               5              11.4
         1               1           E    0.5
         1               2           F  13.91


PS C:\Users\USERNAME>
```

### 17:37, Dell PowerShell

```text
PS C:\Users\USERNAME> Get-Item "$HOME\harold-pi-*.img" | Select-Object Name, Length; "card: $((Get-Disk -Number 1).Size)"

Name                           Length
----                           ------
harold-pi-2027-01-0 1.img 15485370368
card: 15485370368


PS C:\Users\USERNAME>
```

### 17:40, Dell PowerShell

```text
S C:\Users\USERNAME> ssh -i .ssh\id_harold harold-pi@192.168.XXX.XXX 'for s in ssh ufw pihole-FTL opencanary honeypot-alert; do echo $s $(systemctl is-active $s); done; uptime -p'
Enter passphrase for key '.ssh\id_harold':
ssh active
ufw active
pihole-FTL active
opencanary active
honeypot-alert active
up 1 minute
PS C:\Users\USERNAME>
```
