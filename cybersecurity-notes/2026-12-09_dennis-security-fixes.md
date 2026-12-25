# PRIVATE — Dennis Security Fixes (Dec 9, 2026)

> 🔴 **PRIVATE / FUTURE INNOVATION.** Dennis is not public. Do **not** push this file to GitHub or any public repo, and do not give it to Muse for the public notes.
> No passwords, keys or tokens are in this file. The internal token lives only in a locked file on the Pi (see below).

**Device:** Raspberry Pi 4, hostname `hDennis-pi`, second SD card
**Project folder:** `~/dennis` (FastAPI + Uvicorn, Python 3.13, venv at `~/dennis/venv`)
**Session:** Dec 9, about 7:57 PM to 11:36 PM EST
**Method used for every fix:** exploit-test first → apply the fix → re-test, with photos

---

## Standard start command (always use this)

```bash
source ~/dennis/venv/bin/activate && cd ~/dennis && uvicorn main:app --host 127.0.0.1 --port 8000
```

- `--host 127.0.0.1` keeps Dennis reachable **only from the Pi itself**. Never start it with `0.0.0.0`.
- Restart after any code change: press Ctrl+C in the server window, then the Up arrow and Enter.

## Internal token (location only, never the value)

- **File:** `~/.config/dennis/internal_token`
- **Permissions:** folder `700`, file `600` (`-rw-------`, owner `duppy_coder` only).
- **Contents:** a random 32-byte value from `secrets.token_urlsafe(32)`, 43 characters.
- **How to use it** without showing it on screen:

```bash
curl -s -H "Authorization: $(cat ~/.config/dennis/internal_token)" http://127.0.0.1:8000/internal/stats
```

- **Rules:** never `cat` the token file in a photo, never paste the token into chat or notes, and never commit it.
- **To rotate it:** rerun the `python3 -c "import secrets..."` command that writes to the token file, then reapply `chmod 600` to the file. No restart is needed, because the token is read on every request.

---

## Fixes completed

### Fix #1 — Bind to localhost ✅
- **Before:** the server could be started on `0.0.0.0`, reachable from the whole network.
- **After:** it runs on `127.0.0.1:8000` only. Uvicorn confirms: "Uvicorn running on http://127.0.0.1:8000".
- **Note:** this depends on the start command above. There is no systemd service yet.

### Fix #3 — Allowlist bypass (`public/handler.py` → `is_allowed_domain`) ✅
- **Hole:** the check used a substring match (`domain in url`), so any URL that merely *contained* an allowed name passed.
- **Exploit results before the fix:** all three returned `{"allowed":true}`:
  - `https://ascap.com.evil.com`
  - `evilascap.com`
  - `https://evil.com/?r=ascap.com`
- **Fix:** parse the hostname with `urllib.parse.urlparse`, allow only the `http`/`https` schemes, and require an exact match or a true subdomain (`host == d or host.endswith("." + d)`). The log now records only the hostname, not the full URL.
- **After:** all three attacks returned `{"allowed":false}`, while `https://www.bmi.com/repertoire` returned `{"allowed":true}`.
- **Also blocked in local testing:** `https://ascap.com@evil.com`, `javascript://ascap.com/...` and `ftp://ascap.com`.
- **Backup:** `public/handler.py.bak`

### Fix #2 — Stub internal token `internal-dev` (`internal/handler.py`) ✅
- **Hole:** `require_internal_auth` compared the `Authorization` header to the fixed word `internal-dev` using a plain `==`.
- **Exploit before the fix:**
  - `curl -H "Authorization: internal-dev" .../internal/stats` → `{"artists":0,"tracks":0,"plays":0}`, so it got in.
  - With no header → `{"detail":"Internal auth required"}` (401).
- **Fix:**
  - The real token is read from `~/.config/dennis/internal_token`.
  - The comparison uses `hmac.compare_digest` on bytes. This is constant-time, and comparing bytes avoids the ASCII-only limit that applies to strings.
  - **Fails closed:** if the file is missing or the token is shorter than 32 characters, everyone is denied.
  - The audit log records only `ok=True/False`, never the token.
- **After:**

  | Test | Result |
  |---|---|
  | `internal-dev` | **401** |
  | No token | **401** |
  | Real token | **200** |

- **Backup:** `internal/handler.py.bak`

### main.py cleanup — duplicate routes ✅
- **Problem:** `@app.get("/internal/claim-codes")` was repeated **19 times**, left over from repeated nano pastes. FastAPI uses the first matching route, so a bad copy could have overridden a good one.
- **Safety checks before deleting:**
  - Without a token, claim-codes returned 401, so it was protected and there was no open hole.
  - `sed -n '60,184p' main.py | sort | uniq -c` showed only 35 blank lines plus 18 copies each of the 5 route lines. Nothing else was in that range.
- **Fix:** `sed -i '60,184d' main.py`. The single copy at the original line 191 was kept.
- **After:**
  - `main.py` went from 201 to 76 lines, with exactly 7 routes: health, domain-check, consent, song-scan, confirm-upload, claim-codes and stats.
  - claim-codes: no token → 401, real token → `[]` 200, and health → ok.
- **Backup:** `main.py.bak`

### Fix #5 — Audit log (`shared/audit.py`) ✅
- **Timestamp:** `datetime.utcnow()`, deprecated since Python 3.12, was replaced with `datetime.now(timezone.utc)`. New lines end in `+00:00`.
- **Lock-down:** `chmod 700 logs` and `chmod 600 logs/audit.log`.
- **Token leak check:** `grep -c -F -f ~/.config/dennis/internal_token logs/audit.log` → **0**. The token is not in the log.
- **Verified line:** `2026-12-10T03:52:55...+00:00 | public | domain_check | host=www.bmi.com allowed=True`
- **Backup:** `shared/audit.py.bak`

### Fix #4 — Song-scan hardening + log injection (`public/handler.py` → `scan_song`, `shared/audit.py`) ✅
- **Holes found:**
  1. Size over 10 MB was only a **warning**, so a 1 GB file came back `"ok":true`.
  2. The format was taken on trust: `virus.exe` sent with `"fmt":"mp3"` came back `"ok":true`.
  3. **Log injection (CWE-117):** a file name containing a line break wrote a **fake audit entry**.
  4. Negative size and sample rate values were not rejected.
- **Exploit results before the fix:**
  - 1 GB → `"ok":true` with the warning "953.67 MB".
  - `virus.exe` → `"ok":true`.
  - The forged name created this fake log line: `2026-12-10T00:00:00+00:00 | internal | auth_check | ok=FORGED ok=True`
- **Fix:**
  - The file name must fully match the safe pattern `[A-Za-z0-9][A-Za-z0-9 ._()-]{0,99}`, checked with `re.fullmatch`. Python's `$` also matches before a trailing newline, so `fullmatch` is used instead of `^...$`. A failing name is replaced with `rejected-name`.
  - The file extension must equal the claimed format, and the format must be in the allowed list.
  - Size must be greater than 0 and no more than 10 MB, and the over-limit case is now an **error**, not a warning.
  - Bitrate below 128 is an error.
  - A sample rate of 0 or less is an error.
  - **Second layer in `audit()`:** every `\r` and `\n` in a log detail is escaped, so no log line can ever be split.
- **After:**
  - 1 GB → `"ok":false`, "over the 10 MB limit".
  - `virus.exe` → `"ok":false`, "extension does not match format".
  - Forged name → `"ok":false`, logged as `file=rejected-name ok=False` on one line.
  - `My Song (Remix).mp3` → `"ok":true`.
- **Backups:** `public/handler.py.bak2` and `shared/audit.py.bak2`
- ⚠️ **Known test entry:** the `ok=FORGED` line written at about 04:01 UTC on Dec 10 (11:01 PM EST Dec 9) is **from tonight's exploit test, not a real event**. It was left in place on purpose, because audit logs should not be edited after the fact.

---

## Evidence photos

| Fix | Before | After |
|---|---|---|
| #3 Allowlist | `20261209_2010…jpg` | `20261210_013302.jpeg` |
| #2 Token | `20261210_014141.jpeg` | `20261210_015101.jpeg` |
| main.py cleanup | — | `20261210_015732.jpeg` |
| #5 Audit / #4 Song-scan | terminal output pasted in chat (text) | terminal output pasted in chat (text) |

- Optional: retake photos of the #4 before/after output for the coursework folder.
- Before using any photo outside private notes, blur anything showing account names, emails, or the token command's output.

---

## Still open

| # | Item | Notes |
|---|---|---|
| 6 | **Egress firewall (nftables)** on the hDennis-pi card | Biggest one left. Do it fresh, not late at night, because a mistake can cut network access. Have a keyboard on the Pi ready to undo. |
| 6b | **TLS** | Required before anything about Dennis is exposed beyond the Pi. |
| 5b | **Log rotation** | `audit.log` is about 2.5 KB, so this isn't urgent. When added, keep the `600` permissions on new files. |
| 4b | **Real file checks** | When a real upload endpoint exists: enforce the size while the file streams in, check magic bytes / true file type, store under a server-generated name, and never use the client's file name as a path. |
| — | **systemd service** | Optional. It would lock the `127.0.0.1` start command in place instead of relying on memory. |
| — | **Internal vs public separation** | Internal routes still share one app and port with the public ones. Before any public exposure, split them (separate app/port, or a reverse proxy that blocks `/internal/*`). |
| — | **Clean up `.bak` files** | Once everything has run for a while: `public/handler.py.bak`, `.bak2`, `internal/handler.py.bak`, `main.py.bak`, `shared/audit.py.bak`, `.bak2`. Keep them out of any repo. |

## Working notes
- All Dennis work happens **on the Pi**. Copy commands from the chat open in Firefox on the Pi, and paste into nano with Ctrl+Shift+V.
- Use short commands or nano. Long blocks don't paste well into the Pi terminal.
- Use `curl -s -w "\n%{http_code}\n"` so empty replies and status codes are visible in photos.
- Click an empty spot in the terminal before a photo to clear any highlighted selection.
