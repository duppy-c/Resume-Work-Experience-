# Kandies Build Notes: December 16 – 25, 2026

**Time zone:** America/New_York (ET). All times below are ET unless marked UTC.
**Sessions covered:** Dec 16; Dec 22 – early Dec 23; Dec 24; Dec 25.
**Covers:** everything after the Dec 15 notes, from app v79 through v98.

---

## Goal

- Ship the Android update (Google Play release 1.1) with the new icon and the latest web code.
- Fix the claim-code bugs and make the artist setup flow clearer.
- Work through the Codex design review: music-first Home, new player, clearer Spotlight voting, candy play buttons.
- Let artists manage their own music videos (up to 3 each), safely.
- Close storage upload holes in Supabase.
- Harden Dennis (the rules-based artist assistant on the Pi, not an AI), put him on the internet through Tailscale Funnel, and build his tab into the app (v98).

---

## Timeline

### Tuesday, December 16

| Time | What happened |
|---|---|
| 06:26 | Dennis analyzer files locked down (`chmod 600` on the lock file, `chmod 700` on the venv). librosa 1.0.1 still loads. |
| 06:27 | SQL check of storage buckets: `tracks` is public with 111 files; `tracks lowercase` is public with 0 files. |
| 06:29–06:32 | Dashboard: `tracks lowercase` was public with **0 policies** and empty. Settings checked, no changes. Bucket deleted. |
| 06:34 | Re-check: only `tracks` (111 files) is left. |
| 06:37 | Exploit test on Dennis: 100 fast requests to `/public/listener/playlist` all returned 200 in about 3.1 seconds. No rate limit. 13 routes listed. |
| 06:38 | `shared/ratelimit.py` created on the Pi (64 lines), permissions 600, compiles. |
| 06:40 | Limiter switched on in `main.py` (backup `main.py.bak-2026-12-16`), `dennis-public` restarted. Re-test: 30 × 200, 70 × 429. `/health` is not limited. |
| 09:50 | `git status` on the Dell: new icon files (24 launcher PNGs, 3 source assets), `build.gradle`, `www/index.html`, `www/version.json`, and untracked `www/delete-account.html`. No key or password files. |
| 09:52 | Found that the Android app bundles `www/` from the repo (no `server.url`; CI runs `npx cap sync android`). `www/` was still v78. |
| 09:53–09:55 | v79 had never been downloaded to the Dell. `www/index.html` was v78 (683,118 bytes). |
| 09:56–09:58 | v79 saved as `index-v79.html` (not over the old `index.html`). 684,485 bytes. |
| 09:59 | v79 hash matched. Copied into `www/`. |
| 10:00 | `version.json` set to 79. `delete-account.html` identified: live on Netlify since Dec 1 but never committed. |
| 10:01 | Secret scan of `delete-account.html`: no matches. |
| 10:02–10:03 | Commit `f9f61e6` pushed (31 files): icon v2, app v79, versionCode 2 / 1.1, delete-account page. |
| 10:10 | Android Test Build #25 ran on its own from the push: green. |
| 10:29 | Android Release Build #4 (run by hand at about 10:22): green. |
| 10:55–11:00 | Found `kandies-release-aab.zip` in Downloads and unzipped it: `app-release.aab`, 4,859,200 bytes. |
| 11:01–13:34 | **Break** (declared by Devin). |
| 14:15 | Code review of claim and notifications: the app sends no emails and has no admin alerts. Claims happen quietly (Devin's Sept 2026 / v65 decision). |
| 14:18 | A listener sent a screenshot: they tapped "Claim my artist profile" and got the claim-code box. Cause: the button sits right under "Become an artist", so new artists think they must claim. |
| 14:18–19:09 | Interruption (no messages). |
| 19:09 | Planning talk about Dennis (details kept out of public notes). |
| 19:32 | Netlify publish dialog for v79 opened on the live `kandies` project. |
| 19:33 | Devin chose to wait until morning. Dialog cancelled; nothing published. Live site stayed on v78. |
| 20:32 | Bug: the sign-up "Ohio artist" checkbox showed raw escape codes. Fix started as v80. |
| 20:55 | Read the `claim_artist_profile` function (read-only). |
| 21:07 | Bug: "Generate claim code" button did nothing. Fix folded into v80. |
| 21:19–21:21 | v80 saved as `index-v80.html`, hash matched, copied into `www/`, `version.json` set to 80. |
| 21:24 | Netlify publish dialog for v80. The preview pane was blank because the site blocks being embedded (anti-clickjacking header). Expected. |
| ~21:25 | v80 published on Netlify (Devin: "upload went well"). |
| 22:45 | Login security audit of v80 code (see Troubleshooting). |
| 22:53 | iPhone (website, v80) shows the brighter stars. The Android Play app does not. Expected: the Play app has its own copy of `www/`. |
| 23:43 | New request for the Artist Development Assistant tab: sign-up help for The MLC, SoundExchange, and a PRO (BMI / ASCAP / SESAC). Facts must be checked against the official sites. |

### Tuesday, December 22 – Wednesday, December 23

| Time | What happened |
|---|---|
| Dec 22 20:04 | `git status`: only the two v80 web files changed. |
| 20:06 | Commit `69d9189` pushed: v80 (Ohio checkbox text fix, Generate claim code fix). |
| 20:15 | Android Release Build #5: green. |
| 20:25 | Build #5 artifact downloaded as `kandies-release-aab(1).zip` (the old Dec 16 zip was still there). |
| 20:37 | Unzipped: `app-release.aab`, 4,859,268 bytes (68 bytes bigger than Build #4, which fits the small v80 change). |
| 20:55 | Play Console: Create production release, upload screen. |
| 20:55 – Dec 23 03:52 | Interruption (no log entries). |
| Dec 23 03:52 | Play Console "Preview and confirm": one warning (no deobfuscation file). Informational only; R8 is not turned on. No devices lost. versionCode 2 / 1.1. |
| 03:54 | Devin reports an artist claimed her profile. The claim flow works after the v80 fix. |

### Thursday, December 24

| Time | What happened |
|---|---|
| 04:22 | Codex app open on the Dell. Decision: do **not** connect GitHub. Review a copy of `www/` instead. |
| ~04:40 | Review copy made at `C:\Users\Studio One\kandies-design-review` (20 files, `index.html` = v80). |
| 04:43–04:44 | Codex project "Kandies Design Review" created. The app has no read-only mode, so "Ask for approval" (the strictest option) was kept. |
| ~09:56 UTC | Codex design review received (1,507 lines). Claude spot-checked three findings against v80; all confirmed. |
| 05:10–05:14 | v81 downloaded (688,430 bytes), hash matched, copied into `www/`, `version.json` 81. |
| 05:25 | v81 published on Netlify (second try; first try hung). |
| 05:36–05:39 | iPhone check of v81: all working. |
| 05:41–05:43 | Talk about feature songs that appear on two artists' profiles. Request: an admin-only "Feature credit" line on profiles. |
| 05:45–11:19 | **Break** (declared by Devin). |
| 11:21 | Commit `231214c` pushed: v81. |
| 11:28 | Read-only check of grants, triggers, and admin functions on `artists`. |
| 11:41 | `feature-credit.sql` run #1 failed (stray `+` on line 90). |
| 11:42 | Run #2: success. |
| 11:43, 11:45 | Two exploit tests on feature credit: both blocked. |
| 11:46–11:50 | v82 hash check failed (file not downloaded yet). Error output then pasted back into PowerShell by accident. Harmless. |
| 11:53–11:54 | v82 hash matched, copied into `www/`, `version.json` 82. |
| 11:56 | v82 live on Netlify. |
| 11:58–11:59 | iPhone test of feature credit: pass. |
| 12:01–12:02 | Commit `eab986e` pushed: v82. |
| 12:06–12:10 | v83 hash matched, copied, live on Netlify. |
| 12:12–12:14 | iPhone test of v83: pass. |
| 12:15–12:16 | Commit `5011d52` pushed: v83. |
| 12:20–12:25 | v84 hash matched, copied, live on Netlify. |
| 12:28–12:32 | iPhone test of v84 (new player): pass. Devin asked for a brighter Ohio First icon. "My Tracks" and "Stats" labels found wrapping. |
| 12:38–12:41 | v85 hash matched, copied, live, iPhone test pass. |
| 12:46–12:49 | Commit `2c08eb5` pushed: v84 + v85. |
| 12:53–13:01 | v86 hash matched, copied, live, iPhone test pass. |
| 13:02 | Commit `c761178` pushed: v86. |
| 13:07–13:09 | v87 (Spotlight vote clarity) hash matched, copied, live, iPhone test pass. |
| 13:11 | Devin: after voting, the vote box stays open and blocks the page. |
| 13:17–13:22 | v88 (vote box folds up) hash matched, copied, live, iPhone test pass. |
| 13:23–13:24 | Requests: artists should see their music videos on their own page; replace the gray play button with candy icons; add the tagline "Passing sweet sounds out like Kandies". |
| 13:34–13:41 | v89 hash matched, copied, live, iPhone test pass. |
| 13:42–13:43 | Request: bigger Home header title with a subtle pop; tagline under the logo. |
| 13:45–13:49 | v90 hash matched, copied, live. |
| 13:50 | Request: give the tagline the same pop (queued for v91). |
| 13:51–13:53 | Commit `e8d60b1` pushed: v87–v90. |
| 13:59 | Read-only policy check: `spotlight_votes` and `storage.objects`. |
| 14:01 | Read-only bucket settings: no size or type limits on any bucket. |
| 14:03 | Read-only size check of `videos`: 22 files, biggest 39 MB. |
| 14:04 | Devin chose a 250 MB cap for videos. |
| 14:12 | `artist-video.sql` run. Exploit tests A and B: both blocked. |
| 14:14–14:18 | v91 hash matched, copied, live. |
| 14:20–14:25 | iPhone test of v91: tagline OK. Video upload failed: "The object exceeded the maximum allowed size." |
| 14:26 | Request: move the tagline to the footer in its original look; show video limits before upload. |
| 14:33 | Supabase global file size limit set to 250 MB in the dashboard (photo). |
| 14:34–14:37 | v92 hash matched, copied, live. |
| 14:38–14:43 | iPhone test of v92: footer tagline OK; 92 MB video uploaded and saved. Pass. |
| 14:44 | Devin: the new video replaced the old one; artists should have at least 3 videos. |
| 14:45 | Decisions: 3 videos per artist; restore the replaced "Small Town" video. |
| 14:53–16:50 | **Break** (declared by Devin). |
| 15:02 | (During break) Devin sent a flyer to run as a Home ad until the event on Jan 8, 2027 (NORTH STAR / GOAT SZN). |
| 15:40 | (During break) Request: make the candy play button smaller. |
| 17:00 | `multi-videos.sql` run. |
| 17:01 | Read-only search found the replaced "Small Town" file (13 MB, uploaded Sep 1, 2026). |
| 17:27 | "Small Town" restored as video #2 for Itz_Slow. |
| 17:28–17:30 | Three exploit tests on `artist_videos`: all blocked. |
| 17:32 | Devin: "I never uploaded v93." v94 includes v93, so v93 was skipped. |
| 17:32–17:34 | v94 hash matched, copied, live (v93 + v94 together). |
| 17:36–17:38 | iPhone check: smaller candy buttons. Pass. |
| 17:39 | Request: use a video frame as the "Newz" thumbnail, and add edit options for videos. |
| 17:44–17:47 | v95 hash matched, copied, live. |
| 17:49–17:52 | iPhone test: 2 of 3 videos listed with Edit/Remove; Newz thumbnail changed. Pass. |
| 17:54–17:57 | Commit `5c91f39` pushed: v91–v95. |
| 18:00 | Flyer re-sent. The outputs copy had changed; the verified copy was restored and sent. |
| 18:04 | Devin: tapping the flyer ad on Browse took him back to Home. |
| 18:08–18:10 | v96 hash matched, copied, live. |
| 18:10–18:29 | **Break** (declared by Devin at 18:29, counted from the 18:10 photo). |
| 18:49–18:50 | iPhone test of v96: flyer opens full screen. Pass. |
| 18:56–18:57 | Commit `e5f6a2e` pushed: v96. |
| 18:58 | NORTH STAR flyer promo is live on Home, shown in full. |
| 19:00 | Security follow-up chosen: `tracks` and `avatars` buckets have no limits. |
| 19:02 | Read-only storage inventory: only audio in `tracks`, only images elsewhere. |
| 19:06–22:34 | **Break** (declared by Devin). |
| 22:34 | Back. Play Console shows Release 2 (1.1) live on Production, 100% rollout, 178/178 countries, released Dec 23 at 4:12 AM, 7 installs. Devin noticed Dennis is not in the app. Expected: the Dennis tab was not built yet. |
| 22:38 | Devin: the Android launch (splash) icon looks off (box inside a box). Cause found in the Dec 16 icon files. |

### Friday, December 25

| Time | What happened |
|---|---|
| 16:01 | Read-only look at Android splash and icon settings. |
| 16:02 | New icon assets (v3) built. |
| 16:07–16:09 | Icon zip hash matched; unzipped into `assets/`. |
| 16:14 | Android icons regenerated (48 files). |
| 16:18 | Splash background color `#1A0F34` added to `styles.xml`. |
| 16:19 | Commit `2fe3f7b` pushed: Android launch icon and splash fix. |
| 16:23–16:25 | F12 did nothing in Firefox on the Dell. Ctrl+Shift+I opens dev tools. |
| 16:26 | Exploit test in the browser console: a `text/html` file uploaded into both `tracks` and `avatars`. **Hole confirmed.** |
| 16:28 | Fix: size and file-type limits set on all 5 buckets (SQL). |
| 16:29 | Re-test: both uploads blocked ("mime type text/html is not supported"). |
| 17:19–17:26 | Real song upload after the limits ("2:45 Allah Master"): accepted. |
| 17:31 | Devin: the new song plays on iPhone and Android. |
| 17:32–17:33 | Kandies froze on the Acer Chromebook (Play app): "Kandies isn't responding". Devin chose Close app. |
| 17:34–17:35 | Devin explained the trigger: pressed rewind on the first song, the bar stuck in the middle, then pressed forward and it froze. |
| 17:36 | Request: like buttons on music videos. |
| 17:40 | Play Console Crashes and ANRs: "No results", but data was last updated at 3:00 AM, before the freeze. |
| 17:41 | Read-only check of the `track_likes` setup. |
| 17:42 | `video_likes.sql` run. `track_likes` already allows one like per user; 0 duplicates. |
| ~17:43–17:55 | v97 built (freeze fix, video likes, upload label, "1 tap" wording, `isAdmin` fix). |
| 17:51 | v97 size and hash matched; copied into `www/`, `version.json` 97. |
| 17:55 | v97 published on Netlify. |
| 17:58 | iPhone test of video likes: pass. |
| 17:59 | Commit `cdb9548` pushed: v97. |
| 18:01–18:03 | Real profile picture upload after the limits: pass. Storage fix fully tested. |
| 18:03 | Devin: iPhone sign-in froze on "Working…", then flickered, then worked. |
| 18:04–18:06 | Voice call: Devin wants fewer Netlify drops and work done in organized chunks. Wants Dennis in the app for testers. |
| 18:07 | Decisions: Dennis v1 gets all 4 features. The next Play build waits and ships with Dennis. 5-chunk plan made. |
| 18:10–18:12 | SD card question: which card has Dennis? Plan changed to swap the card in the Pi and check the hostname. |
| 18:14 | Devin asked for a Muse prompt to make 10–13 second promo videos of the app. Prompt written (non-admin login, Devin approves before posting, artist approval, no private info on screen). |
| 18:15–19:06 | **Break** (declared by Devin). |
| 19:29 | Pi booted with a swapped card: hostname `hermes-pi`, not `hDennis-pi`. |
| 19:33 | Check: no `~/dennis` folder on this card, services inactive. This is the Hermes card. |
| 19:37 | Dennis card found (`hDennis-pi`). `sudo apt update` run; 2 packages upgradable. |
| 19:51 | Both Dennis services active. Files listed. |
| 19:54 | Dennis routes and protections listed. Two gaps found: no CORS, and the rate limit may see every Funnel visitor as one IP. |
| 20:00 | `shared/ratelimit.py` read. Confirmed it keys on the direct client IP. |
| 20:05 | Backups checked, top of `main.py` read. Patch written and dry-run on copies. |
| 20:08 | CORS allowlist and X-Forwarded-For patch applied. Compiles. |
| 20:08–20:28 | Interruption. |
| 20:28 | Restart + CORS test: Kandies and the Android app allowed; a fake site gets 400. Pass. |
| 20:31 | Per-visitor rate limit test: visitor A blocked on request 31, visitor B still allowed. Pass. |
| 20:31 | Tailscale not installed. Ports 8000 and 8001 listen on 127.0.0.1 only. |
| 20:33 | Tailscale 1.106.6 installed. |
| ~20:34–20:40 | Side task: artist David's song "Terra Martian Girl" (with DJ Raxy), emailed Dec 21. Muse found it is not live on Kandies and drafted a reply. The reply waits for Devin's review. |
| 20:40 | New Tailscale account signed in on the Dell. |
| 20:40–20:49 | Interruption. |
| 20:52 | First `sudo tailscale up` cancelled; status "Logged out"; ran it again. |
| 20:54 | Tailscale connected (`hdennis-pi`). |
| 21:06 | **Funnel live** on port 8000 only. |
| 21:10 | Clipboard mix-up: Pi output pasted into Dell PowerShell. Nothing ran. |
| 21:10 | Outside test 1 from the Dell over the internet: public routes 200; internal routes and docs 404. Pass. |
| 21:14 | Outside test 2: 31 requests with fake X-Forwarded-For addresses; request 31 blocked. Pass. |
| 21:18–21:21 | Dennis API shapes read (BMI song-prep, playlist, checklist). |
| ~21:22–21:40 | v98 built: Artist Development Assistant tab with Dennis. |
| 21:40–22:16 | Interruption. |
| 22:16 | Devin asked for the command to turn Funnel off. |
| 22:17 | **Funnel off** for the night ("No serve config"). Dennis still runs locally on the Pi. |

---

## App versions shipped (v79 – v98)

Sizes are bytes of `www/index.html`. "Hash" = SHA256 of the downloaded file, checked on the Dell. "Phone test" = checked on iPhone at kandiesapp.com unless noted.

| Ver | What changed | Size | SHA256 | Live on Netlify | Phone test | Commit |
|---|---|---|---|---|---|---|
| v79 | Brighter stars. Shipped in the repo with Android icon v2, versionCode 2 / 1.1, and the delete-account page. | 684,485 | `25060BD2693CE247BA3DF9BD39A6839C78863E2DEA8569A1C4312ACC4103F703` | No (publish cancelled Dec 16 19:33; replaced by v80) | — | `f9f61e6` |
| v80 | Ohio checkbox shows real 🏠 and — instead of escape codes; "Generate claim code" works again (missing status box added, handler null-safe). An earlier v80 build (684,477 bytes, `6e765f57…`) was replaced. | 684,690 | `5A9BDDEF512A2850D23F1E7454A63108C71FDA08EAE7CFA9CC9BB4A24D5351E3` | Yes, ~21:25 Dec 16 | Dec 16 22:53 (stars show) | `69d9189` (Dec 22) |
| v81 | Codex review batch 1: music-first Home order, artist setup card ("Create my artist profile" / "I have a claim code"), "Report a problem", 2-step track upload, bigger text, player fixes, focus outlines, friendlier errors, track lookup fix (songs not in Browse now play; missing songs show a message). | 688,430 | `4D645D972F3B2E958FE30E4F2A63C7CC9312633F0F01F85737353A90BE3E6016` | Yes, 05:25 Dec 24 | 05:36–05:39 pass | `231214c` |
| v82 | Admin-only feature credit line on artist profiles ("🤝 Appears on Kandies through a feature with …"). | 691,757 | `FCFFBCD03AFEDD1179F83EF3A5483DC417F661069A3FFE057D3B024E4ACBCDAF` | Yes, 11:56 | 11:58–11:59 pass | `eab986e` |
| v83 | Bio bold/italic (escaped first), "Read more" on long bios, Home New music capped at 4 with "See all", Browse Artists/Songs toggle + search, feature-credit link fixed for non-admins. | 699,036 | `64312FF49727A1BDFB9C10DD7D19E4FB3E126C38DA7D6F3FB26160EDF4BD76BE` | Yes, 12:10 | 12:12–12:14 pass | `5011d52` |
| v84 | Player redesign (artist line, bigger controls, mini player with progress bar, accessible labels); Browse search moved to the top. | 702,684 | `29CAADD2DCC23A6FAD87C26F999241B7EAF468BC7CFABCEA2DCFFE43BF840A3A` | Yes, 12:25 | 12:28–12:32 pass | `2c08eb5` |
| v85 | Bright gradient Ohio First menu icon; My Tracks / Stats labels on one line. | 702,875 | `2E41D13A5CD4545676027ADE8CE60D713B9F7F70DC6F65448C904704B2063318` | Yes, 12:40 | 12:41 pass | `2c08eb5` |
| v86 | Artist page shows songs first (video and admin panel below); Back button names the page you came from. | 703,349 | `4D0F3250B734A698F0713C6C37E9256FB8E065FD09340A7EA26B5DC1B2EB8BEE` | Yes, 12:58 | 12:59–13:01 pass | `c761178` |
| v87 | Spotlight vote clarity: "Cast my vote", "Change my vote", "Remove my vote", clear status messages. No SQL change. | 706,228 | `158048E78232695F35043C6FBED221EFC656B36F8CE63F7BA594481FBC356C04` | Yes, 13:07 | 13:08–13:09 pass | `e8d60b1` |
| v88 | Vote box folds to one line after saving; page keeps its scroll position. | 707,747 | `A091748A18951F1502363DDB14C329830A47B36BFB6EFF9C8921384798C0A9AC` | Yes, 13:18 | 13:21–13:22 pass | `e8d60b1` |
| v89 | Candy play buttons; SVG player icons (no emoji); tagline under the Home title; My Tracks shows the artist's music video. | 713,711 | `50F4F7ABA71A6417D91E173E9DFBA81C61D31151D55BCAA3075B04F4CEEF8CED` | Yes, 13:37 | 13:40–13:41 pass | `e8d60b1` |
| v90 | Bigger Home title with a slow shimmer and glow (off for "reduce motion"); tagline under the candy logo. | 715,147 | `813010309365C2BF6B22A6D23699865076EEC558CD0F97D37FAE620A30089287` | Yes, 13:49 | Not logged | `e8d60b1` |
| v91 | Artists can upload/replace/remove their own music video (250 MB, MP4/MOV/WebM); tagline gets the same pop as the title. | 722,986 | `0A0191D9A9FF6E9A4CB97B4F442A6741A5A35A3D7C47A92535E5E020E6CF71E8` | Yes, 14:18 | 14:20–14:25: tagline OK, upload failed (global limit) | `5c91f39` |
| v92 | Tagline moved to the footer in its original look; "Before you upload" box; file size shown when picked; friendly message for too-big files. | 724,589 | `77937B9684D6C37B3765ADE7BC0270D0D18443529E79CA940BA02EB65ED76A5A` | Yes, 14:37 | 14:38–14:43 pass (92 MB upload saved) | `5c91f39` |
| v93 | Up to 3 music videos per artist (`artist_videos` table); public "Music Videos" list; admin uses the same manager. | 723,637 | `65526F84F0C4310D…` (only the start is in the log) | Not on its own; shipped inside v94 | — | `5c91f39` |
| v94 | v93 + tall promo flyers show in full; smaller candy play buttons (36×24). | 723,866 | `3F59EB9431FB1F4D936DDFD3D32F461DB4465121D6E7B7092A592FD3892DCBBF` | Yes, 17:34 | 17:36–17:38 pass | `5c91f39` |
| v95 | Edit each video's title and thumbnail (My Tracks and admin panel). | 728,833 | `7ABD88B6534D2C94643D17BD589E3F6ABD94D3B5E3F2C45435D309752F5BB84F` | Yes, 17:47 | 17:49–17:52 pass | `5c91f39` |
| v96 | Ads with no link open the picture full screen (Browse, Spotlight, Home) instead of reloading Home. | 732,116 | `E7D5D16C77316A0182086E77295AAF3A7FC1DEDCFDAD0C5D8568DAB90E769A16` | Yes, 18:10 | 18:49–18:50 pass | `e5f6a2e` |
| v97 | Player freeze fix (one waveform job at a time, old ones cancelled, low-memory decode, skip files over 20 MB); heart likes on music videos; "Uploading…" label on new songs; "1 tap" wording; `isAdmin` starts as false. | 737,579 | `320071F6B3AA8D59F91EDD4DB437FE53F3575E5B983035A20977547F56B78DC5` | Yes, 17:55 Dec 25 | 17:58 pass (video likes) | `cdb9548` |
| v98 | Artist Development Assistant tab with Dennis (4 features, see Dennis section). | 761,487 | `C793731C61F69220C0A633E7990BF3771AD52F18DD91128FE3D80BBF8DBD442D` (build hash) | **No** | **No** | **No** |

**v98 status at the end of Dec 25:** built and delivered, but **not yet hash-checked on the Dell, not deployed, and not committed.**

---

## Database / Supabase changes

| When | What was run | Why / result |
|---|---|---|
| Dec 16 06:27, 06:34 | Read-only bucket file count | Found the empty public bucket `tracks lowercase` with 0 policies. Deleted in the dashboard at 06:32. Only `tracks` (111 files) left. |
| Dec 16 20:55 | Read `claim_artist_profile` definition | Codes are single-use and need sign-in. No expiry and no wrong-guess limit (open item). |
| Dec 24 11:28 | Read-only: column grants, triggers, admin functions on `artists` | Chose an admin RPC for feature credit. Found that the signed-out (`anon`) role has INSERT/UPDATE column grants on `artists` (open item). |
| Dec 24 11:41–11:42 | `feature-credit.sql` | Adds `artists.feature_with_artist_id` (links to another artist, cleared if that artist is deleted, can't be self), trigger `protect_feature_credit`, RPC `admin_set_feature_credit` (admins only). |
| Dec 24 11:43, 11:45 | Exploit tests (inside begin/rollback) | Non-admin direct update: blocked ("Feature credits can only be set by Kandies staff."). Non-admin RPC call: blocked ("Admins only"). |
| Dec 24 13:59 | Read-only policy list | `spotlight_votes`: every action limited to the user's own row. Pass. `videos` bucket: public read, admins-only writes. |
| Dec 24 14:01, 14:03 | Read-only bucket settings and `videos` sizes | No size or type limit on any bucket. Videos: 22 files, biggest 39 MB, average 14 MB. |
| Dec 24 14:12 | `artist-video.sql` | `videos` bucket: 250 MB cap and video/image types only. Policies so artists can upload/update/delete in their own folder. Trigger `protect_artist_video` (own folder only, title ≤ 120). |
| Dec 24 14:12–14:13 | Exploit tests A and B | Pointing `video_key` at another folder: blocked. Uploading into another user's folder: blocked by RLS. |
| Dec 24 14:33 | Dashboard: Storage → Settings | Global file size limit set to 250 MB (the save itself is not shown in the photo; the 14:43 upload test worked after it). |
| Dec 24 17:00 | `multi-videos.sql` | New table `artist_videos` with RLS; anyone can read; only the owner or an admin can add/edit/remove; trigger `guard_artist_videos` (max 3 per artist, own folder only, artist can't change). Copied each artist's single video into the list. |
| Dec 24 17:01, 17:27 | Read-only search, then restore | Found the replaced "Small Town" file and added it back as video #2. |
| Dec 24 17:28–17:30 | Exploit tests A, B, C | Adding to another artist: blocked by RLS. A 4th video: blocked. A file from another folder: blocked. |
| Dec 24 19:02 | Read-only storage inventory | Only audio in `tracks`, only images elsewhere. Biggest track 49.6 MB WAV; biggest image 4.3 MB. |
| Dec 25 16:28 | Bucket limits SQL | Images (`avatars`, `dev-images`, `promo-images`): 10 MB, JPEG/PNG/WebP/GIF. `tracks`: 150 MB, `audio/*` and `application/ogg`. `videos`: 250 MB, MP4/MOV/WebM + JPEG/PNG/WebP. 0 leftover test files. |
| Dec 25 17:41 | Read-only `track_likes` setup | RLS on; users read/add/remove only their own likes; counts come from a security-definer function. |
| Dec 25 17:42 | `video_likes.sql` | Created `video_likes` with the same own-row policies. Confirmed `track_likes` has a unique (track, user) rule and 0 duplicates. |

---

## Android / Google Play

- **Dec 16 10:02:** commit `f9f61e6` has icon v2, `build.gradle` versionCode 2 / version 1.1, app v79.
- **Dec 16 10:29:** Release Build #4 green. `.aab` 4,859,200 bytes. **Not uploaded**, because v80 was made that night.
- **Dec 22 20:15:** Release Build #5 green (with v80). `.aab` 4,859,268 bytes.
- **Dec 22 20:55 – Dec 23 03:53:** Production release created and submitted. One warning (no deobfuscation file), informational. Release notes: "New app icon, brighter star backgrounds, player minimize button, swipe-back navigation, and bug fixes."
- **Release 1.1 status (seen Dec 24 22:34):** released Dec 23 at 4:12 AM, "Available on Google Play", 100% rollout, 178/178 countries, 1.0 deactivated, 7 installs.
- **Important:** the Play app carries its own copy of `www/`. Play 1.1 runs **v80** web code. Website updates (v81–v97) do not reach it until a new Play build.
- **Icon / splash fix (Dec 24 22:38 → Dec 25 16:19):**
  - Problem: the launch screen showed a box inside a box on gray.
  - Cause: the Dec 16 foreground layer was the whole square artwork, not a cut-out. `ic_launcher.xml` insets both layers by 16.7%, so the square edges showed. No splash background color was set, so Android used gray.
  - Fix: icon assets v3 (candy on solid `#1A0F34` with soft edges; foreground fully transparent), 48 icons regenerated, `windowSplashScreenBackground` `#1A0F34` added to `styles.xml`.
  - Commit `2fe3f7b` (28 files).
- **Next Play build: still pending.** versionCode must be bumped first. Decision (Dec 25 18:07): ship it together with Dennis (v98) in one batch.

---

## Dennis (rules-based artist assistant on the Pi)

**Dec 16: rate limiting**
- Exploit first: 100 requests in about 3.1 s, all allowed.
- Added `shared/ratelimit.py`: 30 public requests per client per minute, 5 uploads per minute, in memory, capped at 10,000 tracked clients. Writes one audit line per block, not one per request.
- Result: 30 allowed, 70 blocked with 429 and a `Retry-After` header. `/health` is not limited.

**Dec 25: which SD card is Dennis?**
- Three cards: Parrot OS, `hermes-pi`, and `hDennis-pi`. None labeled.
- First card tried in the Pi was `hermes-pi` (no `~/dennis`, services inactive). The remaining card was Dennis (`hDennis-pi`).

**Dec 25: health check (19:51–19:54)**
- `dennis-public` and `dennis-internal` both active. 13 routes. Every public route checks the kill switch. Docs pages are off.
- Input length caps on BMI, listener, and tracker. Tracker caps: 500 artists, 200 songs per artist. Uploads capped at 10 MB.

**Dec 25: CORS allowlist (20:08)**
- Allowed origins: `https://kandiesapp.com`, `https://www.kandiesapp.com`, `https://kandies.netlify.app`, `https://localhost` (Android app), `capacitor://localhost` (future iOS).
- CORS added as the outermost layer, so browser preflight checks don't use up the rate limit.
- Test (20:28): Kandies and the Android app get the allow header; a fake site gets 400.

**Dec 25: X-Forwarded-For fix in the rate limiter (20:08)**
- Problem: behind Tailscale Funnel, every visitor reaches Dennis from 127.0.0.1. All visitors would share one 30-per-minute bucket, so one person could lock everyone out.
- Fix: when the request comes from loopback, use the first address in `X-Forwarded-For`. This is safe because Dennis only listens on 127.0.0.1, and Funnel replaces that header with the real visitor IP.
- Backups: `main.py.bak-2026-12-25-cors`, `shared/ratelimit.py.bak-2026-12-25`.
- Test (20:31): visitor A blocked on request 31; visitor B still allowed.

**Dec 25: Tailscale and Funnel**
- 20:31: ports 8000 (public) and 8001 (internal) listen on 127.0.0.1 only.
- 20:33: Tailscale 1.106.6 installed from the official Debian Trixie package source.
- 20:52–20:54: signed in and connected as `hdennis-pi`.
- 21:06: Funnel on **port 8000 only**: `https://hdennis-pi.<tailnet>.ts.net/` → `http://127.0.0.1:8000`. Port 8001 stays private.
- Outside tests from the Dell (21:10, 21:14): public routes 200; `/internal/stats`, `/internal/claim-codes`, `/docs`, `/openapi.json` all 404; fake X-Forwarded-For addresses did not get around the limit.
- 22:17: **Funnel turned off for the night.** Turn it back on with `sudo tailscale funnel --bg 8000`.

**Dec 25: v98 Artist Development Assistant tab (built, not deployed)**
- Tab renamed "Artist Development Assistant". Dennis panel at the top with a picture spot (shows "D" until the image is ready).
- 4 features:
  1. **BMI sign-up:** join checklist from Dennis, plus a song worksheet (title, up to 10 writers, shares must total 100%, optional 9–11 digit IPI). Checked in the app before sending.
  2. **Credits check:** song file (MP3/WAV/FLAC/M4A/AAC, 10 MB max) sent to Dennis; shows title, artist, composer, lyricist, and warnings. Notice that the file goes to Dennis's server.
  3. **Song tracker:** a private key shown once, saved on the device, and sent only in a header (never in the URL). A 401 clears the stored key.
  4. **Dennis's picks:** pick a vibe and size; Dennis returns a playlist; the app checks the track IDs against Supabase and plays them in Dennis's order.
- All Dennis replies are shown as text only (escaped). Friendly messages for 429/413/415/401/503/422/offline. 25-second timeout.
- Headless tests: all pass.
- Note: the Funnel address is now in the public app code. That can't be avoided if the app is going to reach Dennis.
- While Funnel is off, the panel shows "Can't reach Dennis right now."

---

## Troubleshooting

| Problem | How it was found | Fix |
|---|---|---|
| **Empty public bucket with no policies** (`tracks lowercase`) | Dec 16 SQL file count + dashboard (0 policies, 0 files) | Deleted the bucket; re-check showed only `tracks`. |
| **Dennis had no rate limit** | 100-request burst all returned 200 | Added `shared/ratelimit.py`. The `/public/consent` probe was also blocked afterward because it shares the `public` budget. That is expected. |
| **v79 was never on the Dell** | File size check (683,118 = v78) and a search for a 684,485-byte file found nothing | Downloaded again; saved as `index-v79.html` so it wouldn't replace the old file. |
| **Ohio checkbox showed `\u{1F3E0}` and `\u2014`** | Screenshot; the only escape code outside `<script>` (line 793) | v80 uses the real characters. |
| **"Generate claim code" did nothing** | The handler writes to `avClaimStatus`, which was missing from the HTML, so the first line threw an error. Broken since an edit after v65. | v80 adds the element and makes the handler null-safe. |
| **New artists tapping "Claim my artist profile"** | A listener's screenshot | v81 artist setup card explains "Create my artist profile" vs "I have a claim code". |
| **Android app didn't show v80 stars** | iPhone web vs Play app side by side | Not a bug. The Play app bundles its own `www/`; it updates only with a new Play release. |
| **Netlify v81 upload hung at "Checking your files…"** | After Firefox's folder-upload prompt (Cancel was likely highlighted) | Second try, clicked Upload. |
| **SQL syntax error at "+"** (Dec 24 11:41) | Error pointed to line 90 | Stray `+` deleted; re-run. Syntax errors stop before anything runs, so nothing changed. |
| **v82 hash check: file not found** | `Get-FileHash` error | File wasn't downloaded yet. Claude's earlier message also had a mistyped hash; corrected next message. |
| **Error output pasted back into PowerShell** (11:50) | 1,700 lines of errors | Harmless: `PS` (Get-Process) errored, `At` ran the old at.exe ("Invalid command"), `Command` listed commands. Nothing changed. |
| **Feature-credit link did nothing for listeners** | Found while building v83: the link was wired after an admin-only `return` | Moved the wiring so it runs for everyone (v83). |
| **Bios showed raw `**` and `*`** | iPhone test 11:58 | v83 renders bold/italic after escaping, so typed HTML stays text. |
| **"My Tracks" and "Stats" labels wrapped under icons** | iPhone screenshot 12:28–12:32 | JS set `display: block`; v85 uses `flex`. |
| **Gray "doll" play button** | iOS draws ▶ (U+25B6) as an emoji | v89 candy SVG buttons; v89 SVG player icons. |
| **Vote box stayed open after voting** | Devin's feedback 13:11 | v88 folds it to one line. |
| **Stray "+" in Netlify "Ask an agent…" box** | Photo 13:37 | Cleared it; not sent. |
| **Video upload: "The object exceeded the maximum allowed size."** | The app check passed (under 250 MB) but Supabase refused, so the project's global limit was lower than the file | Global limit raised to 250 MB (14:33). v92 test with a 92 MB video worked. |
| **New video replaced the old one** | Devin 14:44. The replaced file was a Kandies upload at the bucket root, so it was not deleted. | `artist_videos` table (3 per artist) and "Small Town" restored. |
| **Flyer file had changed** | outputs copy was 430,631 bytes, not the verified 424,860 | Restored the verified copy (SHA256 `7AF869FC…5349A5`) and re-sent. |
| **Ad with no link reloaded Home** | Ad cards used `href="#"` with `target="_blank"` | v96: no link + picture opens a full-screen viewer; no link + no picture does nothing. |
| **"Dennis is not live" in the app** (Dec 24 22:34) | Live v96 had 0 mentions of Dennis | Not an outage; the tab wasn't built yet (built in v98). |
| **Android launch icon: box inside a box** | Screenshot + icon files + `ic_launcher.xml` and `styles.xml` | Icon assets v3, regenerated icons, splash color `#1A0F34`, commit `2fe3f7b`. |
| **F12 did nothing on the Dell** | Firefox | Ctrl+Shift+I opens dev tools. |
| **"allow pasting" SyntaxError** | Console | Typed when no paste warning was showing. Harmless. |
| **Storage hole: any file type into `tracks` and `avatars`** | Console exploit test 16:26 uploaded `text/html` into both public buckets | Bucket size and type limits (16:28). Re-test blocked both (16:29). Real song (17:19–17:31) and real picture (18:01–18:03) uploads still work. |
| **Chromebook freeze (ANR)** "Kandies isn't responding" | Devin's report 17:32–17:35: pressed rewind on the first song (bar stuck mid-way), then forward, then it froze. Play app = v80. Code check: rewind on the first song is supposed to restart it. | **Hypothesis (not proven):** `drawWaveformFor` downloads and decodes the whole song every time a track starts and never cancels, so the app was already busy and the next load froze it. v97 fixes this on the web. The Play app still needs a new build. Play Console had no data yet (last update 3:00 AM). Crash report `CRASH-2026-12-25_chromebook-anr.md` is OPEN. |
| **iPhone sign-in froze on "Working…", then flickered** | Devin 18:03 | **Hypothesis (not proven):** first open after a deploy, the app sees a newer `version.json` and reloads itself once during sign-in. Watch: if it happens on a day with no deploy, look at the sign-in flow. |
| **Which SD card is Dennis?** | Cards not labeled; first idea was the Dell card reader | Swapped the card in the Pi and checked `hostname` and `~/dennis`. First try was `hermes-pi`; the last card was `hDennis-pi`. |
| **No CORS on Dennis** | grep of `main.py` 19:54 | CORS allowlist (20:08). |
| **Rate limit would treat all Funnel visitors as one** | Read `ratelimit.py`: it keys on `request.client.host`, which is 127.0.0.1 behind Funnel | Use `X-Forwarded-For` when the peer is loopback (20:08). Tested locally (20:31) and from outside (21:14). |
| **First `tailscale up` cancelled** | `^C` "context canceled", status "Logged out" | Ran `sudo tailscale up` again and approved the device. |
| **Funnel test from Claude's workspace blocked** | Workspace network allowlist (403) | Ran the outside tests from the Dell, which is not on the tailnet. |
| **Pi output pasted into Dell PowerShell** (21:10) | Every line "is not recognized" | Harmless. Deskflow shares one clipboard between the Pi and the Dell. |

---

## Lessons

- Check that a file is really on the machine (size + SHA256) before copying it into `www/`.
- Save downloads with a version in the name (`index-v80.html`) so an old file can't be mistaken for the new one.
- The Play app bundles its own web files. A Netlify deploy does not update it.
- Run SQL first, exploit-test it inside begin/rollback, then deploy the app.
- A trigger or RPC can protect a column even when the role has a grant. Test that it blocks, don't assume.
- Supabase uses the smallest limit: a bucket limit can't go above the global file size limit.
- Set size and file-type limits on every public bucket. A signed-in listener could upload HTML before the Dec 25 fix.
- Never paste terminal output back into a shell. PowerShell aliases like `ps`, `at`, and `command` can turn text into real commands.
- With Deskflow, the clipboard is shared. Copy the new command right before you paste.
- Behind a proxy (Tailscale Funnel), the app sees the proxy's IP. Read `X-Forwarded-For` only when the request comes from the trusted local proxy.
- CORS only controls browsers. The rate limit is the real guard.
- Funnel only the public port (8000). Keep internal ports private and test from outside the tailnet.
- Label SD cards. Check `hostname` before you change anything.
- Play Console crash data lags. "No results" right after a freeze does not mean it's fixed.
- Keep a note of which theory is proven and which is a guess (the ANR and sign-in glitch are still guesses).

---

## Open items / Next up

**Ship**
1. **v98:** hash-check on the Dell, copy into `www/`, set `version.json` to 98, publish on Netlify, phone test, commit.
2. **Turn Funnel back on before testing Dennis:** `sudo tailscale funnel --bg 8000`. Otherwise the panel says "Can't reach Dennis right now."
3. **Next Play build:** bump versionCode first, then Release Build, then upload. It ships the icon/splash fix (`2fe3f7b`), the v97 freeze fix, and Dennis (v98). Test on phones and the Chromebook.

**Watch / re-check**
4. **Play Console Crashes and ANRs:** re-check on Dec 26 after the next data refresh. Keep the Chromebook crash report open until then.
5. **iPhone sign-in glitch:** watch for it on a day with no new deploy.
6. **Unlike while a video is playing:** check on a phone (only tested headless so far).

**Dennis**
7. **Pi uploads cleanup:** files stay in `~/dennis/uploads`. Add automatic cleanup (for example, delete after 1 hour).
8. Add Dennis's picture to the panel (picture spot is empty).
9. Credits check only works on files up to 10 MB; some songs are 46–49 MB WAVs.
10. Sign-up help for The MLC, SoundExchange, and a PRO (Dec 16 request; not in v98). Check facts on the official sites.

**People**
11. **Muse's reply to artist David** about "Terra Martian Girl" is drafted and waiting for Devin's review before it is sent.

**Security follow-ups**
12. Revoke INSERT/UPDATE column grants on `artists` from the signed-out (`anon`) role. Exploit-test first.
13. Claim codes: add an expiry (for example 7 days), a wrong-guess limit, and secure server-side code generation.
14. Login security: check Supabase Auth password settings in the dashboard; there is no MFA and no CAPTCHA in the app; admin-side MFA status is unknown.

**Polish**
15. Hide the empty text strip under promos that have no title (NORTH STAR flyer).
16. Ads with no title show "Sponsored".
17. Same song has different titles on two profiles; plan proper multi-artist song linking.
18. Rights reminder: a major artist's photo/likeness is a separate permission from the song. Cover art is the safer image. (Advice only, not a lawyer.)
