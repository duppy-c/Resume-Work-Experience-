# Pi 3 Security Box Lab: Command List, Session 1

**Date:** 29 December 2026, times in ET
Goes with the Session 1 lab note. No passwords appear in any command.

## Dell: PowerShell

### Check the Imager version (before 21:49)

```powershell
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*','HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*','HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue | Where-Object DisplayName -like '*Imager*' | Format-List DisplayName, DisplayVersion, Publisher, InstallDate
```

- **Does:** finds Raspberry Pi Imager in the installed programs lists. Read-only.
- **Result:** version 2.0.12, as reported in my session summary.

### Connect to the Pi 3 (21:58, 22:00, 22:31)

```powershell
ssh [email redacted]
```

- **Does:** opens a remote login to the Pi.
- **Result:** fingerprint matched and login worked. No warning on the later login.

### Test blocking through Pi-hole (22:46)

```powershell
nslookup ad.doubleclick.net 192.168.0.XXX
```

- **Does:** asks Pi-hole for a known ad domain.
- **Result:** blocked, returned :: and 0.0.0.0.

### Test a normal site through Pi-hole (22:47)

```powershell
nslookup raspberrypi.com 192.168.0.XXX
```

- **Does:** asks Pi-hole for a site that isn't on the blocklist.
- **Result:** real addresses returned.

### Record the Dell's DNS settings (22:50)

```powershell
Get-DnsClientServerAddress
```

- **Does:** lists the DNS servers on each connection. Read-only.
- **Result:** Ethernet (4) and Wi-Fi (6) both used 192.168.0.XXX.

### Test the Dell's default DNS (22:59)

```powershell
nslookup ad.doubleclick.net
```

- **Does:** the same ad test without naming a server.
- **Result:** pi.hole answered and blocked it.

## Dell: PowerShell (Administrator)

### Point the Dell at Pi-hole (22:51 and 22:53)

```powershell
Set-DnsClientServerAddress -InterfaceIndex 4,6 -ServerAddresses 192.168.0.XXX
```

- **Does:** makes Ethernet and Wi-Fi use Pi-hole for DNS.
- **Result:** PermissionDenied in a normal window at 22:51. Worked as administrator at 22:53.

### Undo it (22:52)

```powershell
Set-DnsClientServerAddress -InterfaceIndex 4,6 -ResetServerAddresses
```

- **Does:** goes back to the DNS server the router hands out.
- **Result:** ran with no errors, then replaced by the command above.

## iPhone: iSH

### Install the SSH client (22:02)

```sh
apk add openssh-client
```

- **Does:** adds the SSH program to iSH.
- **Result:** OK, 35 MiB in 37 packages. Probably already installed.

### Connect to the Pi 3 (22:03)

```sh
ssh [email redacted]
```

- **Does:** opens a second login to the Pi.
- **Result:** fingerprint matched, login worked.

## Pi 3

### Show the host key fingerprint (21:56, Pi console)

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

- **Does:** prints the Pi's SSH identity so it can be compared. Read-only.
- **Result:** matched the Dell and iPhone.

### Show network connections (22:04, from iPhone)

```bash
ip -br -4 addr
```

- **Does:** lists connections and their IPv4 addresses. Read-only.
- **Result:** eth0 up at 192.168.0.XXX. No Wi-Fi address.

### Show the router address (22:05, from iPhone)

```bash
ip route show default
```

- **Does:** shows where outside traffic goes. Read-only.
- **Result:** 192.168.0.XXX.

### Refresh package lists (22:25, from Dell)

```bash
sudo apt update
```

- **Does:** updates the list of available software. Installs nothing.
- **Result:** no errors, 2 upgrades available.

### Install upgrades (22:25 to 22:29, from Dell)

```bash
sudo apt full-upgrade
```

- **Does:** installs waiting updates.
- **Result:** libtalloc2 and libwbclient0 upgraded, 0 removed.

### Restart the Pi (between 22:29 and 22:31, from Dell)

```bash
sudo reboot
```

- **Does:** shuts down services in order and restarts.
- **Result:** reconnected at the same address. The command itself was not in the pasted output, so confirm it was run.

### List listening ports (22:33, from Dell)

```bash
sudo ss -tulpn
```

- **Does:** shows open ports and the program behind each. Read-only.
- **Result:** only sshd (22) and avahi-daemon. No conflicts.

### Download the Pi-hole installer (22:33, from Dell)

```bash
wget -O basic-install.sh https://install.pi-hole.net
```

- **Does:** saves the installer without running it.
- **Result:** 109,855 bytes saved.

### Check the installer (22:36, from Dell)

```bash
sha256sum basic-install.sh
```

- **Does:** prints the file's checksum. Read-only.
- **Result:** matched a separately downloaded copy.

### Install Pi-hole (22:40 and 22:42, from Dell)

```bash
sudo bash basic-install.sh
```

- **Does:** installs Pi-hole and what it needs.
- **Result:** first run closed at the Static IP screen. Second run completed.

### Change the Pi-hole password (22:45, from Dell)

```bash
sudo pihole setpassword
```

- **Does:** asks for a new web admin password without showing it.
- **Result:** new password set.

## Entered by mistake

At 22:08 the router's web address was typed into the Pi's shell. It returned "No such file or directory" and changed nothing.
