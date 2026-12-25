# Session Notes: Hardening a Python API Service on a Raspberry Pi 4
Date: 2026-12-13 to 2026-12-14 (Eastern Time, UTC-05:00)

## Session Time
| Block | Start–End | Duration |
|---|---|---|
| Block 1 (Dec 13) | 21:36–23:18 | 1 hr 42 min |
| Interruption | 23:18–23:44 | 26 min |
| Block 2 | 23:44–23:45 | 1 min |
| Interruption (searching old notes; internet trouble from the Meta outage) | 23:45–00:39 | 54 min |
| Block 3 (Dec 14) | 00:39–01:08 | 29 min |

- **Total active time:** about 2 hr 12 min
- **Total elapsed:** 3 hr 32 min

Times come from when each message was sent.

## Goal
Lock down a FastAPI service (two apps: public on 127.0.0.1:8000 and internal on 127.0.0.1:8001) and the Raspberry Pi it runs on, so that:
- it starts on its own,
- it survives crashes and reboots,
- it runs in a sandbox,
- it rotates and cleans its own files,
- it can't be reached from the rest of the home network.

## Setup
- **Server:** Raspberry Pi 4 (Debian-based Raspberry Pi OS, aarch64, kernel 6.18), hostname `hDennis-pi`, IP 192.168.0.XXX. Python 3.13 venv, FastAPI + uvicorn.
- **Client:** Dell desktop, Windows PowerShell, 192.168.0.XXX.
- **Tools:** systemd, `systemd-analyze security`, logrotate, systemd-tmpfiles, nftables, curl, `ss`, `Test-NetConnection`, OpenSSH.

## Timeline
| Time | Event |
|---|---|
| 21:36 | Asked for the Windows equivalent of `sudo apt update`/`upgrade` (winget, PSWindowsUpdate) |
| 21:39 | Started systemd services for the API |
| 21:56 | Confirmed home path, venv uvicorn path and user |
| 21:57 | BEFORE: `systemctl status dennis-public` showed "could not be found" |
| 22:01 | Both service units created and enabled; internal service running |
| 22:06 | Both `active`/`enabled`; health OK; audit log writes through the sandbox |
| 22:08 | Crash test: forced SIGKILL gave `NRestarts=1` and active. Security score **8.4 EXPOSED** |
| 22:12 | Hardening drop-in applied to both services; both active |
| 22:13 | Score **1.3 OK** for both; health and token tests pass |
| 22:20 | Reboot test: both services back with no manual start; log writes (health typo returned 404) |
| 22:23 | Clean health check after reboot |
| 22:27 | logrotate dry run clean; rotates as the service user (euid 1000) |
| 22:28 | Forced rotation: `audit.log.1` plus a new `audit.log`, both 0600; service writes to the new file |
| 22:35 | `python-multipart` not installed. Chose raw-stream uploads instead (no new package) |
| 23:01 | PROBLEM: `public/upload.py` missing (Errno 2) |
| 23:03 | Found the Python code pasted into the systemd `uploads.conf` by mistake |
| 23:09 | `uploads.conf` rewritten with `printf \| sudo tee`; compile OK; service restarted |
| 23:11 | Upload attack tests: fake MP3 **415**, 11 MB **413**, hidden-size 11 MB **413**, real FLAC **200** |
| 23:14 | Test files removed |
| 23:16 | Auto-delete verified: 2-day-old file deleted, new file kept; daily timer active |
| 23:18 | Port inventory (`ss -tulpn`): SSH 22 and rpcbind 111 open on all interfaces; nftables ruleset empty |
| 23:44 | Confirmed SSH from the Dell is needed |
| 00:21 | Internet seemed down. Modem/router lights healthy; cause was the Meta service outage (~22:30 ET start) |
| 00:42 | BEFORE scan from Dell: port 22 **True**, port 111 **True** |
| 00:46 | rpcbind disabled (listening count 0); firewall file written |
| 00:47 | rpcbind masked (both inactive); file contents and syntax confirmed |
| 00:48 | PROBLEM: apply steps ran out of order (cancel before apply, then flush) |
| 00:53 | Firewall reapplied with a systemd rollback timer (3 min) |
| 00:55 | PROBLEM: Linux command run in Windows PowerShell |
| 00:57 | SSH from the Dell reached the Pi through the firewall (host key prompt) |
| 00:58 | Logged in over SSH through the firewall |
| 00:59 | Rollback timer stopped; 20 ruleset lines loaded |
| 01:00 | Host key fingerprint verified on the Pi's own screen: match |
| 01:02 | `nftables` enabled at boot |
| 01:03 | PROBLEM: PowerShell command run inside the SSH session |
| 01:05 | AFTER scan from Dell: port 111 **False** |
| 01:08 | Reboot test: 20 firewall lines plus both services active |

## Problem Log
| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 1 | Service only ran when started by hand in a terminal | 21:57 | 22:06 | 9 min | No service manager setup |
| 2 | High exposure score (8.4 EXPOSED) | 22:08 | 22:13 | 5 min | Only basic sandbox options set |
| 3 | Health check returned 404 | 22:20 | 22:23 | 3 min | Typo in URL (`?` instead of `/`) |
| 4 | Audit log grew forever | 22:24 | 22:28 | 4 min | No rotation configured |
| 5 | Upload module missing (Errno 2) | 23:01 | 23:09 | 8 min | Code pasted into the wrong file (`uploads.conf`) in nano |
| 6 | Health returned nothing after restart | 23:09 | 23:11 | 2 min | Tested before uvicorn finished starting |
| 7 | File checks trusted client claims only | (Dec 9) | 23:11 | n/a | No real upload endpoint |
| 8 | Uploads kept forever | 23:14 | 23:16 | 2 min | No cleanup policy |
| 9 | SSH and rpcbind reachable from the whole LAN; no firewall | 23:18 | 01:05 | 1 hr 47 min elapsed (includes 80 min of interruptions) | Default OS install |
| 10 | Firewall steps run out of order | 00:48 | 00:53 | 5 min | Instructions had two steps with the same number |
| 11 | Safety-net `pkill` matched its own parent shell | 00:50 | 00:53 | 3 min | Pattern too broad; replaced with a named systemd timer |
| 12 | `systemctl` not recognized | 00:55 | 00:57 | 2 min | Pi command run in Windows PowerShell |
| 13 | `Test-NetConnection: command not found` | 01:03 | 01:05 | 2 min | Window was still logged into the Pi over SSH |
| 14 | "Internet down" | 00:21 | 00:24 | 3 min diagnosis | Meta outage, not the home network |

## Security Findings / Hardening Done
| Finding | Fix | Verification |
|---|---|---|
| Service not supervised | systemd units with `Restart=on-failure`, run as a non-root user | SIGKILL gave `NRestarts=1`, active; reboot brought both back |
| Weak sandbox (8.4 EXPOSED) | Drop-in: no capabilities, syscall filter (`@system-service`, minus `@privileged`), kernel/clock/device protections, `MemoryDenyWriteExecute`, read-only system and home, write access only to the logs folder | `systemd-analyze security` gives **1.3 OK** |
| Service could reach the network in and out | `IPAddressDeny=any` + `IPAddressAllow=localhost` | Service works locally; no outbound paths |
| Log grows forever | logrotate: weekly or 5 MB, keep 12, compressed, recreated 0600, rotated as the service user | Forced rotation; new log written |
| Upload checks trusted client claims | Streamed byte counting (10 MB cap), magic-byte type check, random server-side names, rejects deleted | 415 / 413 / 413 / 200, as above |
| Temp uploads never expire | `tmpfiles.d` age rule (24 h by modification time), daily timer | 2-day-old file deleted, new kept |
| rpcbind (111) exposed | Disabled and masked | Port 111 **False** from the Dell |
| No host firewall | nftables: default drop inbound; allow established/loopback/ICMP/DHCP; SSH only from one LAN host; enabled at boot | Port 111 False, SSH from the allowed host works, 20 lines after reboot |
| SSH host trust | Fingerprint verified on the server's own console before accepting | Match |

## Key Lessons / Key Technical Facts
- `systemd-analyze security <unit>` gives a 0–10 exposure score. It's a useful before/after measure, and the docs call it hints, not a guarantee.
- `IPAddressDeny=`/`IPAddressAllow=` firewall a single service without touching the system firewall.
- `ReadWritePaths=` in a drop-in **adds** to the unit's list, so different services can get different write access.
- Reading the request stream directly lets a server enforce a size cap even when the client hides the size (chunked transfer).
- The magic-byte check is cheap, but it only proves the file's header looks right, not that the whole file is valid. A full decoder check is stronger.
- Firewall changes over the network need a rollback plan. `systemd-run --on-active=180 ... nft flush ruleset` is a named, cancellable timer (`systemctl stop <name>.timer`).
- Rules loaded with `nft -f` are lost on reboot unless `nftables.service` is enabled.
- An SSH session inside PowerShell is a Linux shell. Check the prompt before running commands.
- A known-good host key fingerprint must come from the server's own console, not from the same connection being checked.
- `Test-NetConnection` showing **False** after a delay means packets are being dropped. A quick **False** usually means the port was closed and actively refused.

## nano Quick Reference
**Open a file:** `nano filename` (use `sudo nano` for system files)

| Do this | Keys |
|---|---|
| Paste from browser/chat | Ctrl+Shift+V (the terminal's paste) |
| Save | Ctrl+O, then Enter (newer nano also accepts Ctrl+S) |
| Exit | Ctrl+X |
| Jump to top / bottom | Alt+\ / Alt+/ |
| Go to a line number | Alt+G |
| Cut a whole line / paste it back | Ctrl+K / Ctrl+U |
| Delete from the cursor to the end of the file | Alt+T |
| Search / next match | Ctrl+W / Alt+W |
| Find and replace | Alt+R |
| Undo / Redo | Alt+U / Alt+E |
| Show the current line | Ctrl+C |
| Help | Ctrl+G |

- **Empty a whole file:** Alt+\ then Alt+T.
- **Saved correctly:** the bottom bar shows `[ Wrote X lines ]`.

## Future Assignment Ideas (own systems / in scope only)
1. Compare `systemd-analyze security` scores for other services on the same Pi, and harden one more.
2. From another device you own (for example, a phone on the same Wi-Fi), confirm SSH is dropped from any host except the allowed one, then review the nftables counters.
3. Build a test set of real and fake audio files and compare the magic-byte check against a full decoder check.
4. Add logging for dropped firewall packets (rate-limited) and review the log after a scan from your own device.

## Open Items
- Set a DHCP reservation for the allowed SSH client (192.168.0.XXX), since the firewall rule depends on that address.
- TLS when the service is exposed beyond the Pi; outbound allowlist entries at the same time.
- Clean up `.bak` files once stable.
- Find sections 18–19 of the Oct 26 "All Commands" sheet (Hermes gateway checks; Docker install & test).

## Next Steps
- Build the service's artist-facing features on top of the hardened base.
- Reservation on the router for the Dell.

## Sources
- systemd.exec(5) and the Red Hat sandboxing guide: https://www.redhat.com/sysadmin/systemd-secure-services
- Rocky Linux systemd hardening guide: https://docs.rockylinux.org/guides/security/systemd_hardening/
- systemd application firewall (IPAddressDeny/Allow): https://www.ctrl.blog/entry/systemd-application-firewall/
- systemd-run(1): https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html
- logrotate.conf(5): https://manpages.debian.org/trixie/logrotate/logrotate.conf.5.en.html
- tmpfiles.d(5): https://www.man7.org/linux/man-pages/man5/tmpfiles.d.5.html
- nftables simple workstation ruleset: https://wiki.nftables.org/wiki-nftables/index.php/Simple_ruleset_for_a_workstation
- FastAPI Request.stream: https://fastapi.tiangolo.com/tr/reference/request
- GNU nano cheat sheet: https://nano-editor.org/cheatsheet.html
- NETGEAR cable modem LEDs: https://kb.netgear.com/000060399/What-do-the-LEDs-on-my-NETGEAR-cable-modem-mean
- TP-Link Archer LED meanings: https://tp-link.com/us/user-guides/archer-ax50_v1/chapter-1-get-to-know-about-your-router
- Meta outage report, Dec 14 2026: https://www.sentinelassam.com/breakingnews/meta-outage-disrupts-whatsapp-instagram-and-facebook-across-multiple-countries
