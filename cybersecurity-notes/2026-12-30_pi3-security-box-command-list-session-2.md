# Pi 3 Security Box Lab: Command List, Session 2

**Date:** 30 to 31 December 2026, times in ET
Goes with the Session 2 lab note. No passwords or passphrases appear in any command.

## Dell: PowerShell

### Copy the backup to the Dell (23:37 and 23:40)

```powershell
scp harold-pi@192.168.XXX.XXX:pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip .
```

- **Does:** copies the backup from the Pi to the current folder over SSH.
- **Result:** first run was in the Pi window, so the file was copied onto itself. Second run reached the Dell.

### Test ad blocking (23:42)

```powershell
nslookup ad.doubleclick.net
```

- **Does:** looks up a known ad domain with the Dell's default DNS.
- **Result:** pi.hole answered and blocked it.

### List SSH keys (23:43)

```powershell
Get-ChildItem $HOME\.ssh
```

- **Does:** lists file names in the SSH folder. Read-only.
- **Result:** found an existing id_ed25519 key, left unchanged.

### Make a key for the Pi 3 (23:51)

```powershell
ssh-keygen -t ed25519 -f "$HOME\.ssh\id_ed25519_pi3" -C "dell-to-harold-pi"
```

- **Does:** makes a private and public key pair with a passphrase.
- **Result:** created. Replaced an unused key of the same name.

### Add the public key to the Pi (23:52)

```powershell
Get-Content "$HOME\.ssh\id_ed25519_pi3.pub" | ssh harold-pi@192.168.XXX.XXX "umask 077; mkdir -p ~/.ssh && tr -d '\r' >> ~/.ssh/authorized_keys"
```

- **Does:** adds the public key to the list of keys allowed to log in.
- **Result:** done.

### Log in with the key (23:53 and 00:02)

```powershell
ssh -i "$HOME\.ssh\id_ed25519_pi3" harold-pi@192.168.XXX.XXX
```

- **Does:** logs in with the Pi 3 key.
- **Result:** worked before and after passwords were turned off. **This is now the normal way to log in.**

### Test that passwords are refused (00:04)

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password harold-pi@192.168.XXX.XXX
```

- **Does:** tries to log in without any key.
- **Result:** Permission denied (publickey), which is the pass.

## Dell: PowerShell (Administrator)

### Point the Dell at Pi-hole (23:42)

```powershell
Set-DnsClientServerAddress -InterfaceIndex 4,6 -ServerAddresses 192.168.XXX.XXX
```

- **Does:** makes Ethernet and Wi-Fi use Pi-hole.
- **Result:** no errors.

### Undo it before turning the Pi off (23:15, 29 December)

```powershell
Set-DnsClientServerAddress -InterfaceIndex 4,6 -ResetServerAddresses
```

- **Does:** goes back to the router's DNS.
- **Result:** no errors.

## Pi 3

### Turn the Pi off (29 December)

```bash
sudo poweroff
```

- **Does:** shuts the Pi down safely.
- **Result:** not recognized when typed in Windows PowerShell. The run on the Pi is not in the pasted output.

### Check Pi-hole (23:33)

```bash
pihole status
```

- **Does:** shows whether DNS and blocking are running. Read-only.
- **Result:** listening on port 53. Needs sudo to read its settings without warnings.

### Back up Pi-hole (23:34)

```bash
sudo pihole-FTL --teleporter
```

- **Does:** creates a backup file in the current folder.
- **Result:** file created, 24,497 bytes.

### Make the backup private (23:36)

```bash
sudo chown harold-pi: pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip && chmod 600 pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip && ls -l *.zip
```

- **Does:** makes harold-pi the owner, removes access for others, and shows the result.
- **Result:** -rw-------

### Test the backup (23:39)

```bash
unzip -t pi-hole_Harold-pi_teleporter_2026-12-30_23-34-16_EST.zip
```

- **Does:** checks the archive for damage. Changes nothing.
- **Result:** no errors detected.

### See how logins were made (23:56)

```bash
sudo journalctl -u ssh -g Accepted -n 5 --no-pager
```

- **Does:** shows the 5 latest successful SSH logins, newest first. Read-only.
- **Result:** one publickey login, four password logins.

### Find the password login setting (23:57)

```bash
sudo grep -rniE '^(PasswordAuthentication|KbdInteractiveAuthentication|PermitRootLogin|Include)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

- **Does:** searches the SSH settings files. Read-only.
- **Result:** 50-cloud-init.conf had PasswordAuthentication yes.

### Set the undo timer (23:58)

```bash
sudo systemd-run --on-active=20min --unit=ssh-rollback /bin/sh -c 'rm -f /etc/ssh/sshd_config.d/10-hardening.conf && systemctl reload ssh'
```

- **Does:** undoes the SSH change after 20 minutes unless cancelled.
- **Result:** timer started, due at about 00:18.

### Write the new SSH settings (23:59)

```bash
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\nPermitRootLogin no\n' | sudo tee /etc/ssh/sshd_config.d/10-hardening.conf
```

- **Does:** creates a settings file that turns off password, keyboard-interactive and root login.
- **Result:** three lines written.

### Check the settings before applying (23:59)

```bash
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication)'
```

- **Does:** checks for mistakes and prints the final values. Read-only.
- **Result:** passwords no, keyboard-interactive no, root no, public key yes.

### Apply the settings (00:00)

```bash
sudo systemctl reload ssh
```

- **Does:** makes SSH read its settings again without dropping connections.
- **Result:** done.

### Cancel the undo timer (due before 00:18)

```bash
sudo systemctl stop ssh-rollback.timer
```

- **Does:** stops the countdown so the change stays.
- **Result:** not confirmed when this list was written.
