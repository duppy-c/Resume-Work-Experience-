# Lab Note: Mac Mini Home File Server, Session 3 (Restart Fix and Finishing Up)

**Date:** Wednesday, December 30, 2026
**Timezone:** America/New_York (Eastern)
**Status:** Setup finished and 46 GitHub repositories saved. The server is being shut down for now so its Ethernet cord can be used for another lab.

## Session Time

| Block | Start | End | Duration |
|---|---|---|---|
| 1 | 21:12 | 22:49 | 1 h 37 min |

- **Elapsed:** 1 h 37 min
- **Active:** 1 h 37 min. No breaks were declared, so none are subtracted.

**Whole project:** 2 h 59 min + 4 h 46 min + 1 h 37 min = **9 h 22 min** over three sessions.

## Goal

Stop the Seagate from dropping off when the server restarts, finish the last setup steps, and save copies of useful GitHub repositories.

## Setup

| Item | Details |
|---|---|
| Server | Late 2014 Mac mini, yougotserved, Ubuntu Server 26.04.1 LTS |
| Address | 192.168.XXX.XXX, now reserved in the router |
| Storage | Seagate Backup Plus 4 TB, read-only at /mnt/seagate, shared as seagate |
| Router | TP-Link Archer AX50 |
| Dell | Windows 10, PowerShell and File Explorer |

## Timeline

| Time | Event |
|---|---|
| 21:12 | Seagate back and open read-only |
| 21:13 | USB log: the drive never appeared at the 19:51 startup, with no errors |
| 21:15 | Third normal restart |
| 21:17 | Seagate missing again. USB controller reset did not bring it back |
| 21:20 | Full power off and on. Seagate light came on |
| 21:25 | Cause accepted: a restart does not cut the drive's power. No more checks |
| 21:27 | Restarted once with the hard power cycle setting (pci) |
| 21:32 | Hard power cycle setting made permanent |
| 21:44 | Next restart covered, server clock set to Eastern |
| 22:14 | Server's address reserved in the router. Setup finished |
| 22:37 | Trimmed the repository list from 51 to 46 |
| 22:46 | All 46 repositories downloaded, no failures |
| 22:47 | 7.5 GB used by the repositories, 202 GB still free |
| 22:49 | Decided to shut the server down for now and use its cord elsewhere |

## Problem Log

Numbers continue from sessions 1 and 2.

| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 17 | Seagate missing after a restart | 19:39 (session 2) | 21:32 | 1 h 53 min, including the 1 h 19 min between sessions | A normal restart does not cut the drive's power, so it never reconnects. Fixed with reboot=pci, which does a harder restart |

**How sure is this?** It failed on 3 out of 3 normal restarts, with no USB errors, and unplugging the drive always brought it back. The permanent setting was only to be saved if the files showed up after the 21:27 restart, and it was saved. No drive list was captured right after it, but at 22:47 the internal drive had moved from sda to sdb, which means another drive was found first at that startup. The Seagate is the only other drive. The saved version of the setting has not been through its own restart yet.

**What did not work:** resetting the USB controller, and moving to a different USB port.

## Security Findings / Hardening Done

Findings 1 to 4 from session 2 stay fixed. One new finding.

| # | Finding | Status |
|---|---|---|
| 5 | Dell runs Windows 10, past regular support | **Open.** Check Extended Security Updates enrollment |
| 6 | My three GitHub repositories downloaded with no login, so they are public. Two are the listed sources of my home router notes | **Open.** Decide whether to make them private or remove the network details |

**Good practices used**

| Practice | What was done | Result |
|---|---|---|
| Try it once before making it permanent | Tested the restart setting for one restart first | Nothing to undo if it had failed |
| Separate settings file | Put the setting in its own file | Original files not edited. Undo is deleting one file |
| Correct clock | Moved the server from UTC to Eastern | Log times match real time |

## Key Lessons

1. **A restart is not a power off.** Some devices only reconnect after their power is cut.
2. **No error is also a clue.** The log showed the drive never appeared, which is different from being rejected.
3. **Once the cause is clear, fix it.** Repeating checks costs time and adds nothing.
4. **A startup setting only counts after the next startup.** The running system had to be set separately.
5. **Reserve a server's address.** Otherwise its address can change and break SSH and shared folders.

## Future Assignment Ideas (my own systems only)

- Compare the USB log lines from a normal restart and a full power off.
- Write a short guide on when to use reboot and when to use poweroff.
- Make a one-page map of my home network with each reserved address.

## Open Items

- [ ] Get a second Ethernet cord and bring the server back online
- [ ] Decide whether AI-Build and Resume-Work-Experience- should be public
- [ ] **Buy the second external drive** (planned for about mid-January). Copy the Seagate onto it before reformatting anything. The Seagate still holds the only backup of the Mac mini files and the only copy of the flash drive's old files
- [ ] Then decide whether to reformat the Seagate for Linux, so the Dell can save files to it
- [ ] Remove leftover packages from the old kernel (apt autoremove)
- [ ] Check Windows 10 Extended Security Updates on the Dell (program runs to October 12, 2027)
- [ ] Optional: Ubuntu Pro (free for personal use, check the terms first)

## Next Steps

To bring the server back: plug in the Ethernet cord and the Seagate first, then press the power button. Then install any waiting updates. To open the files, press Windows key + R on the Dell and enter:

```text
\\192.168.XXX.XXX\seagate
```

If the Seagate ever goes missing after a restart, turn the server off and back on:

```bash
sudo poweroff
```

Wait for the light to go out, then press the power button.

## Photos That Need Blurring Before Posting

| Photo | What to blur |
|---|---|
| 21:29 Dell, Run box | Printed lab page on the left |

## Sources

- [Linux kernel: restart settings](https://kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-reboot)
- [Linux kernel mailing list: reboot=pci fixing a missing device](https://lore.kernel.org/all/[email-redacted]/)
- [Linux kernel mailing list: reboot=pci powering down fully](https://lore.kernel.org/lkml/[email-redacted]/T/)
- [Ubuntu: Kernel boot parameters](https://wiki.ubuntu.com/Kernel/KernelBootParameters)
- [Resetting USB on Linux](https://blog.wesleyac.com/posts/linux-reset-usb)
- [Linux manual: systemctl](https://man7.org/linux/man-pages/man1/systemctl.1.html)
- [Linux manual: timedatectl](https://man7.org/linux/man-pages/man1/timedatectl.1.html)
- [TP-Link: Address reservation](https://www.tp-link.com/support/faq/1554/)

---

## Appendix: Every Output Sent, in Order

No passwords or router admin details are included. "Next" lines are what was planned at that moment. Log times before 21:44 are in UTC, 5 hours ahead.

### 21:12 - pasted output, server over SSH (first message after the 19:53 session end)
```
USERNAME@yougotserved:~$ sudo mount /mnt/seagate && findmnt /mnt/seagate
[sudo: authenticate] Password:
sudo: Authentication failed, try again.
[sudo: authenticate] Password:
TARGET       SOURCE    FSTYPE  OPTIONS
/mnt/seagate /dev/sdb2 hfsplus ro,relatime,umask=22,uid=0,gid=0,nls=utf8
USERNAME@yougotserved:~$
```
Result: Seagate detected again and open read-only. One mistyped server password, second try worked. Replug not stated, but likely, since the drive was missing at 19:52. Problem 17 (drops off at restart) still open. Next: kernel USB messages since the 19:51 startup, which should show both the startup and the reconnect.

### 21:13 - pasted output, server over SSH
```
USERNAME@yougotserved:~$ sudo journalctl -k -b --no-pager | grep -iE 'usb [12]-|xhci|over-current|enumerate' | grep -v SerialNumber
Dec 31 00:51:06 yougotserved kernel: xhci_hcd 0000:00:14.0: xHCI Host Controller
Dec 31 00:51:06 yougotserved kernel: xhci_hcd 0000:00:14.0: new USB bus registered, assigned bus number 1
Dec 31 00:51:06 yougotserved kernel: xhci_hcd 0000:00:14.0: hcc params 0x200077c1 hci version 0x100 quirks 0x000000000004b810
Dec 31 00:51:06 yougotserved kernel: xhci_hcd 0000:00:14.0: xHCI Host Controller
Dec 31 00:51:06 yougotserved kernel: xhci_hcd 0000:00:14.0: new USB bus registered, assigned bus number 2
Dec 31 00:51:06 yougotserved kernel: xhci_hcd 0000:00:14.0: Host supports USB 3.0 SuperSpeed
Dec 31 00:51:06 yougotserved kernel: usb usb1: Product: xHCI Host Controller
Dec 31 00:51:06 yougotserved kernel: usb usb1: Manufacturer: Linux 7.0.0-56-generic xhci-hcd
Dec 31 00:51:06 yougotserved kernel: usb usb2: Product: xHCI Host Controller
Dec 31 00:51:06 yougotserved kernel: usb usb2: Manufacturer: Linux 7.0.0-56-generic xhci-hcd
Dec 31 00:51:06 yougotserved kernel: usb 1-1: new low-speed USB device number 2 using xhci_hcd
Dec 31 00:51:06 yougotserved kernel: usb 1-1: New USB device found, idVendor=046d, idProduct=c31c, bcdDevice=64.00
Dec 31 00:51:06 yougotserved kernel: usb 1-1: Product: USB Keyboard
Dec 31 00:51:06 yougotserved kernel: usb 1-1: Manufacturer: Logitech
Dec 31 00:51:06 yougotserved kernel: usb 1-2: new low-speed USB device number 3 using xhci_hcd
Dec 31 00:51:06 yougotserved kernel: usb 1-2: New USB device found, idVendor=093a, idProduct=2510, bcdDevice= 1.00
Dec 31 00:51:06 yougotserved kernel: usb 1-2: Product: USB OPTICAL MOUSE
Dec 31 00:51:06 yougotserved kernel: usb 1-2: Manufacturer: PIXART
Dec 31 00:51:06 yougotserved kernel: usb 1-3: new full-speed USB device number 4 using xhci_hcd
Dec 31 00:51:06 yougotserved kernel: usb 1-3: New USB device found, idVendor=0a5c, idProduct=4500, bcdDevice= 1.00
Dec 31 00:51:06 yougotserved kernel: usb 1-3: Product: BRCM20702 Hub
Dec 31 00:51:06 yougotserved kernel: usb 1-3: Manufacturer: Apple Inc.
Dec 31 00:51:06 yougotserved kernel: usb 1-4: new low-speed USB device number 5 using xhci_hcd
Dec 31 00:51:06 yougotserved kernel: usb 1-4: New USB device found, idVendor=05ac, idProduct=8242, bcdDevice= 1.00
Dec 31 00:51:06 yougotserved kernel: usb 1-4: Product: IR Receiver
Dec 31 00:51:06 yougotserved kernel: usb 1-4: Manufacturer: Apple, Inc.
Dec 31 00:51:06 yougotserved kernel: usb 1-3.1: new full-speed USB device number 6 using xhci_hcd
Dec 31 00:51:06 yougotserved kernel: usb 1-3.1: New USB device found, idVendor=05ac, idProduct=820a, bcdDevice= 1.00
Dec 31 00:51:06 yougotserved kernel: usb 1-3.2: new full-speed USB device number 7 using xhci_hcd
Dec 31 00:51:06 yougotserved kernel: usb 1-3.2: New USB device found, idVendor=05ac, idProduct=820b, bcdDevice= 1.00
Dec 31 00:51:06 yougotserved kernel: usb 1-3.3: new full-speed USB device number 8 using xhci_hcd
Dec 31 00:51:07 yougotserved kernel: usb 1-3.3: New USB device found, idVendor=05ac, idProduct=8289, bcdDevice= 1.50
Dec 31 00:51:07 yougotserved kernel: usb 1-3.3: Product: Bluetooth USB Host Controller
Dec 31 00:51:07 yougotserved kernel: usb 1-3.3: Manufacturer: Apple Inc.
Dec 31 00:51:11 yougotserved kernel: usb 1-3.1: USB disconnect, device number 6
Dec 31 00:51:11 yougotserved kernel: usb 1-3.2: USB disconnect, device number 7
Dec 31 02:09:52 yougotserved kernel: usb 2-4: new SuperSpeed USB device number 2 using xhci_hcd
Dec 31 02:09:52 yougotserved kernel: usb 2-4: New USB device found, idVendor=0bc2, idProduct=ab29, bcdDevice= 1.00
Dec 31 02:09:52 yougotserved kernel: usb 2-4: Product: BUP Mac SL
Dec 31 02:09:52 yougotserved kernel: usb 2-4: Manufacturer: Seagate
USERNAME@yougotserved:~$
```
Result: at the 19:51 startup the Seagate never appeared, with no error, failed attempt or power warning in these lines. First seen 21:09:52 on USB 3 (2-4), no errors. Disconnects of 1-3.1 and 1-3.2 are inside Apple's Bluetooth hub, confirmed harmless. Replug at 21:09 not confirmed by the user. USB controller address: 0000:00:14.0.
Next: restart to bring the fault back, leave the cable alone, then test a USB controller reset by hand.

### 21:15 - pasted output, Dell to server after restart 3
```
Last login: Thu Dec 31 00:51:53 2026 from 192.168.XXX.XXX
USERNAME@yougotserved:~$
```
Result: logged back in. Next: confirm the Seagate is missing, then reset the USB controller (0000:00:14.0) by unbind and bind, wait 15 seconds, and list the drives.

### 21:17 - pasted output, server over SSH, after restart 3
```
0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


Last login: Thu Dec 31 00:51:53 2026 from 192.168.XXX.XXX
USERNAME@yougotserved:~$ sudo sh -c 'lsusb | grep Seagate || echo MISSING; cd /sys/bus/pci/drivers/xhci_hcd && echo 0000:00:14.0 > unbind; sleep 3; echo 0000:00:14.0 > bind; sleep 15; lsusb | grep Seagate || echo STILL MISSING'
[sudo: authenticate] Password:
MISSING
STILL MISSING
USERNAME@yougotserved:~$
```
Result: Seagate missing after a third restart, so the fault repeats every time (3 of 3). USB controller reset did NOT bring it back. SSH stayed connected. The reset idea is ruled out as a fix.
Working idea: the drive needs its power cut, which a replug does and a controller reset may not. Next: full power off test (sudo poweroff, light out, 30 seconds, power on, cable not touched).
If a full power off works: look into making the restart command do a full power cycle. If not: USB 2 connection or a powered hub.

### 21:20 - user message (after the full power off test)
"Seagate light turned on like normal"
Reading: the light came on when the Mac mini powered on, which suggests it was off while the Mac mini was off. Not stated outright. Next: check whether the Seagate was detected and opened by itself.

### 21:23 - user message
"I thought we've already concluded that the reboot the pseudo reboot we do. It's not a hard power down. Why are you still questioning whether it's a USB hub"
Agreed: a restart is not a full power down, and that is the leading cause. Hub idea dropped unless the power off test fails. Still needed: output showing the Seagate came back after the full power off, since its light was also on when it was missing at 19:45.

### 21:25 - user message (by voice)
"No, we're not about to keep running commands to figure out this Seagate when we've already concluded what's wrong with it. You don't need another health check. It's running fine. We've already done these health checks. We've done it 3 times. I don't know why you keep trying to have me go in circles and you even keep coming up asking about a USB hub when we've already concluded what the problem is."
Decision: no more Seagate checks, no hub. Cause accepted: a restart does not cut the drive's power. Going straight to the fix: reboot=pci, so a restart does a full power cycle. Not tested on this Mac mini yet. Note: detection after the 21:20 full power off was never shown in output.

### About 21:26 - user message (by voice)
"So listen, save to your memory, stop the redundancies. We don't need to keep doing all these triple and quadruple checks. This is becoming very time consuming."

### 21:27 - pasted output, Dell PowerShell, after the reboot=pci restart
```
USERNAME@yougotserved:~$ Connection to 192.168.XXX.XXX closed by remote host.
Connection to 192.168.XXX.XXX closed.
PS C:\Users\USERNAME>
```
Result: server is restarting with the one-time "pci" restart type. Next: user opens the Seagate folder on the Dell after 2 to 3 minutes, no command.

### 21:29 - photo (20261231_022910.jpeg) and message "It was already set"
Dell screen: Run box with \\192.168.XXX.XXX\seagate already filled in from last time, OK not clicked yet. Behind it: the pci restart command, "closed by remote host", and the Dell prompt.
Photo note: crop the printed page on the left before sharing.
Next: click OK. If the files show, make the restart setting permanent (99-reboot-pci.cfg, update-grub). Not confirmed yet that the Seagate came back.

### 21:32 - pasted output, server over SSH
```
USERNAME@yougotserved:~$ sudo mkdir -p /etc/default/grub.d && echo 'GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT reboot=pci"' | sudo tee /etc/default/grub.d/99-reboot-pci.cfg && sudo update-grub
[sudo: authenticate] Password:
GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT reboot=pci"
Sourcing file `/etc/default/grub'
Sourcing file `/etc/default/grub.d/99-reboot-pci.cfg'
Sourcing file `/etc/default/grub.d/kdump-tools.cfg'
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-7.0.0-56-generic
Found initrd image: /boot/initrd.img-7.0.0-56-generic
Found linux image: /boot/vmlinuz-7.0.0-30-generic
Found initrd image: /boot/initrd.img-7.0.0-30-generic
Warning: os-prober will not be executed to detect other bootable partitions.
Systems on them will not be added to the GRUB boot configuration.
Check GRUB_DISABLE_OS_PROBER documentation entry.
Adding boot menu entry for UEFI Firmware Settings ...
done
USERNAME@yougotserved:~$
```
Result: permanent restart setting saved. The user was told to run this only if the files showed after the 21:27 restart, so Problem 17 is taken as fixed (not stated outright). The os-prober warning is harmless.
Gap: the saved setting is read at startup, and the running system started without it, so the first restart from now would still be the old kind. Next command sets pci for the running system too, and sets the time zone.

### About 21:43 - user message (by voice)
"Listen, how much of this lab is left? Because it seems like you've been having me running circles for almost an hour and a half."

### 21:44 - pasted output, server over SSH
```
USERNAME@yougotserved:~$ echo pci | sudo tee /sys/kernel/reboot/type && sudo timedatectl set-timezone America/New_York && date
pci
Wed Dec 30 09:44:14 PM EST 2026
USERNAME@yougotserved:~$
```
Result: next restart covered, server clock now on Eastern time. Only setup step left: reserve 192.168.XXX.XXX in the router. Router brand asked, not answered yet.

### 21:45 - user message (by voice)
"How about you follow the rules that we have already established within your memory and look through the chats in memory and you tell me what my router is."
Result: searched saved memory, past chats and all session notes. Found: internet provider is Breezeline (stated by the user earlier). No router brand or model is recorded, and past chat search returned nothing from here.

### 21:46 - user sent their router notes as a text file (not copied here: router admin details stay out of these notes)
Router: TP-Link Archer AX50. The user has added address reservations on it before, and their notes say to check the Status column, use dashes in MAC addresses, open the router by its address, and use Firefox if the login page freezes.
Next: add a reservation for yougotserved at 192.168.XXX.XXX.

### 22:14 - user message
"done" (router address reservation)
Result: yougotserved reserved at 192.168.XXX.XXX on the TP-Link Archer AX50, as reported by the user. Setup finished. Session ends 22:14.

### 22:16 - user message
"Now does the Mac mini still need to be hooked up to the display mouse and keyboard?"
Answer: no. Keep power, Ethernet and the Seagate. Keep a keyboard and monitor for emergencies, since SSH passwords are off.

### 22:24 - user sent github-repositories.md (51 repositories) and message
"I want to make sure that these can fit on the Mac mini and then I want to download them and add them to the mac"
Result: all 51 links reached and test downloaded in the workspace: 9.3 GB total. Mac mini had 224 GB free at 18:56, so they fit. Next: one download command on the server into ~/GitHub-Repos.

### 22:37 - user message (by voice), after going over the list section by section
"Yes." (get the trimmed download ready)
Decisions: cut GPT4All, LocalAI and Appwrite. vLLM and Transformers wait for the new computers. Supabase stays, since Kandies uses it. Everything else stays: 46 repositories. Next: run the trimmed download on the server.

### 22:44 - user message
"Does the Mac mini need to always be connected to the ether cord"
Answer: yes, it is the server's only connection. Wi-Fi was never set up.

### 22:46 - pasted output, server over SSH (download block; echoed command lines not repeated here)
```
OK duppy-c/AI-Build
OK duppy-c/Kandies-public-evidence
OK duppy-c/Resume-Work-Experience-
OK ollama/ollama
OK open-webui/open-webui
OK langchain-ai/langchain
OK ggml-org/llama.cpp
OK run-llama/llama_index
OK immich-app/immich
OK syncthing/syncthing
OK caddyserver/caddy
OK dani-garcia/vaultwarden
OK pi-hole/pi-hole
OK jellyfin/jellyfin
OK portainer/portainer
OK louislam/uptime-kuma
OK home-assistant/core
OK raspberrypi/documentation
OK raspberrypi/rpi-imager
OK supabase/supabase
OK lysine-dev/okhttp
OK android/architecture-samples
OK lysine-dev/retrofit
OK android/compose-samples
OK coil-kt/coil
OK androidx/media
OK LMMS/lmms
OK librosa/librosa
OK spotify/pedalboard
OK spotify/basic-pitch
OK Ardour/ardour
OK aubio/aubio
OK aquasecurity/trivy
OK OWASP/CheatSheetSeries
OK gitleaks/gitleaks
OK osquery/osquery
OK semgrep/semgrep
OK wazuh/wazuh
OK zaproxy/zaproxy
OK nmap/nmap
OK SigmaHQ/sigma
OK PyCQA/bandit
OK OISF/suricata
OK TryGhost/Ghost
OK plausible/analytics
OK matomo-org/matomo
USERNAME@yougotserved:~$ find ~/GitHub-Repos -mindepth 2 -maxdepth 2 -type d | wc -l; du -sh ~/GitHub-Repos; df -h /
```
Result: all 46 repositories downloaded, no failures. The last line was waiting for Enter; not needed.
Finding to raise: the user's three duppy-c repositories downloaded with no GitHub login, so they are public. Two of them are the listed sources of the user's router notes.

### 22:47 - pasted output, server over SSH
```
USERNAME@yougotserved:~$ find ~/GitHub-Repos -mindepth 2 -maxdepth 2 -type d | wc -l; du -sh ~/GitHub-Repos; df -h /
46
7.5G    /home/USERNAME/GitHub-Repos
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb2       228G   16G  202G   7% /
USERNAME@yougotserved:~$
```
Result: 46 folders, 7.5 GB, 202 GB still free. The internal drive is now sdb instead of sda, which means another drive was found first at the last startup (21:27, pci restart). The Seagate is the only other drive, so this supports the restart fix for Problem 17.

### 22:49 - user message
"No, the problem is I only have one cord and I have a raspberry pie three honey pot project that I'm doing and that also needs to either cord so I'm probably just going to shut the Mac mini down since everything is saved on it and just use that cord for the raspberry pie three lab for now until I get an extra one"
Result: the server will be shut down and its Ethernet cord used for the Raspberry Pi 3 lab until the user gets a second cord. Session ends 22:49.
