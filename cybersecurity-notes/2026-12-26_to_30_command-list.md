# Command List: December 26 – 30, 2026

**Time zone:** America/New_York (ET).
These are the commands and SQL Devin ran Dec 26–30, in time order. Shell prompts are left out. `<tailnet>` stands in for the real tailnet name. Dec 26, 28 and 29 had no commands run.

---

## Saturday, December 27

### 21:02 — Check whether the Browse featured video is also the artist's own video
**Run in:** Supabase SQL Editor (read-only)

The log keeps the output, not the query text. It compared `browse_video` (id 1) with `artist_videos` for the same artist and video file.
Result: `same_file_on_artist_page = 1`, so the Browse heart can share that video's likes.

---

## Tuesday, December 30

### 11:02 — Hash check (failed attempt; not the command I gave)
**Run in:** Dell → PowerShell
```powershell
"Hash: $((Get-FileHash $file -Algorithm SHA256).Hash.ToLower())"
```
Error "Path is null": `$file` was never set in that window. No harm done.

### 11:03 — Check the v99 download
**Run in:** Dell → PowerShell
```powershell
(Get-Item "$env:USERPROFILE\Downloads\index-v99.html").Length; (Get-FileHash "$env:USERPROFILE\Downloads\index-v99.html" -Algorithm SHA256).Hash
```
Prints the file size and its SHA-256 fingerprint. Result: 763222 / FB77AA38…707B, a match.

### 11:05 — Put v99 into the app folder
**Run in:** Dell → PowerShell
```powershell
cd "$env:USERPROFILE\kandies-app"; Copy-Item "$env:USERPROFILE\Downloads\index-v99.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 99}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
```
Moves into the repo, copies v99 over `www/index.html`, sets the version file, and shows both. Result: 763222 / {"version": 99}.

### 11:05 — Funnel command in the wrong terminal
**Run in:** Dell → PowerShell (by mistake)
```powershell
sudo tailscale funnel --bg 8000
```
Result: "sudo is not recognized". Nothing changed. This command belongs on the Pi.

### 11:14 — Turn Funnel back on
**Run in:** hDennis-pi → Terminal
```bash
sudo tailscale funnel --bg 8000
```
Publishes only Dennis's public port (8000) at `https://hdennis-pi.<tailnet>.ts.net/`, running in the background. Result: "Funnel started and running in the background."
Off switch: `sudo tailscale funnel --https=443 off`

### 11:15 / 11:34 — Check Dennis from the internet
**Run in:** Dell → PowerShell
```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://hdennis-pi.<tailnet>.ts.net/health
```
Asks Dennis's health page over the internet and prints only the status code. Result: 200 both times.

### 11:34 / 11:36 — Check the v100 + picture downloads
**Run in:** Dell → PowerShell
```powershell
"$env:USERPROFILE\Downloads\index-v100.html","$env:USERPROFILE\Downloads\dennis.webp" | ForEach-Object { "{0}  {1}  {2}" -f (Split-Path $_ -Leaf), (Get-Item $_).Length, (Get-FileHash $_ -Algorithm SHA256).Hash }
```
Size + hash for both files. Result: the first run found neither file; the second matched the first v100, but `dennis.webp` was missing.

### 11:36 — Look for the picture in Downloads
**Run in:** Dell → PowerShell
```powershell
Get-ChildItem "$env:USERPROFILE\Downloads" -Filter "*dennis*" | Select-Object Name, Length, LastWriteTime
```
Lists any file with "dennis" in its name. Result: only old Dennis notes and evidence zips, so the picture was never downloaded.

### 11:37 — Unzip the picture (failed: zip not downloaded)
**Run in:** Dell → PowerShell
```powershell
Expand-Archive "$env:USERPROFILE\Downloads\dennis-picture.zip" -DestinationPath "$env:USERPROFILE\Downloads" -Force; $f="$env:USERPROFILE\Downloads\dennis.webp"; "{0}  {1}" -f (Get-Item $f).Length, (Get-FileHash $f -Algorithm SHA256).Hash
```
Result: zip not found. Fix: the picture was built into `index.html` instead.

### 11:39 — Check the rebuilt v100
**Run in:** Dell → PowerShell
```powershell
$f="$env:USERPROFILE\Downloads\index-v100.html"; "{0}  {1}" -f (Get-Item $f).Length, (Get-FileHash $f -Algorithm SHA256).Hash
```
Result: 778460 / 1C7A5C81…F6F9, a match.

### 11:40 — Put v100 into the app folder + count files
**Run in:** Dell → PowerShell
```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v100.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 100}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"; (Get-ChildItem ".\www" -File).Count
```
Result: 778460 / {"version": 100} / 20 files.

### 11:41 — Check what git sees before committing
**Run in:** Dell → PowerShell
```powershell
git status
```
Result: only `www/index.html` and `www/version.json` modified. No key or password files.

### 11:43 — Commit and push v100
**Run in:** Dell → PowerShell
```powershell
git add www/index.html www/version.json; git commit -m "v100: Ask Dennis tab with his picture, Browse video keeps playing when switching tabs (includes v99 Dennis + Browse video likes)"; git push
```
Stages only those two files by name, commits, and pushes. Result: commit `3d9ee26`, `cdb9548..3d9ee26 master -> master`.

### 11:57 / 12:16 / 12:22 — Check the live version
**Run in:** Dell → PowerShell
```powershell
curl.exe -s "https://kandiesapp.com/version.json?nocache=$(Get-Random)"
```
Reads the live version file. The random number skips any cache. Results: 100 (11:57), 100 while v101 was held (12:16), 101 after the approval (12:22).

### 12:12 — Check the v101 download
**Run in:** Dell → PowerShell
```powershell
$f="$env:USERPROFILE\Downloads\index-v101.html"; "{0}  {1}" -f (Get-Item $f).Length, (Get-FileHash $f -Algorithm SHA256).Hash
```
Result: 777888 / 3BA61ADA…5B1E, a match.

### 12:12 — Put v101 into the app folder + git status
**Run in:** Dell → PowerShell
```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v101.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 101}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"; git status
```
Result: 777888 / {"version": 101} / only the 2 expected files.

### 12:14 — Commit, push v101, wait, check live
**Run in:** Dell → PowerShell
```powershell
git add www/index.html www/version.json; git commit -m "v101: Artist Development tab without Dennis (he has his own Ask Dennis tab), Back label for Ask Dennis"; git push; Start-Sleep -Seconds 90; curl.exe -s "https://kandiesapp.com/version.json?nocache=$(Get-Random)"
```
Result: commit `2580869` pushed. Still 100 until the Netlify approval at 12:21.

### 12:43 — Check the v102 download
**Run in:** Dell → PowerShell
```powershell
$f="$env:USERPROFILE\Downloads\index-v102.html"; "{0}  {1}" -f (Get-Item $f).Length, (Get-FileHash $f -Algorithm SHA256).Hash
```
Result: 784504 / C78273B4…E026, a match.

### 12:43 — Put v102 into the app folder + git status
**Run in:** Dell → PowerShell
```powershell
Copy-Item "$env:USERPROFILE\Downloads\index-v102.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 102}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"; git status
```
Result: 784504 / {"version": 102} / only the 2 expected files.

### 12:45 — Commit, push v102, wait, check live
**Run in:** Dell → PowerShell
```powershell
git add www/index.html www/version.json; git commit -m "v102: Share buttons (artist pages + Share Kandies), ?install page for business card QR, ?artist links, TV lite mode"; git push; Start-Sleep -Seconds 90; curl.exe -s "https://kandiesapp.com/version.json?nocache=$(Get-Random)"
```
Result: `2580869..5e1cec9 master -> master`, then {"version": 102}. No approval needed.

### 12:52 — List workflows + look for the app version (read-only)
**Run in:** Dell → PowerShell
```powershell
Get-ChildItem ".github\workflows" | Select-Object Name; Select-String -Path "android\app\build.gradle" -Pattern "versionCode|versionName"
```
Result: `android-release.yml`, `android.yml`. The version search showed nothing on this try.

### 12:53 — Read the release workflow (read-only)
**Run in:** Dell → PowerShell
```powershell
Get-Content ".github\workflows\android-release.yml"
```
Prints the workflow. Result: a manual run that builds a signed `.aab` from secrets by name, prints the SHA-256, deletes the key, and uploads the artifact `kandies-release-aab` (kept 7 days).

### 12:54 — Find the version numbers (read-only)
**Run in:** Dell → PowerShell
```powershell
Get-ChildItem android -Recurse -Include *.gradle,*.gradle.kts,*.properties -File -ErrorAction SilentlyContinue | Where-Object { $_.FullName -notmatch '\\build\\|\\.gradle\\' } | Select-String -Pattern "versionCode|versionName"
```
Searches the Android project settings, skipping build folders. Result: app `versionCode 2` / `versionName "1.1"`. The plugin library's 1 / "1.0" was left alone.

### 12:54 — Bump the app to 1.2 (versionCode 3)
**Run in:** Dell → PowerShell
```powershell
$g="android\app\build.gradle"; (Get-Content $g) -replace 'versionCode 2$','versionCode 3' -replace 'versionName "1.1"','versionName "1.2"' | Set-Content $g; Select-String -Path $g -Pattern "versionCode|versionName"; git status
```
Replaces the two version lines, shows them, and runs git status. Result: versionCode 3 / "1.2"; only `android/app/build.gradle` modified.

### 12:55 — Check the diff, commit and push the bump
**Run in:** Dell → PowerShell
```powershell
git diff --stat; git add android/app/build.gradle; git commit -m "Android 1.2 (versionCode 3): Dennis, Ask Dennis tab, video likes, Share, Chromebook freeze fix"; git push
```
Result: `1 file changed, 2 insertions(+), 2 deletions(-)`; commit `c783bb6`, `5e1cec9..c783bb6 master -> master`.

### ~12:56 – 13:35 — Android Release Build (GitHub website, no command)
GitHub → Actions → Android Release Build → Run workflow (master). Run #6 stayed Queued 35 min and was cancelled. "Re-run all jobs" was used with debug logging off, and run #7 was started. Both stayed Queued.

### 13:37 / 13:38 — Checks (websites, no command)
- githubstatus.com: everything Normal.
- github.com/settings/billing: usage inside the free plan.
