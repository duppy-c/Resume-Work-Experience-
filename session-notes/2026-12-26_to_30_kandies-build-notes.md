# Kandies Build Notes: December 26 – 30, 2026

**Time zone:** America/New_York (ET). All times are ET unless marked UTC.
**Sessions covered:** Dec 26 (short notes), Dec 27, Dec 28, Dec 29 (prompt only), Dec 30.
**Covers:** everything after the Dec 16–25 notes, from app v99 through v102, plus the Android 1.2 build attempt.
**Kept out on purpose:** money figures (BMI license prices, spending), the tailnet name, deploy IDs, artist IDs, account emails, IP addresses and personal contacts.

---

## Goal

- Get Dennis (the rules-based artist assistant on the Pi, not an AI) live in the app for testers.
- Like buttons on the Browse page's featured music video.
- Give Dennis his own tab with his picture.
- Share buttons, an install page for the business card QR codes, and a lighter mode for TV sticks.
- Stop manual Netlify drops: deploy the website straight from GitHub.
- Ship Android 1.2 to Google Play with all of the above.

---

## Results at a glance

| Item | Status |
|---|---|
| v99: Dennis tab + Browse video likes | Live Dec 30 11:20 (last manual Netlify drop) |
| v100: Ask Dennis tab with his picture, Browse video keeps playing | Live Dec 30 11:57 (first GitHub deploy) |
| v101: Artist Development tab without Dennis | Live Dec 30 12:22 |
| v102: Share buttons, `?install` page, `?artist=` links, TV lite mode | Live Dec 30 12:45 |
| Netlify ↔ GitHub auto-deploy | Done. A push to `master` now deploys the site. |
| Business card (2 QR codes) | Done Dec 28 (PNG + PDF) |
| Android 1.2 (versionCode 3) | Version bumped and pushed (commit `c783bb6`). The GitHub build is stuck in "Queued" on GitHub's side. **Not uploaded yet.** |

---

## Timeline

### Friday, December 26

| Time | What happened |
|---|---|
| 05:54 | Request: like button on the Browse page music video ("the browse page is the second page most people will land on"). Queued for the next patch. |
| 15:06 | Question: can a 2013 MacBook Pro build the iOS app? **No.** It tops out at macOS Big Sur 11. The App Store needs Xcode 26+, which needs macOS Sequoia 15.6+. An Apple-silicon Mac or a cloud Mac is needed. |

### Saturday, December 27

| Time | What happened |
|---|---|
| ~12:30–13:06 | Voice: BMI digital license. Without play reports, BMI pays out using data from big services. Devin's decision: Kandies will send play reports. Future build: a play-count export (song, artist, plays). |
| 13:06 | Task added: protections against fake streams (keeps play counts, Spotlight and BMI reports honest). |
| 20:44 | Session start. |
| 21:02 | Database check: the Browse featured video is the same file as the artist's own video. So the Browse heart can share that video's likes, and no database change is needed. |
| ~21:03–21:15 | **v99 built**: v98 (Dennis tab) + Browse featured-video likes. Headless tests passed, including the v97 and v98 suites. |
| ~23:00–23:22 | Voice: live streaming research (MediaMTX + Larix Broadcaster). Saved as a future build, after the Apple launch. |
| 23:24–23:27 | Voice: n8n automation is the next build after the Play release. Netlify ↔ GitHub auto-deploy agreed; v99 would be the last manual drop. |

### Sunday, December 28

| Time | What happened |
|---|---|
| 06:15 | Question: business cards with 2 QR codes (Play Store app + web app). Cards and QR codes are fine. A QR code can't install an app by itself, because the phone always asks the person to tap. Fix: point the QR code at an install page. |
| (time not logged) | ONN TV stick: the launcher showed "Maximum call stack size exceeded" on kandiesapp.com. Cause: the launcher's own add-on code re-installs itself on every page load. Fix on the launcher side: a run-once guard. Kandies side: a lighter TV mode (built in v102). |
| 12:31–12:36 | **Business card built**, 3.5 × 2 in. Front: candy logo, Kandies wordmark, tagline, kandiesapp.com. Back: "Scan to listen free", QR 1 = Google Play listing, QR 2 = `kandiesapp.com/?install`. Both QR codes scan correctly. Delivered as PNG + PDF. |

### Monday, December 29

| Time | What happened |
|---|---|
| (time not logged) | Wrote a prompt for another AI to set up a **Raspberry Pi 3 security box**. It's headless, with Pi-hole first, then a honeypot. LAN only, no port forwarding ever, on a freshly imaged SD card. Revised once: the Pi 3 stands alone (not on Deskflow) and gets a new Raspberry Pi Imager card, not the old Kali one. |

### Tuesday, December 30

| Time | What happened |
|---|---|
| 11:02 | The first v99 check failed: the command used a variable that was never set. Re-sent with the full path. |
| 11:03 | v99 download verified: 763,222 bytes, hash matched. |
| 11:05 | v99 copied into `www/`, `version.json` = 99. |
| 11:05 | The Funnel command was run in Dell PowerShell by mistake ("sudo not recognized"). Harmless. |
| ~11:06–11:14 | Pi 4 SD card swapped from Parrot OS to the Dennis card. |
| 11:14 | Tailscale Funnel back on (Dennis public port 8000 only). |
| 11:15 | Outside check of Dennis `/health` from the Dell: **200**. |
| 11:20 | **v99 published on Netlify** (20 files, last manual drop). |
| 11:21 | Phone: the Dennis panel loads and all 4 features show. Devin: his picture is missing, and he wants Dennis in his own tab. |
| 11:24 | Devin picked the cartoon picture and the tab name "Ask Dennis". Phone: the Browse video like works (♥ 1). |
| 11:25–11:45 | **v100 built**: an Ask Dennis tab and menu item with his picture; the Browse video keeps playing when switching Artists/Songs/genres. |
| 11:34–11:37 | The picture file wouldn't download on the Dell (tried twice). Fix: the picture is now built into `index.html`, so `www/` stays at 20 files. |
| 11:39–11:43 | v100 verified (778,460 bytes), copied, `git status` clean, commit `3d9ee26` pushed. |
| 11:47–11:57 | **Netlify linked to GitHub.** GitHub's Netlify app was given access to `kandies-app` only. Build settings: branch `master`, no base directory, no build command, publish directory `www`. |
| 11:57 | Live check: `{"version": 100}`. **First deploy from GitHub.** |
| 11:58–12:07 | Phone: Ask Dennis looks right; the BMI steps load from the Pi. The Browse video kept playing through Songs → Hip-Hop. |
| 12:07 | Devin: take Dennis fully out of the Artist Development tab. |
| 12:07–12:15 | **v101 built**: the page is renamed "Artist Development", the Dennis card and Dennis line are removed, and the Back button says "Back to Ask Dennis". |
| 12:12–12:14 | v101 verified, copied, commit `2580869` pushed. |
| 12:16–12:21 | v101 didn't go live. Netlify held it as a "deploy request from a Git contributor without a Netlify account". **Approve and match with existing team member** linked GitHub `duppy-c` to Devin's own Netlify account. |
| 12:22 | Live: `{"version": 101}`. |
| 12:36 | Phone: Artist Development shows only the guides. |
| 12:37 | Share scope: artist pages + "Share Kandies" in the menu (not songs). |
| 12:37–12:42 | **v102 built** (details below). |
| 12:43–12:45 | v102 verified, commit `5e1cec9` pushed. **Live in about 90 s with no approval**, which proves the GitHub match works. |
| 12:46–12:47 | iPhone: Share on an artist page and Share Kandies open the share sheet; `?install` shows the iPhone steps. |
| 12:49–12:51 | Shared-link test: Share → Copy copied the whole message ("Check out … https://…"), so Safari searched Google instead of opening the link. **Parked:** share just the title + link so Copy gives a clean link. |
| 12:51 | Devin: Share fix later; ship Dennis to the Google Play testers now. |
| 12:52–12:55 | Release workflow read (secrets by name only). App version bumped from versionCode 2 / "1.1" to **versionCode 3 / "1.2"**. Commit `c783bb6` pushed. |
| ~12:56–13:35 | **Android Release Build** run #6 sat in "Queued" for 35 minutes and never started. Cancelled, re-run, and #7 started; both queued. Earlier builds (#4, #5) took about 3 minutes. |
| 13:37 | githubstatus.com: everything Normal, including Actions. |
| 13:38 | GitHub billing: usage is inside the free plan, nothing owed, no limit warning. So it's GitHub-side; others reported the same on Dec 29. |
| 13:39 | Session end (nap). Plan: check #7 later; if it's still stuck, re-run, build locally, or contact GitHub Support. |

---

## What each version changed

### v99 — Dennis tab + Browse video likes
- The Artist Development Assistant tab with Dennis: BMI sign-up helper, song tracker, Dennis's picks, credits check. The app calls Dennis at `https://hdennis-pi.<tailnet>.ts.net`.
- **Browse featured video like button.** It shares the likes of the artist's matching video, so the count is the same on Browse and on the artist page. A video with no match gets no heart.
- Two silent error catches now log a warning.

### v100 — Ask Dennis tab
- New **Ask Dennis** menu item with his picture. His page shows a large centered picture, "Hi, I'm Dennis", and the 4 features.
- Dennis's picture (cartoon version) is cropped to the circle at 256 × 256 and built into the page.
- Dennis's picks keep playing in order from his page.
- **Browse:** switching Artists/Songs or a genre keeps the same video element, so the music video keeps playing.
- Two more silent failures now log a warning (video like save, service worker).

### v101 — Artist Development without Dennis
- Menu and page title: "Artist Development". The Dennis card and the "Dennis is here to help…" line are removed.
- Back button label: "Back to Ask Dennis".

### v102 — Share, install page, links, TV lite mode
- **↗ Share** on artist pages. The link is `https://kandiesapp.com/?artist=<id>`.
- **↗ Share Kandies** in the menu. The link is `https://kandiesapp.com/?install`.
- Share uses the phone's share sheet (iPhone and Android browsers). In the Android app it shows a copy-link box until the `@capacitor/share` plugin is added. Closing the share sheet doesn't pop the copy box.
- **`?install` page (business card QR):**
  - Android: a "Get Kandies on Google Play" button, plus a one-tap web install when Chrome offers it.
  - iPhone: the Add to Home Screen steps.
- **`?artist=<id>` links:** these open that artist after sign-in. Only real ID formats are accepted; anything else is ignored. The address bar is cleaned afterward.
- **TV lite mode:** no sparkles, animations, blur or waveform download.
  - It turns on for TV browsers (Android TV, Google TV, Fire TV, onn.) or with `?tv=1`, which is remembered.
  - `?tv=0` turns it off.

---

## Files and hashes

| File | Bytes | SHA256 |
|---|---|---|
| index-v99.html | 763,222 | FB77AA38E81702F80946C5EF8592A923E5FFABCF0F1D0CAEC391BA65D447707B |
| index-v100.html (picture built in) | 778,460 | 1C7A5C814496892E68AC3505D75F046D15C846886616E10A2A8FD4907EA2F6F9 |
| index-v101.html | 777,888 | 3BA61ADAF06EFBBFBEC820F6598034080B4A674F6B292CE111908570CA7C5B1E |
| index-v102.html | 784,504 | C78273B421BF1B44E1F53EC8A75EF6E81AF3DDF2E8B7CC96BFB2626B12FDE026 |

Commits on `duppy-c/kandies-app` (master): `3d9ee26` v100 (includes v99) · `2580869` v101 · `5e1cec9` v102 · `c783bb6` Android 1.2 version bump.

---

## Problems and fixes

| # | Problem | Fixed? | Cause / fix |
|---|---|---|---|
| 1 | Hash command error "Path is null" | Yes | The command used `$file`, which was never set. Re-sent with the full path. |
| 2 | `sudo` not recognized | Yes | Pi command run in Dell PowerShell. Moved to the Pi terminal. |
| 3 | Dennis had no picture | Yes | `DENNIS_IMG` was an empty placeholder. Added the cartoon picture. |
| 4 | The picture file wouldn't download (twice) | Yes | Built the picture into `index.html` instead of a separate file. |
| 5 | "Not seeing project configuration" in Netlify | Yes | Netlify's new layout. Used the direct settings address; it's now called "Developer settings". |
| 6 | v101 pushed but not live | Yes | Netlify treated the commit author as an outsider. Matched GitHub `duppy-c` to Devin's Netlify account. |
| 7 | A copied share link opened a Google search | Parked | Copy included the share sentence. Next patch: share the title + link only. |
| 8 | Android build stuck "Queued" | **Open** | Not code, billing or an outage. GitHub-side queue problem. |

---

## Open items

1. **Android 1.2 to Google Play:** wait for build #7 (or re-run it). Check the SHA-256 signing fingerprint against Play Console's upload key. Download the `kandies-release-aab` artifact and upload it to the same track as 1.1.
2. Add `@capacitor/share` (`npm install @capacitor/share` + `npx cap sync`) so Share opens the Android app's share sheet. This can go in this build or the next one.
3. Share link fix: share the title + link only.
4. Fake-stream protections (exploit-test first).
5. n8n automation (after the Play build).
6. BMI play-report export; question to BMI about audio + video + future live use.
7. Pi uploads auto-cleanup; claim-code hardening; backups; MFA.
8. Re-check Play Console ANRs after 1.2 ships (Chromebook freeze fix).
9. Pi 3 security box (prompt ready).

## Next steps

1. After the nap: open GitHub → Actions → Android Release Build. If #7 finished, check the fingerprint and upload the `.aab`. If it's still queued, cancel, re-run once, then choose: a local build on the Dell, or GitHub Support.
2. Phone-test 1.2 on Android, the Chromebook and the ONN stick.
