# Session Notes: Network Address Pinning and Safe Input Validation on a Python API
Date: 2026-12-14 (Eastern Time, UTC-05:00)

## Session Time
| Block | Start–End | Duration |
|---|---|---|
| Block 1: router address reservations | 05:54–06:18 | 24 min |
| Break | 06:18–06:52 | 34 min |
| Block 2: new validation endpoint plus attack tests | 06:52–07:15 | 23 min |

- **Total active time:** about 47 min
- **Total elapsed:** 1 hr 21 min

Times come from when each message was sent.

## Goal
1. Pin the IP addresses of the SSH client (Dell) and the server (Pi) on the home router. The Pi's host firewall only allows SSH from one LAN address, so a DHCP change could cause a lockout.
2. Add a new public form-validation endpoint to the hardened FastAPI service (a song-registration worksheet). It must:
   - reject unexpected fields such as SSNs,
   - store nothing,
   - log without recording personal data.
3. Attack-test the endpoint, fix anything found, then re-test.

## Setup
- **Server:** Raspberry Pi 4, hostname `hDennis-pi`, 192.168.0.XXX, Python venv with FastAPI 0.165.2 and Pydantic 2.14.4, uvicorn under systemd (hardened Dec 13–14).
- **Client:** Dell desktop, Windows PowerShell, 192.168.0.XXX. VirtualBox host-only adapter on 192.168.0.XXX.
- **Router:** TP-Link Archer AX50 v1.0, gateway 192.168.0.XXX.
- **Tools:**
  - PowerShell: `Get-NetAdapter`, `Get-NetIPAddress`, `Get-NetIPConfiguration`, `Start-Process`
  - Router web UI (DHCP Server → Address Reservation)
  - curl, `py_compile`, systemd, grep

## Timeline
| Time | Event |
|---|---|
| 05:58 | PROBLEM: MAC-address command was about to run inside an SSH session to the Pi; exited first |
| 05:59 | `Get-NetAdapter`: two "Up" adapters, `Ethernet` (physical) and `Ethernet 2` (virtual) |
| 06:00 | `Get-NetIPAddress`: `Ethernet` = 192.168.0.XXX; `Ethernet 2` = 192.168.0.XXX (VirtualBox host-only); 169.254.x = unused adapters |
| 06:01 | PROBLEM: gateway query printed an object instead of an address |
| 06:02 | Fixed query returned gateway 192.168.0.XXX |
| 06:03 | PROBLEM: URL typed into PowerShell ("not recognized as a cmdlet") |
| 06:08 | PROBLEM: router login page froze after password entry; browser VPN checked and found off |
| 06:14 | Logged into the router admin page in Firefox |
| 06:16 | Address Reservation list: Pi entry enabled; Dell entry present but **disabled** |
| 06:17 | Dell entry enabled; both reservations active; logged out of the admin page |
| 06:52 | SSH into the Pi; backup of `main.py` made before changes (`main.py.bak-2026-12-14-bmi`, 2244 bytes) |
| 06:54 | Checked existing audit-log call style and library versions |
| 06:56 | New validation module written (48 lines). The terminal redraw looked garbled during the long paste |
| 06:58 | `py_compile` clean, 48 lines, file end verified (the garbled screen was display only) |
| 06:59 | Routes appended to the app (kill-switch check copied from the existing routes) |
| 07:00 | Import test: both new routes registered, no errors |
| 07:01 | Service restarted: `active` |
| 07:02 | Test 1: GET checklist, **200** |
| 07:05 | Test 2: valid worksheet, **200**, warning for the missing ID number |
| 07:07 | Test 3: shares total 90%, **400** |
| 07:11 | Test 4 (attack): extra `ssn` field. **422**, BUT the response **echoed the submitted value back** |
| 07:13 | Fix: custom validation-error handler that drops the `input` value; load test OK; service `active` |
| 07:13 | Test 4 re-test: **422**, no echoed value |
| 07:14 | Test 5 (attack): malformed ID with letters, **422**, value not echoed |
| 07:15 | Audit log review: events recorded as counts only; search for the test SSN = **0 matches** |

## Problem Log
| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 1 | Windows command about to run on the Pi | 05:58 | 05:59 | 1 min | Window still logged into the Pi over SSH (checked the prompt and typed `exit`) |
| 2 | Gateway query showed `MSFT_NetRoute` object text | 06:01 | 06:02 | 1 min | Command formatted a nested object; fixed with `.IPv4DefaultGateway.NextHop` |
| 3 | URL "not recognized" in PowerShell | 06:03 | 06:07 | 4 min | PowerShell runs commands, not web addresses; used `Start-Process "<url>"` |
| 4 | Router login froze after the password | 06:08 | 06:14 | 6 min | Not confirmed. Browser VPN was off; login worked in Firefox |
| 5 | Dell reservation existed but did nothing | 06:16 | 06:17 | 1 min | Entry was disabled (red mark on the status icon) |
| 6 | Garbled screen after a long paste | 06:56 | 06:58 | 2 min | Terminal redraw only; file proven intact with `py_compile`, `wc -l` and `tail` |
| 7 | **Validation errors echoed rejected input (an SSN) back to the caller** | 07:11 | 07:13 | 2 min | Default framework 422 response includes an `input` field with the submitted value |

## Security Findings / Hardening Done
| Finding | Fix | Verification |
|---|---|---|
| SSH firewall allowlist depends on a DHCP address that could change | DHCP reservations for the client (.202) and server (.177) by MAC address | Both entries enabled in the router list |
| Router admin session left open blocks other logins and adds risk | Logged out after the change | — |
| Request bodies could carry unexpected personal data | Pydantic models with `extra="forbid"`, length limits, a numeric-ID pattern and share range checks | Extra `ssn` field rejected with 422 `extra_forbidden` |
| **Information disclosure: the 422 error reflected the rejected value** (CWE-209: error message containing sensitive information) | Custom `RequestValidationError` handler that returns only `type`, `loc` and `msg`, never `input` | Re-test: 422 with no echoed value; malformed ID also not echoed |
| Logs could capture personal data | Audit entries record event names, paths and counts only; no names or values | `grep -c` for the test SSN in the audit log = **0** |
| Changes to live code | Dated backup first; syntax and import test before restart; restart only if the test passes (`&&` chain) | Service stayed `active` throughout |

## Key Lessons / Key Technical Facts
- Check the prompt before every command. `duppy_coder@hDennis-pi` means you're on the Pi; `PS C:\...>` means the Dell.
- A machine can show several "Up" adapters. Match the adapter to the IP you care about (`Get-NetIPAddress`) before reserving its MAC address. `192.168.0.XXX` is VirtualBox's default host-only network; `169.254.x.x` means no DHCP lease.
- A DHCP reservation can exist and still be **disabled**. Always check the status column.
- Blocking bad input is only half the job. **Error messages must not echo the bad input back**, or the error path becomes a data leak.
- Test the unhappy paths on purpose (wrong totals, extra fields, bad formats). That's where Test 4 found the leak the happy-path tests missed.
- `cmd1 && cmd2` only runs `cmd2` if `cmd1` succeeds. That makes "test, then restart" safe: a broken file never gets restarted into production.
- Appending to a file uses `>>`. A single `>` overwrites it.

## Future Assignment Ideas (own systems / in scope only)
1. Search every other endpoint for responses or logs that reflect user input, and write a test for each.
2. Add rate limiting to the public endpoints and measure the effect with a scripted burst from your own machine.
3. From a second device on your own network, confirm the reserved addresses survive a router reboot.

## Open Items
- TLS and an outbound allowlist when the service goes beyond localhost.
- Clean up old `.bak` files once stable.
- Router reboot not done yet. Reservations already match the current leases; confirm after the next router restart.
- Find sections 18–19 of the Oct 26 "All Commands" sheet.

## Sources
- FastAPI, Handling Errors (overriding request validation exceptions): https://fastapi.tiangolo.com/tutorial/handling-errors/
- TP-Link, How to configure Address Reservation: https://www.tp-link.com/faq-1101.html
- TP-Link Archer AX50 V1 FAQ (can't log in to the web page): https://www.tp-link.com/us/user-guides/archer-ax50_v1/faq
- MITRE CWE-209, Generation of Error Message Containing Sensitive Information: https://cwe.mitre.org/data/definitions/209.html
