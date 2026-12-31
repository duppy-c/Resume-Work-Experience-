# Command List: Mac Mini Home File Server, Session 2

**Date:** Wednesday, December 30, 2026 (America/New_York)

Commands are in the order they were run. "Server, over SSH" means a PowerShell window on the Dell that is logged in to the Mac mini.

## 1. By 17:17

**Where:** Mac mini, installer shell (opened with F2)

```bash
reboot
```

- **What it does:** Restarts the Mac mini into the new system.
- **Result:** Worked. First start photographed at 17:17

## 2. 17:24

**Where:** Dell, PowerShell

```powershell
Test-NetConnection 192.168.XXX.XXX -Port 22
```

- **What it does:** Checks whether the server's SSH port answers.
- **Result:** TcpTestSucceeded: True

## 3. 17:26

**Where:** Dell, PowerShell

```powershell
ssh USERNAME@192.168.XXX.XXX
```

- **What it does:** First connection. USERNAME was a placeholder.
- **Result:** Fingerprint verified. Wrong user name

## 4. 17:30

**Where:** Dell, PowerShell

```powershell
ssh another_duppy@192.168.XXX.XXX
```

- **What it does:** Logs in to the server.
- **Result:** Worked. Used again for later logins

## 5. 17:32 to 17:40

**Where:** Server, over SSH

```bash
sudo apt update && sudo apt upgrade
```

- **What it does:** Gets the list of updates and installs them.
- **Result:** 60 updates installed, no errors in the output sent

## 6. Between 17:40 and 17:44

**Where:** Server, over SSH

```bash
sudo reboot
```

- **What it does:** Restarts the server.
- **Result:** Came back by itself, same address

## 7. 17:47

**Where:** Dell, PowerShell

```powershell
Get-ChildItem "$HOME\.ssh"
```

- **What it does:** Looks for SSH keys already on the Dell.
- **Result:** None, so nothing to overwrite

## 8. 17:49

**Where:** Dell, PowerShell

```powershell
ssh-keygen -t ed25519
```

- **What it does:** Makes a key pair for logging in.
- **Result:** Worked on the second try. Replaced later

## 9. 17:50

**Where:** Dell, PowerShell

```powershell
type "$HOME\.ssh\id_ed25519.pub" | ssh another_duppy@192.168.XXX.XXX "umask 077; mkdir -p ~/.ssh; tr -d '\r' >> ~/.ssh/authorized_keys"
```

- **What it does:** Adds the public key to the server.
- **Result:** Worked

## 10. 17:59

**Where:** Dell, PowerShell

```powershell
ssh-keygen -p -f "$HOME\.ssh\id_ed25519"
```

- **What it does:** Changes a key's passphrase.
- **Result:** Failed twice: old passphrase unknown

## 11. 18:03 and 18:10

**Where:** Dell, PowerShell

```powershell
ssh -o PasswordAuthentication=no another_duppy@192.168.XXX.XXX
```

- **What it does:** Logs in with the key only.
- **Result:** 18:03 denied. 18:10 worked with the new key

## 12. 18:05 to 18:07

**Where:** Dell, PowerShell

```powershell
ssh-keygen -t ed25519
```

- **What it does:** Makes a replacement key pair.
- **Result:** Worked

## 13. 18:09

**Where:** Dell, PowerShell

```powershell
type "$HOME\.ssh\id_ed25519.pub" | ssh another_duppy@192.168.XXX.XXX "tr -d '\r' > ~/.ssh/authorized_keys; cat ~/.ssh/authorized_keys"
```

- **What it does:** Replaces the old key on the server and shows the result.
- **Result:** One key on the server, the new one

## 14. 18:11

**Where:** Server, over SSH

```bash
sudo grep -ri passwordauth /etc/ssh/
```

- **What it does:** Finds the setting that allows passwords.
- **Result:** Turned on in 50-cloud-init.conf

## 15. 18:13

**Where:** Server, over SSH

```bash
sudo systemd-run --unit=ssh-undo --on-active=20min sh -c 'rm -f /etc/ssh/sshd_config.d/10-no-passwords.conf; systemctl restart ssh'
```

- **What it does:** Sets a 20 minute undo timer for the SSH change.
- **Result:** Timer running

## 16. 18:14

**Where:** Server, over SSH

```bash
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/10-no-passwords.conf
```

- **What it does:** Writes the settings that turn passwords off.
- **Result:** File written

## 17. 18:15

**Where:** Server, over SSH

```bash
sudo sshd -t && sudo sshd -T | grep -Ei 'passwordauth|kbdinter|pubkeyauth'
```

- **What it does:** Checks for mistakes and shows the settings SSH will use.
- **Result:** No errors. Passwords off, keys on

## 18. 18:16

**Where:** Server, over SSH

```bash
sudo systemctl restart ssh; sleep 2; systemctl is-active ssh
```

- **What it does:** Restarts SSH and checks it.
- **Result:** active

## 19. 18:18

**Where:** Dell, PowerShell

```powershell
ssh -o PubkeyAuthentication=no another_duppy@192.168.XXX.XXX
```

- **What it does:** Tries to log in without the key.
- **Result:** Refused, as wanted

## 20. 18:30

**Where:** Server, over SSH

```bash
sudo systemctl stop ssh-undo.timer; systemctl list-timers --all | grep ssh-undo; ls /etc/ssh/sshd_config.d/
```

- **What it does:** Cancels the undo timer and checks the settings file is there.
- **Result:** Timer gone, both files there

## 21. 18:31

**Where:** Server, over SSH

```bash
sudo ufw status verbose
```

- **What it does:** Shows the firewall status.
- **Result:** inactive

## 22. 18:32

**Where:** Server, over SSH

```bash
sudo systemd-run --unit=ufw-undo --on-active=20min /usr/sbin/ufw disable
```

- **What it does:** Sets a 20 minute undo timer for the firewall.
- **Result:** Timer running

## 23. 18:33

**Where:** Server, over SSH

```bash
sudo ufw allow proto tcp from 192.168.XXX.XXX/24 to any port 22
```

- **What it does:** Allows SSH from the home network.
- **Result:** Rules updated

## 24. 18:34

**Where:** Server, over SSH

```bash
sudo ufw show added
```

- **What it does:** Shows saved rules before turning the firewall on.
- **Result:** Rule correct

## 25. 18:34

**Where:** Server, over SSH

```bash
sudo ufw enable
```

- **What it does:** Turns the firewall on, now and at every start.
- **Result:** Active

## 26. 18:36

**Where:** Server, over SSH

```bash
ssh another_duppy@192.168.XXX.XXX
```

- **What it does:** Meant for the Dell. The server tried to log in to itself.
- **Result:** Canceled at 18:43. Harmless

## 27. 18:38

**Where:** Dell, PowerShell

```powershell
ssh another_duppy@192.168.XXX.XXX
```

- **What it does:** Tests a new login through the firewall.
- **Result:** Worked

## 28. 18:39

**Where:** Server, over SSH

```bash
sudo systemctl stop ufw-undo.timer; systemctl list-timers --all | grep ufw-undo; sudo ufw status verbose
```

- **What it does:** Cancels the undo timer and shows the firewall.
- **Result:** Timer gone, firewall active

## 29. 18:41

**Where:** Server, over SSH

```bash
timeout 10m python3 -m http.server 8080 -d "$(mktemp -d)"
```

- **What it does:** Runs a temporary web server with an empty folder, as a test target.
- **Result:** Running. Stopped with Ctrl + C

## 30. 18:44

**Where:** Dell, PowerShell

```powershell
Test-NetConnection 192.168.XXX.XXX -Port 8080
```

- **What it does:** Tries to reach the test target.
- **Result:** Blocked, as wanted

## 31. 18:48

**Where:** Server, over SSH

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL,MOUNTPOINTS
```

- **What it does:** Lists the drives the server sees.
- **Result:** Seagate found as sdb

## 32. 18:49

**Where:** Server, over SSH

```bash
sudo mkdir -p /mnt/seagate && sudo mount -t hfsplus -o ro /dev/sdb2 /mnt/seagate && ls -l /mnt/seagate
```

- **What it does:** Opens the Seagate read-only and lists it.
- **Result:** Files and backup folder visible

## 33. 18:56

**Where:** Server, over SSH

```bash
sudo apt install samba
```

- **What it does:** Installs Windows-style file sharing.
- **Result:** Installed, no errors

## 34. 18:58

**Where:** Server, over SSH

```bash
sudo cp -p /etc/samba/smb.conf /etc/samba/smb.conf.original && ls -l /etc/samba/
```

- **What it does:** Backs up Samba's settings.
- **Result:** Both files 9164 bytes

## 35. 18:59

**Where:** Server, over SSH

```bash
printf '\n[seagate]\n   path = /mnt/seagate\n   valid users = another_duppy\n   force user = root\n   read only = yes\n   guest ok = no\n' | sudo tee -a /etc/samba/smb.conf
```

- **What it does:** Adds the Seagate as a read-only share.
- **Result:** Section added

## 36. 19:00

**Where:** Server, over SSH

```bash
testparm -s
```

- **What it does:** Checks Samba's settings.
- **Result:** Share read back correctly

## 37. 19:07 and 19:08

**Where:** Server, over SSH

```bash
sudo smbpasswd -a another_duppy
```

- **What it does:** Sets the shared folder password.
- **Result:** First try mismatched. Second worked

## 38. 19:09

**Where:** Server, over SSH

```bash
sudo systemctl restart smbd; sleep 2; systemctl is-active smbd
```

- **What it does:** Restarts Samba and checks it.
- **Result:** active

## 39. 19:10

**Where:** Server, over SSH

```bash
sudo ufw allow proto tcp from 192.168.XXX.XXX/24 to any port 445 && sudo ufw status
```

- **What it does:** Allows file sharing from the home network.
- **Result:** Ports 22 and 445 only

## 40. 19:18

**Where:** Dell, Run box (Windows key + R)

```text
\\192.168.XXX.XXX\seagate
```

- **What it does:** Opens the shared folder in File Explorer.
- **Result:** Opened after signing in

## 41. 19:28

**Where:** Dell, PowerShell

```powershell
New-Item -ItemType File -Path "\\192.168.XXX.XXX\seagate\write-test.txt"
```

- **What it does:** Tries to add a file to the Seagate.
- **Result:** Denied, as wanted

## 42. 19:30

**Where:** Server, over SSH

```bash
sudo cp -p /etc/fstab /etc/fstab.original && cat /etc/fstab && sudo blkid /dev/sdb2
```

- **What it does:** Backs up the startup drive list and shows the Seagate's ID.
- **Result:** Worked

## 43. 19:31

**Where:** Server, over SSH

```bash
echo 'UUID=1ff27802-000b-3538-9c5c-cce5fadb83a1 /mnt/seagate hfsplus ro,nofail 0 0' | sudo tee -a /etc/fstab
```

- **What it does:** Adds the Seagate to the startup drive list.
- **Result:** Line added

## 44. 19:31

**Where:** Server, over SSH

```bash
sudo systemctl daemon-reload && sudo findmnt --verify
```

- **What it does:** Rereads the list and checks it.
- **Result:** 0 errors, 1 harmless warning

## 45. After 19:31, back by 19:38

**Where:** Server, over SSH

```bash
sudo reboot
```

- **What it does:** Restart test 1.
- **Result:** Server came back. Seagate did not

## 46. 19:39

**Where:** Server, over SSH

```bash
uptime; systemctl is-active ssh smbd; findmnt /mnt/seagate; sudo ufw status
```

- **What it does:** Checks everything after the restart.
- **Result:** All good except the Seagate

## 47. 19:44

**Where:** Server, over SSH

```bash
lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS; sudo journalctl -b --no-pager | grep -iE 'seagate|hfsplus|1ff27802|usb.*(disconnect|error|reset)'
```

- **What it does:** Lists drives and searches the startup log.
- **Result:** Seagate missing. Server timed out waiting for it

## 48. 19:46

**Where:** Server, over SSH

```bash
lsusb
```

- **What it does:** Lists everything connected by USB.
- **Result:** No Seagate

## 49. 19:49

**Where:** Server, over SSH

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
```

- **What it does:** Lists drives after replugging the Seagate.
- **Result:** Seagate back

## 50. 19:50

**Where:** Server, over SSH

```bash
sudo mount /mnt/seagate && findmnt /mnt/seagate
```

- **What it does:** Opens the Seagate using the startup list.
- **Result:** Opened read-only

## 51. Between 19:50 and 19:52

**Where:** Server, over SSH

```bash
sudo reboot
```

- **What it does:** Restart test 2, on a different USB port.
- **Result:** Server came back. Seagate did not

## 52. 19:52

**Where:** Server, over SSH

```bash
uptime; lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS; findmnt /mnt/seagate
```

- **What it does:** Checks for the Seagate after the restart.
- **Result:** Missing again

## Given but not run

```bash
df -h / /mnt/seagate
```

- **What it does:** compares used and free space on both drives.
- **Result:** skipped by choice at 18:52.

```bash
sudo journalctl -k -b --no-pager | grep -iE 'usb [12]-|xhci|over-current|enumerate' | grep -v SerialNumber
```

- **What it does:** shows the USB messages from the last startup.
- **Result:** saved for next session. Run it before unplugging the Seagate.

## Keys used (not commands)

| Keys | Where | What they do | Result |
|---|---|---|---|
| Hold Alt at power on | Mac mini | Opens the startup drive menu | Worked |
| F2 | Mac mini, installer | Opens a shell | Worked. Used to restart |
| Ctrl + C | Server, over SSH | Stops the running program | Stopped the test target |

## Undo commands, if ever needed

Not run. These use the backups made this session.

```bash
sudo cp -p /etc/samba/smb.conf.original /etc/samba/smb.conf
```

- **What it does:** puts Samba's original settings back. Restart smbd afterward.

```bash
sudo cp -p /etc/fstab.original /etc/fstab
```

- **What it does:** removes the Seagate from the startup drive list.
