# Command List: December 16 – 25, 2026

**Time zone:** America/New_York (ET).
Every command and SQL query Devin ran in the Dec 16–25 logs, in time order, grouped by day. Shell prompts (`PS C:\...>` and `duppy_coder@...:~ $`) are left out; the command text is copied as it appears in the logs. Placeholders like `<tailnet>` are kept on purpose.

Where the log shows only the output and not the command, the entry says so instead of guessing the command.

---

## Tuesday, December 16

### 06:26 — Lock down the Dennis analyzer files

**Run in:** Pi 4 terminal (hDennis-pi card)

```bash
chmod 600 ~/dennis-analyzer/requirements.lock && chmod 700 ~/dennis-analyzer/venv && ls -la ~/dennis-analyzer/ && ~/dennis-analyzer/venv/bin/python -c "import librosa; print('analyzer still works, librosa', librosa.__version__)"
```

Makes the lock file readable only by the owner and the venv folder usable only by the owner, lists the folder, then checks the analyzer still loads. Result: all files owner-only; "analyzer still works, librosa 1.0.1".

### 06:27 — Count files in the two "tracks" buckets

**Run in:** Supabase SQL Editor

```sql
select b.id as bucket, b.public, count(o.id) as files
from storage.buckets b
left join storage.objects o on o.bucket_id = b.id
where b.id in ('tracks lowercase', 'tracks')
group by b.id, b.public
order by b.id;
```

Read-only check of how many files each bucket holds and whether it is public, before deleting one. Result: `tracks` public, 111 files; `tracks lowercase` public, 0 files.

> 06:32: the empty `tracks lowercase` bucket was deleted in the Supabase dashboard (Edit bucket → Delete bucket), not with a command.

### 06:34 — Same query again, after deleting

**Run in:** Supabase SQL Editor

```sql
select b.id as bucket, b.public, count(o.id) as files
from storage.buckets b
left join storage.objects o on o.bucket_id = b.id
where b.id in ('tracks lowercase', 'tracks')
group by b.id, b.public
order by b.id;
```

Confirms the delete worked. Result: only `tracks` (111 files) is left.

### 06:37 — List Dennis routes and fire 100 fast requests

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
grep -n -E "^@app\.(get|post)" ~/dennis/main.py; S=$(date +%s.%N); for i in $(seq 1 100); do curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:8000/public/listener/playlist -H "Content-Type: application/json" -d '{"request":"surprise me","size":3}'; done | sort | uniq -c; echo "seconds: $(echo "$(date +%s.%N) - $S" | bc)"
```

Lists every route in Dennis's `main.py`, then sends 100 requests as fast as possible and counts the status codes. This is the exploit test for "no rate limit". Result: 13 routes; 100 × 200 in about 3.1 seconds (no limit).

### 06:38 — Check the new rate-limit file

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
chmod 600 ~/dennis/shared/ratelimit.py && ~/dennis/venv/bin/python -m py_compile ~/dennis/shared/ratelimit.py && wc -l ~/dennis/shared/ratelimit.py && sha256sum ~/dennis/shared/ratelimit.py | cut -c1-16
```

Makes `ratelimit.py` owner-only, checks it compiles, counts lines, and shows the start of its hash. Result: 64 lines, hash starts `4e37214d01d843bf`. (The part of the paste that wrote the file is not in the log.)

### 06:40 — Switch the limiter on, restart, re-test

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
cd ~/dennis && cp -p main.py main.py.bak-2026-12-16 && python3 - <<'EOF' && sudo systemctl restart dennis-public && sleep 2 && systemctl is-active dennis-public && for i in $(seq 1 100); do curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:8000/public/listener/playlist -H "Content-Type: application/json" -d '{"request":"surprise me","size":3}'; done | sort | uniq -c; curl -s -i -X POST http://127.0.0.1:8000/public/consent -H "Content-Type: application/json" -d '{}' | grep -i -E "^HTTP|^retry-after|detail"; echo; curl -s -w "  HTTP %{http_code}\n" http://127.0.0.1:8000/health; grep -rh "rate_limit" ~/dennis/logs/ | tail -n 2; cd ~
from pathlib import Path
p = Path("main.py"); s = p.read_text()
anchor = 'app = FastAPI(title="Dennis", version="0.1.0", docs_url=None, redoc_url=None, openapi_url=None)\n'
assert s.count(anchor) == 1, "main.py not as expected - nothing changed"
assert "rate_limit_middleware" not in s, "already patched - nothing changed"
add = 'from shared.ratelimit import rate_limit_middleware\napp.middleware("http")(rate_limit_middleware)\n'
p.write_text(s.replace(anchor, anchor + add))
print("patched")
EOF
```

Backs up `main.py`, adds two lines that turn on the rate-limit middleware (only if the file looks as expected), restarts Dennis, then repeats the 100-request test and checks `/consent`, `/health`, and the audit log. Result: "patched", service active, 30 × 200 and 70 × 429, `/consent` 429 with `retry-after: 58`, `/health` 200, one audit line.

### 09:50 — See what changed in the app repo

**Run in:** Dell PowerShell (`C:\Users\Studio One\kandies-app`)

```powershell
git status --short
```

Shows changed and new files in short form before committing. Result: 24 launcher PNGs, 3 icon source files, `build.gradle`, `www/index.html`, `www/version.json` changed; `www/delete-account.html` untracked. No key or password files.

### 09:52 — Check the web version and how Android bundles it

**Run in:** Dell PowerShell

```powershell
Get-Content www\version.json; Select-String -Path capacitor.config.*, .github\workflows\*.yml -Pattern "url|cap sync|cap copy|webDir"
```

Shows the current version number and searches the Capacitor config and GitHub workflows for how the web files get into the Android app. Result: version 78; `webDir` is `www`; both workflows run `npx cap sync android` (no `server.url`).

### 09:53 — Look for a downloaded v79

**Run in:** Dell PowerShell

```powershell
Get-ChildItem "$env:USERPROFILE\Downloads\index*.html" | Select-Object Name, Length, LastWriteTime
```

Lists any `index*.html` files in Downloads with size and date. Result: only an old `index.html` (678,094 bytes, Nov 30). v79 was not there.

### 09:55 — Check www's version and search for a v79 copy

**Run in:** Dell PowerShell

```powershell
(Get-Item www\index.html).Length; Select-String -Path www\index.html -Pattern "APP_VERSION\s*=\s*\d+" | Select-Object -First 1; Get-ChildItem $env:USERPROFILE -Recurse -Filter *.html -ErrorAction SilentlyContinue | Where-Object Length -eq 684485 | Select-Object FullName, LastWriteTime
```

Shows the size and `APP_VERSION` of the file in `www/`, then searches the whole user folder for a file the exact size of v79. Result: 683,118 bytes, `APP_VERSION = 78`; no v79 file anywhere.

### 09:58 — Confirm v79 downloaded

**Run in:** Dell PowerShell

```powershell
Get-Item "$env:USERPROFILE\Downloads\index-v79.html" | Select-Object Name, Length, LastWriteTime
```

Shows the new download's size and time. Result: 684,485 bytes, 9:58:24 AM.

### 09:59 — Hash check v79

**Run in:** Dell PowerShell

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\index-v79.html" -Algorithm SHA256).Hash
```

Computes the file's SHA256 to prove it is the exact file that was built. Result: `25060BD2…4103F703`, full match.

### 09:59 — Copy v79 into www

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v79.html" www\index.html -Force; (Get-Item www\index.html).Length
```

Replaces the app's `index.html` with v79 and shows the new size. Result: 684,485.

### 10:00 — Set version.json to 79

**Run in:** Dell PowerShell

```powershell
Set-Content -Path www\version.json -Value '{"version": 79}' -Encoding ascii -NoNewline; Get-Content www\version.json
```

Writes the new version number the app uses to detect updates, then prints it. Result: `{"version": 79}`.

### 10:01 — Secret scan of delete-account.html

**Run in:** Dell PowerShell

```powershell
Select-String -Path www\delete-account.html -Pattern "key|token|secret|password|eyJ" | Select-Object LineNumber, Line
```

Searches the page for words that could mean a secret (`eyJ` is how JWT tokens start) before committing it. Result: no matches.

### 10:02 — Commit

**Run in:** Dell PowerShell

```powershell
git add -A; git commit -m "Android icon v2 (bigger candy), app v79 (brighter stars), versionCode 2 / 1.1, add delete-account page"
```

Stages every change and new file and saves a commit. Result: commit `f9f61e6`, 31 files changed (LF→CRLF warning is only a line-ending note).

### 10:03 — Push

**Run in:** Dell PowerShell

```powershell
git push
```

Sends the commit to GitHub. Result: `7af5b61..f9f61e6 master -> master`.

### 10:55 — Look for files downloaded in the last 15 minutes

**Run in:** Dell PowerShell

```powershell
Get-ChildItem "$env:USERPROFILE\Downloads" | Where-Object LastWriteTime -gt (Get-Date).AddMinutes(-15) | Select-Object Name, Length, LastWriteTime
```

Lists only recent downloads, to find the release build zip. Result: nothing.

### 10:58 — Look for files downloaded today

**Run in:** Dell PowerShell

```powershell
Get-ChildItem "$env:USERPROFILE\Downloads" | Where-Object LastWriteTime -gt (Get-Date).Date | Select-Object Name, Length, LastWriteTime
```

Same idea, but for the whole day. Result: `kandies-release-aab.zip` (4,758,495 bytes) from 10:30, which is the Build #4 artifact.

### 11:00 — Unzip the release build

**Run in:** Dell PowerShell

```powershell
Expand-Archive "$env:USERPROFILE\Downloads\kandies-release-aab.zip" "$env:USERPROFILE\Downloads\kandies-release-v1.1" -Force; Get-ChildItem "$env:USERPROFILE\Downloads\kandies-release-v1.1" -Recurse | Select-Object Name, Length, LastWriteTime
```

Extracts the zip into its own folder and lists what was inside. Result: `app-release.aab`, 4,859,200 bytes (time stamp is UTC from the GitHub runner).

### 20:55 — Read the claim function

**Run in:** Supabase SQL Editor

```sql
select pg_get_functiondef(p.oid)
from pg_proc p
where p.proname = 'claim_artist_profile';
```

Read-only: prints the full source of the `claim_artist_profile` database function so it can be reviewed. Result: single-use codes, sign-in required; no expiry and no wrong-guess limit.

### 21:20 — Hash check v80

**Run in:** Dell PowerShell (new window at `C:\Users\Studio One`)

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\index-v80.html" -Algorithm SHA256).Hash
```

Proves the downloaded v80 is the exact built file. Result: `5A9BDDEF…4D5351E3`, full match.

### 21:21 — Copy v80 into www and set version 80

**Run in:** Dell PowerShell

```powershell
cd "C:\Users\Studio One\kandies-app"; Copy-Item "$env:USERPROFILE\Downloads\index-v80.html" www\index.html -Force; Set-Content -Path www\version.json -Value '{"version": 80}' -Encoding ascii -NoNewline; (Get-Item www\index.html).Length; Get-Content www\version.json
```

Goes to the project, puts v80 in `www/`, writes version 80, and prints both to check. Result: 684,690 and `{"version": 80}`.

---

## Tuesday, December 22

### 20:04 — Check changes

**Run in:** Dell PowerShell

```powershell
cd "C:\Users\Studio One\kandies-app"; git status --short
```

Goes to the project and lists changed files. Result: only `www/index.html` and `www/version.json`.

### 20:06 — Commit and push v80

**Run in:** Dell PowerShell

```powershell
git add -u; git commit -m "App v80: Ohio checkbox text fix, Generate claim code fix"; git push
```

Stages changes to tracked files only, commits, and pushes. Result: commit `69d9189`, pushed `f9f61e6..69d9189`.

### 20:37 — Unzip Build #5

**Run in:** Dell PowerShell

```powershell
Expand-Archive "$env:USERPROFILE\Downloads\kandies-release-aab(1).zip" "$env:USERPROFILE\Downloads\kandies-release-v1.1-b5" -Force; Get-ChildItem "$env:USERPROFILE\Downloads\kandies-release-v1.1-b5" | Select-Object Name, Length, LastWriteTime
```

Extracts the Build #5 artifact into a new folder (so it can't mix with Build #4) and lists it. Result: `app-release.aab`, 4,859,268 bytes.

---

## Thursday, December 24

> ~04:40 (review copy for Codex), 05:10 (v81 download listing), 05:13 (v81 hash), 05:14 (v81 into www): only the output is in the log, not the command. Results: 20 files copied; v81 688,430 bytes; hash `4D645D97…BE3E6016` matched; `version.json` 81.
>
> 11:21 (v81 commit + push): output only. Result: commit `231214c`, pushed `69d9189..231214c`.
>
> 11:28 (read-only grants/triggers/functions on `artists`): query not in the log; output saved separately.
>
> 11:41–11:42 `feature-credit.sql` (90 lines) run in the SQL Editor; the file's text is not in the log. Run #1 failed on a stray `+`; run #2 "Success. No rows returned."
>
> 11:43 and 11:45 exploit tests (in begin/rollback): SQL not in the log. Both blocked.

### 11:46 — Hash check v82 (file not there yet)

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v82.html" -Algorithm SHA256 | Select-Object Hash
```

Tries to hash v82. Result: "Cannot find path … because it does not exist." The file wasn't downloaded yet.

> 11:50: the error output above was pasted back into PowerShell by accident (not a command). Each line ran on its own; nothing changed.

### 11:53 — Hash check v82

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v82.html" -Algorithm SHA256 | Select-Object Hash
```

Same check after downloading. Result: `FCFFBCD0…ACBCDAF`, match.

### 11:54 — Copy v82 into www

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v82.html" ".\www\index.html" -Force; (Get-Item ".\www\index.html").Length
```

Puts v82 into `www/` and shows its size. Result: 691,757.

### 11:54 — Set version.json to 82

**Run in:** Dell PowerShell

```powershell
Set-Content ".\www\version.json" '{"version": 82}' -NoNewline; Get-Content ".\www\version.json"
```

Writes version 82 and prints it. Result: `{"version": 82}`.

### 12:01 — Pre-commit check

**Run in:** Dell PowerShell

```powershell
git status --short
```

Makes sure only the two expected files changed. Result: `www/index.html`, `www/version.json`.

### 12:02 — Commit and push v82

**Run in:** Dell PowerShell

```powershell
git add www/index.html www/version.json; git commit -m "v82: admin-only feature credit on artist profiles"; git push
```

Stages only the two web files by name, commits, pushes. Result: commit `eab986e`, pushed `231214c..eab986e`.

### 12:06 — Hash check v83

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v83.html" -Algorithm SHA256 | Select-Object Hash
```

Verifies the v83 download. Result: `64312FF4…F4BD76BE`, match.

### 12:08 — v83 into www and version 83

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v83.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 83}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Copies v83 in, writes version 83, prints size and version. Result: 699,036 and `{"version": 83}`.

### 12:15 — Pre-commit check

**Run in:** Dell PowerShell

```powershell
git status --short
```

Result: only the two web files.

### 12:16 — Commit and push v83

**Run in:** Dell PowerShell

```powershell
git add www/index.html www/version.json; git commit -m "v83: bio formatting + read more, New music cap, Browse search + Songs tab, feature link fix"; git push
```

Result: commit `5011d52`, pushed `eab986e..5011d52`.

### 12:20 — Hash check v84

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v84.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `29CAADD2…BF840A3A`, match.

> 12:21 (v84 into www + version 84): the start of the command was cut off in the paste. Result: 702,684 and `{"version": 84}`.

### 12:38 — Hash check v85

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v85.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `2E41D13A…4B2063318`, match.

### 12:39 — v85 into www and version 85

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v85.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 85}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 702,875 and `{"version": 85}`.

### 12:46 — Pre-commit check

**Run in:** Dell PowerShell

```powershell
git status --short
```

Result: only the two web files.

### 12:49 — Commit and push v84 + v85

**Run in:** Dell PowerShell

```powershell
git add www/index.html www/version.json; git commit -m "v84-v85: player redesign, Browse search at top, bright Ohio First menu icon, menu row fix"; git push
```

One commit for both versions (v84 was not committed on its own). Result: commit `2c08eb5`, pushed `5011d52..2c08eb5`.

### 12:53 — Hash check v86

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v86.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `4D0F3250…B2EB8BEE`, match.

### 12:53 — v86 into www and version 86

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v86.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 86}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 703,349 and `{"version": 86}`.

### 13:02 — Pre-commit check

**Run in:** Dell PowerShell

```powershell
git status --short
```

Result: only the two web files.

### 13:02 — Commit and push v86

**Run in:** Dell PowerShell

```powershell
git add www/index.html www/version.json; git commit -m "v86: artist page songs first, Back returns to previous page"; git push
```

Result: commit `c761178`, pushed `2c08eb5..c761178`.

### 13:07 — Hash check v87

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v87.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `158048E7…FBC356C04`, match.

### 13:07 — v87 into www and version 87

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v87.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 87}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 706,228 and `{"version": 87}`.

### 13:17 — Hash check v88

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v88.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `A091748A…98C0A9AC`, match.

### 13:18 — v88 into www and version 88

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v88.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 88}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 707,747 and `{"version": 88}`.

### 13:34 — Hash check v89

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v89.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `50F4F7AB…CEEF8CED`, match.

### 13:34 — v89 into www and version 89

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v89.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 89}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 713,711 and `{"version": 89}`.

### 13:45 — Hash check v90

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v90.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `81301030…A30089287`, match.

### 13:45 — v90 into www and version 90

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v90.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 90}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 715,147 and `{"version": 90}`.

### 13:51 — Pre-commit check

**Run in:** Dell PowerShell

```powershell
git status --short
```

Result: only the two web files.

### 13:53 — Commit and push v87–v90

**Run in:** Dell PowerShell

```powershell
git add www/index.html www/version.json; git commit -m "v87-v90: Spotlight vote clarity + fold-up box, candy play buttons, SVG player icons, tagline, My Tracks video, bigger Home title"; git push
```

Result: commit `e8d60b1`, pushed `c761178..e8d60b1`. (The 13:53 paste also shows the 13:45 copy line again from scrollback.)

> 13:59 (policies on `spotlight_votes` and `storage.objects`), 14:01 (bucket size/type settings), 14:03 (size of files in `videos`): read-only queries in the SQL Editor; the query text is not in the log. Results: votes limited to the user's own row; no bucket limits; 22 videos, biggest 39 MB.
>
> 14:12 `artist-video.sql` run in the SQL Editor (text not in the log): "Success. No rows returned." Exploit tests A (14:12) and B (14:13), SQL not in the log: both blocked.

### 14:14 — Hash check v91

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v91.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `0A0191D9…E6CF71E8`, match.

### 14:14 — v91 into www and version 91

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v91.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 91}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 722,986 and `{"version": 91}`.

> 14:33: Supabase global file size limit set to 250 MB in the dashboard (Storage → Settings), not a command.

### 14:34 — Hash check v92

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v92.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `77937B96…ED76A5A`, match.

### 14:35 — v92 into www and version 92

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v92.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 92}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 724,589 and `{"version": 92}`.

> 17:00 `multi-videos.sql`, 17:01 search for the replaced video, 17:27 "Small Town" restore, 17:28–17:30 exploit tests A/B/C: all run in the SQL Editor; the SQL text is not in the log. Results: success; one 13 MB file found; restored as sort_order 1; all three tests blocked.

### 17:32 — Hash check v94

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v94.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `3F59EB94…3892DCBBF`, match. (v93 was skipped; v94 includes it.)

### 17:33 — v94 into www and version 94

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v94.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 94}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 723,866 and `{"version": 94}`.

### 17:44 — Hash check v95

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v95.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `7ABD88B6…2F5BB84F`, match.

### 17:45 — v95 into www and version 95

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v95.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 95}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 728,833 and `{"version": 95}`.

### 17:54 — Pre-commit check

**Run in:** Dell PowerShell

```powershell
git status --short
```

Result: only the two web files.

### 17:57 — Commit and push v91–v95

**Run in:** Dell PowerShell

```powershell
git add www/index.html www/version.json; git commit -m "v91-v95: artist video uploads (250 MB limit shown first), up to 3 videos per artist, edit video title/thumbnail, tall flyers shown in full, smaller candy buttons, tagline in footer"; git push
```

Result: commit `5c91f39`, pushed `e8d60b1..5c91f39`.

### 18:08 — Hash check v96

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\index-v96.html" -Algorithm SHA256 | Select-Object Hash
```

Result: `E7D5D16C…0E769A16`, match.

### 18:09 — v96 into www and version 96

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v96.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 96}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 732,116 and `{"version": 96}`.

### 18:56 — Pre-commit check

**Run in:** Dell PowerShell

```powershell
git status --short
```

Result: only the two web files.

### 18:57 — Commit and push v96

**Run in:** Dell PowerShell

```powershell
git add www/index.html www/version.json; git commit -m "v96: tap an ad picture with no link to see it full screen (Browse, Spotlight, Home); ads with no link no longer reload Home"; git push
```

Result: commit `e5f6a2e`, pushed `5c91f39..e5f6a2e`.

> 19:02 storage inventory (file types and sizes per bucket): read-only query in the SQL Editor; query text not in the log. Result: only audio in `tracks`, only images elsewhere.

---

## Friday, December 25

### 16:01 — Read Android splash and icon settings

**Run in:** Dell PowerShell

```powershell
Get-Content android\app\src\main\res\values\styles.xml; Get-Content android\app\src\main\res\mipmap-anydpi-v26\ic_launcher.xml; Get-ChildItem android\app\src\main\res -Directory | Where-Object Name -like "drawable*" | Select-Object -ExpandProperty Name; Select-String -Path package.json -Pattern "splash|assets"
```

Read-only: prints the launch theme, the adaptive icon file, the drawable folders, and any splash/assets packages. Result: both icon layers inset 16.7%; launch theme has no splash background color; `@capacitor/assets` 4.

### 16:07 — Hash check icon assets v3

**Run in:** Dell PowerShell

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\kandies-icon-assets-v3.zip" -Algorithm SHA256 | Select-Object Hash
```

Result: `11223766…4529357B`, match.

### 16:09 — Unzip icon assets into assets/

**Run in:** Dell PowerShell

```powershell
Expand-Archive "$env:USERPROFILE\Downloads\kandies-icon-assets-v3.zip" ".\assets" -Force; Get-ChildItem .\assets | Select-Object Name, Length
```

Replaces the three icon source files and lists their sizes. Result: background 681,966, foreground 4,144, icon-only 681,966. All match.

### 16:14 — Generate Android icons

**Run in:** Dell PowerShell

```powershell
npx capacitor-assets generate --android
```

Builds every Android icon size from the files in `assets/`. Result: 48 files, 383.42 KB; foreground PNGs are tiny because they are transparent. (npm update notice ignored.)

### 16:18 — Add the splash background color

**Run in:** Dell PowerShell

```powershell
$p="android\app\src\main\res\values\styles.xml"; (Get-Content $p -Raw) -replace '<item name="android:background">@drawable/splash</item>', ('<item name="windowSplashScreenBackground">#1A0F34</item>' + "`r`n        " + '$0') | Set-Content $p -NoNewline; Get-Content $p
```

Inserts a `windowSplashScreenBackground` line (Kandies purple) right above the existing splash line in the launch theme, then prints the file. Result: added once, in the right place.

### 16:19 — Commit and push the icon fix

**Run in:** Dell PowerShell

```powershell
git add assets android/app/src/main/res; git commit -m "Android: fix launch screen icon (no box edges), Kandies purple splash background" -m "Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>`nClaude-Session: <claude-session-url>"; git push
```

Stages the icon sources and Android resources, commits with a second message paragraph, pushes. Result: commit `2fe3f7b`, 28 files, pushed `e5f6a2e..2fe3f7b`. (The session link in the commit message is replaced with a placeholder here.)

> 16:23: F12 did nothing in Firefox on the Dell. **Ctrl+Shift+I** opens dev tools; type in the Console tab at the `>>` line.

### 16:26 — Storage exploit test

**Run in:** Firefox console on kandiesapp.com (Dell, signed in)

```js
allow pasting
```

Typed to unlock pasting in Firefox's console. There was no paste warning showing, so it gave a harmless SyntaxError.

```js
(async () => { const { data: { user } } = await sb.auth.getUser(); const out = []; for (const b of ['tracks','avatars']) { const key = user.id + '/exploit-test-' + Date.now() + '.html'; const r = await sb.storage.from(b).upload(key, new Blob(['<h1>exploit test</h1>'], { type: 'text/html' }), { contentType: 'text/html' }); out.push(b + ': ' + (r.error ? 'BLOCKED - ' + r.error.message : 'UPLOADED (hole confirmed)')); if (!r.error) await sb.storage.from(b).remove([key]); } console.log(out.join('\n')); })();
```

Tries to upload a small HTML file into your own folder in `tracks` and `avatars`, reports if it worked, and deletes it if it did. Result: "tracks: UPLOADED (hole confirmed)" and "avatars: UPLOADED (hole confirmed)". (The 16:26 log shows this snippet shortened; the full text is from the 16:29 re-run.)

> 16:28: bucket limits SQL run in the SQL Editor; the SQL text is not in the log. Result: size and type limits on all 5 buckets, 0 leftover test files.

### 16:29 — Re-run the storage exploit test

**Run in:** Firefox console on kandiesapp.com (Dell)

```js
(async () => { const { data: { user } } = await sb.auth.getUser(); const out = []; for (const b of ['tracks','avatars']) { const key = user.id + '/exploit-test-' + Date.now() + '.html'; const r = await sb.storage.from(b).upload(key, new Blob(['<h1>exploit test</h1>'], { type: 'text/html' }), { contentType: 'text/html' }); out.push(b + ': ' + (r.error ? 'BLOCKED - ' + r.error.message : 'UPLOADED (hole confirmed)')); if (!r.error) await sb.storage.from(b).remove([key]); } console.log(out.join('\n')); })();
```

Same test after the fix. Result: both HTTP 400, "BLOCKED - mime type text/html is not supported".

> 17:41 (read-only `track_likes` setup) and 17:42 (`video_likes.sql`): run in the SQL Editor; SQL text not in the log. Results: own-row policies; unique like per user; 0 duplicates; `video_likes` created.

### 17:51 — Size and hash check v97

**Run in:** Dell PowerShell

```powershell
(Get-Item "$env:USERPROFILE\Downloads\index-v97.html").Length; (Get-FileHash "$env:USERPROFILE\Downloads\index-v97.html" -Algorithm SHA256).Hash
```

Shows the file size and SHA256 in one go. Result: 737,579 and `320071F6…F56B78DC5`, match.

### 17:51 — v97 into www and version 97

**Run in:** Dell PowerShell

```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v97.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 97}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```

Result: 737,579 and `{"version": 97}`.

### 17:59 — Pre-commit check

**Run in:** Dell PowerShell

```powershell
git status
```

Long form of status. Result: on `master`, up to date with origin; only `www/index.html` and `www/version.json` modified.

### 17:59 — Commit and push v97

**Run in:** Dell PowerShell

```powershell
git add www/index.html www/version.json; git commit -m "v97: fix player freeze when skipping songs (waveform jobs cancel, one at a time, low-memory decode, skip files over 20 MB); like buttons on music videos; Uploading label on new songs; 1 tap wording; isAdmin starts false"; git push
```

Result: commit `cdb9548`, pushed `2fe3f7b..cdb9548`.

### 19:33 — Which SD card is this?

**Run in:** Pi 4 terminal (card shows `hermes-pi`)

```bash
hostname; ls -d ~/dennis 2>/dev/null || echo "NO DENNIS FOLDER"; systemctl is-active dennis-public dennis-internal
```

Shows the hostname, checks for the Dennis folder, and checks the two Dennis services. Result: `hermes-pi`, "NO DENNIS FOLDER", both inactive. Wrong card.

### 19:37 — Update package lists on the Dennis card

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
sudo apt update
```

Refreshes the list of available packages and security updates. Result: 603 kB fetched; 2 packages can be upgraded. (No upgrade output is in the log.)

> 19:51: Devin sent "'clear", probably meant for the Pi terminal. Not counted as a command.

### 19:51 — Dennis services and files

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
systemctl is-active dennis-public dennis-internal; ls ~/dennis; ls ~/dennis/public
```

Checks both services and lists Dennis's main and public folders. Result: both active; backups up to `main.py.bak-2026-12-16`; public modules listed.

### 19:54 — Dennis routes and protections

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
cd ~/dennis && venv/bin/python -c "import main; [print(sorted(r.methods or []), r.path) for r in main.app.routes]; print('middleware:', [m.cls.__name__ for m in main.app.user_middleware])"; grep -n -i "cors\|limit\|allow_origins\|KILL_SWITCH\|max_size\|MAX_" main.py public/*.py | head -40; cd ~
```

Loads the app to print every route and middleware, then searches the code for CORS, limits, and the kill switch. Result: 13 routes, one middleware (the rate limiter), kill switch on every public route, input and upload caps; no CORS.

### 20:00 — Read the rate limiter

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
cat ~/dennis/shared/ratelimit.py
```

Prints the file. Result: it keys on `request.client.host`, which would be 127.0.0.1 for every Funnel visitor.

> 20:05 (backups + top of `main.py`) and 20:08 (applying `patch_cors_xff.sh`): the command text was not in the pastes (20:08's start was cut off). Results: backups `main.py.bak-2026-12-25-cors` and `shared/ratelimit.py.bak-2026-12-25` made; "patched", "COMPILE OK"; CORS lines and the `x-forwarded-for` line present.

### 20:28 — Restart Dennis and test CORS

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
sudo systemctl restart dennis-public && sleep 2 && systemctl is-active dennis-public && echo "--- Kandies:" && curl -s -o /dev/null -D - -X OPTIONS http://127.0.0.1:8000/public/bmi/join-checklist -H "Origin: https://kandiesapp.com" -H "Access-Control-Request-Method: GET" | grep -i "HTTP/\|access-control-allow-origin" && echo "--- Android app:" && curl -s -o /dev/null -D - -X OPTIONS http://127.0.0.1:8000/public/bmi/join-checklist -H "Origin: https://localhost" -H "Access-Control-Request-Method: GET" | grep -i "HTTP/\|access-control-allow-origin" && echo "--- Fake site:" && curl -s -o /dev/null -D - -X OPTIONS http://127.0.0.1:8000/public/bmi/join-checklist -H "Origin: https://evil-site.example" -H "Access-Control-Request-Method: GET" | grep -i "HTTP/\|access-control-allow-origin"
```

Restarts the public service, then sends a browser-style preflight check from three origins. Result: Kandies 200 with allow header, Android app 200 with allow header, fake site 400.

### 20:31 — Per-visitor rate limit test

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
echo "--- Visitor A, 31 requests:"; for i in $(seq 1 31); do curl -s -o /dev/null -w "%{http_code} " http://127.0.0.1:8000/public/bmi/join-checklist -H "X-Forwarded-For: 203.0.113.10"; done; echo; echo "--- Visitor B, 1 request:"; curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/public/bmi/join-checklist -H "X-Forwarded-For: 203.0.113.20"
```

Pretends to be two visitors (test IP addresses) to prove each gets their own limit. Result: visitor A got 30 × 200 then 429; visitor B got 200.

### 20:31 — Is Tailscale installed? What is listening?

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
tailscale version 2>/dev/null || echo "TAILSCALE NOT INSTALLED"; tailscale status 2>/dev/null | head -n 5; sudo ss -ltnp | grep -E ":8000|:8001"
```

Checks for Tailscale and shows which addresses ports 8000 and 8001 listen on. Result: not installed; both ports on 127.0.0.1 only.

> 20:33: Tailscale install from the official Debian Trixie package source. The start of the paste was cut off, so the install commands are not in the log. Result: version 1.106.6.

### 20:52 — Sign Pi in to Tailscale

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
sudo tailscale up
```

Starts Tailscale and prints a one-time login link. First try was cancelled with Ctrl+C ("context canceled").

```bash
tailscale status
```

Shows connection state. Result: "Logged out."

```bash
sudo tailscale up
```

Second try; new login link opened and the device approved. Result: "Success." (Login links are not copied into these notes.)

### 20:54 — Check Tailscale is connected

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
tailscale status
```

Result: `hdennis-pi` listed, linux, connected.

### 21:06 — Turn on Funnel for port 8000 only

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
sudo tailscale funnel --bg 8000
```

Publishes local port 8000 to the internet over HTTPS and keeps it running in the background. First use asked for a web approval to enable Funnel. Result: "Available on the internet: `https://hdennis-pi.<tailnet>.ts.net/` → proxy `http://127.0.0.1:8000`".

> 21:10: the Pi's Funnel output (still on the shared Deskflow clipboard) was pasted into Dell PowerShell by mistake. Every line errored; nothing ran.

### 21:10 — Outside test 1: what can the internet reach?

**Run in:** Dell PowerShell (not on the tailnet)

```powershell
$u="https://hdennis-pi.<tailnet>.ts.net"; foreach($p in "/health","/public/bmi/join-checklist","/internal/stats","/internal/claim-codes","/docs","/openapi.json"){ "$p -> " + (curl.exe -s -o NUL -w "%{http_code}" "$u$p") }
```

Requests six paths over the public internet and prints each status code. Result: `/health` and the public checklist 200; internal routes, `/docs`, `/openapi.json` 404.

### 21:14 — Outside test 2: can fake IP headers dodge the limit?

**Run in:** Dell PowerShell

```powershell
$u="https://hdennis-pi.<tailnet>.ts.net/public/bmi/join-checklist"; $codes = foreach($i in 1..31){ curl.exe -s -o NUL -w "%{http_code}" -H "X-Forwarded-For: 198.51.100.$i" $u }; $codes -join " "
```

Sends 31 requests, each with a different fake `X-Forwarded-For` address. Result: 30 × 200 then 429. Funnel replaced the fake header with the real IP, so the trick did not work.

> 21:18 and 21:21: the commands that printed Dennis's API models and samples are not in the log (output only).

### 22:16–22:17 — Turn Funnel off for the night

**Run in:** Pi 4 terminal (hDennis-pi)

```bash
sudo tailscale funnel --https=443 off
```

Stops publishing Dennis on the internet. This is the command given at 22:16; the log shows the status check after it.

```bash
tailscale funnel status
```

Shows whether anything is being served. Result: "No serve config". Dennis is offline from the internet but still running on the Pi.

To turn it back on later:

```bash
sudo tailscale funnel --bg 8000
```

---

## Dec 25 commands that weren't captured in the session log (added from the chat)

### 16:28 ET — Lock down storage buckets (Run in: Dell → Firefox → Supabase SQL Editor)
Used for: closing the storage hole. Sets a size limit and an allowed-file-type list on each bucket, then shows the settings and checks for leftover test files.
```sql
update storage.buckets set file_size_limit = 157286400,
  allowed_mime_types = array['audio/*','application/ogg']
  where id = 'tracks';
update storage.buckets set file_size_limit = 10485760,
  allowed_mime_types = array['image/jpeg','image/png','image/webp','image/gif']
  where id in ('avatars','promo-images','dev-images');
select id, file_size_limit, allowed_mime_types,
  (select count(*) from storage.objects o where o.bucket_id = b.id and o.name like '%exploit-test-%') as leftover_tests
from storage.buckets b order by id;
```
Result: tracks 150 MB audio only; avatars, promo-images and dev-images 10 MB JPEG/PNG/WebP/GIF; videos unchanged; 0 leftover test files.

### 17:41 ET — Create the video likes table (Run in: Supabase SQL Editor)
Used for: heart buttons on music videos. Creates `video_likes` with one like per person per video, row-level security (see, add or remove only your own likes, no editing), and a protected function that returns totals only.
```sql
begin;
create table public.video_likes (
  id uuid primary key default gen_random_uuid(),
  video_id uuid not null references public.artist_videos(id) on delete cascade,
  user_id uuid not null default auth.uid() references auth.users(id) on delete cascade,
  created_at timestamptz not null default now(),
  unique (video_id, user_id)
);
alter table public.video_likes enable row level security;
create policy "read own video likes" on public.video_likes for select to authenticated using (user_id = auth.uid());
create policy "users can like videos" on public.video_likes for insert to authenticated with check (user_id = auth.uid());
create policy "users can unlike videos" on public.video_likes for delete to authenticated using (user_id = auth.uid());
revoke all on public.video_likes from anon;
revoke update on public.video_likes from authenticated;
create or replace function public.video_like_counts(p_video_ids uuid[])
  returns table(video_id uuid, likes bigint)
  language sql stable security definer set search_path = public
as $$ select l.video_id, count(*) from video_likes l where l.video_id = any(p_video_ids) group by l.video_id $$;
revoke all on function public.video_like_counts(uuid[]) from public;
grant execute on function public.video_like_counts(uuid[]) to anon, authenticated;
commit;
```
Result: 3 policies created; song likes already had a one-like-per-person rule and 0 duplicates.

### 20:05 ET — Back up Dennis files before changing them (Run in: Pi terminal)
Used for: safety copies of `main.py` and the rate limiter, then shows the top of `main.py`.
```bash
cd ~/dennis && cp main.py main.py.bak-2026-12-25-cors && cp shared/ratelimit.py shared/ratelimit.py.bak-2026-12-25 && ls -l main.py.bak-2026-12-25-cors shared/ratelimit.py.bak-2026-12-25 && head -n 20 main.py; cd ~
```

### 20:08 ET — Add the CORS allowlist and the per-visitor rate limit fix (Run in: Pi terminal)
Used for: (1) only the Kandies website and apps may call Dennis from a browser; (2) behind Tailscale Funnel, the rate limiter uses the visitor's real address from X-Forwarded-For (only trusted when the request comes from the Pi itself). Checks backups exist, stops if a file doesn't look as expected, then compiles both files.
```bash
cd ~/dennis && ls -l main.py.bak-2026-12-25-cors shared/ratelimit.py.bak-2026-12-25 && venv/bin/python - <<'PY'
import pathlib
m = pathlib.Path("main.py"); s = m.read_text()
anchor = 'app.middleware("http")(rate_limit_middleware)\n'
assert s.count(anchor) == 1, "anchor not found once in main.py"
assert "CORSMiddleware" not in s, "CORS already added"
cors = (
    "# Dec 25: only the Kandies website and apps may call Dennis from a browser\n"
    "from fastapi.middleware.cors import CORSMiddleware\n"
    "app.add_middleware(CORSMiddleware,\n"
    "    allow_origins=['https://kandiesapp.com', 'https://www.kandiesapp.com', 'https://kandies.netlify.app',\n"
    "                   'https://localhost', 'capacitor://localhost'],\n"
    "    allow_methods=['GET', 'POST'], allow_headers=['Content-Type', 'X-Artist-Key'],\n"
    "    allow_credentials=False, max_age=600)\n"
)
m.write_text(s.replace(anchor, anchor + cors))
r = pathlib.Path("shared/ratelimit.py"); t = r.read_text()
old = '    client = request.client.host if request.client else "unknown"\n'
assert t.count(old) == 1, "client line not found once in ratelimit.py"
xff = (
    "    # Dec 25: behind Tailscale Funnel every request comes from 127.0.0.1;\n"
    "    # Funnel sets X-Forwarded-For to the visitor's real IP. Only trusted from loopback.\n"
    '    if client in ("127.0.0.1", "::1"):\n'
    '        fwd = request.headers.get("x-forwarded-for", "").split(",")[0].strip()\n'
    "        if fwd:\n"
    "            client = fwd[:64]\n"
)
r.write_text(t.replace(old, old + xff))
print("patched")
PY
venv/bin/python -m py_compile main.py shared/ratelimit.py && echo "COMPILE OK" && grep -n "CORSMiddleware\|allow_origins" main.py && grep -n "x-forwarded-for" shared/ratelimit.py; cd ~
```
Result: backups listed, "patched", "COMPILE OK".

### 20:33 ET — Install Tailscale (Run in: Pi terminal)
Used for: adds Tailscale's signing key and package source for Debian Trixie (official commands from pkgs.tailscale.com), installs it, and prints the version. Installs only; opens nothing.
```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings && curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null && curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list && sudo apt-get update && sudo apt-get install -y tailscale && tailscale version
```
Result: Tailscale 1.106.6.

### 20:34–20:54 ET — Connect the Pi to Tailscale (Run in: Pi terminal)
Used for: signs the Pi into Devin's Tailscale account. Prints a one-time login link that Devin opened and approved himself.
```bash
sudo tailscale up
```
```bash
tailscale status
```
Result: "Success."; the Pi is listed as hdennis-pi.

### 21:06 ET — Put Dennis online, port 8000 only (Run in: Pi terminal)
Used for: Tailscale Funnel publishes only Dennis's public app (127.0.0.1:8000) at an HTTPS .ts.net address. Port 8001 (internal) stays private. `--bg` keeps it running in the background.
```bash
sudo tailscale funnel --bg 8000
```

### 21:18–21:21 ET — Read Dennis's API shapes (Run in: Pi terminal, read-only)
Used for: seeing exactly what the BMI helper and playlist builder expect and return, so the app screens match.
```bash
cd ~/dennis && sed -n 1,45p public/bmi.py; echo "=== LISTENER MODEL"; grep -n "class \|Field(\|Literal\|return {" public/listener.py; echo "=== CHECKLIST SAMPLE"; curl -s http://127.0.0.1:8000/public/bmi/join-checklist | head -c 1500; echo; echo "=== PLAYLIST SAMPLE"; curl -s -X POST http://127.0.0.1:8000/public/listener/playlist -H "Content-Type: application/json" -d '{"request":"chill late night","size":3}' | head -c 1500; echo; cd ~
```
```bash
cd ~/dennis && grep -n "class \|Field(\|Literal\|Optional\|: str\|: float\|: int" public/bmi.py | head -20; echo "=== SONG-PREP SAMPLE"; curl -s -X POST http://127.0.0.1:8000/public/bmi/song-prep -H "Content-Type: application/json" -d '{"title":"Test Song","writers":[{"name":"Writer One","share":60},{"name":"Writer Two","share":40}]}' | head -c 1500; echo; cd ~
```

### 22:16–22:17 ET — Take Dennis off the internet, then check (Run in: Pi terminal)
Used for: the off switch for Funnel. Dennis keeps running on the Pi but can't be reached from outside. Turn back on with `sudo tailscale funnel --bg 8000`.
```bash
sudo tailscale funnel --https=443 off
```
```bash
tailscale funnel status
```
Result: "No serve config".
