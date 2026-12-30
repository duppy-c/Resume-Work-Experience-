# Session Notes: Deploying From GitHub Safely, Least-Privilege App Access, Link Input Checks and a Stuck CI Build
Dates: 2026-12-26 to 2026-12-30 (Eastern Time, UTC-05:00)

## Session Time
Times come from when each message, paste or photo was sent. Rules used for this table:
- **Break** = only where the log says Devin declared a break. None were declared Dec 26–30.
- **Interruption** = any other gap of 30 minutes or more with no logged messages. These are **not** counted as active work.
- Gaps under 30 minutes, and waits for builds/deploys, are counted as active.
- A block with only one message is counted as 0 min.

### Dec 26
| Block | Start–End | Duration |
|---|---|---|
| Block 1: note-only request (Browse video likes) | 05:54 | 0 min |
| Interruption (no logged messages) | 05:54–15:06 | 9 hr 12 min |
| Block 2: one question (MacBook Pro 2013) | 15:06 | 0 min |

- **Active:** 0 min (planning notes only)

### Dec 27
| Block | Start–End | Duration |
|---|---|---|
| Block 1: voice — BMI license research | ~12:30–13:06 | about 36 min |
| Interruption (no logged messages) | 13:06–20:44 | 7 hr 38 min |
| Block 2: session start, database check, v99 build + tests | 20:44–~21:15 | about 31 min |
| Interruption (no logged messages) | ~21:15–~23:00 | about 1 hr 45 min |
| Block 3: voice — live streaming, n8n, deploy plan | ~23:00–23:27 | about 27 min |

- **Active:** 36 + 31 + 27 = **about 94 min = 1 hr 34 min**
- **Elapsed:** ~12:30–23:27 = about 10 hr 57 min. Check: 94 + 563 interruptions = 657 min.

### Dec 28
| Block | Start–End | Duration |
|---|---|---|
| Block 1: one question (business card QR codes) | 06:15 | 0 min |
| Interruption (no logged messages) | 06:15–12:31 | 6 hr 16 min |
| Block 2: business card design + QR check | 12:31–12:36 | 5 min |
| ONN launcher logcat review | time not logged | not counted |

### Dec 29
| Block | Start–End | Duration |
|---|---|---|
| Pi 3 security-box prompt (written + revised) | time not logged | not counted |

### Dec 30
| Block | Start–End | Duration |
|---|---|---|
| Block 1: v99 deploy, Dennis back online, v100–v102, Netlify ↔ GitHub, Android 1.2 build attempt | 11:02–13:39 | 2 hr 37 min |

- The longest gap inside the block (12:56–13:27, 31 min) was spent waiting for the GitHub build, with a voice sidebar, so it's counted as active.
- **Active:** **157 min = 2 hr 37 min**. **Elapsed:** 11:02–13:39 = 2 hr 37 min.

**Total active Dec 26–30 (logged times): about 94 + 5 + 157 = 256 min = about 4 hr 16 min.**

## Goal
1. Put the Dennis API back on the internet and ship his app tab to testers, without exposing anything new.
2. Replace manual uploads with deploys from GitHub, giving Netlify the least access it needs.
3. Add shareable links (`?artist=`, `?install`) without opening an injection hole.
4. Build a signed Android release in CI without leaking the signing key.

## Setup
- **Dell desktop** (Windows, PowerShell, Firefox): main workstation, git repo `duppy-c/kandies-app` (private).
- **Raspberry Pi 4, "hDennis-pi" SD card:** Dennis API (FastAPI). Public service on 127.0.0.1:8000, internal on 127.0.0.1:8001. Exposed only through Tailscale Funnel on port 8000.
- **Netlify** (kandiesapp.com) for the website; **Supabase** backend; **GitHub Actions** builds the signed Android bundle.
- **iPhone** (Safari) and Android for phone tests.
- Pi 4 also has a Parrot OS card and a Hermes card; only one card runs at a time.

## Timeline
| HH:MM | Event |
|---|---|
| Dec 26 05:54 | Request: like button on the Browse music video (queued) |
| Dec 26 15:06 | 2013 MacBook Pro can't build for the App Store (macOS too old for Xcode 26) |
| Dec 27 ~12:30 | Voice: BMI license; decision to send real play reports |
| Dec 27 13:06 | Task: anti-fake-stream protections |
| Dec 27 21:02 | Read-only DB check: Browse video = the artist's own video file |
| Dec 27 ~21:15 | v99 built and headless-tested |
| Dec 28 12:36 | Business card with 2 QR codes done (both decode) |
| Dec 29 | Pi 3 security-box prompt written and revised |
| Dec 30 11:03 | v99 file hash verified before deploy |
| Dec 30 11:05 | Wrong-terminal mistake (`sudo` in PowerShell): no effect |
| Dec 30 11:14 | Funnel on, port 8000 only |
| Dec 30 11:15 | Outside `/health` check: 200 |
| Dec 30 11:20 | v99 live (last manual drop) |
| Dec 30 11:43 | v100 committed after a clean `git status` |
| Dec 30 11:53 | GitHub OAuth screen checked (real github.com, returns to api.netlify.com) |
| Dec 30 11:54 | Netlify GitHub App limited to **one repo** |
| Dec 30 11:57 | First deploy from GitHub; live version 100 |
| Dec 30 12:19 | Netlify held v101: "Git contributor without a Netlify account" |
| Dec 30 12:21 | Matched GitHub duppy-c to Devin's Netlify account (didn't turn on auto-approve for everyone) |
| Dec 30 12:22 | v101 live |
| Dec 30 12:45 | v102 live with no approval needed: the match works |
| Dec 30 12:53 | Release workflow reviewed: secrets used by name; key file deleted after the build |
| Dec 30 12:55 | Android versionCode 3 / 1.2 pushed |
| Dec 30 13:29 | Build #6 stuck "Queued" 33 min |
| Dec 30 13:37 | GitHub status: all Normal |
| Dec 30 13:38 | Billing: inside the free plan → not a billing block |
| Dec 30 13:39 | Session end; build #7 left queued |

## Problem Log
| # | Problem | Found | Fixed | Time to fix | Cause |
|---|---|---|---|---|---|
| 1 | Hash command printed "Path is null" | Dec 30 11:02 | 11:03 | 1 min | Command used a `$file` variable that was never set |
| 2 | `sudo` not recognized | 11:05 | 11:14 | 9 min (incl. SD card swap) | Pi command typed in Dell PowerShell; Pi had the Parrot card in |
| 3 | Dennis showed "D", no picture | 11:21 | 11:45 | 24 min | Picture placeholder was empty |
| 4 | Picture file wouldn't download | 11:34 | 11:39 | 5 min | Browser didn't save the .webp/.zip; fixed by building the picture into the page |
| 5 | Couldn't find Netlify "Project configuration" | 11:47 | 11:51 | 4 min | New Netlify layout; my wrong pointer to Firefox's sidebar; used the direct URL |
| 6 | v101 pushed but not live | 12:16 | 12:22 | 6 min | Netlify's Git-contributor gate didn't know duppy-c was Devin |
| 7 | Copied share link opened a Google search | 12:49 | open (parked) | — | Copy included the share sentence + link |
| 8 | Android release build stuck "Queued" | 13:29 | open | — | GitHub-side queue problem (status Normal, billing fine) |

## Security Findings / Hardening Done

### 1. Netlify deploy gate: deploys from unknown Git authors are held
- **Found:** v101 pushed at 12:14 but still served v100 at 12:16.
- **Proof test:** Netlify Activity showed "Deploy request from a Git contributor… The contributor doesn't have a Netlify team member account."
- **Fix:** **Approve and match with existing team member**: GitHub `duppy-c` matched to Devin's own Netlify account. I did **not** turn on "auto-approvals". That would let anyone's commits deploy, and the gate exists to stop that.
- **Re-test:** v102 pushed at 12:45 went live in about 90 seconds with no request. Unknown authors still need approval.

### 2. Least-privilege access for Netlify on GitHub
- **Found:** GitHub's Netlify app install offers "All repositories" or "Only select repositories".
- **Fix:** Only select repositories → `duppy-c/kandies-app`. Other private repos (cybersecurity-labs, pi-labs, kandies-build-notes and more) stay hidden. Permissions requested: read code/metadata; read/write checks and commit statuses.
- **Proof:** Netlify's repo picker listed **only** kandies-app.

### 3. OAuth screen checked before approving
- The authorize page was on `github.com/login/oauth/authorize` and returned to `api.netlify.com`. It asked only for identity and email read; repo access was chosen separately.
- The address bar held an OAuth `state` token, so that screenshot is kept private.

### 4. Input checks on new link parameters (`?artist=`)
- **Risk:** a link parameter that ends up in the page could carry an injection.
- **Fix:** `?artist=` is accepted only if it matches the exact ID format (8-4-4-4-12 hex). The address bar is cleaned after reading.
- **Proof test (headless):** `?artist=<script>alert(1)</script>` → ignored (nothing stored, no page error). A valid ID → stored, then the artist opens after sign-in.

### 5. Dennis exposure back on, same limits as Dec 25
- Funnel serves only port 8000 (the public API). Outside `/health` = 200.
- The Dec 25 controls are unchanged: internal routes 404 from outside, rate limit 30/min per visitor, CORS allowlist.
- Funnel can be turned off with `sudo tailscale funnel --https=443 off`.

### 6. Secrets in CI (release workflow review)
- The signing key and password come from GitHub secrets by name. No secret is printed; only the certificate's SHA-256 fingerprint is shown.
- The key file is deleted in an `if: always()` step, even if the build fails.
- **Debug logging was left off on re-run**, because it can print extra details into the logs.
- To do: check the printed SHA-256 against Play Console's upload certificate before uploading.

### 7. Change control
- File size + SHA-256 checked before every deploy (v99–v102).
- `git status` before every commit; only the expected files changed; no keystore, `.env` or password files.
- Version bump reviewed with `git diff --stat`: 2 lines.

### 8. No silent failures
- More silent catches now log a warning: video-like save, service worker registration, share and links code. Problems show up in the console instead of failing quietly.

### 9. Evidence privacy
- Kept private / not in the public zip:
  - screenshots with deploy IDs or the OAuth state token
  - the account email
  - private repo names
  - personal contacts in the share sheet
  - a public IP address (VPN)
  - an artist ID

## Key Lessons / Key Technical Facts
- A GitHub-linked host can block deploys from authors it doesn't recognize. Matching your own identity is safer than auto-approving everyone.
- Pick the smallest GitHub App scope ("Only select repositories").
- A link parameter is user input: check its format before using it, and never place it into the page raw.
- iPhone's share sheet "Copy" copies the text plus the URL. If the share includes a sentence, the copied value isn't a clean link.
- A CI run stuck in "Queued" with no steps isn't a code problem. Check the status page, then billing, then cancel and re-run.
- Run Pi commands only after checking the prompt (`user@hDennis-pi`); PowerShell has no `sudo`.

## Future Assignment Ideas (own systems / in scope only)
- Compare Netlify's Git contributor gate with GitHub branch protection rules and required reviews.
- Write a short test plan for URL parameter validation (allow-list vs block-list) on my own site.
- Map secrets handling in a CI pipeline: where secrets live, when they're exposed, how they're cleaned up.
- Pi 3 home security box: Pi-hole + honeypot, LAN only (prompt ready).

## Open Items
1. Android 1.2: build #7 queued; check the fingerprint, upload to Play.
2. Add `@capacitor/share` for the Android app share sheet.
3. Share link should copy only the link.
4. Fake-stream protections (exploit test → fix → re-test).
5. Pi uploads cleanup; claim-code hardening; backups; MFA.

## Next Steps
1. Check build #7. If it's still queued: cancel → re-run once → local build or GitHub Support.
2. After the upload: phone-test 1.2 on Android, the Chromebook and the ONN stick; re-check ANRs.

## Sources
- GitHub Community, "GitHub Actions stuck in Queued state" (Dec 29 2026): https://github.com/orgs/community/discussions/216689
- GitHub Community, stuck-queued runs and incidents: https://github.com/orgs/community/discussions/211761
- Netlify Support Forums, deploy requests from Git contributors and matching team members: https://answers.netlify.com/t/github-autodeploy-not-working-after-account-mail-changed/124500
- Netlify Docs, linking a repository: https://docs.netlify.com/build/git-workflows/repo-permissions-linking
- Netlify Changelog, untrusted deploys policy (Nov 16 2026): https://www.netlify.com/changelog/2026-11-16-untrusted-deploys-policy/
- GitHub Status: https://www.githubstatus.com/

## Appendix A: Evidence file list
Public zip: `2026-12-26_to_30_evidence.zip`. Kept **private** (not in the zip) because they show a deploy ID, an OAuth token, an account email, private repo names, personal contacts, an IP address or an artist ID:
- 1120 Netlify v99 published, 1147 Netlify layout, 1153 GitHub authorize, 1154b/c repo lists, 1217 / 1219 / 1221 Netlify deploys and match screen, 1246 #2 and #4 share sheets (contacts), 1249 #1 and #2 link test (artist ID, IP).

| File | Bytes | What it shows |
|---|---|---|
| 2026-12-28_1236_business-card-back.png | 62,904 | Business card back (2 QR codes: Google Play, kandiesapp.com/?install) |
| 2026-12-28_1236_business-card-front.png | 205,136 | Business card front (logo, wordmark, tagline, kandiesapp.com) |
| 2026-12-30_1121_phone-v99-dennis-panel.png | 828,765 | iPhone: v99 Dennis panel loads (no picture yet) |
| 2026-12-30_1124_dennis-avatar-cartoon-original.jpg | 222,447 | Dennis cartoon picture Devin chose |
| 2026-12-30_1124_phone-v99-browse-video-like.png | 2,352,218 | iPhone: Browse featured video like ♥ 1 (v99) |
| 2026-12-30_1151_netlify-developer-settings-repo-not-linked.jpg | 618,019 | Netlify Developer settings: repository "Not linked" |
| 2026-12-30_1154a_github-install-netlify-only-select.jpg | 539,813 | GitHub Netlify app install: "Only select repositories" + permissions |
| 2026-12-30_1156_netlify-select-repo-only-kandies-app.jpg | 469,970 | Netlify repo picker shows only kandies-app (least privilege proof) |
| 2026-12-30_1157_netlify-build-settings.jpg | 462,915 | Netlify build settings: master / empty base / empty build cmd / publish www |
| 2026-12-30_1158_phone-v100-ask-dennis-1.png | 698,677 | Phone check v100 Ask Dennis (menu, page, BMI, credits, tracker, picks) |
| 2026-12-30_1158_phone-v100-ask-dennis-2.png | 799,335 | Phone check v100 Ask Dennis (menu, page, BMI, credits, tracker, picks) |
| 2026-12-30_1158_phone-v100-ask-dennis-3.png | 685,802 | Phone check v100 Ask Dennis (menu, page, BMI, credits, tracker, picks) |
| 2026-12-30_1158_phone-v100-ask-dennis-4.png | 855,570 | Phone check v100 Ask Dennis (menu, page, BMI, credits, tracker, picks) |
| 2026-12-30_1158_phone-v100-ask-dennis-5.png | 885,819 | Phone check v100 Ask Dennis (menu, page, BMI, credits, tracker, picks) |
| 2026-12-30_1158_phone-v100-ask-dennis-6.png | 896,535 | Phone check v100 Ask Dennis (menu, page, BMI, credits, tracker, picks) |
| 2026-12-30_1206_phone-v100-develop-menu.png | 638,889 | iPhone: v100 menu with Ask Dennis |
| 2026-12-30_1207_phone-v100-browse-video-playing-songs-hiphop.png | 1,669,965 | iPhone: Browse video keeps playing after Songs + Hip-Hop (v100) |
| 2026-12-30_1218_netlify-liveapp-menu-nothing-in-progress.jpg | 535,733 | Netlify: "Nothing in progress" while v101 was held |
| 2026-12-30_1220_netlify-approve-options.jpg | 541,270 | Netlify deploy request options (Approve and match with existing team member) |
| 2026-12-30_1236_phone-v101-artist-development.png | 689,868 | iPhone: v101 Artist Development without Dennis |
| 2026-12-30_1236_phone-v101-menu.png | 751,170 | iPhone: v101 menu (Artist Development, Ask Dennis) |
| 2026-12-30_1246_phone-v102-1.png | 1,994,282 | iPhone: artist page with Share button (v102) |
| 2026-12-30_1246_phone-v102-3.png | 852,871 | iPhone: menu with Share Kandies (v102) |
| 2026-12-30_1246_phone-v102-5.png | 716,141 | iPhone: ?install shows Add to Home Screen steps (v102) |
| 2026-12-30_1249_phone-v102-link-test-3.png | 999,640 | iPhone: pasted share text opened a Google search (problem #7) |
| 2026-12-30_1329_github-release-build-6-queued.jpg | 591,084 | GitHub Actions: Android Release Build #6 Queued 33 min |
| 2026-12-30_1331_github-build-6-cancelled.jpg | 498,072 | GitHub Actions: #6 cancelled after 35 min, no steps ran |
| 2026-12-30_1335_github-runs-7-and-6-queued.jpg | 520,038 | GitHub Actions: #7 and #6 queued; #5/#4 took ~3 min |
| 2115_v99-headless-test-output.txt | 2,896 | Dec 27 v99 headless test output (Browse video likes + v97/v98 regression) |
| test-v100-ask-dennis.png | 135,917 | Headless test screenshot: Ask Dennis page |
| test-v100-develop.png | 131,212 | Headless test screenshot: Artist Development with Ask Dennis card (v100, removed in v101) |
| test-v100-menu.png | 63,569 | Headless test screenshot: menu with Ask Dennis |
| test-v102-artist-share.png | 77,964 | Headless test screenshot: artist page Share button |
| test-v102-install-android.png | 178,246 | Headless test screenshot: Android ?install sheet with Google Play button |
| test-v102-menu.png | 54,227 | Headless test screenshot: menu with Share Kandies |

## Appendix B: Session log, word for word (Dec 26–30)
Copied from the running session log. Money figures are replaced with [amounts kept private]; the tailnet name is shown as `<tailnet>`.

## Dec 26
### 05:54 ET — Request (user, verbatim)
"I want to add a like button to music videos that are on the browse page as well that's important seeing that the browse page is the second page most people will land on"
- Code check (v98): Browse "Featured Video" comes from table browse_video (one row, id=1: artist_id, video_key, video_title, poster_key), uploaded by admin with a 'browse-' file name. It is NOT a row in artist_videos, and video_likes points at artist_videos(id). Need to see whether the current featured video is also one of the artist's own videos before designing.
### 05:54 ET — User: "Add that to the next round of patchwork I'm just making a note. I'm not starting work right now. We'll start it later tonight."
- QUEUED for next patch batch (tonight, Dec 26): like button on the Browse page Featured Video. First step when work starts: run the read-only browse_video vs artist_videos query, then build (share likes with the artist's matching video, or its own like count if it's a separate upload).
### Dec 26 15:06 ET — Question: would a MacBook Pro 2013 work for the Capacitor iOS wrap? Answer: No.
- Late 2013 MacBook Pro tops out at macOS Big Sur 11. App Store Connect requires Xcode 26+ / iOS 26 SDK since Apr 28, 2026; Xcode 26 needs macOS Sequoia 15.6+; Xcode 27 needs Apple silicon + Tahoe 26.6, and 27 SDKs become required from April 2027. → Need an Apple silicon Mac (or a cloud Mac).

## Dec 27
### ~12:30–13:06 ET — Voice call (summary; money figures kept out of public notes)
- Discussed BMI digital license and payouts. Key facts found: BMI's small digital licenses are flat yearly tiers with "no reporting requirements"; without play reports, BMI distributes using proxy data from big services, so the money would mostly follow big names. Devin: will NOT skip reports ("I'm not going to allow them to just pick and choose who they want to give money to"). Future build: play-count export (song, artist, plays) for BMI.
### 13:06 ET — Task added (user, verbatim): "Put on the task list, we need to develop or we need to develop some type of security parameters to stop people from um, doing illegal streams."
- Added to task list: anti-fake-stream protections (needed so play counts, Spotlight and BMI reports stay honest).

### 20:44 ET Dec 27 — SESSION START (user: "okay lets get to work")
Plan: (1) read browse_video vs artist_videos → build Browse featured-video like into the same batch (v99, replaces undeployed v98); (2) Funnel back on; (3) one Netlify drop + commit; (4) Play build with versionCode bump; (5) Play Console ANR check.

### 21:02 ET — browse_video check (pasted, verbatim; IDs replaced)
```
| artist_id | video_key | video_title | same_file_on_artist_page | artist_video_count | artist_video_titles |
| <uuid> | artist-<uuid>-1788229833955.mp4 | Excellence(Freedom Messiah) Ft. Byg Cheef | 1 | 1 | Excellence(Freedom Messiah) Ft. Byg Cheef |
```
- Same file as the artist's own video → the Browse heart will share that video's likes (one count on Browse and the artist page). No database change needed.

### ~21:03–21:15 ET — v99 BUILT (Claude) = v98 (Dennis tab) + Browse featured-video likes
index-v99.html: 763222 bytes, SHA256 FB77AA38E81702F80946C5EF8592A923E5FFABCF0F1D0CAEC391BA65D447707B (patch_v99.py, v99.diff)
- Browse load finds the artist_videos row with the same video_key → heart under the Featured Video shares that video's likes (one count on Browse + artist page). No match (admin-only upload) → no heart.
- loadMyVideoLikes now updates only the videos asked about (Browse + artist page share one set). Like counts come from the page showing (videoLikeCountsMap).
- Two silent catch blocks now log a warning.
Headless (ev/2115_v99-headless-test-output.txt): Browse heart shows ♥4 liked; unlike → delete, ♡3, video element kept; like → insert {video_id, user_id}, ♥4; no-match video → no heart, video still shows; regression: v97 video-like suite and v98 Dennis suite all pass on v99; no errors.
- v98 never deployed; v99 replaces it.
### Dec 27 ~23:00–23:22 ET — Voice: live streaming research (future build after Apple launch)
- Devin sent MediaMTX (mediamtx.org) and Larix Broadcaster (Softvelum). Fit: artist streams from phone (Larix) → MediaMTX server → listeners in Kandies (HLS). Run on a rented cloud server, not the Pi/home internet; lock to approved artists. Alternative: Cloudflare Stream (paid per minute watched). Saved to project memory as a future build.
- BMI form check: page lists one-time yearly fee tiers [amounts kept private], priced on forecast revenue and streaming hours; form asks Music Type (Audio Only / Audio-Visual Only) and Music Use (incl. Virtual Concerts). BMI's page doesn't say what changes the price → ask BMI. Note: Kandies already has music videos (audio-visual) today.
### Dec 27 23:24–23:27 ET — Voice: n8n + workflow
- n8n (self-hosted automation) → current build after v99 + Play build; start with one workflow; keep private on Tailscale. Netlify ↔ GitHub auto-deploy agreed (Devin: credits aren't a concern); v99 = last manual drop.
### 23:27 ET — "send me back the commands. Let's get to work." Next: v99 hash check.

## Dec 28
### 06:15 ET — Question: business cards with two QR codes (Play Store app + web app), and a QR that auto-adds the web app to the home screen. Answer: cards + 2 QR codes yes; auto-install no (browsers require the user to tap). Workaround: QR to an install page (Android Install button via beforeinstallprompt; iPhone step-by-step).
### 12:31–12:36 ET Dec 28 — Business card design created (Design canvas 'Kandies business card'): front = candy logo, Kandies gradient wordmark, tagline, kandiesapp.com; back = 2 QR codes (Google Play com.kandiesapp.app; https://kandiesapp.com/?install), both decoded OK. 3.5x2 in. Task added: build the ?install page.

## Dec 30
### 11:02 ET (16:02 UTC) — v99 check attempt (pasted, verbatim)
```
PS C:\Users\Studio One> "Hash: $((Get-FileHash $file -Algorithm SHA256).Hash.ToLower())"
Get-FileHash : Cannot bind argument to parameter 'Path' because it is null.
...
Hash:
```
- Not my command: it used a $file variable that was never set in this window, so PowerShell had no file to hash. Resent the full command with the path written out.
### 11:03 ET — v99 download verified (pasted, verbatim)
```
PS C:\Users\Studio One> (Get-Item "$env:USERPROFILE\Downloads\index-v99.html").Length; (Get-FileHash "$env:USERPROFILE\Downloads\index-v99.html" -Algorithm SHA256).Hash
763222
FB77AA38E81702F80946C5EF8592A923E5FFABCF0F1D0CAEC391BA65D447707B
PS C:\Users\Studio One>
```
MATCH.
### 11:05 ET — v99 copied into www, version.json set (pasted, verbatim)
```
PS C:\Users\Studio One> cd "$env:USERPROFILE\kandies-app"; Copy-Item "$env:USERPROFILE\Downloads\index-v99.html" ".\www\index.html" -Force; Set-Content ".\www\version.json" '{"version": 99}' -NoNewline; (Get-Item ".\www\index.html").Length; Get-Content ".\www\version.json"
763222
{"version": 99}
PS C:\Users\Studio One\kandies-app>
```
OK. Next: turn Funnel back on (Dennis must be reachable before the drop).
### 11:05 ET — Funnel command run on the wrong machine (pasted, verbatim)
```
PS C:\Users\Studio One\kandies-app> sudo tailscale funnel --bg 8000
sudo : The term 'sudo' is not recognized as the name of a cmdlet, function, script file, or operable program. ...
    + FullyQualifiedErrorId : CommandNotFoundException
```
- Harmless: it ran in Dell PowerShell, which has no sudo, so nothing changed. It has to run on hDennis-pi.
### ~11:06–11:14 ET — swapped Pi 4 SD card from Parrot OS to the Dennis card (voice)
### 11:14 ET — Funnel back on (pasted, verbatim; tailnet name redact in public notes)
```
duppy_coder@hDennis-pi:~ $ sudo tailscale funnel --bg 8000
Available on the internet:

https://hdennis-pi.<tailnet>.ts.net/
|-- proxy http://127.0.0.1:8000

Funnel started and running in the background.
To disable the proxy, run: tailscale funnel --https=443 off
duppy_coder@hDennis-pi:~ $
```
OK. Next: outside /health check from the Dell before the Netlify drop.
### 11:15 ET — outside /health check (pasted, verbatim; tailnet redact in public notes)
```
PS C:\Users\Studio One\kandies-app> curl.exe -s -o NUL -w "%{http_code}`n" https://hdennis-pi.<tailnet>.ts.net/health
200
PS C:\Users\Studio One\kandies-app>
```
OK — Dennis reachable. Next: Netlify drop of www (v99, last manual drop).
### 11:20 ET — Netlify drop v99 Published (photo: ev/2026-12-30_1120_netlify-v99-published.jpg — BLUR deploy ID in URL bar + preview URL before public use)
- Screen shows: Versions / "Dropped www" — "You dropped 20 files" (/delete-account.html, /get-kandies.html, /google…html, /icon-192.png, /icon-512.png, and 15 more) — Drop / Live — "What happened · 3 steps · no credits" — Published.
- Banner: "You're looking at "Dropped www", which went live just now."
- Credits: 2,733. Agent box left empty. Last manual drop.
Next: phone checks (v99 Dennis tab + Browse video like).
### 11:21 ET — phone check v99, Artist Development Assistant tab (screenshot: ev/2026-12-30_1121_phone-v99-dennis-panel.png)
- Dennis panel loads (not offline): "Hi, I'm Dennis" + BMI sign-up / Credits check / Song tracker / Dennis's picks, then Guides below.
- Devin (verbatim): "His picture is not in the profile picture. Also, I would like to give him his own separate tab. It just looks like a lot bunched up together."
- Cause of missing picture: v98/v99 code has `const DENNIS_IMG = '';` (placeholder, shows "D") — no Dennis image was ever put into the app. Devin made two versions Dec 16 (illustrated/cartoon and photo-real). Need the file from him.
- Added to next patch (v100): Dennis gets his own tab + his picture.
### 11:24 ET — Devin's answers + Browse like check
- Picture: sent the cartoon/illustrated Dennis (ev/2026-12-30_1124_dennis-avatar-cartoon-original.jpg, 1024x1024).
- Tab name (verbatim): "Ask Dennis"
- Browse screenshot (ev/2026-12-30_1124_phone-v99-browse-video-like.png): FEATURED VIDEO "Excellence(Freedom Messiah) Ft. Byg Cheef" with pink heart + count 1 — v99 Browse video like PASS.
### 11:25–11:45 ET — built v100 (patch_v100.py)
- Ask Dennis gets its own menu item + page (Dennis's picture, bigger centered intro, all 4 features). Artist Development Assistant page now shows a small "Ask Dennis →" card instead of the full panel.
- DENNIS_IMG = 'dennis.webp' (cartoon picture cropped to the circle, 256x256, 8,556 bytes) — new 21st file in www.
- Browse (task #13): switching Artists/Songs or a genre keeps the same featured video element, so it keeps playing.
- Two silent errors now log a warning (video like save failure; service worker register).
- Tests: t100 (browse keeps video through Songs→Artists→genre, like still works; Ask Dennis menu/page/avatar/features; develop link + back) PASS; regressions t97, t98 (pointed at the new tab), t99 PASS; 0 page errors.
### 11:34 ET — health re-check 200; v100 hash check: both files "does not exist" in Downloads (not downloaded yet on the Dell). Nothing changed.
### 11:36 ET — index-v100.html MATCH (766940 / 1B5654B8…4E62). dennis.webp still not in Downloads (ran twice).
### 11:36 ET — Downloads search: no dennis.webp (only old dennis evidence zips/notes). Sent dennis-picture.zip as a reliable download.
### 11:37 ET — dennis-picture.zip also not in Downloads (2nd failed download). Stopped retrying.
- Fix: built Dennis's picture into index.html itself (data:image/webp, 8,556-byte picture → page grows ~11.5 KB). No extra file; www stays 20 files. Re-ran t100/t97/t98/t99: PASS, picture loads (256 px), 0 errors.
### 11:39 ET — new v100 download verified (pasted, verbatim)
```
$f="$env:USERPROFILE\Downloads\index-v100.html"; "{0}  {1}" -f (Get-Item $f).Length, (Get-FileHash $f -Algorithm SHA256).Hash
778460  1C7A5C814496892E68AC3505D75F046D15C846886616E10A2A8FD4907EA2F6F9
```
MATCH. Next: copy into www, version.json 100.
### 11:40 ET — v100 copied into www (pasted, verbatim)
```
778460
{"version": 100}
20
```
OK. Plan: commit + push (v99 + v100), then connect Netlify to GitHub so the push deploys v100 (no manual drop).
### 11:41 ET — git status (pasted, verbatim)
```
On branch master
Your branch is up to date with 'origin/master'.
Changes not staged for commit:
        modified:   www/index.html
        modified:   www/version.json
```
Clean: only the 2 expected files, no keystore/.env/passwords.
### 11:43 ET — commit + push (pasted, verbatim)
```
warning: in the working copy of 'www/index.html', LF will be replaced by CRLF the next time Git touches it
[master 3d9ee26] v100: Ask Dennis tab with his picture, Browse video keeps playing when switching tabs (includes v99 Dennis + Browse video likes)
 2 files changed, 452 insertions(+), 18 deletions(-)
...
To https://github.com/duppy-c/kandies-app.git
   cdb9548..3d9ee26  master -> master
```
OK. LF/CRLF warning is harmless (Windows line endings in the local copy only). Next: connect Netlify to GitHub (task #15).
### 11:47 ET — Netlify: "Not seeing project configuration" (photo ev/2026-12-30_1147_netlify-new-layout-no-config-menu.jpg; blur deploy ID in status-bar link)
- Netlify shows its new agent layout (Versions / Live app, icon rail on left, gear at bottom-left). Docs' "Project configuration" is behind the gear / the configuration URL.
### 11:47–11:51 ET — finding the setting
- My mistake: I said the gear on the left strip; that strip is Firefox's sidebar, not Netlify. Used the direct address instead.
- 11:51 photo (ev/2026-12-30_1151_netlify-developer-settings-repo-not-linked.jpg): Netlify → Manage / Developer settings → Repository: "Current repository: Not linked", "Link repository" dropdown. (New layout calls it Developer settings; URL .../configuration/developer-settings.)
### 11:52 ET — Link repository dropdown shows two choices: link to existing repository / push to new repository. → choose existing.
### 11:53 ET — GitHub "Authorize Netlify" (photo ev/2026-12-30_1153_github-authorize-netlify.jpg — BLUR address bar: it holds the OAuth state token)
- Real GitHub page (github.com/login/oauth/authorize), sends back to api.netlify.com. Asks: verify identity (duppy-c), know which resources you can access, act on your behalf; Email addresses (read). Netlify app created 9 years ago, >1K users.
- This step only lets Netlify know who you are; repo access is picked on the next GitHub screen (Netlify app install → Only select repositories).
### 11:54 ET — GitHub "Install Netlify" on Duppy-C (photos ev/2026-12-30_1154a/b/c — repo names visible; review before public use)
- "Only select repositories" already chosen. Permissions: read access to code and metadata; read/write checks, commit statuses, issues, pull requests; user permission: read email addresses.
- Repo list shows kandies-app at top (also cybersecurity-labs, kandies-build-notes, AI-Build, pi-labs, anansi-album-project, Resume-Work-Experience-, Kandies-public-evidence). Mouse was hovering anansi-album-project in photo b — told Devin to pick only kandies-app.
### 11:56 ET — Netlify step 2 "Select repository" (photo ev/2026-12-30_1156_netlify-select-repo-only-kandies-app.jpg)
- Only one repo visible: kandies-app (HTML, Private) — proves the GitHub app install is limited to kandies-app. PASS.
### 11:57 ET — Netlify build settings (photo ev/2026-12-30_1157_netlify-build-settings.jpg)
- Branch to deploy: master · Base directory: empty · Build command: empty · Publish directory: www · Functions directory: netlify/functions (default; folder doesn't exist, harmless). CORRECT → told Devin to click Deploy.
### 11:57 ET — live version check after GitHub auto-deploy (pasted, verbatim)
```
PS C:\Users\Studio One\kandies-app> curl.exe -s "https://kandiesapp.com/version.json?nocache=$(Get-Random)"
{"version": 100}
```
v100 LIVE via Netlify ↔ GitHub (duppy-c/kandies-app, master, publish www). Task #15 done: from now on, git push = deploy; no more manual drops.
### 11:58–12:00 ET — phone check v100 (iPhone; ev/2026-12-30_1158_phone-v100-ask-dennis-1..6.png)
- Menu: "Ask Dennis" with his picture, under Artist Development Assistant. PASS
- Ask Dennis page: big picture, "Hi, I'm Dennis", 4 features. PASS
- BMI sign-up opened and loaded real steps from the Pi ("Joining BMI as a songwriter is free…", 4 steps, Never send Dennis box, Song worksheet) → Dennis reachable from the phone over Funnel. PASS
- Credits check (file picker + "Check credits"), Song tracker ("Start my tracker" / paste key), Dennis's picks (vibe box, 10 songs, "Get my picks") all open. PASS
- Still to check: Artist Development page link card; Browse video keeps playing when switching.
### 12:06–12:07 ET — phone check v100 (cont.)
- Browse: video kept playing after Songs + Hip-Hop (screenshot shows video mid-play, Songs + Hip-Hop selected, "HIP-HOP SONGS (73)", K now-playing in Dynamic Island). Task #13 PASS.
- Devin (verbatim): "Video kept playing, but let's totally take the assistant out of the artist development tab seeing that the assistant has his own tab now"
→ v101: remove Ask Dennis card from that page, rename tab/banner back to "Artist Development", drop the Dennis sentence.
### 12:07–12:15 ET — built v101 (patch_v101.py)
- Artist Development page: Ask Dennis card removed; banner/menu renamed "Artist Development"; dropped "Dennis is here to help with the paperwork side." No Dennis text left on that page.
- Back button label now knows the Ask Dennis page ("Back to Ask Dennis").
- Tests: t101 + regressions t97/t98/t99 PASS, 0 errors.
### 12:12 ET — live still {"version": 100} (expected, v101 not pushed yet); index-v101.html MATCH 777888 / 3BA61ADA…5B1E
### 12:12 ET — v101 into www + git status (pasted): 777888 / {"version": 101} / only www/index.html + www/version.json modified. Clean.
### 12:14 ET — v101 commit + push (pasted, verbatim)
```
[master 2580869] v101: Artist Development tab without Dennis (he has his own Ask Dennis tab), Back label for Ask Dennis
 2 files changed, 6 insertions(+), 14 deletions(-)
To https://github.com/duppy-c/kandies-app.git
   3d9ee26..2580869  master -> master
```
(curl result not in paste yet — the 90 s wait was still running)
### 12:15 ET — (Devin pasted a CYB lab question by mistake: OTX URL → https://otx.alienvault.com, from lab step 3) 
### 12:16 ET — live check after v101 push: still {"version": 100} (~2 min after push). Waiting / checking Netlify deploy list.
### 12:17 ET — Netlify Versions list photo (ev/2026-12-30_1217_netlify-versions-list-scrolled.jpg; blur deploy ID in status bar)
- Shows only "Dropped www" entries (Dec 30, Dec 25, Dec 24, Dec 24); list scrollbar is partway down → newest (git) deploys likely above. Asked Devin to scroll to the top.
### 12:18 ET — Netlify "Live app" menu (photo ev/2026-12-30_1218_…): "In progress — Nothing in progress". Agent-style Versions list doesn't show Git deploys clearly → sent Devin to the classic Deploys page URL.
### 12:19 ET — FOUND why v101 isn't live (photo ev/2026-12-30_1219_netlify-deploy-request-pending.jpg; blur preview ID in status bar)
- Activity: "Live · Production deploy · Published 22 min ago" (= v100, from the repo link). Yellow box: "Deploy request from a Git contributor… has to invite them and approve… turning on auto-approvals". "Deploy requests · 1 — Production deploy · master — From a Git contributor without a Netlify account · by duppy-c · 6 min ago — Review changes".
- Cause: Netlify doesn't recognize the commit's Git author (duppy-c / the git email) as a Netlify team member, so it holds the deploy for approval. This is Netlify's Git-contributor gate (a security feature: stops outsiders' pushes from deploying).
- Plan: approve this one (it's Devin's own commit 2580869, 6 min ago matches the 12:14 push). Then match duppy-c to Devin's Netlify account so his own pushes deploy without approval, and anyone else's still wait.
### 12:20 ET — Netlify deploy request options (photo ev/2026-12-30_1220_netlify-approve-options.jpg)
- Request: Production deploy · master · by duppy-c · 7 min ago. Buttons: Reject / Further action required ▾ → Approve and invite as team member / Approve and match with existing team member / Approve and add as Git contributor.
- Chose: "Approve and match with existing team member" → match duppy-c to Devin's own Netlify account (approves this deploy AND fixes future pushes; no new seat, no outside contributor added).
### 12:21 ET — Netlify "Match with team member → Confirm" (photo ev/2026-12-30_1221_… — BLUR account email + merge ID in URL before public use)
- Matching GitHub duppy-c with Devin's own Netlify account; will approve "kandies: Production: master@2580869 — By duppy-c: v101: Artist Development tab without Dennis (he has his own Ask Dennis tab), Back label for Ask Dennis — Today at 12:13 PM". Commit matches. → click "Match contributor and approve deploy".
### 12:22 ET — v101 LIVE (pasted, verbatim)
```
PS C:\Users\Studio One\kandies-app> curl.exe -s "https://kandiesapp.com/version.json?nocache=$(Get-Random)"
{"version": 101}
```
- duppy-c now matched to Devin's Netlify account → his future pushes should deploy without approval; anyone else's still wait. Confirm on next push.
### 12:36 ET — phone check v101 (ev/2026-12-30_1236_phone-v101-*.png)
- Menu: "Artist Development" (renamed) + "Ask Dennis" with picture. PASS
- Artist Development page: title "Artist Development", "Learn how to navigate the music industry, grow your career, and get your music heard." — no Dennis card or line; Manage content + Guides. PASS
- Waiting on Devin: Share scope for next patch.
### 12:37 ET — Devin: Share scope "1 and 3" (artist pages + Share Kandies in menu; not songs)
### 12:37–12:42 ET — built v102 (patch_v102.py)
- Share: artist page "↗ Share" button (link https://kandiesapp.com/?artist=<id>); menu "↗ Share Kandies" (link https://kandiesapp.com/?install). Uses Android app share sheet (@capacitor/share, needs install in Play build), else the phone browser's share sheet, else a copy-link box. Closing the share sheet doesn't pop the copy box.
- Links: ?artist=<id> (must be a real ID format; anything else ignored) opens that artist after sign-in; ?install opens the install sheet (Android: "Get Kandies on Google Play" button + one-tap web install when Chrome offers it; iPhone: Add to Home Screen steps). Address bar cleaned after.
- TV lite mode (ONN): no sparkles, animations, blur or waveform download. On for TV browsers (Android TV / Google TV / Fire TV / onn. in the browser ID) or with ?tv=1 (remembered); ?tv=0 turns it off.
- Tests t102 (install iOS/Android, prompt, artist link, bad link ignored, share native/fallback/cancel, menu share, TV UA/on/off, normal phone) + t97/t98/t99/t101 PASS, 0 page errors.
### 12:43 ET — index-v102.html MATCH 784504 / C78273B4…E026
### 12:43 ET — v102 into www + git status: 784504 / {"version": 102} / only www/index.html + www/version.json modified. Clean.
### 12:45 ET — v102 commit + push + live check (pasted, verbatim)
```
 2 files changed, 120 insertions(+), 3 deletions(-)
To https://github.com/duppy-c/kandies-app.git
   2580869..5e1cec9  master -> master
{"version": 102}
```
v102 LIVE with NO approval needed → the duppy-c match works. Push = deploy confirmed.
### 12:46–12:47 ET — phone check v102 (iPhone; ev/2026-12-30_1246_phone-v102-1..5.png — #2 and #4 show the share sheet with personal contact names: KEEP PRIVATE / blur contacts)
- Artist page (3GL Baby): "↗ Share" next to heart. PASS
- Tap Share → iPhone share sheet "3GL Baby on Kandies · kandiesapp.com". PASS
- Menu: "Share Kandies" at bottom. Tap → share sheet "Kandies · kandiesapp.com". PASS
- kandiesapp.com/?install in Safari → "Add Kandies to your home screen" iPhone steps; address bar cleaned to kandiesapp.com. PASS
- Still to check: open a shared artist link → lands on that artist.
### 12:49–12:51 ET — shared-link test (ev/2026-12-30_1249_phone-v102-link-test-1..3.png — PRIVATE: #2 shows public IP + artist UUID; blur before any public use)
- Devin (verbatim): "I had my VPN on, but when I took it off, it just sent me to Google search"
- Cause: Share → Copy copied the whole message "Check out 3GL Baby on Kandies. https://kandiesapp.com/?artist=…", so Safari treated the pasted text as a search (Google showed a robot check while on VPN, then search results). The link itself wasn't tested yet.
- Fix for next patch: share only the title + link (no extra sentence) so Copy gives a clean link.
### 12:51 ET — Devin (verbatim): "Hey, we can do the share button thing later. I'm a little tired. I wanna go ahead and upload it to Google play council so dennis can be rolled out to the Google testers as well."
→ Share link fix parked. Starting the Play build: check the build setup in the repo first (versionCode + workflow).
### 12:52 ET — workflows: android-release.yml, android.yml. No versionCode/versionName lines found in android\app\build.gradle (file may not exist locally — Android project likely made by the workflow). Reading android-release.yml next.
### 12:53 ET — android-release.yml read (no secrets in it; uses secrets ANDROID_KEYSTORE_BASE64 / ANDROID_KEYSTORE_PASSWORD by name)
- Manual run (workflow_dispatch): npm ci → npx cap sync android → gradlew bundleRelease signed with upload key alias kandies-upload → prints SHA-256 → deletes key → uploads artifact "kandies-release-aab" (app-release.aab, kept 7 days).
- Version numbers not set by the workflow → must be in the android project files. Searching for them.
### 12:54 ET — version numbers found (pasted)
```
android\app\build.gradle:10:        versionCode 2
android\app\build.gradle:11:        versionName "1.1"
android\capacitor-cordova-android-plugins\build.gradle:24:        versionCode 1   (plugin library, not the app — leave alone)
```
Plan: app → versionCode 3, versionName "1.2".
### 12:54 ET — bumped (pasted): versionCode 3 / versionName "1.2"; git status: only android/app/build.gradle modified. Clean.
### 12:55 ET — version bump committed + pushed (pasted)
```
 android/app/build.gradle | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
[master c783bb6] Android 1.2 (versionCode 3): Dennis, Ask Dennis tab, video likes, Share, Chromebook freeze fix
To https://github.com/duppy-c/kandies-app.git
   5e1cec9..c783bb6  master -> master
```
Next: run "Android Release Build" on GitHub Actions (manual).
### ~12:56–13:27 ET — voice sidebar: Hermes is on its own SD card (hermes-pi), not the Dennis card; one card at a time on the Pi 4 (4 GB). Could combine later but Dennis must stay up for testers → wait for Pi 5 or use the Mac mini.
### 13:27 ET — Devin: "It's still building" (Android Release Build run)
### 13:29 ET — Android Release Build #6 (c783bb6, master) photo ev/2026-12-30_1329_…: "Manually triggered 33 minutes ago · Status Queued · Total duration – · Artifacts –"; release job yellow, never started.
- Not a code problem: no runner picked it up. Common causes (per GitHub community/docs search): GitHub Actions incident, Actions minutes/spending limit on the private repo, or a stuck run that clears with cancel + re-run.
- Plan: check githubstatus.com, then cancel and re-run.
### 13:31 ET — Build #6 cancelled (photo ev/2026-12-30_1331_…): "Status Cancelled · Total duration 35m 28s · Artifacts –"; release job 35m 25s, never ran a step. Re-run jobs menu open (Re-run all jobs / Re-run failed jobs) → Re-run all jobs.
### 13:32 ET — "Re-run all jobs" confirm box (release job; debug logging unchecked) → click Re-run jobs.
### 13:35 ET — Actions list (photo ev/2026-12-30_1335_…): "Run was successfully requested." Build #7 (2 min ago) Queued; #6 (re-run) Queued; #5 Dec 22 8:10 PM ✓ 2m 53s; #4 Dec 16 ✓ 2m 52s. Normal build ≈ 3 min → nothing is being picked up. Likely GitHub-side (incident) or account block (billing/minutes). Two runs queued now — keep #7, cancel #6.
### 13:37 ET — githubstatus.com (pasted): every component incl. Actions "Today Normal" (Actions 99.67% 90-day uptime). → Not a GitHub outage; check account billing/minutes next.
### 13:38 ET — GitHub billing (pasted): December usage fully covered by the free plan's included usage [amount kept private]; top repo kandies-app; no payment due, no limit banner. → NOT a billing/minutes block.
- Matches an open GitHub community report from Dec 29 2026 (runs stuck Queued, no jobs created, status page says operational). GitHub-side, account/run specific; nothing to fix in our code.
- Decision offered: leave #7 queued (it may start on its own), cancel #6; if still stuck next session → re-run, contact GitHub Support, or build the AAB locally.
