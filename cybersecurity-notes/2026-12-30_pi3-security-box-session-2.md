# Pi 3 Security Box Lab: Session 2

**Date:** Wednesday, 30 December 2026, into Thursday, 31 December 2026
**Timezone:** America/New_York (ET)
**Student:** Devin, University of Phoenix
**Scope:** my own equipment on my home network only

---

## Session Time

| Block | Start | End | Elapsed | Active |
|---|---|---|---|---|
| Session 1 shutdown (after the Session 1 note was written) | 23:08, 29 Dec | 23:15, 29 Dec | 7 min | 7 min |
| Session 2 | 22:29, 30 Dec | 00:05, 31 Dec | 1 h 36 min | 1 h 36 min (no breaks reported) |

Hands-on work on the Pi in Session 2 ran from 23:32 to 00:05.

---

## Goal

Finish Pi-hole on the Dell, back it up, and secure remote login on the Pi 3 before adding a honeypot.

**Hard rule:** no router port forwarding, ever.

---

## Setup

| Item | Detail |
|---|---|
| Security box | Raspberry Pi 3, hostname Harold-pi, user harold-pi, 192.168.XXX.XXX (Ethernet) |
| System | Raspberry Pi OS Lite 32-bit, Debian 13 (Trixie) |
| Main computer | Dell desktop, Windows, 192.168.XXX.XXX |
| DNS on the Dell | Pi-hole, on Ethernet and Wi-Fi |
| Remote login | SSH with a key made for this Pi only, protected by a passphrase |

---

## Timeline

| Time (ET) | Event |
|---|---|
| 23:15, 29 Dec | Dell DNS returned to the router so the Pi could be turned off. |
| 22:29 | Session 2 started. Reviewed the remaining work. |
| 23:32 | Logged in to the Pi from the Dell. |
| 23:33 | Pi-hole confirmed listening on port 53. |
| 23:34 | Pi-hole backup created. |
| 23:36 | Backup restricted to my account only. |
| 23:37 | Copy command run in the wrong window, so the Pi copied the file onto itself. |
| 23:39 | Backup tested: no errors. |
| 23:40 | Backup copied to the Dell. |
| 23:42 | Dell pointed back at Pi-hole. Ad domain blocked again. |
| 23:43 | Existing SSH key found on the Dell. Left unchanged. |
| 23:51 | New key pair created for the Pi 3. |
| 23:52 | Public key added to the Pi. |
| 23:53 | First login with the key. |
| 23:56 | Log proved the key was used, and that earlier logins used a password. |
| 23:57 | Found the setting that turns password login on. |
| 23:58 | 20-minute undo timer started. |
| 23:59 | New SSH settings file written and checked. |
| 00:00 | SSH reloaded with the new settings. |
| 00:02 | New login with the key worked. |
| 00:04 | Login with only a password was refused. |
| 00:05 | Stopped for the night. |

---

## Problem Log

| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 1 | "sudo" not recognized, then a Windows command not found on the Pi | 23:15, 29 Dec | 23:15, 29 Dec | under 1 min | Each command was run on the wrong machine. |
| 2 | Couldn't recall where the Pi password was saved | 23:15 | 23:32 | 17 min | It was not stored anywhere I could find at first. |
| 3 | Pi-hole status showed "Permission denied" warnings | 23:33 | 23:42 | 9 min | Command was run without sudo. Blocking was proven with a lookup instead. |
| 4 | Backup did not reach the Dell | 23:37 | 23:40 | 3 min | Copy command was run inside the SSH window. |
| 5 | Overwrote a key file of the same name | 23:51 | 23:51 | none needed | The key had just been made and was never installed. |
| 6 | "5: command not found" | 23:55 | 23:56 | 1 min | Explanation text was pasted in place of the command. |
| 7 | Four "command not found" lines | 00:00 | 00:00 | under 1 min | Earlier output was pasted back into the shell. |

---

## Security Findings / Hardening Done

### 1. SSH accepted passwords
- **Found:** /etc/ssh/sshd_config.d/50-cloud-init.conf set PasswordAuthentication to yes.
- **Proof test:** the SSH log showed four "Accepted password" logins.
- **Fix:** created a key pair with a passphrase, then added 10-hardening.conf. It turns off password login, keyboard-interactive login and root login. It is read before the 50 file, so it wins. A 20-minute undo timer was set first.
- **Re-test:** new login with the key worked. Password-only login was refused with "Permission denied (publickey)".
- **Status:** fixed and re-tested. **Cancelling the undo timer was not confirmed when this note was written.** If it was not cancelled by about 00:18, password login is back on.

### 2. Pi-hole backup readable by any account on the Pi
- **Found:** Pi-hole's backup tool creates a file that any account can read. It holds settings, databases and the scrambled web password.
- **Proof test:** known from the documentation I checked. The original permissions were not displayed.
- **Fix:** made harold-pi the owner and set permissions to 600.
- **Re-test:** listing showed -rw-------. **Closed.**

### Lab tests

| Test | Result |
|---|---|
| Pi kept 192.168.XXX.XXX after being turned off overnight | Pass (the power-off itself is not in the pasted output) |
| Pi-hole starts by itself | Pass |
| Ad domain blocked from the Dell after the restart | Pass |
| Backup file intact | Pass |
| Key login works | Pass |
| Password-only login refused | Pass |

---

## Key Lessons

- Read the prompt before pasting. PS C:\ is the Dell. harold-pi@ is the Pi.
- In PowerShell, a right-click pastes whatever was copied last.
- For SSH settings, the first value found wins, so the file name order matters.
- Use one key per machine. If one is lost, the others are safe.
- Answer "n" to an overwrite question unless certain.
- A login that works does not show how it worked. The log does.
- An open session can't prove a new setting. Test from a new connection.
- A backup needs three things: test it, protect it, and keep a copy on another machine.

---

## Future Assignment Ideas (my own systems only)

1. Compare the SSH log before and after key-only login, and explain each entry.
2. Restore the Pi-hole backup to a spare card and time the recovery.
3. Scan the Pi 3 from the Dell before and after adding a firewall.
4. Document how Linux chooses between conflicting settings files.

---

## Open Items

- [ ] Confirm the SSH undo timer was cancelled and passwords are still off.
- [ ] Confirm the old Pi-hole web password is refused.
- [ ] The iPhone (iSH) needs its own key to log in to the Pi 3 again.
- [ ] No firewall has been set up on the Pi 3 yet.
- [ ] Switch the whole house to Pi-hole, after telling the people I live with.
- [ ] Prove from cellular that nothing on the Pi 3 is reachable.
- [ ] Make an image of the working SD card.
- [ ] Optional: encrypt Pi-hole's upstream lookups.
- [ ] Optional: delete the disabled WireGuard rule on the router.

**Closed from Session 1:** address reservation test, Pi-hole backup, SSH password login (subject to the first item above).

---

## Next Steps

1. Check that the SSH fix is permanent.
2. Add a firewall with a timed undo. Allow only what is needed, from the home network only.
3. Install OpenCanary on ports 21 and 23 only.
4. Set up alerts, then trigger the honeypot from the Dell.
5. Run the outside test from cellular.
6. Image the SD card.

---

## Screenshots

None were sent this session. Nothing needs blurring.

---

## Sources

- Pi-hole command: https://docs.pi-hole.net/main/pihole-command/
- Pi-hole Teleporter from the command line: https://discourse.pi-hole.net/t/import-teleporter-backup-from-command-line/55884
- Teleporter file permissions: https://lumadock.com/tutorials/pi-hole-backup-teleporter
- chown: https://manpages.debian.org/trixie/coreutils/chown.1.en.html
- chmod: https://manpages.debian.org/trixie/coreutils/chmod.1.en.html
- scp: https://manpages.debian.org/trixie/openssh-client/scp.1.en.html
- ssh: https://manpages.debian.org/trixie/openssh-client/ssh.1.en.html
- ssh-keygen: https://manpages.debian.org/trixie/openssh-client/ssh-keygen.1.en.html
- sshd and authorized_keys: https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html
- sshd_config: https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html
- journalctl: https://manpages.debian.org/trixie/systemd/journalctl.1.en.html
- systemd-run: https://manpages.debian.org/trixie/systemd/systemd-run.1.en.html
- SSH keys on Windows: https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement
- Set-DnsClientServerAddress: https://learn.microsoft.com/en-us/powershell/module/dnsclient/set-dnsclientserveraddress
- nslookup: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup

---

## Appendix: Terminal Output

Everything below is pasted output, word for word. Some pastes started partway through, so the command line above them is missing.

### 23:15, 29 December, Dell PowerShell (Administrator), then the Pi 3

```text
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Try the new cross-platform PowerShell https://aka.ms/pscore6

PS C:\WINDOWS\system32> Set-DnsClientServerAddress -InterfaceIndex 4,6 -ResetServerAddresses
PS C:\WINDOWS\system32> sudo poweroff
sudo : The term 'sudo' is not recognized as the name of a cmdlet, function, script file, or operable program. Check
the spelling of the name, or if a path was included, verify that the path is correct and try again.
At line:1 char:1
+ sudo poweroff
+ ~~~~
    + CategoryInfo          : ObjectNotFound: (sudo:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32> ssh harold-pi@192.168.XXX.XXX
harold-pi@192.168.XXX.XXX's password:
Linux Harold-pi 6.18.65+rpt-rpi-v7 #1 SMP Raspbian 1:6.18.65-1+rpt1 (2026-11-27) armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Tue Dec 29 22:31:21 2026 from 192.168.XXX.XXX
harold-pi@Harold-pi:~ $ Set-DnsClientServerAddress -InterfaceIndex 4,6 -ResetServerAddresses
-bash: Set-DnsClientServerAddress: command not found
harold-pi@Harold-pi:~ $
```

### 23:32, 30 December, Pi 3

```text
Last login: Tue Dec 29 23:14:56 2026 from 192.168.XXX.XXX
harold-pi@Harold-pi:~ $
```

### 23:33, Pi 3

```text
harold-pi@Harold-pi:~ $ pihole status
Warning: /etc/pihole/pihole.toml exists but cannot be read (Permission denied).
         The value shown below may not reflect the current configuration.
         Try running this command with sudo.
  [✓] FTL is listening on port 53
     [✓] UDP (IPv4)
     [✓] TCP (IPv4)
     [✓] UDP (IPv6)
     [✓] TCP (IPv6)

Warning: /etc/pihole/pihole.toml exists but cannot be read (Permission denied).
         The value shown below may not reflect the current configuration.
         Try running this command with sudo.
Warning: /etc/pihole/pihole.toml exists but cannot be read (Permission denied).
         The value shown below may not reflect the current configuration.
         Try running this command with sudo.
  [✓] Pi-hole blocking is enabled
harold-pi@Harold-pi:~ $
```

### 23:34, Pi 3

```text
pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip
harold-pi@Harold-pi:~ $
```

### 23:36, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo chown harold-pi: pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip && chmod 600 pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip && ls -l *.zip
-rw------- 1 harold-pi harold-pi 24497 Dec 30 23:34 pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip
harold-pi@Harold-pi:~ $
```

### 23:37, Pi 3 (wrong window)

```text
pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip                                                                                                   100%   24KB   7.6MB/s   00:00
harold-pi@Harold-pi:~ $
```

### 23:39, Pi 3

```text
No errors detected in compressed data of pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip.
harold-pi@Harold-pi:~ $
```

### 23:40, Dell PowerShell

```text
pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip                              100%   24KB   3.3MB/s   00:00
PS C:\Users\[user]>
```

### 23:42, Dell PowerShell (Administrator)

```text
[redacted]
PS C:\WINDOWS\system32>
```

### 23:42, Dell PowerShell

```text
PS C:\Users\[user]> nslookup ad.doubleclick.net
Server:  pi.hole
Address:  192.168.XXX.XXX

Name:    ad.doubleclick.net
Addresses:  ::
          0.0.0.0
```

### 23:43, Dell PowerShell

```text
PS C:\Users\[user]> Get-ChildItem $HOME\.ssh


    Directory: C:\Users\[user]\.ssh


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        12/30/2026   6:07 PM            464 id_ed25519
-a----        12/30/2026   6:07 PM            109 id_ed25519.pub
-a----        12/30/2026   5:30 PM           3360 known_hosts
-a----        12/30/2026   5:25 PM           2616 known_hosts.old


PS C:\Users\[user]>
```

### 23:51, Dell PowerShell

```text
PS C:\Users\[user]> ssh-keygen -t ed25519 -f "$HOME\.ssh\id_ed25519_pi3" -C "dell-to-harold-pi"
Generating public/private ed25519 key pair.
C:\Users\[user]\.ssh\id_ed25519_pi3 already exists.
Overwrite (y/n)? y
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in C:\Users\[user]\.ssh\id_ed25519_pi3
Your public key has been saved in C:\Users\[user]\.ssh\id_ed25519_pi3.pub
The key fingerprint is:
SHA256:[redacted] dell-to-harold-pi
The key's randomart image is:
+--[ED25519 256]--+
|           o .   |
|          +.E    |
|      . . oB o   |
|     . + o  +    |
|      o S .o.    |
|     o B + o..   |
|    + B +.o=.    |
|   o + = +B B.   |
|    . o .=+B+o   |
+----[SHA256]-----+
PS C:\Users\[user]>
```

### 23:53, Pi 3 (logged in with the key)

```text
Last login: Wed Dec 30 23:32:03 2026 from 192.168.XXX.XXX
harold-pi@Harold-pi:~ $
```

### 23:55, Pi 3 (pasted by mistake)

```text
harold-pi@Harold-pi:~ $  5 most recent entries containing “Accepted”. The Pi writes one for every successful login. It’s read-o
-bash: 5: command not found
harold-pi@Harold-pi:~ $
```

### 23:56, Pi 3

```text
[sudo] password for harold-pi:
Dec 30 23:53:36 Harold-pi sshd-session[1192]: Accepted publickey for harold-pi from 192.168.XXX.XXX port 62271 ssh2: ED25519 SHA256:[redacted]
Dec 30 23:52:45 Harold-pi sshd-session[1110]: Accepted password for harold-pi from 192.168.XXX.XXX port 62149 ssh2
Dec 30 23:40:09 Harold-pi sshd-session[1090]: Accepted password for harold-pi from 192.168.XXX.XXX port 60738 ssh2
Dec 30 23:37:23 Harold-pi sshd-session[1076]: Accepted password for harold-pi from 192.168.XXX.XXX port 42060 ssh2
Dec 30 23:32:03 Harold-pi sshd-session[987]: Accepted password for harold-pi from 192.168.XXX.XXX port 59818 ssh2
harold-pi@Harold-pi:~ $
```

### 23:57, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo grep -rniE '^(PasswordAuthentication|KbdInteractiveAuthentication|PermitRootLogin|Include)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
/etc/ssh/sshd_config:12:Include /etc/ssh/sshd_config.d/*.conf
/etc/ssh/sshd_config:64:KbdInteractiveAuthentication no
/etc/ssh/sshd_config.d/50-cloud-init.conf:1:PasswordAuthentication yes
harold-pi@Harold-pi:~ $
```

### 23:58, Pi 3

```text
harold-pi@Harold-pi:~ $ sudo systemd-run --on-active=20min --unit=ssh-rollback /bin/sh -c 'rm -f /etc/ssh/sshd_config.d/10-hardening.conf && systemctl reload ssh'
Running timer as unit: ssh-rollback.timer
Will run service as unit: ssh-rollback.service
harold-pi@Harold-pi:~ $
```

### 23:59, Pi 3

```text
harold-pi@Harold-pi:~ $ printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\nPermitRootLogin no\n' | sudo tee /etc/ssh/sshd_config.d/10-hardening.conf
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
harold-pi@Harold-pi:~ $
```

```text
harold-pi@Harold-pi:~ $ sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication)'
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
harold-pi@Harold-pi:~ $
```

### 00:00, 31 December, Pi 3 (pasted by mistake)

```text
harold-pi@Harold-pi:~ $ permitrootlogin no
-bash: permitrootlogin: command not found
harold-pi@Harold-pi:~ $ pubkeyauthentication yes
-bash: pubkeyauthentication: command not found
harold-pi@Harold-pi:~ $ passwordauthentication no
-bash: passwordauthentication: command not found
harold-pi@Harold-pi:~ $ kbdinteractiveauthentication no
-bash: kbdinteractiveauthentication: command not found
harold-pi@Harold-pi:~ $ harold-pi@Harold-pi:~ $
-bash: harold-pi@Harold-pi:~: command not found
harold-pi@Harold-pi:~ $
harold-pi@Harold-pi:~ $
```

### 00:02, Pi 3 (new login with the key)

```text
Last login: Wed Dec 30 23:53:37 2026 from 192.168.XXX.XXX
harold-pi@Harold-pi:~
```

### 00:04, Dell PowerShell

```text
PS C:\Users\[user]> ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password harold-pi@192.168.XXX.XXX
harold-pi@192.168.XXX.XXX: Permission denied (publickey).
PS C:\Users\[user]>
```
