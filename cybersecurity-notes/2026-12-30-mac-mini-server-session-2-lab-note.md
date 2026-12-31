# Lab Note: Mac Mini Home File Server, Session 2 (Linux Install, Security and File Sharing)

**Date:** Wednesday, December 30, 2026
**Timezone:** America/New_York (Eastern)
**Status:** The server is installed, secured and shared with the Dell. **One open problem:** the Seagate drops off every time the Mac mini restarts. As of 19:53 it is dropped off, so the shared folder looks empty. No sign of file damage.

## Session Time

| Block | Start | End | Duration |
|---|---|---|---|
| 1 | 15:07 | 19:53 | 4 h 46 min |

- **Elapsed:** 4 h 46 min
- **Active:** 4 h 46 min. No breaks were declared, so none are subtracted. This includes waiting on the installer, updates and restarts.

## Goal

Finish turning the old Mac mini into a Linux file server: get the installer to start, install Ubuntu, lock the server down, and open the Seagate's files from the Dell.

## Setup

| Item | Details |
|---|---|
| Server | Late 2014 Mac mini, named yougotserved, user another_duppy |
| System | Ubuntu Server 26.04.1 LTS, kernel 7.0.0-56, on the internal 234 GB Apple SSD |
| Address | 192.168.XXX.XXX, given out by the router (not reserved yet) |
| Storage | Seagate Backup Plus, 4 TB, Mac format (hfsplus), opened read-only at /mnt/seagate |
| Dell | Windows 10, 192.168.XXX.XXX, uses PowerShell and File Explorer |
| File sharing | Samba 4.23.6, share name seagate |
| Clock | Server still runs on UTC, 5 hours ahead of Eastern |

**Decisions**

- Do not copy the Seagate to the Mac mini's own drive. A second external drive will be the backup, and there are other plans for the internal drive.
- Keep the Seagate read-only and unformatted until its files exist on a second drive.

## Timeline

| Time | Event |
|---|---|
| 15:07 | Session opened |
| 15:25 | Mac mini starts normally with no drives plugged in |
| 15:29 | Startup menu works, so the flash drive becomes the main suspect |
| 15:33 | Installer froze on a black screen, Caps Lock light dead |
| 16:08 | Flash drive rewritten in DD Image mode |
| 16:27 | Installer starts. Problem 7 fixed |
| 16:33 | Storage checked: internal drive only, Seagate not connected |
| 16:49 | Ubuntu installed. macOS is gone |
| 17:17 | First start of the new server |
| 17:26 | Server's SSH fingerprint verified against its own screen |
| 17:30 | First SSH login from the Dell |
| 17:40 | 60 updates installed |
| 17:44 | Restarted by itself. Found that SSH accepts a password |
| 17:54 | Key passphrase was exposed in the chat |
| 18:09 | New key pair made, old key removed from the server |
| 18:10 | Key login works |
| 18:16 | Password login turned off, with a 20 minute rollback timer |
| 18:18 | Proved password login is refused |
| 18:30 | Rollback timer canceled. Change is permanent |
| 18:31 | Found that no firewall was running |
| 18:34 | Firewall turned on, with a 20 minute rollback timer |
| 18:39 | Rollback timer canceled |
| 18:44 | Proved the firewall blocks an unapproved port |
| 18:48 | Seagate plugged into the server and detected |
| 18:49 | Seagate opened read-only, files and backup folder visible |
| 18:56 | Samba installed |
| 19:10 | Firewall opened for file sharing, home network only |
| 19:18 | **Seagate files open on the Dell** |
| 19:28 | Proved the Dell cannot change the Seagate |
| 19:31 | Seagate added to the startup drive list |
| 19:39 | Restart test 1: everything came back except the Seagate |
| 19:49 | Seagate returned after replugging it into a different port |
| 19:52 | Restart test 2: Seagate missing again |
| 19:53 | Session ended |

## Problem Log

Numbers continue from session 1.

| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 7 | Mac mini will not start from the flash drive | 03:16 (session 1) | 16:27 | 13 h 11 min, including the overnight gap | The flash drive copy was bad or unsuited to this Mac. Rewriting it in DD Image mode fixed it. The exact reason was not proven |
| 8 | Black screen, clicking and flashing light on a normal start | 03:16 (session 1) | Not reported again | Not known | **Not known.** The video switch box by the monitor is a possible cause, not tested |
| 9 | Rufus seemed stuck loading | 15:44 | 15:44 | Under 5 min | Windows was waiting for Yes on its permission box |
| 10 | Could not reach the installer's Close and Reboot buttons | 16:50 | 17:17 | 27 min | Most likely the monitor cuts off the picture's edges. Restarted from the installer's shell |
| 11 | SSH tried to log in as USERNAME | 17:26 | 17:30 | 4 min | Placeholder typed as is |
| 12 | Key passphrase unknown and exposed | 17:54 | 18:10 | 16 min | A copied command was pasted as the passphrase, then shared in the chat |
| 13 | Permission denied when logging in with the key | 18:03 | 18:10 | 7 min | Most likely the server still held an older key. Replacing it fixed the login |
| 14 | Firewall login test ran on the server instead of the Dell | 18:36 | 18:38 | 2 min | Unclear window instructions from Claude. Now labeled SERVER window and DELL window |
| 15 | Shared folder password mismatch | 19:07 | 19:08 | 1 min | Typing slip |
| 16 | "Access is denied" when opening the share | 19:13 | 19:18 | 5 min | Not confirmed. Most likely Windows tried its own account first |
| 17 | **Seagate missing after a restart** | 19:39 | **Open** | Open | **Not proven.** See below |

**About problem 17.** It happened on both restarts, on two different USB ports. The cable was not touched before the first one. The drive's light was on, but it was not on the server's USB list at all. Unplugging it and plugging it back in brought it back. The startup setting is fine, because the drive opened with it at 19:50. The leading idea is that a restart does not cut the drive's power, so it never reconnects. Other people have reported the same behavior on Linux.

## Security Findings / Hardening Done

| # | Finding | Proof | Fix | Re-test | Status |
|---|---|---|---|---|---|
| 1 | Mac mini ran OS X Yosemite, long out of support | About This Mac (session 1) | Ubuntu Server 26.04.1 LTS with all updates | 0 updates waiting at 17:44 | **Fixed** |
| 2 | Key passphrase was weak and exposed | It was a copied command, shared in the chat | New key pair, new passphrase, old key removed | Key login worked at 18:10 with one key on the server | **Fixed** |
| 3 | SSH accepted a password | Logged in with only a password at 17:44 | New settings file that turns passwords off | 18:18 refused without the key. 18:19 key login worked | **Fixed** |
| 4 | No firewall running | Status: inactive at 18:31 | UFW on. Blocks everything incoming except approved ports | 18:38 SSH worked. 18:44 port 8080 blocked while something was listening on it | **Fixed** |
| 5 | Dell runs Windows 10, past regular support | User report (session 1) | Check Extended Security Updates enrollment | Not done | **Open** |

In the appendix, "finding #1" is number 3 here (SSH passwords), and "finding #2" is number 4 (firewall).

**Good practices used**

| Practice | What was done | Result |
|---|---|---|
| Verify the host key | Compared the fingerprint with the one on the server's own screen | Match |
| Timed rollback | 20 minute undo timers for the SSH and firewall changes | Neither was needed. Both canceled after testing |
| Back up settings first | Copied the Samba and startup drive files before editing | Originals saved |
| Check before restarting | Ran the built-in checkers for SSH, Samba and the drive list | No errors |
| Least access | Ports 22 and 445 only, from the home network only | Everything else incoming is blocked |
| Protect the only backup | Seagate is read-only on the drive and on the share | Write test from the Dell denied at 19:28 |

**Known trade-off:** the share reads files as root, because some old Mac files are locked to accounts that do not exist on this server. A password is still required, and both the share and the drive are read-only. Change this before the share is ever made writable.

## Key Lessons

1. **Test the restart.** Everything worked until the server restarted, and that is when the Seagate problem showed up.
2. **Set the undo before the change.** A rollback timer makes a remote security change much safer.
3. **"Permission denied" can be the win.** It proved the password and write protections work.
4. **Test blocking against something real.** A blocked port only means something if a program is listening on it.
5. **Read the prompt before pasting.** PS C:\ is the Dell. another_duppy@yougotserved is the server.
6. **The first SSH setting wins.** A file starting with 10 beats one starting with 50.
7. **A light only means power.** The server's own list shows whether a drive is really connected.
8. **Use a drive's ID, not its letter.** Letters can change when drives are added.
9. **nofail saved the restart.** The server started even though the Seagate was missing.

## Future Assignment Ideas (my own systems only)

- Scan my own server from the Dell and compare the result with the firewall rules.
- Read the SSH log and find my own refused login from 18:18.
- Compare SSH settings before and after hardening, and explain each change.
- Write a one-page restore plan for the Seagate, then practice it with one folder.
- Practice recovery: remove a test line from a copied settings file, then restore it from the backup.

## Open Items

- [ ] **Problem 17:** Seagate drops off after every restart
- [ ] **Buy a second external drive.** Do not reformat the Seagate before its files are copied there. It holds the only backup of the Mac mini files and the only copy of the flash drive's old files
- [ ] Check the Seagate's health with smartmontools
- [ ] Reserve 192.168.XXX.XXX for the server in the router
- [ ] Set the server's clock to America/New_York
- [ ] Remove leftover packages from the old kernel (apt autoremove)
- [ ] Check Windows 10 Extended Security Updates on the Dell (program runs to October 12, 2027)
- [ ] Decide on Ubuntu Pro (free for personal use, check the terms first)
- [ ] Tell Claude the other plans for the Mac mini's own drive, so nothing gets in the way

## Next Steps

1. **To use the Seagate before the fix:** unplug it, wait 10 seconds, plug it back in, then run this on the server:

```bash
sudo mount /mnt/seagate
```

2. Restart once more **without** touching the cable, and read the server's USB messages. That command was given but not run.
3. If the messages fit the leading idea, test a USB controller reset by hand. If it brings the drive back, have the server do it at startup.
4. Restart again and prove the Seagate comes back by itself.
5. Then do the router reservation and the clock.

## Photos That Need Blurring Before Posting

| Photo | What to blur |
|---|---|
| 15:47 and 16:09 Dell, Rufus | Printed security plan behind the monitor, file names |
| 16:26 Linux starting | Flash drive serial number |
| 16:29 installer network screen | MAC address |
| 16:32 and 16:33 installer storage screens | Drive serial numbers |
| 18:40, 19:13 and 19:28 Dell | Printed lab pages around the monitor |

**The appendix also has private details.** It lists personal file and folder names from the Seagate, and home network addresses. Remove the 18:49 entry before sharing this note with a class or posting it.

## Sources

- [Rufus](https://rufus.ie)
- [Ubuntu Server: Firewall](https://ubuntu.com/server/docs/how-to/security/firewalls/)
- [Ubuntu Server: Samba as a file server](https://ubuntu.com/server/docs/samba-file-server)
- [Ubuntu help: HFS+](https://help.ubuntu.com/community/hfsplus)
- [Debian manual: systemd-run](https://manpages.debian.org/trixie/systemd/systemd-run.1.en.html)
- [Python: http.server](https://docs.python.org/3/library/http.server.html)
- [Microsoft: Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
- [Microsoft: New-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item)
- [Microsoft: Secure SMB traffic](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-secure-traffic)
- [Samba: testparm](https://www.samba.org/samba/docs/current/man-html/testparm.1.html)
- [Samba: smbpasswd](https://www.samba.org/samba/docs/current/man-html/smbpasswd.8.html)
- [Linux manual: fstab](https://man7.org/linux/man-pages/man5/fstab.5.html)
- [Linux manual: systemd.mount](https://man7.org/linux/man-pages/man5/systemd.mount.5.html)
- [Linux manual: findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html)
- [Linux USB mailing list: drive not detected after a restart](https://linux-usb.vger.kernel.narkive.com/1t3sA5g2/xhci-hcd-external-drive-not-initialised-if-already-connected-during-restart-or-cold-boot)
- [Resetting USB on Linux](https://blog.wesleyac.com/posts/linux-reset-usb)

---

## Appendix: Every Output Sent, in Order

Copied from photos and pasted text. Serial numbers and the MAC address are removed, and no passwords are included. Repeated output is marked instead of copied twice. "Next" lines are what was planned at that moment, not the current plan.

### 15:07 - user returned
"Hello, I'm ready to get back to working on this home server"
Carried over: Problem 7 (will not start from flash drive) and Problem 8 (black screen, clicking, flashing light) causes not known.
Next: normal start with no flash drive and no Seagate.

### 15:25 - user report
"Everything is connected and the Mac mini is working fine"
Read as: normal start works. Not confirmed: whether the flash drive and Seagate were unplugged for the test, or whether there was any static or clicking.
Next: hold Alt at power on with no flash drive and no Seagate.

### 15:28 - user report
"Yeah, she flash drive or disconnected been disconnected"
Read as: the Seagate and flash drive were already disconnected, so the 15:25 normal start was a clean test. Next: Alt key test.

### 15:29 - user report
"I got the two drive icons" (Alt at power on, no flash drive, no Seagate). Icon names not confirmed.
Result: keyboard, monitor and startup menu all work. Flash drive is now the main suspect for Problem 7.
Next: plug the flash drive in while the menu is open and see whether EFI Boot appears.

### 15:30 - user report
"EFI boo Drive third one just popped up with a green light on"
Result: flash drive appears as EFI Boot when plugged in after the menu is open. The Mac recognizes it as startable. Next: select it and start the Ubuntu installer (nothing is erased until a storage confirmation).

### 15:32 - user report
"Yeah, the screen just went black and it's not doing anything" (after choosing EFI Boot)
Not known yet: whether a menu showed first, whether the flash drive light is blinking. Next: wait to 5 minutes, check flash drive light and Caps Lock light.

### 15:33 - user correction
"No, there was never no greenlight on the flash drive that green light was on the EFT boot hard drive picture icon that was on the screen"
Correction to the 15:30 entry: the green was on the EFI Boot icon on the screen, not a light on the flash drive. Next: Caps Lock light test.

### 15:33 - user report
"Keyboard light is not working when I press caps"
Reading: the Mac mini is likely frozen or still loading. Next: one more Caps Lock check at 15:38, then power off and rewrite the flash drive on the Dell in DD Image mode.

### 15:44 - user reports
"I clicked to open roof almost 5 minutes ago, and it's still loading with the blue circle on the cursor"
"Thank you I didn't give a permission to run. It's open now."
Problem: Rufus would not open. Cause: Windows permission prompt was waiting for Yes. Fixed 15:44.

### 15:47 - photo, Dell Rufus 4.16.2445 (Portable)
Device: Ubuntu-Server 26.04.1 LTS amd64 (E:) [64 GB] | Boot selection: ubuntu-26.04.1-live-server-amd64.iso
Persistent partition size: 0 (No persistence) | Partition scheme: GPT | Target system: UEFI (non CSM)
Volume label: Ubuntu-Server 26.04.1 LTS amd64 | File system: Large FAT32 (Default) | Cluster size: 32 kilobytes (Default)
Status: READY | Using image: ubuntu-26.04.1-live-server-amd64.iso
Result: settings correct. Told to click START and choose DD Image mode.

### 16:08 - user report
"Rufus is done greenbar ready"
Second write finished. DD Image mode was the instruction; not confirmed by photo. Next: Mac mini startup menu first, then plug in the flash drive and choose EFI Boot.

### 16:09 - photo, Dell Rufus 4.16.2445 (Portable) (blur before posting: printed security plan behind the monitor, file names)
Device: Multiple Partitions (E:) (F:) [64 GB] | Boot selection: ubuntu-26.04.1-live-server-amd64.iso
Persistent partition size: 0 (No persistence) | Partition scheme: GPT | Target system: UEFI (non CSM)
Volume label: Ubuntu-Server 26.04.1 LTS amd64 | File system: Large FAT32 (Default) | Cluster size: 32 kilobytes (Default)
Status: READY (full green bar) | 1 device found | 00:06:56
Result: write finished in 6 min 56 s. "Multiple Partitions" fits DD Image mode (last night's ISO mode write showed one partition).

### 16:24 - photo, Mac mini startup menu
Icons left to right: Untitled (selected, arrow under it) | Recovery-10.10.5 | EFI Boot (orange, small green light drawn on the icon)
Choose Network... (Wi-Fi menu, not needed)
Result: the DD mode flash drive is recognized. Next: move to EFI Boot and press Enter.

### 16:26 - photo, Mac mini starting the Ubuntu installer (small text, a few characters may be misread; flash drive serial removed; blur it before posting)
```
[    1.485064] usb 1-3.1: new full-speed USB device number 6 using xhci_hcd
[    1.562285] usb 1-3.1: New USB device found, idVendor=05ac, idProduct=820a, bcdDevice= 1.00
[    1.563676] usb 1-3.1: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[    1.672128] usb 1-7: new high-speed USB device number 7 using xhci_hcd
[    2.230912] usb 1-7: New USB device found, idVendor=18a5, idProduct=0302, bcdDevice= 1.10
[    2.232333] usb 1-7: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[    2.233578] usb 1-7: Product: STORE N GO
[    2.234774] usb 1-7: Manufacturer: Verbatim
[    2.235962] usb 1-7: SerialNumber: [REDACTED]
[    2.267957] hid: raw HID events driver (C) Jiri Kosina
[    2.283897] usb 1-3.2: new full-speed USB device number 8 using xhci_hcd
[    2.290817] usbcore: registered new interface driver usbhid
[    2.292740] usbhid: USB HID core driver
[    2.312142] input: Logitech USB Keyboard as /devices/pci0000:00/0000:00:14.0/usb1/1-1/1-1:1.0/0003:046D:C31C.0001/input/input3
[    2.322200] usb-storage 1-7:1.0: USB Mass Storage device detected
[    2.323393] scsi host1: usb-storage 1-7:1.0
[    2.324559] usbcore: registered new interface driver usb-storage
[    2.328109] usbcore: registered new interface driver uas
[    2.361970] usb 1-3.2: New USB device found, idVendor=05ac, idProduct=820b, bcdDevice= 1.00
[    2.362472] usb 1-3.2: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[    2.364331] hid-generic 0003:046D:C31C.0001: input,hidraw0: USB HID v1.10 Keyboard [Logitech USB Keyboard] on usb-0000:00:14.0-1/input0
[ ... keyboard, mouse, IR receiver and Bluetooth lines, readable only in the photo ... ]
[    2.565098] usb 1-3.3: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[    2.566190] usb 1-3.3: Product: Bluetooth USB Host Controller
[    2.567287] usb 1-3.3: Manufacturer: Apple Inc.
Begin: Loading essential drivers ... [    2.722990] raid6: avx2x4   gen() 28872 MB/s
[    2.739979] raid6: avx2x2   gen() 22977 MB/s
[    2.756988] raid6: avx2x1   gen() 26591 MB/s
[    2.757976] raid6: using algorithm avx2x4 gen() 28872 MB/s
[    2.774980] raid6: .... xor() 11184 MB/s, rmw enabled
[    2.775390] raid6: using avx2x2 recovery algorithm
[    2.778531] xor: automatically using best checksumming function   avx
[    2.780112] async_tx: api initialized (async)
done.
Begin: Running /scripts/init-premount ... done.
Begin: Mounting root file system ... Begin: Running /scripts/nfs-top ... done.
Begin: Running /scripts/nfs-premount ... done.
[    3.336427] scsi 1:0:0:0: Direct-Access     Verbatim STORE N GO       PMAP PQ: 0 ANSI: 6
[    3.340075] sd 1:0:0:0: Attached scsi generic sg1 type 0
[    3.665690] sd 1:0:0:0: [sdb] 121145344 512-byte logical blocks: (62.0 GB/57.8 GiB)
[    3.669155] sd 1:0:0:0: [sdb] Write Protect is off
[    3.673104] sd 1:0:0:0: [sdb] Write cache: disabled, read cache: enabled, doesn't support DPO or FUA
[    3.712825]  sdb: sdb1 sdb2 sdb3
[    3.715010] sd 1:0:0:0: [sdb] Attached SCSI removable disk
Begin: Running /scripts/casper-premount ... done.
done.
[    4.815286]  sdb: sdb1 sdb2 sdb3 sdb4
GPT PMBR size mismatch (5718479 != 121145343) will be corrected by write.
GPT PMBR size mismatch (5718479 != 121145343) will be corrected by write.
48+0 records in
48+0 records out
GPT PMBR size mismatch (5718479 != 121145343) will be corrected by write.
48+0 records in
48+0 records out
```
Result: Linux is starting on the Mac mini. Problem 7 fixed so far by the DD mode flash drive (last night's stick froze). The size mismatch lines are about the flash drive (sdb), which is bigger than the copied image. Next: wait for the language screen.

### 16:27 - photo, Ubuntu installer language screen
Willkommen! Bienvenue! Welcome! ... Welkom!
Use UP, DOWN and ENTER keys to select your language.
English highlighted (list runs from Asturianu to Ukrainian).
Result: Problem 7 FIXED 16:27. The Mac mini starts the installer from the DD mode flash drive.

### 16:29 - photo, Ubuntu installer network screen (blur before posting: MAC address)
```
Network configuration
Configure at least one interface this server can use to talk to other machines, and which preferably provides sufficient access for updates.
  NAME      TYPE  NOTES
[ enp3s0f0  eth   -            > ]
  DHCPv4    192.168.XXX.XXX/24
  DHCPv6    -
  [REDACTED MAC] / Broadcom Inc. and subsidiaries / NetXtreme BCM57766 Gigabit Ethernet PCIe
[ Create bond > ]
[ Done ]  [ Back ]
```
Result: Ethernet works, private address 192.168.XXX.XXX from the router (DHCP, may change later; reserve it in the router after the install).

### 16:31 - photo, Ubuntu installer mirror screen
```
Ubuntu archive mirror configuration
If you use an alternative mirror for Ubuntu, enter its details here.
Mirror address:  http://us.archive.ubuntu.com/ubuntu/
                 You may provide an archive mirror to be used instead of the default.
This mirror location passed tests.
Ign:1 file:/cdrom resolute InRelease
Get:2 file:/cdrom resolute Release [664 B]
Get:2 file:/cdrom resolute Release [664 B]
Get:3 file:/cdrom resolute Release.gpg [228 B]
Get:3 file:/cdrom resolute Release.gpg [228 B]
Hit:4 http://us.archive.ubuntu.com/ubuntu resolute InRelease
Get:5 http://us.archive.ubuntu.com/ubuntu resolute-updates InRelease [137 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu resolute-backports InRelease [137 kB]
Fetched 274 kB in 1s (448 kB/s)
Reading package lists...
[ Done ]  [ Back ]
```
Result: internet and update server work. Also visible: a small box labeled "Newcare" by the monitor, possibly a video switch or adapter. Possible cause of last night's static, not tested.

### 16:32 - photo, Ubuntu installer guided storage screen (blur before posting: drive serial number)
```
Guided storage configuration
Configure a guided storage layout, or create a custom one:
(X)  Use an entire disk
     [ APPLE_SSD_SM0256F_[SERIAL REDACTED]      local disk 233.762G v ]
     [X]  Set up this disk as an LVM group
          [ ]  Encrypt the LVM group with LUKS
                    Passphrase:
            Confirm passphrase:
               [ ]  Also create a recovery key
                    The key will be stored as ~/recovery-key.txt in the live system and will be copied to /var/log/installer/ in the target system.
( )  Custom storage layout
[ Done ]  [ Back ]
```
Result: correct drive selected (internal Apple SSD). Recommended: turn off LVM, leave encryption off. Nothing erased yet.

### 16:33 - photo, Ubuntu installer storage summary (blur before posting: both drive serial numbers)
```
Storage configuration
FILE SYSTEM SUMMARY
  MOUNT POINT     SIZE      TYPE       DEVICE TYPE
[ /               232.709G  new ext4   new partition of local disk > ]
[ /boot/efi         1.049G  new fat32  new partition of local disk > ]

AVAILABLE DEVICES
  DEVICE                                               TYPE         SIZE
[ Verbatim_STORE_N_GO_[SERIAL REDACTED]                local disk   57.766G > ]
  partition 2  existing, unused ESP, already formatted as vfat       5.027M >
  partition 3  existing, unused                                    300.000K >
[ Create software RAID (md) > ]
[ Create volume group (LVM) > ]

USED DEVICES
  DEVICE                                               TYPE         SIZE
[ APPLE_SSD_SM0256F_[SERIAL REDACTED]                  local disk  233.762G > ]
  partition 1  new, primary ESP, to be formatted as fat32, mounted at /boot/efi    1.049G >
  partition 2  new, to be formatted as ext4, mounted at /          232.709G >
[ Verbatim_STORE_N_GO_[SERIAL REDACTED]                local disk   57.766G > ]
  partition 1  existing, already formatted as iso9660, in use        2.721G >
  partition 4  existing, already formatted as ext4, in use          55.037G >
[ Done ]  [ Reset ]  [ Back ]
```
Result: LVM off, full internal drive used, only the Apple SSD will be formatted, no 4 TB Seagate listed. Cleared to continue. The next confirmation erases macOS.

### 16:40 - photo, Ubuntu installer Ubuntu Pro screen
```
Upgrade to Ubuntu Pro
Upgrade this machine to Ubuntu Pro for security updates on a much wider range of packages, until 2036. Assists with FedRAMP, FIPS, STIG, HIPAA and other compliance or hardening requirements.
[ About Ubuntu Pro > ]
( )  Enable Ubuntu Pro
(X)  Skip for now
     You can always enable Ubuntu Pro later using the 'pro attach' command.
[ Continue ]  [ Back ]
```
Result: past the erase confirmation and Profile screens (between 16:33 and 16:40, no photos). macOS is being replaced. Next: SSH screen.

### 16:46 - photo, Ubuntu installer progress ("Still waiting.")
```
curtin command extract
  acquiring and extracting image from cp:///tmp/tmpb3mbhsv0/mount
configuring keyboard
  curtin command in-target
executing curtin install curthooks step
  curtin command install
    configuring installed system
      running 'curtin curthooks'
        curtin command curthooks
          configuring apt configuring apt
          installing missing packages
          Installing packages on target system: ['efibootmgr', 'grub-efi-amd64', 'grub-efi-amd64-signed', 'shim-signed']
          configuring iscsi service
          configuring raid (mdadm) service
          configuring NVMe over TCP
          installing kernel
          setting up swap
          apply networking config
          writing etc/fstab
          configuring multipath
          updating packages on target system
          configuring pollinate user-agent on target
          configuring kernel crash dumps settings
          final kernel configuration
          configuring target system bootloader
          installing grub to target devices
          copying metadata from /cdrom
final system configuration
  calculating extra packages to install
  installing openssh-server
    retrieving openssh-server
    curtin command system-install
    unpacking openssh-server
    curtin command system-install
  configuring cloud-init
  downloading and installing security updates
    curtin command in-target \
[ View full log ]
```
Result: system, startup loader and OpenSSH server installed without errors shown. Last listed step is security updates.

### 16:49 - photo, Ubuntu installer "Installation complete!" with Full installer output open (left edge cut off)
```
ning command ['unshare', '--fork', '--pid', '--mount-proc=/target/proc', '--', 'chroot', '/target', 'apt-get', 'update'] wi
pture=False)
:1 file:/cdrom resolute InRelease
:2 file:/cdrom resolute Release [664 B]
:2 file:/cdrom resolute Release [664 B]
:4 http://us.archive.ubuntu.com/ubuntu resolute InRelease
:5 http://security.ubuntu.com/ubuntu resolute-security InRelease
:6 http://us.archive.ubuntu.com/ubuntu resolute-updates InRelease
:7 http://security.ubuntu.com/ubuntu resolute-security/main Translation-en [192 kB]
:8 http://us.archive.ubuntu.com/ubuntu resolute-backports InRelease
:9 http://us.archive.ubuntu.com/ubuntu resolute/main Translation-en [524 kB]
:10 http://security.ubuntu.com/ubuntu resolute-security/restricted Translation-en [148 kB]
:11 http://security.ubuntu.com/ubuntu resolute-security/universe Translation-en [129 kB]
:12 http://security.ubuntu.com/ubuntu resolute-security/multiverse Translation-en [8320 B]
:13 http://us.archive.ubuntu.com/ubuntu resolute/restricted Translation-en [25.8 kB]
:14 http://us.archive.ubuntu.com/ubuntu resolute/universe Translation-en [6329 kB]
:15 http://us.archive.ubuntu.com/ubuntu resolute/multiverse Translation-en [127 kB]
:16 http://us.archive.ubuntu.com/ubuntu resolute-updates/main Translation-en [239 kB]
:17 http://us.archive.ubuntu.com/ubuntu resolute-updates/restricted Translation-en [167 kB]
:18 http://us.archive.ubuntu.com/ubuntu resolute-updates/universe Translation-en [188 kB]
:19 http://us.archive.ubuntu.com/ubuntu resolute-updates/multiverse Translation-en [6780 B]
:20 http://us.archive.ubuntu.com/ubuntu resolute-backports/universe Translation-en [7988 B]
ched 8092 kB in 1s (6561 kB/s)
ding package lists...
ning command ['udevadm', 'settle'] with allowed return codes [0] (capture=False)
ED subp(['udevadm', 'settle']): 0.007
ning command ['mount', '--make-private', '/target/usr/bin/ischroot'] with allowed return codes [0] (capture=False)
ning command ['umount', '/target/usr/bin/ischroot'] with allowed return codes [0] (capture=False)
ning command ['mount', '--make-private', '/target/sys/firmware/efi/efivars'] with allowed return codes [0] (capture=False)
ning command ['umount', '/target/sys/firmware/efi/efivars'] with allowed return codes [0] (capture=False)
ning command ['mount', '--make-private', '/target/sys'] with allowed return codes [0] (capture=False)
ning command ['umount', '/target/sys'] with allowed return codes [0] (capture=False)
ning command ['mount', '--make-private', '/target/run'] with allowed return codes [0] (capture=False)
ning command ['umount', '/target/run'] with allowed return codes [0] (capture=False)
ning command ['mount', '--make-private', '/target/proc'] with allowed return codes [0] (capture=False)
ning command ['umount', '/target/proc'] with allowed return codes [0] (capture=False)
ning command ['mount', '--make-private', '/target/dev'] with allowed return codes [0] (capture=False)
ning command ['umount', '/target/dev'] with allowed return codes [0] (capture=False)
ish: cmd-in-target: SUCCESS: curtin command in-target
```
Result: Ubuntu Server installed on the Mac mini, last step SUCCESS. Next: close the log, Reboot Now, remove the flash drive when asked.

### 16:50 - user report
"Tab just takes me to the help menu"

### 17:12 - photo, same "Installation complete!" log screen as 16:49 (SUCCESS on the last line)
Problem: cannot reach the Close and Reboot Now buttons. Found 16:50. Likely cause: the monitor cuts off the bottom and left edges of the picture. Workaround: F2 opens a shell, then reboot.
Also visible: the Newcare box has a Select label and several cables, so it looks like a video switch.

### 17:15 - user report
"My screen is still black, but the Mac mini is on" (after rebooting)

### 17:17 - photo, first start of the installed system (left edge cut off; key art not copied, it is in the photo)
```
19.174635] cloud-init[1602]: Generating public/private ecdsa key pair.
19.174717] cloud-init[1602]: Your identification has been saved in /etc/ssh/ssh_host_ecdsa_key
19.174803] cloud-init[1602]: Your public key has been saved in /etc/ssh/ssh_host_ecdsa_key.pub
19.174891] cloud-init[1602]: The key fingerprint is:
19.174973] cloud-init[1602]: SHA256: [ECDSA fingerprint, in the photo] root@yougotserved
19.176081] cloud-init[1602]: Generating public/private ed25519 key pair.
19.176158] cloud-init[1602]: Your identification has been saved in /etc/ssh/ssh_host_ed25519_key
19.176243] cloud-init[1602]: Your public key has been saved in /etc/ssh/ssh_host_ed25519_key.pub
19.176331] cloud-init[1602]: The key fingerprint is:
19.176417] cloud-init[1602]: SHA256:FgekbJDu4Le1SMo51kkgiikgC8Msooph2PzVX0+UJ/Y root@yougotserved
[key art]
tu 26.04.1 LTS yougotserved tty1
```
Result: Ubuntu Server 26.04.1 LTS starts from the internal drive. Server name: yougotserved. Reboot workaround worked. The ED25519 fingerprint (read from the photo, public, not secret) will be used to verify the first SSH connection from the Dell.

### 17:24 - pasted output, Dell PowerShell
```
S C:\Users\Studio One\kandies-app> Test-NetConnection 192.168.XXX.XXX -Port 22

ComputerName     : 192.168.XXX.XXX
RemoteAddress    : 192.168.XXX.XXX
RemotePort       : 22
InterfaceAlias   : Ethernet
SourceAddress    : 192.168.XXX.XXX
TcpTestSucceeded : True

PS C:\Users\Studio One\kandies-app>
```
Result: the Dell reaches the server's SSH port. Server kept 192.168.XXX.XXX. Next: first SSH login with fingerprint check.

### 17:26 - pasted output, Dell PowerShell
```
PS C:\Users\Studio One\kandies-app> ssh USERNAME@192.168.XXX.XXX
The authenticity of host '192.168.XXX.XXX (192.168.XXX.XXX)' can't be established.
ED25519 key fingerprint is SHA256:FgekbJDu4Le1SMo51kkgiikgC8Msooph2PzVX0+UJ/Y.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? SHA256:FgekbJDu4Le1SMo51kkgiikgC8Msooph2PzVX0+UJ/Y
Warning: Permanently added '192.168.XXX.XXX' (ED25519) to the list of known hosts.
USERNAME@192.168.XXX.XXX's password:
```
Result: host key VERIFIED out of band (fingerprint from the server's own screen at 17:17 accepted by ssh). The placeholder USERNAME was typed as is. Next: cancel and reconnect with the real username.

### 17:30 - pasted output, Dell PowerShell, first SSH login
```
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-56-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Dec 30 10:30:16 PM UTC 2026

  System load:  0.03               Temperature:               41.0 C
  Usage of /:   3.3% of 228.00GB   Processes:                 137
  Memory usage: 4%                 Users logged in:           0
  Swap usage:   0%                 IPv4 address for enp3s0f0: 192.168.XXX.XXX

Expanded Security Maintenance for Applications is not enabled.

60 updates can be applied immediately.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

another_duppy@yougotserved:~$
```
Result: SSH login from the Dell works. Clock is on UTC. 60 updates waiting. Next: install updates.

### 17:32 - pasted output, server over SSH (sudo apt update && sudo apt upgrade)
```
Hit:1 http://us.archive.ubuntu.com/ubuntu resolute InRelease
Hit:2 http://us.archive.ubuntu.com/ubuntu resolute-updates InRelease
Hit:3 http://security.ubuntu.com/ubuntu resolute-security InRelease
Hit:4 http://us.archive.ubuntu.com/ubuntu resolute-backports InRelease
60 packages can be upgraded. Run 'apt list --upgradable' to see them.
The following packages were automatically installed and are no longer required:
  libflashrom1  libjcat1            libjson-glib-1.0-common  linux-headers-7.0.0-30-generic         linux-main-modules-zfs-7.0.0-30-generic  linux-tools-7.0.0-30
  libftdi1-2    libjson-glib-1.0-0  linux-headers-7.0.0-30   linux-image-unsigned-7.0.0-30-generic  linux-modules-7.0.0-30-generic           linux-tools-7.0.0-30-generic
Use 'sudo apt autoremove' to remove them.

Upgrading:
  apt          gnupg-utils     libaudit-common  libldap2           motd-news-config     python3-netplan              thermald                      ubuntu-server
  base-files   gpg             libaudit1        libnetplan1        netplan-generator    python3-software-properties  tmux                          ubuntu-server-minimal
  dirmngr      gpg-agent       libdrm-amdgpu1   libnss-systemd     netplan.io           snapd                        ubuntu-drivers-common         ubuntu-standard
  distro-info  gpg-wks-client  libdrm-common    libpam-systemd     open-vm-tools        software-properties-common   ubuntu-kernel-accessories     udev
  dmidecode    gpgconf         libdrm2          libsystemd-shared  python-apt-common    systemd                      ubuntu-minimal
  fwupd        gpgsm           libflashrom1     libsystemd0        python3-apt          systemd-cryptsetup           ubuntu-pro-client
  gnupg        gpgv            libfwupd3        libudev1           python3-distro-info  systemd-resolved             ubuntu-pro-client-l10n
  gnupg-l10n   libapt-pkg7.0   libldap-common   mdadm              python3-distupgrade  systemd-sysv                 ubuntu-release-upgrader-core

Summary:
  Upgrading: 60, Installing: 0, Removing: 0, Not Upgrading: 0
  Download size: 56.1 MB
  Freed space: 57.4 MB

Continue? [Y/n]
```
Result: all from Ubuntu's own servers, nothing removed. Told to answer y.

### 17:40 - pasted output, server over SSH (end of apt upgrade)
```
update-initramfs: Generating /boot/initrd.img-7.0.0-56-generic
Scanning processes...
Scanning candidates...
Scanning processor microcode...
Scanning linux images...

Running kernel seems to be up-to-date.

The processor microcode seems to be up-to-date.

Restarting services...
 systemctl restart bolt.service cron.service multipathd.service packagekit.service polkit.service rsyslog.service ssh.service udisks2.service

Service restarts being deferred:
 systemctl restart ModemManager.service
 /etc/needrestart/restart.d/dbus.service
 systemctl restart getty@tty1.service
 systemctl restart networkd-dispatcher.service
 systemctl restart systemd-logind.service
 systemctl restart unattended-upgrades.service

No containers need to be restarted.

User sessions running outdated binaries:
 another_duppy @ session #2: apt[6038], bash[5896], sshd-session[5790], sudo[6030,6037]
 another_duppy @ user manager: (sd-pam)[5803]

No VM guests are running outdated hypervisor (qemu) binaries on this host.
another_duppy@yougotserved:~$
```
Result: updates finished, no errors in the part pasted. Finding "unsupported OS" (Yosemite) fixed: now on Ubuntu 26.04.1 LTS with updates installed. Next: restart and confirm the server comes back by itself.

### 17:44 - pasted output, Dell PowerShell, login after restart
```
PS C:\Users\Studio One\kandies-app> ssh another_duppy@192.168.XXX.XXX
another_duppy@192.168.XXX.XXX's password:
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-56-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Dec 30 10:43:29 PM UTC 2026

  System load:  0.14               Temperature:               44.0 C
  Usage of /:   3.3% of 228.00GB   Processes:                 151
  Memory usage: 4%                 Users logged in:           0
  Swap usage:   0%                 IPv4 address for enp3s0f0: 192.168.XXX.XXX

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

Last login: Wed Dec 30 22:30:17 2026 from 192.168.XXX.XXX
another_duppy@yougotserved:~$
```
Result: server restarted by itself, same address, 0 updates waiting.
Finding: SSH accepts a password (proof: this login used only a password). Plan: key login, then turn passwords off, then re-test. Next: look for existing SSH keys on the Dell.

### 17:47 - pasted output, Dell PowerShell (Get-ChildItem "$HOME\.ssh")
```
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        12/30/2026   5:30 PM           3360 known_hosts
-a----        12/30/2026   5:25 PM           2616 known_hosts.old
```
Result: no SSH keys in the default folder on the Dell, so nothing to overwrite. Next: create an ed25519 key with a passphrase.

### 17:49 - pasted output, Dell PowerShell (ssh-keygen -t ed25519)
```
Enter file in which to save the key (C:\Users\Studio One/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in C:\Users\Studio One/.ssh/id_ed25519
Your public key has been saved in C:\Users\Studio One/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:2JJSdTBY5f+qne/th+hpx42CH13ULipz2ONOJL97jmA studio one@DESKTOP-PKN36Q6
The key's randomart image is:
+--[ED25519 256]--+
|       o=oo      |
|      .. +      .|
|      .   .     o|
|     . +   .   o |
|    . + S . o . o|
|     . .   * + o |
|          E.Ooo+ |
|         ..O+O*.o|
|          .*&O+.+|
+----[SHA256]-----+
PS C:\Users\Studio One>
```
Result: key pair created on the Dell. Next: put the public key on the server.

### 17:50 - pasted output, Dell PowerShell (repeats the 17:47 and 17:49 output; new parts below)
```
PS C:\Users\Studio One> ssh-keygen -t ed25519
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\Studio One/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Passphrases do not match.  Try again.
Enter passphrase (empty for no passphrase):
[second run succeeded, same output as 17:49]
PS C:\Users\Studio One> type "$HOME\.ssh\id_ed25519.pub" | ssh another_duppy@192.168.XXX.XXX "umask 077; mkdir -p ~/.ssh; tr -d '\r' >> ~/.ssh/authorized_keys"
another_duppy@192.168.XXX.XXX's password:
PS C:\Users\Studio One>
```
Result: public key added to the server with no error. Next: log in with the key only (password login refused by the client for this test).

### 17:54 to 17:56 - user reports
The key's passphrase was set to a pasted command by accident, and it was then shared in the chat (not recorded here).
Finding: weak and exposed key passphrase. Private key file itself was not shared. Fix: change the passphrase (key stays the same, no server change). Next: ssh-keygen -p, then log in with the key.

### 17:59 - pasted output, Dell PowerShell
```
PS C:\Users\Studio One> ssh-keygen -p -f "$HOME\.ssh\id_ed25519"
Enter old passphrase:
Failed to load key C:\\Users\\Studio One\\.ssh\\id_ed25519: incorrect passphrase supplied to decrypt private key
PS C:\Users\Studio One> ssh-keygen -p -f "$HOME\.ssh\id_ed25519"
Enter old passphrase:
Failed to load key C:\\Users\\Studio One\\.ssh\\id_ed25519: incorrect passphrase supplied to decrypt private key
PS C:\Users\Studio One>
```
Result: failed twice, so stopped guessing. The real passphrase is unknown. Decision: replace the key pair, then replace (not add to) the authorized_keys entry on the server. Password login still on, so no lockout.

### 18:03 - pasted output, Dell PowerShell
```
PS C:\Users\Studio One> ssh -o PasswordAuthentication=no another_duppy@192.168.XXX.XXX
another_duppy@192.168.XXX.XXX: Permission denied (publickey,password).
PS C:\Users\Studio One>
```
Result: the server refused the key and never asked for a passphrase, which fits the Dell now holding a different key than the one on the server. Not confirmed. Next: check that the user knows the current key's passphrase, then replace the key on the server.

### 18:05 to 18:07 - pasted output, Dell PowerShell (new key pair)
```
PS C:\Users\Studio One> ssh-keygen -t ed25519
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\Studio One/.ssh/id_ed25519):
C:\Users\Studio One/.ssh/id_ed25519 already exists.
Overwrite (y/n)? y
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in C:\Users\Studio One/.ssh/id_ed25519
Your public key has been saved in C:\Users\Studio One/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:iSt3sJXsrpcFx4jlgeVjbz7fRYgWhmuBSHpXrtG/+pI studio one@DESKTOP-PKN36Q6
[key art, in the chat]
PS C:\Users\Studio One>
```
Result: replacement key created with a new passphrase. Next: replace authorized_keys on the server (> instead of >>), which also removes the first key.

### 18:09 - pasted output, Dell PowerShell (key swap; also repeats the 18:07 output)
```
PS C:\Users\Studio One> type "$HOME\.ssh\id_ed25519.pub" | ssh another_duppy@192.168.XXX.XXX "tr -d '\r' > ~/.ssh/authorized_keys; cat ~/.ssh/authorized_keys"
another_duppy@192.168.XXX.XXX's password:
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICyC2mDjgkJz1MLgPdILczNEcA9yfAi3JXcmjW7sY1Vs studio one@DESKTOP-PKN36Q6
PS C:\Users\Studio One>
```
Result: server now holds exactly one allowed key, the new one. Next: key-only login test.

### 18:10 - pasted output, Dell PowerShell, key-only login
```
Last login: Wed Dec 30 22:43:29 2026 from 192.168.XXX.XXX
another_duppy@yougotserved:~$
```
Result: KEY LOGIN WORKS with password login refused by the client. Weak-passphrase finding FIXED (new key and passphrase, old key removed). Next: find where the server allows passwords, then turn it off with a timed rollback.

### 18:11 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo grep -ri passwordauth /etc/ssh/
[sudo: authenticate] Password:
/etc/ssh/sshd_config:#PasswordAuthentication yes
/etc/ssh/sshd_config:# PasswordAuthentication.  Depending on your PAM configuration,
/etc/ssh/sshd_config:# PAM authentication, then enable this but set PasswordAuthentication
/etc/ssh/sshd_config.d/50-cloud-init.conf:PasswordAuthentication yes
/etc/ssh/ssh_config:#   PasswordAuthentication yes
another_duppy@yougotserved:~$
```
Result: password login is turned on by 50-cloud-init.conf. Plan: add /etc/ssh/sshd_config.d/10-no-passwords.conf (read first, first value wins), leaving the original file untouched. Next: set a 20 minute rollback timer named ssh-undo.

### 18:13 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo systemd-run --unit=ssh-undo --on-active=20min sh -c 'rm -f /etc/ssh/sshd_config.d/10-no-passwords.conf; systemctl restart ssh'
Running timer as unit: ssh-undo.timer
Will run service as unit: ssh-undo.service
another_duppy@yougotserved:~$
```
Result: rollback timer running, fires about 18:33. Next: create 10-no-passwords.conf.

### 18:14 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/10-no-passwords.conf
PasswordAuthentication no
KbdInteractiveAuthentication no
another_duppy@yougotserved:~$
```
Result: file written, not active yet. Next: syntax check and effective settings (sshd -t, sshd -T), then restart.

### 18:15 - pasted output, server over SSH (sshd -t and sshd -T check)
```
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
pubkeyauthoptions none
another_duppy@yougotserved:~$
```
Result: no syntax errors; new file takes priority over 50-cloud-init.conf. Next: restart ssh, then test from a second window.

### 18:16 - user report, server over SSH (systemctl restart ssh; sleep 2; systemctl is-active ssh)
```
active
```
Result: SSH running with the new settings. Next: re-test password login from a second window (must be refused), then key login (must work).

### 18:16 - user message
"So now I have two windows that are SSH into the Mac mini"
Note: password-refused test NOT confirmed. The second window got in; not yet known which command was used or whether it asked for a password. Finding #1 stays open. Next: exit the second window and paste its full contents.

### 18:17 - user message
"It's not from that command I already had a terminal that was SSH you had me open a second terminal and have Me keep running commands in that same window, which led us to another SSH"
Clarified: both logged-in windows are from before the restart (the second is from the earlier key login). The password-refused test has NOT been run yet. Next: run it in a fresh third window.

### 18:18 - pasted output, Dell PowerShell (new third window)
```
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Try the new cross-platform PowerShell https://aka.ms/pscore6

PS C:\Users\Studio One> ssh -o PubkeyAuthentication=no another_duppy@192.168.XXX.XXX
another_duppy@192.168.XXX.XXX: Permission denied (publickey).
PS C:\Users\Studio One>
```
Result: RE-TEST PASSED. Password login refused; the server now offers publickey only. Finding #1 fixed; remaining: confirm a fresh key login works, then cancel the ssh-undo timer (fires about 18:33).

### 18:19 - pasted output, Dell PowerShell (third window), after ssh another_duppy@192.168.XXX.XXX
```
Last login: Wed Dec 30 23:09:58 2026 from 192.168.XXX.XXX
another_duppy@yougotserved:~$
```
Result: new key login works after the restart. Finding #1 (SSH accepts password) FIXED and re-tested. Next: cancel ssh-undo.timer before about 18:33 and confirm it is gone.

### 18:30 - user message
"next"
Note: no output received for the timer cancel step, so cancellation is NOT confirmed. Timer is due about 18:33. Asked user to run/re-run the cancel and check command and paste the output.

### 18:30 - pasted output, Dell PowerShell (third window), full window
```
Copyright (C) Microsoft Corporation. All rights reserved.

Try the new cross-platform PowerShell https://aka.ms/pscore6

PS C:\Users\Studio One> ssh -o PubkeyAuthentication=no another_duppy@192.168.XXX.XXX
another_duppy@192.168.XXX.XXX: Permission denied (publickey).
PS C:\Users\Studio One> ssh another_duppy@192.168.XXX.XXX
Enter passphrase for key 'C:\Users\Studio One/.ssh/id_ed25519':
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-56-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Dec 30 11:19:06 PM UTC 2026

  System load:  0.02               Temperature:               43.0 C
  Usage of /:   3.3% of 228.00GB   Processes:                 142
  Memory usage: 4%                 Users logged in:           0
  Swap usage:   0%                 IPv4 address for enp3s0f0: 192.168.XXX.XXX


Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


Last login: Wed Dec 30 23:09:58 2026 from 192.168.XXX.XXX
another_duppy@yougotserved:~$ sudo systemctl stop ssh-undo.timer; systemctl list-timers --all | grep ssh-undo; ls /etc/ssh/sshd_config.d/
[sudo: authenticate] Password:
10-no-passwords.conf  50-cloud-init.conf
another_duppy@yougotserved:~$
```
Result: timer canceled, settings file still in place. Finding #1 CLOSED (proven 17:44, fixed 18:16, re-tested 18:18 and 18:19, made permanent 18:30).
Next: firewall. First a read-only status check (sudo ufw status verbose) as the proof step for finding "no firewall".

### 18:31 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo ufw status verbose
Status: inactive
another_duppy@yougotserved:~$
```
Result: FINDING #2 PROVEN - no firewall running on the server. Status OPEN. Next: 20 minute rollback timer named ufw-undo that runs "ufw disable", then the SSH allow rule, then enable.

### 18:32 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo ufw status verbose
Status: inactive
another_duppy@yougotserved:~$ sudo systemd-run --unit=ufw-undo --on-active=20min /usr/sbin/ufw disable
Running timer as unit: ufw-undo.timer
Will run service as unit: ufw-undo.service
another_duppy@yougotserved:~$
```
Result: firewall rollback timer running, fires about 18:52. Next: allow SSH (tcp 22) from 192.168.XXX.XXX/24.

### 18:33 - pasted output, server over SSH (new lines only; earlier lines repeat 18:31 and 18:32)
```
another_duppy@yougotserved:~$ sudo ufw allow proto tcp from 192.168.XXX.XXX/24 to any port 22
Rules updated
another_duppy@yougotserved:~$
```
Result: SSH allow rule saved, firewall still off. Next: check the saved rule with ufw show added, then enable.

### 18:34 - pasted output, server over SSH (new lines only; earlier lines repeat 18:31 to 18:33)
```
another_duppy@yougotserved:~$ sudo ufw show added
Added user rules (see 'ufw status' for running firewall):
ufw allow from 192.168.XXX.XXX/24 to any port 22 proto tcp
another_duppy@yougotserved:~$
```
Result: saved rule is correct. Next: ufw enable (answer y), then status check and a fresh login test.

### 18:34 - pasted output, server over SSH (new lines only; earlier lines repeat 18:31 to 18:34)
```
another_duppy@yougotserved:~$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
another_duppy@yougotserved:~$
```
Result: firewall on and set to start at boot. Next: test a fresh key login from a new Dell window, then check status, then cancel ufw-undo (fires about 18:52).

### 18:36 - pasted output (typed in a window already logged in to the server, not a new Dell window)
```
another_duppy@yougotserved:~$ ssh another_duppy@192.168.XXX.XXX
The authenticity of host '192.168.XXX.XXX (192.168.XXX.XXX)' can't be established.
ED25519 key fingerprint is: SHA256:FgekbJDu4Le1SMo51kkgiikgC8Msooph2PzVX0+UJ/Y
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
```
Result: the server was connecting to itself, so this does NOT test the firewall. Fingerprint matches the one verified at 17:26, so answering yes was harmless. Firewall login test still to be done from a PS C:\ prompt.

### 18:37 - user message
"How did it run in the wrong window when you had me close the other two, which is the same one you told me to run commands in?"
Clarified: only one window was open, the logged-in one. The login test needs a second, new Dell window. Test still to be done; ufw-undo fires about 18:52.

### 18:38 - pasted output, new Dell window, after ssh another_duppy@192.168.XXX.XXX
```
Last login: Wed Dec 30 23:19:06 2026 from 192.168.XXX.XXX
another_duppy@yougotserved:~$
```
Result: fresh key login works with the firewall on. Next: cancel ufw-undo.timer (due about 18:52), confirm it is gone, and check ufw status verbose.

### 18:39 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo systemctl stop ufw-undo.timer; systemctl list-timers --all | grep ufw-undo; sudo ufw status verbose
[sudo: authenticate] Password:
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.XXX.XXX/24

another_duppy@yougotserved:~$
```
Result: rollback timer canceled, firewall stays on. Finding #2 fixed; block re-test pending: temporary empty web server on port 8080 (stops itself after 10 minutes), then try to reach it from the Dell (should fail).

### 18:40 - photo (20261230_234047.jpeg) and message "Which one?"
Dell screen with two PowerShell windows, both logged in to the server.
- Left window: fresh login (system information as of 11:38:39 PM UTC), timer cancel and ufw status output as pasted at 18:39, now at an empty another_duppy@yougotserved prompt.
- Right window: ufw steps from 18:31 to 18:34, then the ssh-to-itself command, still waiting at "Are you sure you want to continue connecting (yes/no/[fingerprint])? yes" (Enter not pressed yet).
Correction to the 18:36 note: "yes" was typed but not submitted, so nothing was saved.
Photo note: blur or crop the printed page edges above and beside the monitor before sharing.
Next: run the practice target in the LEFT window; the RIGHT window becomes the DELL window (Ctrl+C, then exit).

### 18:41 - pasted output, server over SSH (left window)
```
another_duppy@yougotserved:~$ timeout 10m python3 -m http.server 8080 -d "$(mktemp -d)"
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```
Result: practice target running, stops itself about 18:51. Next: right window Ctrl+C then exit, to get back to a Dell prompt.

### 18:42 - pasted output, right window
```
The authenticity of host '192.168.XXX.XXX (192.168.XXX.XXX)' can't be established.
ED25519 key fingerprint is: SHA256:FgekbJDu4Le1SMo51kkgiikgC8Msooph2PzVX0+UJ/Y
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yesexit
Please type 'yes', 'no' or the fingerprint:
```
Result: the old question was not canceled first, so "exit" was added to "yes". Harmless. Next: answer no, then exit.

### 18:43 - user message
"there"
Result: right window is back at the Dell prompt (reported, no output pasted). Next: Test-NetConnection to port 8080 from the Dell; should fail because the firewall blocks it. Target stops about 18:51.

### 18:44 - pasted output, Dell PowerShell (right window)
```
logout
Connection to 192.168.XXX.XXX closed.
PS C:\Users\Studio One> Test-NetConnection 192.168.XXX.XXX -Port 8080
WARNING: TCP connect to (192.168.XXX.XXX : 8080) failed


ComputerName           : 192.168.XXX.XXX
RemoteAddress          : 192.168.XXX.XXX
RemotePort             : 8080
InterfaceAlias         : Ethernet
SourceAddress          : 192.168.XXX.XXX
PingSucceeded          : True
PingReplyDetails (RTT) : 0 ms
TcpTestSucceeded       : False



PS C:\Users\Studio One>
```
Result: RE-TEST PASSED. Port 8080 was in use on the server but blocked from the Dell; SSH still works. Finding #2 (no firewall) CLOSED: proven 18:31, enabled 18:34, login tested 18:38, made permanent 18:39, block tested 18:44.
Next: stop the practice target (Ctrl+C), plug the Seagate into the Mac mini, list drives with lsblk (read-only). Do NOT format the Seagate.

### 18:48 - pasted output, server over SSH (left window), Seagate plugged into the Mac mini
```
another_duppy@yougotserved:~$ lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL,MOUNTPOINTS
NAME     SIZE FSTYPE   LABEL                     MODEL            MOUNTPOINTS
loop0   66.8M squashfs                                            /snap/core24/1643
loop1   50.1M squashfs                                            /snap/snapd/27710
loop2    1.5M squashfs                                            /snap/hwctl/123
sda    233.8G                                    APPLE SSD SM0256
├─sda1     1G vfat                                                /boot/efi
└─sda2 232.7G ext4                                                /
sdb      3.6T                                    BUP Mac SL
├─sdb1   200M vfat     EFI
└─sdb2   3.6T hfsplus  Seagate Backup Plus Drive
another_duppy@yougotserved:~$
```
Result: Seagate detected as sdb; files are on sdb2 (hfsplus), not mounted. Practice target stopped (prompt is back). Next: open sdb2 read-only at /mnt/seagate and list the top folders.

### 18:49 - pasted output (attached text file), server over SSH (left window)
```
Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


Last login: Wed Dec 30 23:19:06 2026 from 192.168.XXX.XXX
another_duppy@yougotserved:~$ sudo systemctl stop ufw-undo.timer; systemctl list-timers --all | grep ufw-undo; sudo ufw status verbose
[sudo: authenticate] Password:
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.XXX.XXX/24

another_duppy@yougotserved:~$ timeout 10m python3 -m http.server 8080 -d "$(mktemp -d)"
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
^C
Keyboard interrupt received, exiting.
another_duppy@yougotserved:~$ lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL,MOUNTPOINTS
NAME     SIZE FSTYPE   LABEL                     MODEL            MOUNTPOINTS
loop0   66.8M squashfs                                            /snap/core24/1643
loop1   50.1M squashfs                                            /snap/snapd/27710
loop2    1.5M squashfs                                            /snap/hwctl/123
sda    233.8G                                    APPLE SSD SM0256
├─sda1     1G vfat                                                /boot/efi
└─sda2 232.7G ext4                                                /
sdb      3.6T                                    BUP Mac SL
├─sdb1   200M vfat     EFI
└─sdb2   3.6T hfsplus  Seagate Backup Plus Drive
another_duppy@yougotserved:~$ sudo mkdir -p /mnt/seagate && sudo mount -t hfsplus -o ro /dev/sdb2 /mnt/seagate && ls -l /mnt/seagate
total 888696
drwxr-xr-x  1 99   99         12 Mar 23  2017 ' old phone'
drwxr-xr-x  1 99   99         32 Dec 28  2019 '1001 Sound Effects'
-rwxr-----  1 99   99    5008210 Jul  9  2017 '11 - Jurassic Park - Prod By [Flowzz Beatzz].mp3'
-rwxr-----+ 1 99   99      63296 May 10  2017  11150735_831833723571031_9192134883412908755_n.jpg
drwxrwxrwx  1 99   99          8 Dec 13  2020  1LifeTaLive
drwxrwxrwx  1 99   99         39 Dec 22  2025 'Audio Files'
-rwxr-xr-x  1 99   99         32 Jul 16  2012  Autorun.inf
-rw-r--r--  1 root root   300733 Jun  4  2015  BackupPlus.ico
drwxr-xr-x+ 1 root root        6 Oct  7 21:05  Backups.backupdb
-rw-rw-rw-  1 99   99   87322756 Sep  7  2017 'Bad Guy.wav'
-rw-rw-rw-+ 1 99   99   87322756 Sep  7  2017 'Bad Guy2.wav'
-rw-rw-rw-+ 1 99   99   87322756 Sep 11  2017 'Bad Guyz.wav'
drwxrwxrwx  1 99   99          8 Nov  3  2018  Bankroll
-rw-rw-rw-  1 99   99   20469176 Mar 15  2017  Bay.L.wav
-rw-rw-rw-  1 99   99   20469176 Mar 15  2017  Bay.R.wav
-rw-r--r--+ 1 99   99    1424117 Mar 15  2017  Bay.mp3
-rw-rw-rw-  1 99   99     122745 Nov 17  2017 'Big screens.ptf'
-rw-rw-rw-  1 99   99     120900 Dec 21  2019 'Black Ty track.ptf'
drwxr-xr-x+ 1 99   99         50 Oct  8 03:12 'Born Justice'
drwxr-xr-x  1 99   99          5 Jan 24  2017 'Cee Life'
drwxr-xr-x  1 99   99         10 Dec 22  2017  CliffBeatz
drwxrwxrwx  1 99   99          8 Jul 19 21:02 'Copy of Copy of All Lies'
drwxrwxrwx  1 99   99          8 Nov 18 05:45 'Copy of Copy of Toppinparty'
drwxrwxrwx  1 99   99          7 Apr  3  2017 'Copy of Copy of ondemphones'
drwxrwxrwx  1 99   99          7 Oct  8 03:15 'Copy of CopyofBlowindaMoney'
-rw-rw-rw-  1 99   99     144835 Dec 28  2019 'Copy of Wat it is.recovered.ptf'
drwxr-xr-x  1 99   99          7 Oct  8 03:16 'Copy of scary sight dilla   apr 11 2022'
-rw-rw-rw-  1 99   99   56575810 Sep 23  2017 'Dee Dilla-Newz.wav'
drwxrwxrwx  1 99   99          5 Sep 24  2018  Desktop
-rwxr-----  1 99   99   10037934 Apr  2  2017 'Did Ta Me.mp3'
drwxr-xr-x+ 1 99   99         10 Oct  7  2017 'Dilla Tape MIX2'
drwxrwxrwx  1 99   99         10 Sep 29 04:40 'Dilla&Kimbo'
-rw-rw-rw-+ 1 99   99     112800 Jan 20  2019 'Dilla-JonBoi Beat.ptf'
-rw-rw-rw-  1 99   99   16629892 Apr  3  2017  English.L.wav
-rw-rw-rw-  1 99   99   16629892 Apr  3  2017  English.R.wav
drwxrwxrwx  1 99   99          4 Jun 26  2018 'Fade Files'
drwxr-xr-x  1 99   99          9 Oct 11 23:35 'Frank Largos'
drwxrwxrwx  1 99   99         11 Oct  8 00:01 'From Da O'
drwxr-xr-x+ 1 99   99         14 Oct  8 00:09 'GMG Podcas test run.fcpbundle'
-rw-rw-rw-  1 99   99     105033 Mar  9  2018 'Get It Up.ptf'
-rw-r--r--  1 99   99      42062 Feb 16  2021 'Get It Up.ptf.zip'
-rw-r--r--+ 1 99   99    2740522 Oct 13  2017 'Gummo snip.mp3'
-rw-rw-rw-  1 99   99     120282 Jan 29  2017 'Gutta ft. dilla.bak.00.ptf'
drwxrwxrwx  1 99   99         11 Oct  7 21:02 'I jus'
-rwxr-----+ 1 99   99    3282250 Oct 10  2017  IMG_02091.jpg
drwxr-xr-x  1 99   99      16616 Oct  9 15:32 'Iphone16 Photos '
drwx------+ 1 501  root       17 Oct  3 09:29 'Kandies App'
-rw-rw-rw-+ 1 99   99     143268 Jun 27  2018  Kimbo-MILF.ptf
drwx------  1 99   99         37 Oct 11  2017 'Let It Go(Snip) by BDE_DeeDilla _ BDE Dee Dilla _ Free Listening on SoundCloud_files'
-rw-rw-rw-  1 99   99     125766 Apr 25  2018  Life.ptf
drwxr-xr-x  1 501  root       15 Dec 30 07:11  MacMini-Backup-2026-12-30
drwxr-xr-x  1 99   99         68 Oct  8 03:37  Mentalz
-rw-rw-rw-+ 1 99   99   53404804 Sep  7  2017 'Mood Ruff.wav'
-rw-rw-rw-  1 99   99   53404804 Sep  6  2017  Mood.wav
drwxrwxrwx  1 99   99          8 Oct  7 21:49  Never
drwxrwxrwx  1 99   99          6 Sep 21  2017  Newz
-rw-rw-rw-  1 99   99   53404804 Sep  5  2017 'Newz Ruff 2.wav'
-rw-rw-rw-  1 99   99   53404804 Sep  5  2017 'Newz Ruff.wav'
drwxrwxrwx  1 99   99          9 Sep 15  2018  Newz2
drwxrwxrwx  1 99   99         11 Oct  7 02:18 'No English'
-rw-rw-rw-  1 99   99   61908484 Apr  3  2017 'On Dem Phones Snip.wav'
drwxr-xr-x  1 99   99         40 Jan 24  2017 'Phone Music'
drwxr-xr-x  1 99   99         48 Jun 25  2016  Pics
-rw-r--r--  1 99   99      13906 Mar 29  2018 'Pip Program copy.docx'
-rw-r--r--  1 99   99        775 Mar 29  2018 'Pip Program.rtf'
drwxrwxrwx  1 99   99          3 Jun 25  2016 'Plug-In Settings'
drwxrwxrwx  1 99   99         53 Oct 13 22:58 'Pro Tools Tracks'
-rw-rw-rw-  1 99   99     142347 May  6  2018 'Queen Cee-Great.ptf'
-rw-rw-rw-  1 99   99   58207336 Apr 27  2018 'Queen Cee-Nice 4 Wat.wav'
-rw-rw-rw-  1 99   99      92248 Feb 10  2018  RUN.ptf
drwxrwxrwx  1 99   99         11 Oct  8 00:11  Raw
drwxr-xr-x  1 99   99         23 May 13  2022 'SESSIONS AT MAGICS'
drwxr-xr-x  1 99   99          3 Sep 16  2015  Seagate
drwxrwxrwx  1 99   99        150 Oct  8 23:41 'Session File Backups'
-rw-r--r--  1 root root 19286784 Jun  3  2015  Set_Up.exe
drwxrwxrwx  1 99   99          6 Oct  7  2017 'Show mix finale'
drwxr-xr-x  1 99   99          9 May 15  2017  Steelz
drwxrwxrwx  1 99   99          3 Jun 17  2016  TheVolumeSettingsFolder
-rw-rw-rw-+ 1 99   99   55306846 Sep  5  2017 'WL HouseParty.wav'
drwxr-xr-x+ 1 99   99         18 May  2  2022  WWST
-rw-r--r--+ 1 root root  1146400 Jan  8  2015  Warranty.pdf
-rw-r--r--+ 1 99   99    3940526 Nov 19  2017 'Wat It Is Ruff 1.mp3'
-rw-r--r--  1 99   99    5005573 Oct  8 00:15  WaveCache.wfm
-rw-rw-rw-  1 99   99   55306846 Sep  5  2017 'Whole Life Ruff.wav'
drwxrwxrwx  1 99   99         16 Nov 20  2017 'beatz clif'
-rw-r--r--+ 1 99   99     351104 Oct 12  2017 'big check PT8.ptf'
-rw-r--r--  1 99   99     113705 Feb 16  2021 'big check PT8.ptf.zip'
drwxrwxrwx  1 99   99         16 Nov 27 19:42  cheef
drwxrwxrwx  1 99   99          4 Oct  7 23:58 'dee dilla'
drwxrwxrwx  1 99   99          7 Nov  7 01:01 'down 4 my'
-rw-rw-rw-+ 1 99   99     139797 Aug 20  2018 'herbo flo.ptf'
-rw-r--r--  1 99   99   18573200 Dec 13  2020 'mask off vocalss.wav'
drwxrwxrwx  1 99   99         10 Nov 11 22:40  sesssss
-rw-rw-rw-  1 99   99         20 May  6  2018  smsdTQVFgwpcJCQX
-rw-r--r--  1 99   99        493 Feb 15  2021  smsdTQVFgwpcJCQX.zip
-rwxr-xr-x+ 1 root root   115716 May 11  2015  tmbootpicker.efi
drwxrwxrwx  1 99   99         10 Dec 22  2017  trail
drwxrwxrwx  1 99   99          5 Oct 11 23:38  ttryout
drwx------+ 1 99   99         19 Mar 29  2024  wetransfer_video-shots_2024-03-16_1156
another_duppy@yougotserved:~$
```
Result: Seagate opened read-only at /mnt/seagate. MacMini-Backup-2026-12-30 is there, plus the older music sessions, photos and an older Backups.backupdb folder. Privacy note: this list shows personal file names; ask before sharing the appendix with anyone.
Limit: Linux does not safely write to journaled HFS+, so the Seagate stays read-only for now.
Next: compare Seagate used space with free space on the internal drive (df -h), to see whether a second copy fits there.

### 18:52 - user message
"No, I don't wanna do that. I've already discussed in this chat that I was going to purchase another external hard drive so I have other plans for the Mac mini."
Decision: do NOT copy the Seagate to the internal drive. User will buy another external drive for the second copy and has other plans for the Mac mini's own drive. df check not run. Seagate stays read-only and unformatted until then.
Next: install Samba so the Dell can open the Seagate as a read-only shared folder.

### 18:56 - pasted output (attached text file), server over SSH: sudo apt install samba
```
Installing dependencies:
  libavahi-client3      libldb2        liburing2      python3-talloc    samba-libs
  libavahi-common-data  libtalloc2     libwbclient0   python3-tdb       tdb-tools
  libavahi-common3      libtdb1        python3-ldb    samba-common
  libcups2t64           libtevent0t64  python3-samba  samba-common-bin

Suggested packages:
  cups-common  winbind         samba-vfs-glusterfs  heimdal-clients
  ctdb         samba-vfs-ceph  attr

Summary:
  Upgrading: 0, Installing: 19, Removing: 0, Not Upgrading: 0
  Download size: 13.4 MB
  Space needed: 60.6 MB / 224 GB available

Continue? [Y/n] y
Get:1 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libavahi-common-data amd64 0.8-18ubuntu1.1.26.04.1 [27.3 kB]
Get:2 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libavahi-common3 amd64 0.8-18ubuntu1.1.26.04.1 [23.6 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libavahi-client3 amd64 0.8-18ubuntu1.1.26.04.1 [27.2 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libcups2t64 amd64 2.4.16-1ubuntu1.6 [271 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libtalloc2 amd64 2:2.6.0+samba4.23.6+dfsg-1ubuntu2.8 [56.4 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libtdb1 amd64 2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8 [75.1 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libtevent0t64 amd64 2:0.17.1+samba4.23.6+dfsg-1ubuntu2.8 [41.9 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libldb2 amd64 2:2.11.0+samba4.23.6+dfsg-1ubuntu2.8 [150 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu resolute/main amd64 liburing2 amd64 2.14-1 [25.4 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 libwbclient0 amd64 2:4.23.6+dfsg-1ubuntu2.8 [62.8 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-ldb amd64 2:2.11.0+samba4.23.6+dfsg-1ubuntu2.8 [41.7 kB]
Get:12 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 samba-libs amd64 2:4.23.6+dfsg-1ubuntu2.8 [6,650 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-tdb amd64 2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8 [16.7 kB]
Get:14 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-talloc amd64 2:2.6.0+samba4.23.6+dfsg-1ubuntu2.8 [14.5 kB]
Get:15 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-samba amd64 2:4.23.6+dfsg-1ubuntu2.8 [3,232 kB]
Get:16 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 samba-common all 2:4.23.6+dfsg-1ubuntu2.8 [52.8 kB]
Get:17 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 samba-common-bin amd64 2:4.23.6+dfsg-1ubuntu2.8 [1,413 kB]
Get:18 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 samba amd64 2:4.23.6+dfsg-1ubuntu2.8 [1,239 kB]
Get:19 http://us.archive.ubuntu.com/ubuntu resolute-updates/main amd64 tdb-tools amd64 2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8 [28.1 kB]
Fetched 13.4 MB in 1s (14.9 MB/s)
Selecting previously unselected package libavahi-common-data:amd64.
(Reading database… 139688 files and directories currently installed.)
Preparing to unpack …/00-libavahi-common-data_0.8-18ubuntu1.1.26.04.1_amd64.deb…
Unpacking libavahi-common-data:amd64 (0.8-18ubuntu1.1.26.04.1)…
Selecting previously unselected package libavahi-common3:amd64.
Preparing to unpack …/01-libavahi-common3_0.8-18ubuntu1.1.26.04.1_amd64.deb…
Unpacking libavahi-common3:amd64 (0.8-18ubuntu1.1.26.04.1)…
Selecting previously unselected package libavahi-client3:amd64.
Preparing to unpack …/02-libavahi-client3_0.8-18ubuntu1.1.26.04.1_amd64.deb…
Unpacking libavahi-client3:amd64 (0.8-18ubuntu1.1.26.04.1)…
Selecting previously unselected package libcups2t64:amd64.
Preparing to unpack …/03-libcups2t64_2.4.16-1ubuntu1.6_amd64.deb…
Unpacking libcups2t64:amd64 (2.4.16-1ubuntu1.6)…
Selecting previously unselected package libtalloc2:amd64.
Preparing to unpack …/04-libtalloc2_2%3a2.6.0+samba4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking libtalloc2:amd64 (2:2.6.0+samba4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package libtdb1:amd64.
Preparing to unpack …/05-libtdb1_2%3a1.4.14+samba4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking libtdb1:amd64 (2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package libtevent0t64:amd64.
Preparing to unpack …/06-libtevent0t64_2%3a0.17.1+samba4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking libtevent0t64:amd64 (2:0.17.1+samba4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package libldb2:amd64.
Preparing to unpack …/07-libldb2_2%3a2.11.0+samba4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking libldb2:amd64 (2:2.11.0+samba4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package liburing2:amd64.
Preparing to unpack …/08-liburing2_2.14-1_amd64.deb…
Unpacking liburing2:amd64 (2.14-1)…
Selecting previously unselected package libwbclient0:amd64.
Preparing to unpack …/09-libwbclient0_2%3a4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking libwbclient0:amd64 (2:4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package python3-ldb.
Preparing to unpack …/10-python3-ldb_2%3a2.11.0+samba4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking python3-ldb (2:2.11.0+samba4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package samba-libs:amd64.
Preparing to unpack …/11-samba-libs_2%3a4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking samba-libs:amd64 (2:4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package python3-tdb.
Preparing to unpack …/12-python3-tdb_2%3a1.4.14+samba4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking python3-tdb (2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package python3-talloc:amd64.
Preparing to unpack …/13-python3-talloc_2%3a2.6.0+samba4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking python3-talloc:amd64 (2:2.6.0+samba4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package python3-samba.
Preparing to unpack …/14-python3-samba_2%3a4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking python3-samba (2:4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package samba-common.
Preparing to unpack …/15-samba-common_2%3a4.23.6+dfsg-1ubuntu2.8_all.deb…
Unpacking samba-common (2:4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package samba-common-bin.
Preparing to unpack …/16-samba-common-bin_2%3a4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking samba-common-bin (2:4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package samba.
Preparing to unpack …/17-samba_2%3a4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking samba (2:4.23.6+dfsg-1ubuntu2.8)…
Selecting previously unselected package tdb-tools.
Preparing to unpack …/18-tdb-tools_2%3a1.4.14+samba4.23.6+dfsg-1ubuntu2.8_amd64.deb…
Unpacking tdb-tools (2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8)…
Setting up libtdb1:amd64 (2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8)…
Setting up samba-common (2:4.23.6+dfsg-1ubuntu2.8)…
Creating config file /etc/samba/smb.conf with new version
Setting up libwbclient0:amd64 (2:4.23.6+dfsg-1ubuntu2.8)…
Setting up libtalloc2:amd64 (2:2.6.0+samba4.23.6+dfsg-1ubuntu2.8)…
Setting up python3-tdb (2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8)…
Setting up libavahi-common-data:amd64 (0.8-18ubuntu1.1.26.04.1)…
Setting up tdb-tools (2:1.4.14+samba4.23.6+dfsg-1ubuntu2.8)…
update-alternatives: using /usr/bin/tdbbackup.tdbtools to provide /usr/bin/tdbbackup (tdbbackup) in auto mode
Setting up liburing2:amd64 (2.14-1)…
Setting up libtevent0t64:amd64 (2:0.17.1+samba4.23.6+dfsg-1ubuntu2.8)…
Setting up python3-talloc:amd64 (2:2.6.0+samba4.23.6+dfsg-1ubuntu2.8)…
Setting up libavahi-common3:amd64 (0.8-18ubuntu1.1.26.04.1)…
Setting up libldb2:amd64 (2:2.11.0+samba4.23.6+dfsg-1ubuntu2.8)…
Setting up libavahi-client3:amd64 (0.8-18ubuntu1.1.26.04.1)…
Setting up samba-libs:amd64 (2:4.23.6+dfsg-1ubuntu2.8)…
Setting up python3-ldb (2:2.11.0+samba4.23.6+dfsg-1ubuntu2.8)…
Setting up libcups2t64:amd64 (2.4.16-1ubuntu1.6)…
Setting up python3-samba (2:4.23.6+dfsg-1ubuntu2.8)…
Setting up samba-common-bin (2:4.23.6+dfsg-1ubuntu2.8)…
Setting up samba (2:4.23.6+dfsg-1ubuntu2.8)…
Created symlink '/etc/systemd/system/smb.service' → '/usr/lib/systemd/system/smbd.service'.
Created symlink '/etc/systemd/system/multi-user.target.wants/smbd.service' → '/usr/lib/systemd/system/smbd.service'.
Created symlink '/etc/systemd/system/nmb.service' → '/usr/lib/systemd/system/nmbd.service'.
Created symlink '/etc/systemd/system/multi-user.target.wants/nmbd.service' → '/usr/lib/systemd/system/nmbd.service'.
Processing triggers for ufw (0.36.2-9build1)…
Processing triggers for man-db (2.13.1-1build1)…
Processing triggers for libc-bin (2.43-2ubuntu2.9)…
Scanning processes...
Scanning processor microcode...
Scanning linux images...

Running kernel seems to be up-to-date.

The processor microcode seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
another_duppy@yougotserved:~$
```
Result: Samba 4.23.6 installed with 18 supporting packages, no errors. smbd and nmbd start at boot; firewall still blocks file sharing from the network. User did not say what the other plans for the Mac mini are yet.
Next: back up /etc/samba/smb.conf before editing. Then add a read-only share. Watch for: some Seagate files are owner-only (user 99, 501 or root), so the share must account for that.

### 18:58 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo cp -p /etc/samba/smb.conf /etc/samba/smb.conf.original && ls -l /etc/samba/
total 28
-rw-r--r-- 1 root root    8 Mar 18  2026 gdbcommands
-rw-r--r-- 1 root root 9164 Dec 16 16:08 smb.conf
-rw-r--r-- 1 root root 9164 Dec 16 16:08 smb.conf.original
another_duppy@yougotserved:~$
```
Result: Samba settings backed up, both 9164 bytes. Next: add the [seagate] read-only share to the end of smb.conf, then check with testparm.

### 18:59 - pasted output, server over SSH (command line cut off at the start in the paste)
```
rs = another_duppy\n   force user = root\n   read only = yes\n   guest ok = no\n' | sudo tee -a /etc/samba/smb.conf

[seagate]
   path = /mnt/seagate
   valid users = another_duppy
   force user = root
   read only = yes
   guest ok = no
another_duppy@yougotserved:~$
```
Result: [seagate] section added to smb.conf, not active yet. Next: testparm -s check, then Samba password, restart, firewall rule for 445 from the home network.

### 19:00 - pasted output, server over SSH: testparm -s (only the end was pasted)
```
[seagate]
        force user = root
        path = /mnt/seagate
        valid users = another_duppy
another_duppy@yougotserved:~$
```
Result: settings file loads and the share reads back correctly. The "Loaded services file OK" line was not in the paste. Next: user sets a Samba password with smbpasswd -a (typed by user, never recorded).

### 19:07 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo smbpasswd -a another_duppy
New SMB password:
Retype new SMB password:
Mismatch - password unchanged.
Unable to get new password.
another_duppy@yougotserved:~
```
Result: the two entries did not match (first try). Nothing was changed. Asked user to run it again.

### 19:08 - pasted output, server over SSH: sudo smbpasswd -a another_duppy (second try)
```
Added user another_duppy.
another_duppy@yougotserved:~$
```
Result: Samba password set (not recorded). Next: restart smbd, wait 2 seconds, confirm active. Then allow port 445 from 192.168.XXX.XXX/24.

### 19:09 - user report, server over SSH: restart smbd; is-active
```
active
```
Result: Samba running with the seagate share. Next: allow tcp 445 from 192.168.XXX.XXX/24 in the firewall (adding an allow rule cannot lock out SSH, so no rollback timer needed).

### 19:10 - pasted output, server over SSH: allow tcp 445 from the home network, then ufw status
```
445 && sudo ufw status
Rule added
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       192.168.XXX.XXX/24
445/tcp                    ALLOW       192.168.XXX.XXX/24
```
Result: firewall allows only SSH (22) and file sharing (445), both from the home network only. Next: open \\192.168.XXX.XXX\seagate from the Dell, then test that writing is refused.

### 19:13 - photo (20261231_001303.jpeg), no text
Dell screen: Windows Security box "Enter network credentials / Enter your credentials to connect to: 192.168.XXX.XXX", both boxes empty, "Remember my credentials" unchecked, yellow text "Access is denied." Blank File Explorer window still loading behind it.
Reading: the Dell reached the server through port 445. Not known yet whether the user had already typed the name and password. Likely cause if not: Windows first tried its own account by itself, and the share only allows another_duppy.
Photo note: blur or crop the printed lab pages on the left before sharing.
Next: type the user name and shared folder password in this box; if denied again, read the Samba log on the server.

### 19:18 - user message
"The Seagate file opened"
Result: the Seagate share opens on the Dell in File Explorer after signing in as another_duppy. MAIN GOAL REACHED: Seagate files reachable from the Dell over the network. Problem "Access is denied" box at 19:13 cleared by signing in.
Next: write test from the Dell (New-Item on the share) must be refused, to prove the backup cannot be changed over the network. Still to do: open the drive automatically at boot, reserve the address, time zone.

### 19:28 - photo (20261231_002823.jpeg), no text
Left window (server): smbpasswd "Added user another_duppy.", smbd restart "active", ufw rules 22/tcp and 445/tcp ALLOW from 192.168.XXX.XXX/24.
Right window (Dell), new output:
```
PS C:\Users\Studio One> New-Item -ItemType File -Path "\\192.168.XXX.XXX\seagate\write-test.txt"
New-Item : Access to the path '\\192.168.XXX.XXX\seagate\write-test.txt' is denied.
At line:1 char:1
+ New-Item -ItemType File -Path "\\192.168.XXX.XXX\seagate\write-test.txt ...
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : PermissionDenied: (\\192.168.XXX.XXX\seagate\write-test.txt:String) [New-Item], UnauthorizedAccessException
    + FullyQualifiedErrorId : NewItemUnauthorizedAccessError,Microsoft.PowerShell.Commands.NewItemCommand

PS C:\Users\Studio One>
```
Also visible: "Please type 'yes', 'no' or the fingerprint: no / Host key verification failed. / exit / logout" from 18:43.
Result: WRITE TEST PASSED. The Seagate cannot be changed over the network.
Photo note: blur or crop the printed lab pages on the left and top before sharing.
Next: back up /etc/fstab and get the UUID of sdb2, then add a read-only nofail line so the drive opens at boot.

### 19:30 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo cp -p /etc/fstab /etc/fstab.original && cat /etc/fstab && sudo blkid /dev/sdb2
[sudo: authenticate] Password:
sudo: Authentication failed, try again.
[sudo: authenticate] Password:
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/sda2 during curtin installation
/dev/disk/by-uuid/5e060fe4-aadf-4169-8e60-9462ceb7d631 / ext4 defaults 0 1
# /boot/efi was on /dev/sda1 during curtin installation
/dev/disk/by-uuid/91F0-0833 /boot/efi vfat defaults 0 1
/swap.img       none    swap    sw      0       0
/dev/sdb2: UUID="1ff27802-000b-3538-9c5c-cce5fadb83a1" BLOCK_SIZE="8192" LABEL="Seagate Backup Plus Drive" TYPE="hfsplus" PARTLABEL="Seagate Backup Plus Drive" PARTUUID="e024705e-793d-4b98-b4ba-9e606e6857ab"
another_duppy@yougotserved:~$
```
Result: fstab backed up to fstab.original; Seagate UUID found. One mistyped server password, second try worked. Next: add the Seagate line (ro,nofail) to fstab, then findmnt --verify before any reboot.

### 19:31 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ echo 'UUID=1ff27802-000b-3538-9c5c-cce5fadb83a1 /mnt/seagate hfsplus ro,nofail 0 0' | sudo tee -a /etc/fstab
UUID=1ff27802-000b-3538-9c5c-cce5fadb83a1 /mnt/seagate hfsplus ro,nofail 0 0
another_duppy@yougotserved:~$
```
Result: Seagate line added to fstab, ID matches blkid. Next: daemon-reload and findmnt --verify, then a real reboot test.

### 19:31 - pasted output, server over SSH (new lines only)
```
another_duppy@yougotserved:~$ sudo systemctl daemon-reload && sudo findmnt --verify
none
   [W] non-bind mount source /swap.img is a directory or regular file

0 parse errors, 0 errors, 1 warning
another_duppy@yougotserved:~$
```
Result: 0 errors. The one warning is about Ubuntu's own swap file line, not the Seagate line. Next: reboot test (SSH, firewall, Seagate and Samba should all come back by themselves).

### 19:38 - pasted output, Dell to server after sudo reboot
```
Last login: Wed Dec 30 23:38:40 2026 from 192.168.XXX.XXX
another_duppy@yougotserved:~$
```
Result: logged back in with the key after the restart, same address. Next: check that the Seagate, Samba and the firewall came back by themselves.

### 19:39 - pasted output, server over SSH (command line cut off at the start in the paste)
```
e; sudo ufw status
 00:39:02 up 6 min,  1 user,  load average: 0.11, 0.11, 0.07
active
active
[sudo: authenticate] Password:
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       192.168.XXX.XXX/24
445/tcp                    ALLOW       192.168.XXX.XXX/24

another_duppy@yougotserved:~$
```
Result: SSH, Samba and the firewall came back by themselves (up 6 min, so started about 19:33). PROBLEM: findmnt printed nothing, so the Seagate did NOT open at boot. Cause not known yet. nofail worked as intended: the server still started. Next: read-only look at the mount unit status, the kernel messages and lsblk.

### 19:44 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS; sudo journalctl -b --no-pager | grep -iE 'seagate|hfsplus|1ff27802|usb.*(disconnect|error|reset)'
NAME     SIZE FSTYPE   UUID                                 MOUNTPOINTS
loop0   66.8M squashfs                                      /snap/core24/1643
loop1    1.5M squashfs                                      /snap/hwctl/123
loop2   50.1M squashfs                                      /snap/snapd/27710
loop3    1.5M squashfs                                      /snap/hwctl/146
sda    233.8G
├─sda1     1G vfat     91F0-0833                            /boot/efi
└─sda2 232.7G ext4     5e060fe4-aadf-4169-8e60-9462ceb7d631 /
Dec 31 00:32:44 yougotserved systemd[1]: Expecting device dev-disk-by\x2duuid-1ff27802\x2d000b\x2d3538\x2d9c5c\x2dcce5fadb83a1.device - /dev/disk/by-uuid/1ff27802-000b-3538-9c5c-cce5fadb83a1...
Dec 31 00:32:46 yougotserved kernel: usb 1-3.1: USB disconnect, device number 6
Dec 31 00:32:46 yougotserved kernel: usb 1-3.2: USB disconnect, device number 7
Dec 31 00:34:14 yougotserved systemd[1]: dev-disk-by\x2duuid-1ff27802\x2d000b\x2d3538\x2d9c5c\x2dcce5fadb83a1.device: Job dev-disk-by\x2duuid-1ff27802\x2d000b\x2d3538\x2d9c5c\x2dcce5fadb83a1.device/start timed out.
Dec 31 00:34:14 yougotserved systemd[1]: Timed out waiting for device dev-disk-by\x2duuid-1ff27802\x2d000b\x2d3538\x2d9c5c\x2dcce5fadb83a1.device - /dev/disk/by-uuid/1ff2780
-000b-3538-9c5c-cce5fadb83a1.
Dec 31 00:34:14 yougotserved systemd[1]: Dependency failed for mnt-seagate.mount - /mnt/seagate.
Dec 31 00:34:14 yougotserved systemd[1]: mnt-seagate.mount: Job mnt-seagate.mount/start failed with result 'dependency'.
Dec 31 00:34:14 yougotserved systemd[1]: dev-disk-by\x2duuid-1ff27802\x2d000b\x2d3538\x2d9c5c\x2dcce5fadb83a1.device: Job dev-disk-by\x2duuid-1ff27802\x2d000b\x2d3538\x2d9c5c\x2dcce5fadb83a1.device/start failed with result 'timeout'.
another_duppy@yougotserved:~$
```
Result: the fstab line is fine; the server waited 90 seconds for the right ID. The Seagate is not in the drive list at all, 12 minutes after startup, so this is not just a slow start. Two USB items (1-3.1, 1-3.2) disconnected at 00:32:46 UTC; not known what they are, possibly the Mac's built-in Bluetooth. Next: lsusb to see whether the Seagate shows up on USB. Light status and whether it is still plugged in: asked, not answered yet.

### 19:45 - user message
"The Mac mini is at the login screen maybe I should login on the Mac mini"
Answer given: no login needed; the drive list is handled at startup, before anyone logs in, and the SSH login is the same account. Still waiting for lsusb output, light status and power cord answer.

### 19:45 - user message (second)
"She gate light is on and it's plugged up to Mac mini" (Seagate)
Result: the Seagate has power and is plugged into the Mac mini. Still to come: lsusb output. If no Seagate line: unplug, wait 10 seconds, plug into a different USB port, and check lsblk. Safe to unplug because it is not mounted.

### 19:46 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 002: ID 046d:c31c Logitech, Inc. Keyboard K120
Bus 001 Device 003: ID 093a:2510 Pixart Imaging, Inc. Optical Mouse
Bus 001 Device 004: ID 0a5c:4500 Broadcom Corp. BCM2046B1 USB 2.0 Hub (part of BCM2046 Bluetooth)
Bus 001 Device 005: ID 05ac:8242 Apple, Inc. Built-in IR Receiver
Bus 001 Device 008: ID 05ac:8289 Apple, Inc. Bluetooth Host Controller
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
another_duppy@yougotserved:~$
```
Result: the Seagate is not on USB at all, although its light is on. The 1-3.1 and 1-3.2 disconnects at startup look like part of the built-in Bluetooth hub, not the Seagate. User did not say whether the cable was moved. Next: unplug 10 seconds, plug into a different port, check lsblk.

### 19:47 - user message
"I never touched the sea gate. The sea gate is still plugged in"
Result: the Seagate was never moved, so it dropped off USB across the restart by itself. Not a user mistake. Next: unplug it from the Mac mini, wait 10 seconds, plug into a different port, check lsblk.

### 19:49 - pasted output, server over SSH, after unplugging and replugging the Seagate
```
other_duppy@yougotserved:~$ lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
NAME     SIZE FSTYPE   LABEL                     MOUNTPOINTS
loop0   66.8M squashfs                           /snap/core24/1643
loop1    1.5M squashfs                           /snap/hwctl/123
loop2   50.1M squashfs                           /snap/snapd/27710
loop3    1.5M squashfs                           /snap/hwctl/146
sda    233.8G
├─sda1     1G vfat                               /boot/efi
└─sda2 232.7G ext4                               /
sdb      3.6T
├─sdb1   200M vfat     EFI
└─sdb2   3.6T hfsplus  Seagate Backup Plus Drive
another_duppy@yougotserved:~$
```
Result: the Seagate is back after a replug; not mounted yet. Not known whether a different port was used. Next: sudo mount /mnt/seagate (tests the fstab line), findmnt, then a second reboot test. If it drops again, the problem is the drive not reconnecting on a restart.

### 19:50 - user message
"Yes, I plugged it into a different port. Now let's talk about the iPhone 16."
Result: Seagate moved to a different USB port. NOT done yet: sudo mount /mnt/seagate (no output received) and the second reboot test. Parked while the user talks about the iPhone 16. Asked what they want: open the server from the phone, move phone photos to the server, or the "Iphone16 Photos" folder on the Seagate.

### 19:50 - user message (second)
"Ignore the iPhone 16"
Result: iPhone topic dropped. Back to opening the Seagate with sudo mount /mnt/seagate, then the second reboot test.

### 19:50 - pasted output, server over SSH
```
another_duppy@yougotserved:~$ sudo mount /mnt/seagate && findmnt /mnt/seagate
TARGET       SOURCE    FSTYPE  OPTIONS
/mnt/seagate /dev/sdb2 hfsplus ro,relatime,umask=22,uid=0,gid=0,nls=utf8
another_duppy@yougotserved:~$
```
Result: the fstab line works; Seagate open read-only on the new USB port. Next: second reboot test with the drive left plugged in.

### 19:52 - pasted output, Dell to server after the second reboot
```
Last login: Thu Dec 31 00:35:24 2026 from 192.168.XXX.XXX
another_duppy@yougotserved:~$
```
Result: logged back in with the key. Next: check that the Seagate came back on the new USB port (uptime, lsblk, findmnt). Light behavior during restart asked, not answered yet.

### 19:52 - pasted output, server over SSH, after the second reboot
```
another_duppy@yougotserved:~$ uptime; lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS; findmnt /mnt/seagate
 00:52:25 up 1 min,  1 user,  load average: 0.52, 0.29, 0.11
NAME     SIZE FSTYPE   LABEL MOUNTPOINTS
loop0    1.5M squashfs       /snap/hwctl/123
loop1   66.8M squashfs       /snap/core24/1643
loop2   50.1M squashfs       /snap/snapd/27710
loop3    1.5M squashfs       /snap/hwctl/146
sda    233.8G
├─sda1     1G vfat           /boot/efi
└─sda2 232.7G ext4           /
another_duppy@yougotserved:~$
```
Result: FAILED A SECOND TIME, on a different USB port. The Seagate is missing again after a restart (checked 1 minute after startup). The port is not the cause. Seen twice, so stopped to explain before trying more. Next: read-only look at kernel USB messages.

### 19:53 - user message
"I would do that later. I'm gonna take me a nap. Don't leave my notes, please."
Result: session ends 19:53. Server left running with SSH, Samba and the firewall up; Seagate plugged in but not detected, so the shared folder is empty until it is replugged and mounted. USB log command not run yet.
