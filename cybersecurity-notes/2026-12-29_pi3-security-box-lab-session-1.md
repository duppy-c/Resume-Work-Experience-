# Pi 3 Security Box Lab: Session 1

**Date:** Tuesday, 29 December 2026
**Timezone:** America/New_York (ET)
**Student:** Devin, University of Phoenix
**Scope:** my own equipment on my home network only

---

## Session Time

| Block | Start | End | Elapsed | Active |
|---|---|---|---|---|
| Card imaging and first boot | not recorded | before 21:49 | not recorded | not recorded |
| Logged session | 21:47 | 23:08 | 1 h 21 min | 1 h 21 min (no breaks reported) |

---

## Goal

Turn a Raspberry Pi 3 into a small headless security box on my home network.

- **Phase 1:** Pi-hole, to block ads and trackers through DNS. Installed tonight and working on the Dell.
- **Phase 2:** OpenCanary honeypot that alerts me when something touches it. Not started.
- **Hard rule:** no router port forwarding, ever. Nothing on the Pi 3 may be reachable from the internet.

---

## Setup

| Item | Detail |
|---|---|
| Security box | Raspberry Pi 3, hostname Harold-pi, user harold-pi |
| System | Raspberry Pi OS Lite 32-bit, Debian 13 (Trixie), kernel 6.18.65+rpt-rpi-v7 |
| Card | 16 GB microSD, written with Raspberry Pi Imager 2.0.12 |
| Network | Ethernet (eth0), 192.168.0.XXX, reserved on the router |
| Remote access | SSH from the Dell (PowerShell) and iPhone (iSH), password login |
| Main computer | Dell desktop, Windows, 192.168.0.XXX |
| Router | TP-Link Archer AX50 v1.0, firmware 1.1.2 Build 20251022, at 192.168.0.XXX |
| Pi-hole choices | Interface eth0; blocklist StevenBlack (85,524 domains). Chosen from the instructions, not separately confirmed: Quad9 (filtered, DNSSEC), query logging on, privacy level 0 |

### Port plan

| Port | Used by | Status |
|---|---|---|
| 22 | Real SSH | In use |
| 53 | Pi-hole DNS | In use |
| 80, 443 | Pi-hole web page | 80 confirmed; 443 per Pi-hole docs |
| 123 | Pi-hole time service, if used | Per Pi-hole docs |
| 21, 23 | OpenCanary honeypot | Planned |

---

## Timeline

| Time (ET) | Event |
|---|---|
| Before 21:49 | Imager 2.0.12 confirmed. First card write failed, second succeeded and verified. Pi 3 booted. |
| 21:50 | Console showed the Pi at 192.168.0.XXX. |
| 21:53 | Console login failed: hostname typed as the username. |
| 21:54 | Logged in at the console as harold-pi. |
| 21:56 | Read the SSH host key fingerprint from the Pi's own screen. |
| 21:58 | Dell showed the same fingerprint. Verified before accepting. |
| 22:00 | First SSH login from the Dell confirmed. |
| 22:03 | SSH login from the iPhone, fingerprint verified again. |
| 22:04 | Confirmed the Pi is on Ethernet only. |
| 22:05 | Router address confirmed as 192.168.0.XXX. |
| 22:08 | Router address typed into the Pi shell by mistake. No effect. |
| 22:12 | Router model identified from my earlier notes. |
| 22:14 | Found the Pi's address reservation saved but disabled. |
| 22:15 | Reservation enabled. |
| 22:17 | Found an active port-forwarding rule: WireGuard, UDP 51820 to 192.168.0.XXX. |
| 22:23 | Rule disabled. DMZ and UPnP confirmed off. Logged out of the router. |
| 22:25 | Package lists refreshed. Two upgrades approved. |
| 22:29 | Upgrades finished with no errors. |
| 22:31 | Reconnected at 192.168.0.XXX with no host key warning. |
| 22:33 | Port check: only SSH (22) and avahi-daemon listening. |
| 22:34 | Pi-hole installer downloaded, not run. |
| 22:36 | Installer checksum matched a separately downloaded copy. |
| 22:40 | First install attempt closed at the Static IP screen. |
| 22:42 | Second attempt got past that screen. |
| 22:44 | Pi-hole installed. Admin password was visible in a photo. |
| 22:45 | Admin password changed. |
| 22:46 | Ad domain blocked when asked from the Dell. |
| 22:47 | Normal site resolved through Pi-hole. |
| 22:50 | Dell's original DNS settings recorded. |
| 22:51 | DNS change refused: PowerShell was not in admin mode. |
| 22:52 | Admin window worked, but the undo command was run first. |
| 22:53 | Dell pointed at Pi-hole. |
| 22:59 | Dell used Pi-hole without being told which server to use. |
| 23:01 | Firefox secure DNS page checked. It had been on Default. |
| 23:04 | Firefox secure DNS off. An ad-heavy site loaded with no ads. |
| 23:06 | Pi-hole log showed the Dell's lookups, both allowed and blocked. |
| 23:08 | Stopped for the night. Whole-house switch moved to the next session. |

---

## Problem Log

| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 1 | Imager failed with "Error writing to storage device" | before 21:49 | before 21:49 | not recorded | Not confirmed. Worked after reseating the card and changing USB port. |
| 2 | Console login incorrect | 21:53 | 21:54 | 1 min | Typed the hostname (Harold-pi). Usernames are lowercase and case-sensitive. |
| 3 | Fingerprints seemed to differ by one character | 21:58 | 21:58 | under 1 min | A Z was misread as a 2 in the TV font. The keys matched. |
| 4 | First "yes" to SSH returned to the PS prompt | by 22:00 | by 22:00 | not recorded | Probably a login timeout. Not confirmed. |
| 5 | "No such file or directory" for the router address | 22:08 | 22:12 | 4 min | A web address was entered in the terminal, not the browser. |
| 6 | Pi's address reservation not active | 22:14 | 22:15 | 1 min | Entry was saved but its status was disabled. |
| 7 | Live port-forwarding rule | 22:17 | 22:23 | 6 min | Left over from an old Hermes remote-access setup, never recorded in my notes. |
| 8 | Pi-hole installer closed | 22:40 | 22:42 | 2 min | Exit was selected, or an arrow key was read as Esc. Tab worked. |
| 9 | Pi-hole admin password visible in a photo | 22:44 | 22:45 | 1 min | The final installer screen was photographed. |
| 10 | DNS change gave PermissionDenied | 22:51 | 22:52 | 1 min | PowerShell was not run as administrator. |
| 11 | Undo command run in place of the change | 22:52 | 22:53 | 1 min | Two similar commands were given together. |
| 12 | Firefox could skip Pi-hole | 23:01 | 23:04 | 3 min | Firefox's own DNS over HTTPS was on Default. |

---

## Security Findings / Hardening Done

### 1. Unknown SSH host key
- **Found:** a first connection can't tell the real Pi from an impostor.
- **Proof test:** read the fingerprint on the Pi's own console and compared it with the Dell and iPhone.
- **Fix:** accepted the key only after it matched.
- **Re-test:** later logins gave no warning. **Closed.**

### 2. Forgotten port-forwarding rule
- **Found:** WireGuard, UDP 51820, forwarded from the internet to 192.168.0.XXX. It did not point at the Pi 3.
- **Proof test:** seen as enabled on the router's Virtual Servers page. It was not tested from outside.
- **Fix:** rule disabled.
- **Re-test:** router shows it as blocked. DMZ off, UPnP off, Port Triggering empty. **Closed on the router. Outside test from cellular still to do.**

### 3. Address reservation disabled
- **Found:** the Pi's address could have changed, which would break DNS.
- **Proof test:** status icon showed the entry as disabled.
- **Fix:** enabled it.
- **Re-test:** Pi reconnected at the same address at 22:31. The restart itself was not shown in the output. **Fixed. Confirm at the next restart.**

### 4. Running an installer from the internet as admin
- **Found:** Pi-hole's one-line install runs code before it can be read.
- **Fix:** downloaded it first, scanned it, and compared SHA-256 checksums.
- **Re-test:** checksums matched exactly. This shows the file wasn't altered in transit. It can't prove the source itself is safe. **Closed.**

### 5. Pi-hole admin password exposed
- **Found:** password visible in a photo.
- **Fix:** changed with the interactive command, so it wasn't shown on screen.
- **Re-test:** confirm the old password is refused. **Fixed. Re-test open.**

### 6. Firefox able to bypass DNS blocking
- **Found:** Firefox DNS over HTTPS was on Default and its page showed "Success".
- **Fix:** set to Off.
- **Re-test:** ad-heavy site showed no ads, and lookups appeared in the Pi-hole log. **Closed.**

### Pi-hole lab tests

| Test | Result |
|---|---|
| Known ad domain blocked, asked from another device | Pass |
| Normal site resolves | Pass |
| Dell uses Pi-hole by default | Pass |
| Lookups visible in the Pi-hole log | Pass |
| Zero active port-forwarding rules on the router | Pass |

---

## Key Lessons

- The hostname names the machine. The username names the account. Linux treats capitals as different letters.
- Check an SSH fingerprint through a second route before typing "yes".
- Check the live device, not only the notes. My notes said there were no port forwards, and there was one.
- "Saved" does not mean "enabled". Check the status column.
- Read the prompt before typing. It shows whether I'm on the Pi, in normal PowerShell or in admin PowerShell.
- Download, inspect and checksum an installer before running it as admin.
- A browser with its own secure DNS can go around network-wide blocking.
- With only one DNS server set, a Pi that is off means websites won't load.
- Don't photograph password screens, router tables or DNS logs.

---

## Future Assignment Ideas (my own systems only)

1. Compare SSH password login with SSH keys, then turn password login off with a timed rollback.
2. Capture DNS traffic from the Dell before and after encrypting Pi-hole's upstream lookups.
3. Scan the Pi 3 from the Dell before and after adding a firewall, and explain each change.
4. Trigger the honeypot three ways and compare what each alert records.
5. Audit my router settings against my written notes and report the differences.

---

## Open Items

- [ ] Confirm the old Pi-hole password is refused.
- [ ] Confirm that the restart was run before 22:31, or repeat the test.
- [ ] Back up Pi-hole's settings, then make an image of the working SD card.
- [ ] Switch the whole house to Pi-hole, after telling the people I live with.
- [ ] Prove from cellular that nothing on the Pi 3 is reachable.
- [ ] Delete the disabled WireGuard rule if it is no longer wanted.
- [ ] SSH still uses password login, and no firewall has been set up on the Pi 3.
- [ ] Pi-hole's lookups to its upstream DNS provider are not encrypted yet.
- [ ] The Parrot card uses its own encrypted DNS, so it will skip Pi-hole.

---

## Next Steps

1. Close the first two open items.
2. Back up Pi-hole.
3. Switch the house to Pi-hole at the router, with the current settings recorded first.
4. Install OpenCanary on ports 21 and 23 only.
5. Trigger the honeypot from the Dell and prove an alert fires.
6. Run the outside test from the phone on cellular.

---

## Screenshots and Photos

| Time | Shows | Before using it |
|---|---|---|
| 21:50, 21:53, 21:54, 21:56 | Pi console | **Blur** the address starting with fe80 (contains the MAC) |
| 22:00 | Dell SSH login | Fine as is |
| 22:02 to 22:05 | iPhone SSH screens | Fine as is |
| 22:14, 22:15 | Router reservations | **Blur** MAC addresses, computer name and browser tabs |
| 22:16 (two) | Router NAT pages | **Blur** browser tabs |
| 22:39 to 22:42 | Pi-hole installer | Fine as is |
| 22:44 | Installer final screen | **Do not use** (password) |
| 23:06 | Pi-hole query log | **Do not use** (browsing history, excluded at my request) |

---

## Sources

- Raspberry Pi OS downloads: https://www.raspberrypi.com/software/operating-systems/
- Raspberry Pi getting started: https://www.raspberrypi.com/documentation/computers/getting-started.html
- Raspberry Pi OS updates: https://www.raspberrypi.com/documentation/computers/os.html
- Raspberry Pi Imager releases: https://github.com/raspberrypi/rpi-imager/releases
- Pi-hole prerequisites: https://docs.pi-hole.net/main/prerequisites/
- Pi-hole installation: https://docs.pi-hole.net/main/basic-install/
- Pi-hole post-install: https://docs.pi-hole.net/main/post-install/
- Pi-hole command: https://docs.pi-hole.net/main/pihole-command/
- Pi-hole blocking modes: https://docs.pi-hole.net/ftldns/blockingmode/
- ssh-keygen: https://manpages.debian.org/trixie/openssh-client/ssh-keygen.1.en.html
- sshd: https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html
- ip: https://manpages.debian.org/trixie/iproute2/ip.8.en.html
- ip-route: https://manpages.debian.org/trixie/iproute2/ip-route.8.en.html
- ss: https://manpages.debian.org/trixie/iproute2/ss.8.en.html
- sha256sum: https://manpages.debian.org/trixie/coreutils/sha256sum.1.en.html
- reboot and poweroff: https://manpages.debian.org/trixie/systemd-sysv/reboot.8.en.html
- TP-Link AX50 NAT forwarding: https://www.tp-link.com/us/user-guides/archer-ax50_v1/chapter-10-nat-forwarding
- WireGuard protocol: https://www.wireguard.com/protocol/
- nslookup: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup
- Get-DnsClientServerAddress: https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientserveraddress
- Set-DnsClientServerAddress: https://learn.microsoft.com/en-us/powershell/module/dnsclient/set-dnsclientserveraddress
- Firefox DNS over HTTPS: https://support.mozilla.org/en-US/kb/dns-over-https

---

## Appendix: Terminal Output

Pasted output is word for word. Output from photos was typed out from the picture. The TV cuts off the left edge, so those lines start mid-word. **[hidden]** marks an address removed because it contains the Pi's MAC. When a paste repeated earlier output, it appears once.

### 21:50, Pi 3 console (photo, last lines)

```text
ld-pi login:
bian GNU/Linux 13 Harold-pi tty1

P address is 192.168.0.XXX [hidden]
```

Earlier lines repeated the same banner with "P address is 127.0.1.1".

### 21:53, Pi 3 console (photo)

```text
bian GNU/Linux 13 Harold-pi tty1

P address is 192.168.0.XXX [hidden]

ld-pi login: Harold-pi
word:
n incorrect

ld-pi login: H_
```

### 21:54 and 21:56, Pi 3 console (photos)

```text
bian GNU/Linux 13 Harold-pi tty1

P address is 192.168.0.XXX [hidden]

ld-pi login: harold-pi
word:
x Harold-pi 6.18.65+rpt-rpi-v7 #1 SMP Raspbian 1:6.18.65-1+rpt1 (2026-11-27) armv7l

programs included with the Debian GNU/Linux system are free software;
exact distribution terms for each program are described in the
vidual files in /usr/share/doc/*/copyright.

an GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
itted by applicable law.
ld-pi@Harold-pi:~ $ ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
SHA256:[redacted] root@raspberrypi (ED25519)
ld-pi@Harold-pi:~ $
```

### 21:58 and 22:00, Dell PowerShell (paste, completed from photo)

```text
PS C:\Users\Studio One> ssh [email redacted]
The authenticity of host '192.168.0.XXX (192.168.0.XXX)' can't be established.
ED25519 key fingerprint is SHA256:[redacted].
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
PS C:\Users\Studio One> ssh [email redacted]
The authenticity of host '192.168.0.XXX (192.168.0.XXX)' can't be established.
ED25519 key fingerprint is SHA256:[redacted].
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.0.XXX' (ED25519) to the list of known hosts.
[email redacted]'s password:
Linux Harold-pi 6.18.65+rpt-rpi-v7 #1 SMP Raspbian 1:6.18.65-1+rpt1 (2026-11-27) armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
harold-pi@Harold-pi:~ $
```

### 22:02 to 22:04, iPhone iSH (screenshots, wrapped lines rejoined)

```text
localhost:~# apk add openssh-client
fetch http://apk.ish.app/v3.14-2023-05-19/main/x86/APKINDEX.tar.gz
fetch http://apk.ish.app/v3.14-2023-05-19/community/x86/APKINDEX.tar.gz
OK: 35 MiB in 37 packages
localhost:~# ssh [email redacted]
The authenticity of host '192.168.0.XXX (192.168.0.XXX)' can't be established.
ED25519 key fingerprint is SHA256:[redacted].
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.0.XXX' (ED25519) to the list of known hosts.
[email redacted]'s password:
Linux Harold-pi 6.18.65+rpt-rpi-v7 #1 SMP Raspbian 1:6.18.65-1+rpt1 (2026-11-27) armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Tue Dec 29 21:59:45 2026 from 192.168.0.XXX
harold-pi@Harold-pi:~ $ ip -br -4 addr
lo               UNKNOWN        127.0.0.1/8
eth0             UP             192.168.0.XXX/24
harold-pi@Harold-pi:~ $
```

### 22:05, iPhone iSH (screenshot, wrapped line rejoined)

```text
harold-pi@Harold-pi:~ $ ip route show default
default via 192.168.0.XXX dev eth0 proto dhcp src 192.168.0.XXX metric 100
harold-pi@Harold-pi:~ $
```

### 22:08, Dell PowerShell, SSH'd into the Pi 3

```text
harold-pi@Harold-pi:~ $ http://192.168.0.XXX
-bash: http://192.168.0.XXX: No such file or directory
harold-pi@Harold-pi:~ $
```

### 22:17, router Virtual Servers page (photo)

```text
ID  Service Type  External Port  Internal IP    Internal Port  Protocol  Status
1   WireGuard     51820          192.168.0.XXX  51820          UDP       On
```

### 22:25 to 22:29, Dell PowerShell, SSH'd into the Pi 3

```text
harold-pi@Harold-pi:~ $ sudo apt update
[sudo] password for harold-pi:
Hit:1 http://archive.raspberrypi.com/debian trixie InRelease
Get:2 http://raspbian.raspberrypi.com/raspbian trixie InRelease [15.0 kB]
Get:3 http://raspbian.raspberrypi.com/raspbian trixie/main armhf Packages [15.7 MB]
Fetched 15.7 MB in 11s (1,494 kB/s)
2 packages can be upgraded. Run 'apt list --upgradable' to see them.
harold-pi@Harold-pi:~ $ sudo apt full-upgrade
Upgrading:
  libtalloc2  libwbclient0

Summary:
  Upgrading: 2, Installing: 0, Removing: 0, Not Upgrading: 0
  Download size: 135 kB
  Space needed: 4,096 B / 11.2 GB available

Continue? [Y/n] y
Get:1 http://raspbian.raspberrypi.com/raspbian trixie/main armhf libtalloc2 armhf 2:2.6.0+samba4.22.11+dfsg-0+deb13u3+rpi1 [64.6 kB]
Get:2 http://raspbian.raspberrypi.com/raspbian trixie/main armhf libwbclient0 armhf 2:4.22.11+dfsg-0+deb13u3+rpi1 [70.1 kB]
Fetched 135 kB in 1s (125 kB/s)
Reading changelogs... Done
(Reading database ... 67800 files and directories currently installed.)
Preparing to unpack .../libtalloc2_2%3a2.6.0+samba4.22.11+dfsg-0+deb13u3+rpi1_armhf.deb ...
Unpacking libtalloc2:armhf (2:2.6.0+samba4.22.11+dfsg-0+deb13u3+rpi1) over (2:2.4.3+samba4.22.10+dfsg-0+deb13u2+rpi1) ...
Preparing to unpack .../libwbclient0_2%3a4.22.11+dfsg-0+deb13u3+rpi1_armhf.deb ...
Unpacking libwbclient0:armhf (2:4.22.11+dfsg-0+deb13u3+rpi1) over (2:4.22.10+dfsg-0+deb13u2+rpi1) ...
Setting up libwbclient0:armhf (2:4.22.11+dfsg-0+deb13u3+rpi1) ...
Setting up libtalloc2:armhf (2:2.6.0+samba4.22.11+dfsg-0+deb13u3+rpi1) ...
Processing triggers for libc-bin (2.41-12+rpt2+deb13u6) ...
harold-pi@Harold-pi:~ $
```

### 22:31, Dell PowerShell

```text
PS C:\Users\Studio One> ssh [email redacted]
[email redacted]'s password:
Linux Harold-pi 6.18.65+rpt-rpi-v7 #1 SMP Raspbian 1:6.18.65-1+rpt1 (2026-11-27) armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Tue Dec 29 22:03:16 2026 from 192.168.0.XXX
harold-pi@Harold-pi:~ $
```

### 22:33, Dell PowerShell, SSH'd into the Pi 3

```text
harold-pi@Harold-pi:~ $ sudo ss -tulpn
[sudo] password for harold-pi:
Netid          State           Recv-Q          Send-Q                    Local Address:Port                      Peer Address:Port          Process
udp            UNCONN          0               0                               0.0.0.0:53935                          0.0.0.0:*              users:(("avahi-daemon",pid=563,fd=14))
udp            UNCONN          0               0                               0.0.0.0:5353                           0.0.0.0:*              users:(("avahi-daemon",pid=563,fd=12))
udp            UNCONN          0               0                                     *:5353                                 *:*              users:(("avahi-daemon",pid=563,fd=13))
udp            UNCONN          0               0                                     *:53015                                *:*              users:(("avahi-daemon",pid=563,fd=15))
tcp            LISTEN          0               128                             0.0.0.0:22                             0.0.0.0:*              users:(("sshd",pid=731,fd=6))
tcp            LISTEN          0               128                                [::]:22                                [::]:*              users:(("sshd",pid=731,fd=7))
harold-pi@Harold-pi:~ $
```

### 22:34, Dell PowerShell, SSH'd into the Pi 3

```text
harold-pi@Harold-pi:~ $ wget -O basic-install.sh https://install.pi-hole.net
--2026-12-29 22:33:54--  https://install.pi-hole.net/
Resolving install.pi-hole.net (install.pi-hole.net)... 37.59.98.252
Connecting to install.pi-hole.net (install.pi-hole.net)|37.59.98.252|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://raw.githubusercontent.com/pi-hole/pi-hole/master/automated%20install/basic-install.sh [following]
--2026-12-29 22:33:54--  https://raw.githubusercontent.com/pi-hole/pi-hole/master/automated%20install/basic-install.sh
Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 185.199.109.133, 185.199.110.133, 185.199.111.133, ...
Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|185.199.109.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 109855 (107K) [text/plain]
Saving to: ‘basic-install.sh’

basic-install.sh                                100%[====================================================================================================>] 107.28K  --.-KB/s    in 0.05s

2026-12-29 22:33:54 (2.10 MB/s) - ‘basic-install.sh’ saved [109855/109855]

harold-pi@Harold-pi:~ $
```

### 22:36, Dell PowerShell, SSH'd into the Pi 3

```text
harold-pi@Harold-pi:~ $ sha256sum basic-install.sh
755d4fe51cdfa29352df9e172f950acbe4da1d0a497ed9f3ba6e72c4c4bc29ba  basic-install.sh
harold-pi@Harold-pi:~ $
```

### 22:40, Pi-hole installer, first attempt (photo, logo left out)

```text
harold-pi@Harold-pi:~ $ sudo bash basic-install.sh

  [✓] Root user check

  [i] SELinux not detected
  [✓] Update local cache of available packages
  [✓] Building dependency package pihole-meta.deb
  [✓] Installing Pi-hole dependency package

  [i] Installer exited at static IP message.
  [i] Installer exited at static IP message.
harold-pi@Harold-pi:~ $
```

### 22:44, Pi-hole installer, final screen (photo, password removed)

```text
Installation Complete!
Configure your devices to use the Pi-hole as their DNS server using:

IPv4: 192.168.0.XXX
IPv6: Not Configured
If you have not done so already, the above IP should be set to static.
View the web interface at http://pi.hole:80/admin or http://192.168.0.XXX:80/admin

Your Admin Webpage login password is [removed]

To allow your user to use all CLI functions without authentication,
refer to https://docs.pi-hole.net/main/post-install/
```

### 22:46, Dell PowerShell

```text
PS C:\Users\Studio One> nslookup ad.doubleclick.net 192.168.0.XXX
Server:  pi.hole
Address:  192.168.0.XXX

Name:    ad.doubleclick.net
Addresses:  ::
          0.0.0.0

PS C:\Users\Studio One>
```

### 22:47, Dell PowerShell

```text
PS C:\Users\Studio One> nslookup raspberrypi.com 192.168.0.XXX
Server:  pi.hole
Address:  192.168.0.XXX

Non-authoritative answer:
Name:    raspberrypi.com
Addresses:  2606:4700:3035::6815:58ea
          2606:4700:3036::ac43:9a35
          104.21.88.234
          172.67.154.53

PS C:\Users\Studio One>
```

### 22:50, Dell PowerShell

```text
PS C:\Users\Studio One> Get-DnsClientServerAddress

InterfaceAlias               Interface Address ServerAddresses
                             Index     Family
--------------               --------- ------- ---------------
Ethernet                             4 IPv4    {192.168.0.XXX, 192.168.0.XXX}
Ethernet                             4 IPv6    {}
Ethernet 2                          10 IPv4    {}
Ethernet 2                          10 IPv6    {fec0:0:0:ffff::1, fec0:0:0:ffff::2, fec0:0:0...
Wi-Fi                                6 IPv4    {192.168.0.XXX, 192.168.0.XXX}
Wi-Fi                                6 IPv6    {}
Local Area Connection* 2            12 IPv4    {}
Local Area Connection* 2            12 IPv6    {fec0:0:0:ffff::1, fec0:0:0:ffff::2, fec0:0:0...
Local Area Connection* 4             3 IPv4    {}
Local Area Connection* 4             3 IPv6    {fec0:0:0:ffff::1, fec0:0:0:ffff::2, fec0:0:0...
Bluetooth Network Connection        13 IPv4    {}
Bluetooth Network Connection        13 IPv6    {fec0:0:0:ffff::1, fec0:0:0:ffff::2, fec0:0:0...
Loopback Pseudo-Interface 1          1 IPv4    {}
Loopback Pseudo-Interface 1          1 IPv6    {fec0:0:0:ffff::1, fec0:0:0:ffff::2, fec0:0:0...


PS C:\Users\Studio One>
```

### 22:51, Dell PowerShell (not admin)

```text
C:\Users\Studio One> Set-DnsClientServerAddress -InterfaceIndex 4,6 -ServerAddresses 192.168.0.XXX
Set-DnsClientServerAddress : Access to a CIM resource was not available to the client.
At line:1 char:1
+ Set-DnsClientServerAddress -InterfaceIndex 4,6 -ServerAddresses 192.1 ...
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : PermissionDenied: (MSFT_DNSClientS...temName = "23"):ROOT/Standa
   rdCi...ntServerAddress) [Set-DnsClientServerAddress], CimException
    + FullyQualifiedErrorId : MI RESULT 2,Set-DnsClientServerAddress

Set-DnsClientServerAddress : Access to a CIM resource was not available to the client.
At line:1 char:1
+ Set-DnsClientServerAddress -InterfaceIndex 4,6 -ServerAddresses 192.1 ...
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : PermissionDenied: (MSFT_DNSClientS...stemName = "2"):ROOT/Standa
   rdCi...ntServerAddress) [Set-DnsClientServerAddress], CimException
    + FullyQualifiedErrorId : MI RESULT 2,Set-DnsClientServerAddress

Set-DnsClientServerAddress : Access to a CIM resource was not available to the client.
At line:1 char:1
+ Set-DnsClientServerAddress -InterfaceIndex 4,6 -ServerAddresses 192.1 ...
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : PermissionDenied: (MSFT_DNSClientS...temName = "23"):ROOT/Standa
   rdCi...ntServerAddress) [Set-DnsClientServerAddress], CimException
    + FullyQualifiedErrorId : MI RESULT 2,Set-DnsClientServerAddress

Set-DnsClientServerAddress : Access to a CIM resource was not available to the client.
At line:1 char:1
+ Set-DnsClientServerAddress -InterfaceIndex 4,6 -ServerAddresses 192.1 ...
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : PermissionDenied: (MSFT_DNSClientS...stemName = "2"):ROOT/Standa
   rdCi...ntServerAddress) [Set-DnsClientServerAddress], CimException
    + FullyQualifiedErrorId : MI RESULT 2,Set-DnsClientServerAddress

PS C:\Users\Studio One>
```

### 22:52 and 22:53, Dell PowerShell (Administrator)

```text
PS C:\WINDOWS\system32> Set-DnsClientServerAddress -InterfaceIndex 4,6 -ResetServerAddresses
PS C:\WINDOWS\system32> Set-DnsClientServerAddress -InterfaceIndex 4,6 -ServerAddresses 192.168.0.XXX
PS C:\WINDOWS\system32>
```

### 22:59, Dell PowerShell

```text
PS C:\Users\Studio One> nslookup ad.doubleclick.net
Server:  pi.hole
Address:  192.168.0.XXX

Name:    ad.doubleclick.net
Addresses:  ::
          0.0.0.0

PS C:\Users\Studio One>
```

### 23:01, Firefox DNS over HTTPS page (pasted text)

```text
Advanced settings
Domain Name System over HTTPS (DoH) encrypts site lookups so it’s harder for your internet provider or others to see what websites you’re about to visit. Learn more
Success
Default
Use secure DNS in regions where it’s available
Custom
Always use secure DNS with control over your provider and fallback behavior
Always warn me if secure DNS isn’t available
Choose provider:
Off
Use your default DNS resolver
```
