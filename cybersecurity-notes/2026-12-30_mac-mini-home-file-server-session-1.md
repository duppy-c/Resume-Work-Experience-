# Lab Note: Mac Mini Home File Server, Session 1 (Backup and Linux Installer)

**Date:** Wednesday, December 30, 2026
**Timezone:** America/New_York (Eastern)
**Status:** Paused. Backups are done and checked. Linux is NOT installed. Nothing on the Mac mini was erased.

## Session Time

| Block | Start | End | Duration |
|---|---|---|---|
| 1 | 00:23 | 03:22 | 2 h 59 min |

- **Elapsed:** 2 h 59 min
- **Active:** 2 h 59 min. No breaks were declared, so none are subtracted. This includes waiting on copies and downloads.

## Goal

Turn an old Mac mini that no longer gets updates into a home file server running Linux, with files and software stored on an external drive and reached from the Dell.

## Setup

| Item | Details |
|---|---|
| Mac mini (Late 2014) | 2.6 GHz Core i5, 8 GB memory, Intel Iris, 251 GB flash drive, OS X Yosemite 10.10.5 |
| Seagate Backup Plus | 4 TB external, Mac OS Extended (Journaled), about 160 GB used before the backup |
| Flash drive | STORE N GO, 64 GB, now the Ubuntu installer |
| Dell | Windows 10, used to download and write the installer |
| Network | Mac mini on Ethernet, next to the router |
| Keyboard | Logitech K120, wired, Windows layout (Alt acts as Option) |
| Planned system | Ubuntu Server 26.04.1 LTS |

**Decisions:** replace macOS with Linux. Use the Seagate as main storage. Buy another external drive in a couple of weeks for backup. Pro Tools 10 does not need to be kept.

## Timeline

| Time | Event |
|---|---|
| 00:23 | Session opened |
| 00:42 | Identified the Mac mini as a Late 2014 model |
| 00:55 | Checked drive sizes and free space |
| 00:59 | Chose the Seagate as main storage |
| 01:00 | Internal drive health check: Verified |
| 01:04 | Measured personal files: about 4.9 GB |
| 01:07 | Problem 1: permission denied writing to the Seagate |
| 01:12 | Found the cause: the drive's top level belongs to the system user |
| 01:17 | Made the backup folder with sudo |
| 01:20 | Took ownership of the backup folder |
| 01:55 | Mac mini copy reported finished |
| 01:58 | Problem 2: first comparison flooded with harmless Library lines |
| 02:04 | Seven personal folders matched the backup |
| 02:06 | Confirmed no leftover user accounts |
| 02:09 | Flash drive identified as disk2 |
| 02:13 | Flash drive copy compared: good |
| 02:16 | Flash drive ejected, Seagate unplugged by mistake |
| 02:17 | Problem 5 reported: Disk Not Ejected Properly |
| 02:20 | Seagate file system check: OK |
| 02:22 | Seven folders matched again |
| 02:27 | Ubuntu Server downloaded on the Dell |
| 02:34 | Ubuntu download verified by SHA256 |
| 02:43 | Rufus publisher verified: Akeo Consulting |
| 02:47 | Started writing the installer |
| 03:01 | Installer finished |
| 03:11 | Seagate ejected before the install |
| 03:16 | Problem 7: Mac mini did not start from the flash drive |
| 03:22 | macOS login screen back, session paused |

## Problem Log

| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 1 | Permission denied making a folder on the Seagate | 01:07 | 01:20 | 13 min | Top level owned by the system user, everyone else read-only |
| 2 | First comparison printed screens of "No such file" lines | 01:58 | 02:04 | 6 min | The command was too broad and included Library, which has broken app shortcuts |
| 3 | Shared folder not listed | 02:05 | 02:06 | 1 min | Typo: ? instead of / |
| 4 | Flash drive missing from the drive list | 02:08 | 02:09 | 1 min | Not confirmed. Most likely not plugged in yet |
| 5 | Seagate disconnected without being ejected | 02:17 | 02:22 | 5 min | Wrong drive unplugged by mistake. No damage found |
| 6 | Dell went to sleep while writing the installer | 02:47 to 03:01 | Same window | Not recorded | Sleep clicked by accident. Rufus carried on and finished |
| 7 | Mac mini will not start from the flash drive: black or staticky screen, no drive icons | 03:16 | **Open** | Open | **Not known yet** (see below) |
| 8 | Mac mini showed a black screen on a normal start, with clicking and a flashing light | 03:16 to 03:22 | Recovered by 03:22 | Under 6 min | **Not known.** macOS came back after an NVRAM reset |

**About problems 7 and 8.** During the call the flash drive got the blame. That is possible, since the write was interrupted by sleep, but it is **not proven**. By the user's account the screen was also black on a normal start after being told to remove the flash drive, and a bad flash drive would not explain that. Other suspects are the monitor or its cable, the Mac's startup settings, or a hardware fault. The clicking and flashing light are unexplained.

## Security Findings / Hardening Done

| Finding | Proof | Fix | Re-test | Status |
|---|---|---|---|---|
| Mac mini runs OS X Yosemite 10.10.5, long out of support | About This Mac | Replace with Ubuntu Server LTS | Not done | **Open** |
| Dell runs Windows 10, whose regular support ended October 14, 2025 | User report | Check Extended Security Updates enrollment | Not done | **Open** |

**Good practices used**

| Practice | What was done | Result |
|---|---|---|
| Verify downloads | Compared the Ubuntu file's SHA256 with Ubuntu's published value | Match, 64 of 64 characters |
| Verify software publisher | Checked the Rufus signature | Verified publisher: Akeo Consulting |
| Least privilege | Used sudo for one folder and changed only that folder's owner, instead of giving everyone write access | Copy worked, rest of the drive unchanged |
| Verify backups | Compared copies with originals, and again after the disconnect | Seven folders matched both times |
| Protect the backup | Ejected the Seagate before the install | Installer cannot select it once it is unplugged |

## Key Lessons

1. **A backup isn't a backup until you've checked it.**
2. **"Permission denied" is not a broken drive.** Check who owns the folder first.
3. **Least privilege:** open up only the one thing you need.
4. **Identify a drive before erasing it.** List the drives before and after plugging one in.
5. **Eject and look twice before unplugging.** Mixing up two drives is easy.
6. **A matching SHA256 shows the file is complete and unaltered.**
7. **Don't blame the first suspect.** Test one thing at a time.
8. **Shortcuts:** * fills in names, Tab completes them, the up arrow repeats commands.

## Future Assignment Ideas (my own systems only)

- Change one character in a copied text file and show how its SHA256 changes completely.
- Compare what a normal user and sudo can do on a test folder.
- Practice a restore: bring back one folder and prove it matches.
- After Linux is installed: scan my own server before and after turning on its firewall.
- Set up SSH keys, turn off password logins, and prove password logins fail.

## Open Items

- [ ] Problem 7: Mac mini does not start from the flash drive
- [ ] Clicking and flashing light during startup, cause unknown
- [ ] Confirm the Seagate is physically unplugged from the Mac mini
- [ ] Install Ubuntu Server (internal 251 GB drive only)
- [ ] Set up SSH, file sharing and a firewall
- [ ] Check the Seagate's health with smartmontools
- [ ] Buy a second external drive. **Do not reformat the Seagate before then.** It has the only other copy of the Mac mini files, and the only copy of the flash drive's old files
- [ ] Check Windows 10 Extended Security Updates on the Dell (program runs to October 12, 2027)

**Skipped by choice:** a second comparison of the flash drive copy after the Seagate was disconnected (02:23). Risk is low, not zero.

## Next Steps

Test one thing at a time, before rewriting the flash drive:

1. Start the Mac mini normally, **with no flash drive**. Check that macOS loads and listen for clicking.
2. Shut down. Start holding **Alt, still with no flash drive**.
   - **Drive icon shows:** the keyboard and screen work, so the flash drive becomes the main suspect.
   - **Black or static again:** the flash drive is not the cause. Check the monitor, cable and port next.
3. If the flash drive is the suspect, rewrite it in Rufus with **DD Image mode**.
4. Try starting from it again, then install Ubuntu with the Seagate unplugged.

**Stop if the clicking comes back** or macOS will not load. The files are already backed up.

## Photos That Need Blurring Before Posting

| Photo | What to blur |
|---|---|
| 00:42 About This Mac | Serial number |
| 02:42, 02:44 and 02:46 Dell screens | Browser tabs, file and folder names, personal names in the sidebar |
| 02:44 and 02:46 Rufus window | The printed page behind the monitor, which shows home network security plans |

## Sources

- [Apple: Identify your Mac mini model](https://support.apple.com/HT3476)
- [Apple: Mac mini (Late 2014) tech specs](https://support.apple.com/en-ie/111931)
- [Apple: Permission to use files on a Mac disk](https://support.apple.com/guide/mac-help/mchlp1204/mac)
- [Apple: Check if a Mac disk is about to fail](https://support.apple.com/guide/mac-help/mchlp2548/mac)
- [Apple: Mac startup key combinations](https://support.apple.com/en-us/ht201255)
- [Apple: Reset NVRAM on your Mac](https://support.apple.com/en-gb/ht204063)
- [Apple: If your Mac starts up to a blank screen](https://support.apple.com/102575)
- [ditto manual page](https://keith.github.io/xcode-man-pages/ditto.1.html)
- [GNU: Comparing directories with diff](https://www.gnu.org/software/hello/manual/diff/Comparing-Directories.html)
- [Ubuntu: Get Ubuntu Server](https://ubuntu.com/download/server)
- [Ubuntu 26.04.1 release files](https://releases.ubuntu.com/26.04.1/)
- [Ubuntu: Create a bootable USB stick](https://ubuntu.com/desktop/docs/en/26.04/how-to/create-a-bootable-usb-stick/)
- [Rufus](https://rufus.ie)
- [Microsoft: Get-FileHash](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash)
- [Microsoft: Windows 10 support has ended](https://support.microsoft.com/en-us/windows/windows-10-support-has-ended-on-october-14-2025-2ca8b313-1946-43d3-b55c-2b95b107f281)

---

## Appendix: Every Output Sent, in Order

Copied from photos and pasted text. The serial number is removed. A few blurry characters are marked where they appear. "Next" lines are what was planned at that moment, not the current plan.

### 00:42 - photo, About This Mac, Overview tab (screenshot needs blurring: serial number)
OS X Yosemite
Version 10.10.5
Mac mini
Processor 2.6 GHz Intel Core i5
Memory 8 GB 1600 MHz DDR3
Graphics Intel Iris 1536 MB
Serial Number [REDACTED]

### 00:55 - photo, About This Mac, Storage tab (some small digits are blurry)
Untitled - 230.08 GB free of 250.14 GB
251 GB Flash Storage
Apps 9.71 GB | Other 4.35 GB | Audio 3.22 GB | Movies 1.78 GB | Photos 974.2 MB | Backups 25.2 MB
Seagate Backup Plus Drive - 3.84 TB free of 4 TB
External 4 TB USB Disk
Movies 88.01 GB (first digits blurry) | Other 29.05 GB | Audio 22.82 GB | Photos 21.6 GB | Backups 25.2 MB

### 00:55 - user asked for a drive health check before going further

### 00:59 - decision
User decided: the 4 TB Seagate will be the server's main storage. User plans to buy another external drive in a couple of weeks (to be the backup).

### 01:00 - photo, Mac mini Terminal
```
Last login: Wed Dec 30 00:39:41 on console
Musics-Mac-mini:~ musicproduction$ diskutil info disk0 | grep SMART
   SMART Status:              Verified
Musics-Mac-mini:~ musicproduction$
```
Result: internal drive passed its self-check. Desktop also shows Pro Tools 10 and a folder "Dilla&Kimbo" (spelling read from photo).

### Between 01:00 and 01:04 - by voice
User checked System Preferences > Users & Groups: this account (musicproduction) is an Admin. The only other account listed is Guest User (grayed out). No other accounts to back up. User says Pro Tools sessions live on the Seagate and in files on this login.

### 01:04 - photo, Mac mini Terminal
```
Last login: Wed Dec 30 00:39:41 on console
Musics-Mac-mini:~ musicproduction$ diskutil info disk0 | grep SMART
   SMART Status:              Verified
Musics-Mac-mini:~ musicproduction$ clea
-bash: clea: command not found
Musics-Mac-mini:~ musicproduction$ du -sh ~/*
291M    /Users/musicproduction/Desktop
436K    /Users/musicproduction/Documents
1.8G    /Users/musicproduction/Downloads
311M    /Users/musicproduction/Library
  0B    /Users/musicproduction/Movies
2.4G    /Users/musicproduction/Music
112M    /Users/musicproduction/Pictures
  0B    /Users/musicproduction/Public
Musics-Mac-mini:~ musicproduction$
```
Result: about 4.9 GB to back up.

### 01:07 - photo, Mac mini Terminal
```
2.4G    /Users/musicproduction/Music
112M    /Users/musicproduction/Pictures
  0B    /Users/musicproduction/Public
Musics-Mac-mini:~ musicproduction$ clear
Musics-Mac-mini:~ musicproduction$ mkdir "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
mkdir: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30: Permission denied
Musics-Mac-mini:~ musicproduction$
```
Problem 1: cannot write to the Seagate. Found 01:07. Cause: checking (owner/permissions).

### 01:10 - photo, Terminal (same Permission denied output as 01:07) and Finder
Finder window "Seagate Backup Plus Drive" opens and reads normally. Visible: Documents: Pip Program (RTF), Pip Program copy (DOCX). Folders, Show All (48): old phone, 1LifeTaLive, 1001 Sound Effects, Audio Files. "Images" section below. Get Info not opened yet.

### 01:12 - photo, Seagate Get Info window
Seagate Backup Plus Drive
Created: March 23, 2016 at 4:00 AM (year digit slightly blurry)
Modified: October 9, 2026 at 1:05 PM
Format: Mac OS Extended (Journaled)
Capacity: 4 TB | Available: 3.84 TB | Used: about 159.48 GB on disk
Sharing & Permissions: You can only read
system: Read & Write | wheel: Read & Write | everyone: Read only
Padlock unlocked. No "Ignore ownership on this volume" checkbox shown.
Problem 1 cause found 01:12: top level of the drive is owned by system (root), so this account can only read. Missing checkbox suggests past Time Machine use (per Apple).

### 01:16 - photo, Mac mini Terminal
```
Musics-Mac-mini:~ musicproduction$ sudo mkdir "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"

WARNING: Improper use of the sudo command could lead to data loss
or the deletion of important system files. Please double-check your
typing when using sudo. Type "man sudo" for more information.

To proceed, enter your password, or type Ctrl-C to abort.

Password:
```
Waiting at the password prompt. Result not seen yet.

### 01:17 - photo, Mac mini Terminal (same sudo mkdir output as 01:16, then)
```
Password:
Musics-Mac-mini:~ musicproduction$
```
Result: no error, so the backup folder was created. Next: chown it to musicproduction.

### 01:20 - photo, Mac mini Terminal
```
Musics-Mac-mini:~ musicproduction$ sudo chown musicproduction "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
Musics-Mac-mini:~ musicproduction$
```
Result: no error, folder now belongs to musicproduction. Problem 1 fix applied 01:20; proven once the copy succeeds.

### 01:24 - photo, Mac mini Terminal (command typed, Return not pressed yet)
```
Musics-Mac-mini:~ musicproduction$ ditto ~ "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
```
By voice before this: user went through Energy Saver to keep the Mac awake for the copy.

### 01:26 - user update
Mac mini is already on Ethernet; user moved the router next to it. User may have a flash drive, with files on it that need saving to the Seagate before it is erased. Size not known yet.

### 01:55 - photo, Mac mini Terminal (photo blurry, readable)
```
Musics-Mac-mini:~ musicproduction$ ditto ~ "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
Musics-Mac-mini:~ musicproduction$
```
Result: copy finished with no errors (exact finish time not known, between 01:26 and 01:55). Problem 1 fixed: this account can write to its backup folder. Next: compare copy with originals.

### 01:58 - photo, Mac mini Terminal (diff still running; the one screen of output that was photographed, 66 lines; earlier lines had scrolled off)
```
diff: /Users/musicproduction/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/com.apple.security_common.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/com.apple.security_common.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/com.apple.speech.synthesis.general.prefs.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/com.apple.speech.synthesis.general.prefs.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/com.apple.speech.voice.prefs.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/com.apple.speech.voice.prefs.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/com.nvidia.OpenGL.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/com.nvidia.OpenGL.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/org.cups.PrintingPrefs.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/org.cups.PrintingPrefs.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/pbs.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.AddressBook.InternetAccountsBridge/Data/Library/Preferences/pbs.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/QuickLook: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/QuickLook: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Documents/iChats: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Documents/iChats: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Application Scripts/com.apple.BKAgentService: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Application Scripts/com.apple.BKAgentService: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Application Support/SyncServices: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Application Support/SyncServices: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Application Support/iCloud: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Application Support/iCloud: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/ColorSync: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/ColorSync: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Components: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Components: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Images/People: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Images/People: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/KeyBindings: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/KeyBindings: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.BKAgentService.LSSharedFileList.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.BKAgentService.LSSharedFileList.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.LaunchServices.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.LaunchServices.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.MultitouchSupport.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.MultitouchSupport.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.avfoundation.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.avfoundation.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.cmio.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.cmio.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.coremedia.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.coremedia.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.coremediaio.support.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.coremediaio.support.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.corevideo.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.corevideo.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.inputmethodkit.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.inputmethodkit.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.opengl.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.opengl.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.security.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.security.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.security_common.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.security_common.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.speech.synthesis.general.prefs.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.speech.synthesis.general.prefs.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.speech.voice.prefs.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.apple.speech.voice.prefs.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.nvidia.OpenGL.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/com.nvidia.OpenGL.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/org.cups.PrintingPrefs.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/org.cups.PrintingPrefs.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/pbs.plist: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/Preferences/pbs.plist: No such file or directory
diff: /Users/musicproduction/Library/Containers/com.apple.BKAgentService/Data/Library/QuickLook: No such file or directory
diff: /Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/Library/Containers/com.apple.BKAgentService/Data/Library/QuickLook: No such file or directory
```
Reading: missing on BOTH sides, consistent with app shortcuts (symlinks) that point to nothing. Not a failed copy.

### 02:03 - photo, Mac mini Terminal (command typed, Return not pressed yet; left edge of prompt cut off)
```
usicproduction$ for f in Desktop Documents Downloads Movies Music Pictures Public; do diff -rq ~/$f "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/$f"; done; echo CHECK DONE
```
Typing checked against the command given: matches. User asked for short commands from now on (cannot copy and paste on the Mac mini).

### 02:04 - photo, Mac mini Terminal (left edge cut off, blurry, readable)
```
[cut off]-Mac-mini:~ musicproduction$ for f in Desktop Documents Downloads Movies Music Pictures Public; do diff -rq ~/$f "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/$f"; done; echo CHECK DONE
[cut off] DONE
[cut off]-Mac-mini:~ musicproduction$
```
Result: no differences listed. The seven personal folders match the backup. Next: look for files outside the home folder before any wipe.

### 02:05 - photo, Mac mini Terminal
```
Musics-Mac-mini:~ musicproduction$ ls / /Users?Shared
ls: /Users?Shared: No such file or directory
/:
Applications    System     bin      etc                          net        tmp
Library         Users      cores    home                         private    usr
Network         Volumes    dev      installer.failurerequests    sbin       var
Musics-Mac-mini:~ musicproduction$
```
Result: no personally named folders at the top level of the drive. Typo: ? typed instead of / so the Shared folder was not listed. Next: list everything under /Users (also shows leftover folders from old accounts).

### 02:06 - photo, Mac mini Terminal (02:05 output still above it)
```
Musics-Mac-mini:~ musicproduction$ ls /Users/*
/Users/Shared:
SC Info adi

/Users/musicproduction:
Desktop    Documents    Downloads    Library    Movies    Music    Pictures    Public
Musics-Mac-mini:~ musicproduction$
```
Result: no leftover folders from other accounts. Shared holds only two system-type items (SC Info, adi). Next: flash drive.

### 02:08 - photo, Mac mini Terminal
```
Musics-Mac-mini:~ musicproduction$ diskutil list
/dev/disk0
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *251.0 GB   disk0
   1:                        EFI EFI                     209.7 MB   disk0s1
   2:                  Apple_HFS Untitled                250.1 GB   disk0s2
   3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
/dev/disk1
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *4.0 TB     disk1
   1:                        EFI EFI                     209.7 MB   disk1s1
   2:                  Apple_HFS Seagate Backup Plus ... 4.0 TB     disk1s2
Musics-Mac-mini:~ musicproduction$
```
Result: disk0 = Mac mini internal, disk1 = Seagate. Flash drive NOT listed (not known yet whether it was plugged in).

### 02:09 - photo, Mac mini Terminal
```
Musics-Mac-mini:~ musicproduction$ diskutil list
/dev/disk0
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *251.0 GB   disk0
   1:                        EFI EFI                     209.7 MB   disk0s1
   2:                  Apple_HFS Untitled                250.1 GB   disk0s2
   3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
/dev/disk1
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *4.0 TB     disk1
   1:                        EFI EFI                     209.7 MB   disk1s1
   2:                  Apple_HFS Seagate Backup Plus ... 4.0 TB     disk1s2
/dev/disk2
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *62.0 GB    disk2
   1:             Windows_FAT_32 STORE N GO              62.0 GB    disk2s1
Musics-Mac-mini:~ musicproduction$
```
Result: flash drive = disk2, named STORE N GO, 62.0 GB, FAT32. Big enough. Labels can change after unplugging, so re-check before erasing.

### 02:10 - photo, Mac mini Terminal
```
Musics-Mac-mini:~ musicproduction$ cd /Volumes/Sea*/MacMini*
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$
```
Result: Terminal is now inside the backup folder on the Seagate. Next: copy the flash drive into a folder named USB here.

### 02:12 - user report (no photo)
"The copy went through"
Command given: ditto /Volumes/STO* USB. Terminal output not seen. Next: compare flash drive with the USB folder.

### 02:13 - photo, Mac mini Terminal
```
Musics-Mac-mini:~ musicproduction$ cd /Volumes/Sea*/MacMini*
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$ ditto /Volumes/STO* USB
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$ diff -rq /Volumes/STO* USB
Only in /Volumes/STORE N GO: ._.Trashes
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$
```
Result: flash drive copy verified. Only difference is ._.Trashes, a hidden Mac trash helper file, not user data. Next: eject the flash drive, move to the Dell.

### 02:16 - photo, Mac mini Terminal
```
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$ diskutil eject /Volumes/STO*
Disk /Volumes/STORE N GO ejected
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$
```
Result: flash drive safely ejected. Seagate still connected. Next: Ubuntu Server 26.04.1 download on the Dell.

### 02:17 - photo, Mac mini notification (clock reads Wed 2:16 AM)
Disk Not Ejected Properly
Eject "Seagate Backup Plus Drive" before disconnecting or turning it...
Problem 5: Seagate lost its connection without being ejected. Found 02:17. Flash drive had already ejected correctly at 02:16. Cause: not confirmed (wrong plug pulled, bumped cable, or drive dropping out). Next: reconnect, verify the volume, re-run the backup checks before any wipe.

### 02:20 - photo, Mac mini Terminal (new window)
```
Last login: Wed Dec 30 00:56:58 on ttys000
Musics-Mac-mini:~ musicproduction$ diskutil verifyVolume /Volumes/Sea*
Started file system verification on disk1s2 Seagate Backup Plus Drive
Verifying file system
Checking Journaled HFS Plus volume
Checking extents overflow file
Checking catalog file
Checking multi-linked files
Checking catalog hierarchy
Checking extended attributes file
Checking volume bitmap
Checking volume information
The volume Seagate Backup Plus Drive appears to be OK
File system check exit code is 0
Finished file system verification on disk1s2 Seagate Backup Plus Drive
Musics-Mac-mini:~ musicproduction$
```
Result: Seagate reconnected, file system healthy. Problem 5 file system check passed 02:20; cause still not confirmed by user. Next: re-run the seven-folder backup comparison, then the flash drive one.

### 02:22 - photo, Mac mini, two Terminal windows
Top window:
```
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$ diskutil eject /Volumes/STO*
Disk /Volumes/STORE N GO ejected
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$ for f in Desktop Documents Downloads Movies Music Pictures Public; do diff -rq ~/$f "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/$f"; done; echo CHECK DONE
CHECK DONE
Musics-Mac-mini:MacMini-Backup-2026-12-30 musicproduction$
```
Bottom window: same verifyVolume output as 02:20.
Result: seven personal folders still match after the Seagate disconnect. Next: re-check the flash drive copy.

### 02:23 - decision
User chose to skip the second comparison of the flash drive copy. Basis: the copy matched at 02:13, the Seagate file system check passed at 02:20, and the seven folders matched again at 02:22. Remaining risk low, not zero. Next: Ubuntu download on the Dell.

### 02:27 - user report
"done" (Ubuntu Server download on the Dell). File name not confirmed yet. Next: SHA256 check.

### 02:33 - user update
User pulled the Seagate by mistake at about 02:16, thinking that was the drive to unplug. Problem 5 cause confirmed: wrong drive unplugged, not a drive fault. Fixed 02:22 (reconnected, file system OK, seven folders match).

### 02:34 - user report
Dell runs Windows 10. SHA256 result for the Ubuntu file not received yet.

### 02:34 - user report
"they just printed" (SHA256 codes showed in PowerShell on the Dell). Values not received yet, so NOT verified.

### 02:34 - pasted output, Dell PowerShell
```
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Try the new cross-platform PowerShell https://aka.ms/pscore6

PS C:\Users\[user]> Get-FileHash "$HOME\Downloads\ubuntu-26.04.1-live-server-amd64.iso" | Format-List; curl.exe -s https://releases.ubuntu.com/26.04.1/SHA256SUMS | Select-String "live-server-amd64"

Algorithm : SHA256
Hash      : CC8A95CDE20F6CED61A322420DE00F10CC3C90CED545DAA46CB9C1A117F1D927
Path      : C:\Users\[user]\Downloads\ubuntu-26.04.1-live-server-amd64.iso

dec49008a71f6098d0bcfc822021f4d042d5f2db279e4d75bdd981304f1ca5d9
*ubuntu-26.04-live-server-amd64.iso
cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927
*ubuntu-26.04.1-live-server-amd64.iso


PS C:\Users\[user]>
```
Result: SHA256 MATCHES Ubuntu's published value for 26.04.1. Download verified. Next: write it to the flash drive.

### 02:36 - photo, Dell browser at rufus.ie/en/#download
Latest releases (all dated 2026.11.17):
rufus-4.16.exe | Standard | Windows x64 | 1.9 MB
rufus-4.16p.exe | Portable | Windows x64 | 1.9 MB
rufus-4.16_x86.exe | Standard | Windows x86 | 1.8 MB
rufus-4.16_arm64.exe | Standard | Windows ARM64 | 5.2 MB
System Requirements: Windows 8 or later. Once downloaded, the application is ready to use.
Result: correct official site. Told to use rufus-4.16p.exe.

### 02:42 - photo, Dell Firefox downloads list
rufus-4.16p.exe (Show in Folder) | rufus-4.16p(1).exe Completed, 1.9 MB | rufus-4.16p.exe File deleted | ubuntu-26.04.1-live-server-amd64.iso Completed, 2.7 GB

### 02:43 - user report
"Yes, we're good" (Rufus digital signature check, expected signer Akeo Consulting). No photo. Next: set up Rufus, photo before START.

### 02:43 - photo, Dell User Account Control prompt
Do you want to allow this app to make changes to your device?
Rufus
Verified publisher: Akeo Consulting
File origin: Downloaded from the Internet
Result: publisher confirmed by photo. Told to click Yes.

### 02:44 - photo, Dell Rufus prompt
Rufus update policy
Do you want to allow Rufus to check for application updates online?
More information | Yes | No
Told to click Yes (Ubuntu's guide says to allow it).

### 02:44 - photo, Dell Rufus 4.16.2445 (Portable) main window
Device: STORE N GO (E:) [64 GB] | Boot selection: Disk or ISO image (Please select)
Partition scheme: MBR (grayed) | Target system: BIOS (or UEFI-CSM) (grayed)
Volume label: STORE N GO | File system: Large FAT32 (Default) | Cluster size: 32 kilobytes (Default)
Status: READY | 1 device found
Result: correct drive selected and it is the only one listed. Ubuntu file not selected yet.

### 02:46 - photo, Dell Rufus window, ready to write
Device: STORE N GO (E:) [64 GB] | Boot selection: ubuntu-26.04.1-live-server-amd64.iso
Persistent partition size: 0 (No persistence) | Partition scheme: GPT | Target system: UEFI (non CSM)
Volume label: Ubuntu-Server 26.04.1 LTS amd64 | File system: Large FAT32 (Default) | Cluster size: 32 kilobytes (Default)
Status: READY | Using image: ubuntu-26.04.1-live-server-amd64.iso
Result: all settings correct. Told to click START.

### 02:46 - photo, Rufus prompt "ISOHybrid image detected"
Options: Write in ISO Image mode (Recommended) [selected] | Write in DD Image mode. Told to keep ISO mode and click OK.

### 02:47 - photo, Rufus warning
WARNING: ALL DATA ON DEVICE 'STORE N GO (E:) [64 GB]' WILL BE DESTROYED.
To continue with this operation, click OK. To quit click CANCEL.
Result: names the correct drive, contents already backed up and checked. Told to click OK.

### Between 02:47 and 03:01 - by voice
User accidentally put the Dell to sleep during the Rufus write, woke it, and reported Rufus was still copying. Sleep timer set to one hour.

### 03:01 - user report
"I got a green ready bar" (Rufus write finished, no error reported). Note: write was interrupted by sleep, so watch the Ubuntu file check at startup. If it fails, rewrite the stick.
Next: eject and unplug the Seagate from the Mac mini before the install.

### 03:11 - user report
"Everything ejected, and the keyboard and mouse are wired to the Mac Mini." No photo. Next: start the Mac mini from the flash drive (Startup Manager).

### 03:14 - photo, Mac mini keyboard
Logitech K120, wired, Windows layout. Alt key on either side of the space bar acts as Option.


### 03:16 - user report
"It didn't work the first time" (Startup Manager from the flash drive).

### Between 03:16 and 03:22 - by voice (exact times not recorded)
- Second try, Alt released: black screen, then a staticky screen. No drive icons seen.
- User heard clicking from the Mac itself, with its light flashing at each click.
- Third try, holding Alt: plain black screen, not staticky.
- Told to remove the flash drive and start normally: still a black screen, slower than usual.
- NVRAM reset (Alt + Windows + P + R): static again, then black, sounded like a restart, with ticking.
- macOS login screen came back.

### 03:22 - user ended the session
"We'll do it whenever I get up."
 # Command List: Mac Mini Home File Server, Session 1

**Date:** Wednesday, December 30, 2026 (America/New_York)

Commands are in the order they were run.

## 1. 01:00

**Where:** Mac mini, Terminal

```bash
diskutil info disk0 | grep SMART
```

- **What it does:** Reads the internal drive's own health status.
- **Result:** Verified

## 2. 01:04

**Where:** Mac mini, Terminal

```bash
clea
```

- **What it does:** Typo for clear.
- **Result:** Command not found. Harmless

## 3. 01:04

**Where:** Mac mini, Terminal

```bash
du -sh ~/*
```

- **What it does:** Shows the size of each folder in the home folder.
- **Result:** About 4.9 GB total

## 4. 01:07

**Where:** Mac mini, Terminal

```bash
clear
```

- **What it does:** Clears the Terminal screen.
- **Result:** Worked

## 5. 01:07

**Where:** Mac mini, Terminal

```bash
mkdir "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
```

- **What it does:** Makes a backup folder on the Seagate.
- **Result:** Failed: Permission denied

## 6. 01:17

**Where:** Mac mini, Terminal

```bash
sudo mkdir "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
```

- **What it does:** Makes the same folder with admin rights.
- **Result:** Worked

## 7. 01:20

**Where:** Mac mini, Terminal

```bash
sudo chown musicproduction "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
```

- **What it does:** Makes the user the owner of that one folder.
- **Result:** Worked

## 8. After 01:24, done by 01:55

**Where:** Mac mini, Terminal

```bash
ditto ~ "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
```

- **What it does:** Copies the whole home folder to the Seagate, keeping Mac file details.
- **Result:** Worked, no errors

## 9. 01:58

**Where:** Mac mini, Terminal

```bash
diff -rq ~ "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30"
```

- **What it does:** Compares every file with its copy.
- **Result:** Stopped: too broad, flooded with harmless Library lines

## 10. 02:04 and 02:22

**Where:** Mac mini, Terminal

```bash
for f in Desktop Documents Downloads Movies Music Pictures Public; do diff -rq ~/$f "/Volumes/Seagate Backup Plus Drive/MacMini-Backup-2026-12-30/$f"; done; echo CHECK DONE
```

- **What it does:** Compares the seven personal folders with their copies.
- **Result:** No differences, both times

## 11. 02:05

**Where:** Mac mini, Terminal

```bash
ls / /Users?Shared
```

- **What it does:** Lists the top of the drive and the Shared folder. The ? was a typo for /.
- **Result:** Top level listed, Shared not found

## 12. 02:06

**Where:** Mac mini, Terminal

```bash
ls /Users/*
```

- **What it does:** Lists what is in every user folder.
- **Result:** Only Shared and musicproduction

## 13. 02:08 and 02:09

**Where:** Mac mini, Terminal

```bash
diskutil list
```

- **What it does:** Lists every connected drive.
- **Result:** First: 2 drives. Second: flash drive showed as disk2

## 14. 02:10

**Where:** Mac mini, Terminal

```bash
cd /Volumes/Sea*/MacMini*
```

- **What it does:** Moves into the backup folder.
- **Result:** Worked

## 15. 02:12

**Where:** Mac mini, Terminal

```bash
ditto /Volumes/STO* USB
```

- **What it does:** Copies the flash drive into a USB folder in the backup.
- **Result:** Worked

## 16. 02:13

**Where:** Mac mini, Terminal

```bash
diff -rq /Volumes/STO* USB
```

- **What it does:** Compares the flash drive with its copy.
- **Result:** Good. Only a hidden system file differed

## 17. 02:16

**Where:** Mac mini, Terminal

```bash
diskutil eject /Volumes/STO*
```

- **What it does:** Safely ejects the flash drive.
- **Result:** Ejected

## 18. 02:20

**Where:** Mac mini, Terminal

```bash
diskutil verifyVolume /Volumes/Sea*
```

- **What it does:** Checks the Seagate's file system without changing it.
- **Result:** Appears to be OK, exit code 0

## 19. 02:34

**Where:** Dell, PowerShell

```powershell
Get-FileHash "$HOME\Downloads\ubuntu-26.04.1-live-server-amd64.iso" | Format-List; curl.exe -s https://releases.ubuntu.com/26.04.1/SHA256SUMS | Select-String "live-server-amd64"
```

- **What it does:** Shows the download's SHA256 fingerprint next to Ubuntu's official one.
- **Result:** Match

## 20. By 03:11

**Where:** Mac mini, Terminal

```bash
diskutil eject /Volumes/Sea*
```

- **What it does:** Safely ejects the Seagate before the install.
- **Result:** User reported ejected. No photo

## Given but not run

```bash
diff -rq /Volumes/STO* /Volumes/Sea*/MacMini*/USB
```

- **What it does:** compares the flash drive with its copy from any folder.
- **Result:** skipped by choice at 02:23.

## Startup keys used (not commands)

| Keys | Where | What they do | Result |
|---|---|---|---|
| Hold Alt at power on | Mac mini | Opens the menu for choosing a startup drive | Failed: black or staticky screen |
| Alt + Windows + P + R at power on | Mac mini | Resets NVRAM, the Mac's small startup settings memory | macOS login screen came back |
