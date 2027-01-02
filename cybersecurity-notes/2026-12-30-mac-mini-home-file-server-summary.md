# Lab Summary: Turning an Old Mac Mini into a Linux File Server

**Date:** December 30, 2026 | **Time:** 9 h 22 min over three sessions

## Goal

Turn a Late 2014 Mac mini that no longer gets updates into a secure home file server, with its external drive reachable from a Windows PC.

## Setup

| Part | Used |
|---|---|
| Server | Mac mini (Late 2014), Ubuntu Server 26.04.1 LTS |
| Storage | 4 TB Seagate external drive, Mac format, read-only |
| Client | Dell, Windows 10, PowerShell and File Explorer |
| Tools | Rufus, OpenSSH, UFW firewall, Samba |

## What I Did

1. Backed up the Mac's files to the Seagate and compared the copies with the originals.
2. Checked the Ubuntu download against its official SHA256 value.
3. Replaced macOS with Ubuntu Server and installed all updates.
4. Set up remote login (SSH) and verified the server's fingerprint on its own screen.
5. Secured the server and tested each change.
6. Shared the Seagate with the Dell as a read-only folder.
7. Reserved the server's address in the router.
8. Saved offline copies of 46 open source repositories.

## Security Results

| Weakness | Fix | Proof it worked |
|---|---|---|
| Operating system no longer supported | Ubuntu Server LTS, fully updated | 0 updates waiting |
| Login key had an exposed passphrase | New key and passphrase, old key removed | New key logs in |
| SSH accepted passwords | Key-only login | Login without the key refused |
| No firewall | Only SSH and file sharing allowed, from the home network only | Another port was blocked while in use |

I also tried to add a file to the shared drive from the Dell, and it was denied. The SSH change and turning on the firewall each had a 20 minute undo timer in case I got locked out.

## Main Problems Solved

| Problem | Fix |
|---|---|
| Mac mini would not start from the installer drive | Rewrote it in Rufus using DD Image mode |
| External drive disappeared after every restart | A normal restart does not cut the drive's power. Set the server to do a harder restart (reboot=pci) |

## What I Learned

- A backup is not a backup until it is checked.
- Prove a weakness, fix it, then test it again.
- Set up an undo before changing remote access.
- A restart is not the same as a power off.

## Still to Do

- Buy a second external drive and copy the Seagate to it before reformatting anything.
- Check the Dell's Windows 10 extended security updates.
