# Session Notes: Parrot Pi + Deskflow (2026-12-23)

- **Date:** 2026-12-23 (times are US Eastern, ET)
- **Pi:** Raspberry Pi 4, Parrot OS (Debian 13 "trixie" base), hostname `parrot`, user `pi`, IP `192.168.0.XXX`
- **Dell (Deskflow server):** Windows, IP `192.168.0.XXX` (main Ethernet adapter)
- **Result:** Deskflow client on the Pi is connected to the Dell. Launcher added to autostart and the Desktop.

---

## Timeline

| Time (ET) | Event |
|---|---|
| ~04:24 | Started a health check of the SD card. `cat /etc/os-release` showed `hermes-pi` (Debian), the wrong card. Found the Parrot card. |
| (morning) | `apt update` failed: "Temporary failure resolving 'deb.parrot.sh'". |
| (morning) | Root cause found: the Pi has no RTC, so its clock was about a month behind (Nov 22). Strict DNS-over-TLS could not validate Cloudflare's certificate, and NTP could not resolve a time server without DNS. |
| (morning) | Clock set by hand. `timedatectl` then showed `System clock synchronized: yes`. DNS and `apt` worked. |
| (morning) | Full package upgrade finished. `deskflow` 1.22.0+dfsg-7 installed. |
| 13:25 | Dell `ipconfig`: Deskflow address is `192.168.0.XXX`. (`192.168.0.XXX` is the VirtualBox adapter, not used.) |
| 13:30 | Dell's Deskflow accepted new client `parrot`. |
| 13:33 | Asked for autostart + Desktop icon. |
| 13:35 | Found launcher: `/usr/share/applications/org.deskflow.deskflow.desktop`. |
| 13:37 | Launcher copied to `~/.config/autostart/` (confirmed with `ls`). |
| 13:39 | Desktop icon opened a second copy. Dell refused it: "server already has a connected client with name 'parrot'". |
| 13:41 | MATE "Execute file" prompt shown for the new Desktop launcher. Chose Execute. |
| 13:42 | Confirmed working. |

---

## Commands used (in order)

### 1. Identify the card

**Pi (terminal):**

```bash
cat /etc/os-release
```

Showed `hermes-pi` / Debian 13 (not Parrot). Switched to the Parrot card.

### 2. Diagnose the DNS failure

**Pi (terminal):**

```bash
sudo apt update
nmcli device status
ip -br addr
ip route
ping -c 4 1.1.1.1
cat /etc/resolv.conf
ping deb.parrot.sh
systemctl is-active systemd-resolved
resolvectl status
timedatectl
```

- `ping 1.1.1.1` worked, but `ping deb.parrot.sh` failed, so it was a DNS problem, not a network problem.
- `resolvectl status` showed strict DNS-over-TLS to Cloudflare (your Lab 3 setup).
- `timedatectl` showed the clock on Nov 22 and not synchronized.
- A `journalctl` look at the `systemd-resolved` log also confirmed it. (Exact flags not recorded.)

### 3. Changes that were tried and reverted

**Pi (terminal):**

```bash
sudo nmcli general reload dns-rc
sudo nmcli connection modify "NoService" ipv4.dns "1.1.1.1 8.8.8.8" ipv4.ignore-auto-dns yes
nmcli connection up NoService
```

This did not help and differed from the Lab 3 setup, so it was **reverted**:

**Pi (terminal):**

```bash
sudo nmcli connection modify NoService ipv4.dns ""
sudo nmcli connection up NoService
```

Lab 3 DNS settings are back to exactly how they were.

### 4. The fix: set the clock

**Pi (terminal):**

```bash
sudo date -s "2026-12-23 05:45:00"
timedatectl
```

- Result: `System clock synchronized: yes`, `ping deb.parrot.sh` worked.
- First attempt left a `>` prompt because the closing quote was missing. Fix was Ctrl+C and rerun.
- This change lasts until reboot. NTP keeps it correct once the clock is close.

### 5. Update and install Deskflow

**Pi (terminal):**

```bash
sudo apt update
apt list --upgradeable
apt-cache policy deskflow
sudo apt install deskflow
dpkg -s deskflow | grep Version
```

- A full package upgrade was also run (exact upgrade command not recorded).
- Deskflow version installed: `1.22.0+dfsg-7`.
- The `parrot.list.old` notice from `apt` is harmless.

### 6. Find the Dell's address

**Dell (Windows PowerShell):**

```powershell
ipconfig
```

Used the main Ethernet adapter: `192.168.0.XXX`.

### 7. Reachability test (optional check)

**Pi (terminal):**

```bash
timeout 3 bash -c '</dev/tcp/192.168.0.XXX/24800' && echo open || echo closed
```

Deskflow's port is TCP 24800. (Its result was not reported, but the client connected.)

### 8. Connect the client

**Pi (terminal):**

```bash
deskflow
```

- Chose client mode, server `192.168.0.XXX`.
- On the Dell, accepted the "New client connecting" box. The Dell then said client `parrot` was accepted and needed adding to the layout.
- Added `parrot` in the Dell's Configure Server layout (to the left of the Dell).

### 9. Autostart and Desktop icon

**Pi (terminal):**

```bash
dpkg -L deskflow | grep -E "\.desktop|/bin/"
cat /usr/share/applications/org.deskflow.deskflow.desktop
mkdir -p ~/.config/autostart
cp /usr/share/applications/org.deskflow.deskflow.desktop ~/.config/autostart/
cp /usr/share/applications/org.deskflow.deskflow.desktop ~/Desktop/
chmod +x ~/Desktop/org.deskflow.deskflow.desktop
ls -l ~/.config/autostart/ ~/Desktop/
```

- Launcher's `Exec=` line is `deskflow`.
- Same mechanism as your existing `display-fix.desktop`.
- The first run skipped the Desktop `cp`, so `chmod` failed with "No such file". Re-running `cp` then `chmod` fixed it.

### 10. Fix the duplicate-client error

**Pi (terminal):**

```bash
pgrep -a deskflow
pkill deskflow
pgrep -a deskflow
```

Stopped all Deskflow copies, then started one from the Desktop icon (clicked **Execute** on MATE's prompt).

### 11. After a reboot (still to do)

**Pi (terminal):**

```bash
date
```

---

## What was NOT changed (your Lab 3 setup is intact)

- `/etc/systemd/resolved.conf.d/dns-over-tls.conf` (strict DNS-over-TLS to Cloudflare)
- `resolved.conf`
- UFW (deny incoming, allow outgoing). Not needed: Deskflow client only makes an outgoing connection.
- NetworkManager connection `NoService` (restored to its Lab 3 state).

---

## Lessons

- With no RTC and strict DoT, a long-powered-off Pi can't fix its own clock: NTP needs DNS, and DNS needs a correct clock.
- Running Deskflow twice with the same name makes the Dell refuse the second one. Check the taskbar before clicking the icon.
- Autostart runs after desktop login, not at power-on. The Dell can't control the Pi at the login screen unless auto-login is enabled (not changed).
- Dell hotkeys (from earlier notes): Ctrl+Alt+1 = Dell, Ctrl+Alt+2 = Pi 4.

---

## Open items

- [ ] Reboot the Pi, log in, confirm Deskflow starts by itself and reconnects. Check `date`.
- [ ] Optional: permanent clock fix (explain first; needs your OK because it changes settings).
- [ ] Optional: auto-login for control before login (needs your OK).
- [ ] Dell DHCP reservation for `192.168.0.XXX`, so the address doesn't change.
- [ ] Confirm which card is which: `dpkg -l | grep parrot-tools-full` and `lsblk`.
- [ ] SD card health check outputs (commands were given earlier, no output reported).
- [ ] Earlier labs still open: Metasploitable VM + host-only ping, Kali Pi Wi-Fi reconnect after monitor mode, Wireshark handshake rows, Kali TV 4K at 30 Hz, iPhone hotspot visibility.
