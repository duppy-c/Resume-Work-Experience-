# Kandies Build & Security Notes: Dec 10–12, 2026

No passwords, keys or tokens are in this file.

## Dec 10: Source map and key exposure check

**Question:** are source maps off in production?
**Answer:** Kandies has none to turn off. It's one hand-written HTML/JS/CSS file with no build step, and source maps are only produced by build tools that minify or transform code. That also means the app's code can be read through View Source, or by unzipping the APK, so what matters is that **no secrets are in the file**.

**Files checked** on the Dell, using PowerShell `Select-String` and printing counts only:
- the Android build copy (`android/app/src/main/assets/public/index.html`)
- the GitHub zip copy (`www/index.html`)
- a Downloads copy

| Check | Result (all 3 files) |
|---|---|
| `sourceMappingURL` | 0 |
| `service_role` (plain text) | 0 |
| `sb_secret_` (new-format secret key) | 0 |
| `eyJ...` keys, decoded to read the role | 0 |
| `sb_publishable_` (public key) | 1 each, which is expected and safe |
| `createClient` | 1 each |

**Lessons:**
- A plain-text search for `service_role` **can't catch a leaked legacy key**, because the role is encoded inside the `eyJ...` token. You have to decode the token and read its role. I tested this on fake keys.
- PowerShell has no `grep`. Use `Select-String -SimpleMatch`.
- Kandies already uses Supabase's new publishable key, so the early-2027 retirement of the legacy keys doesn't affect it.
- **Next security check: an RLS audit.** Row Level Security is what actually protects the data, since the public key is visible to anyone.

The results are saved in the "Kandies Key and Source Map Check" spreadsheet.

## Dec 10: Project backup to flash drive

- **Drive:** E:, labeled "STORE N GO", FAT32, 57.7 GB.
- **Project copy:** `robocopy` with `/E /XD node_modules build .gradle /FFT /R:1 /W:1`
  - Preview with `/L` first: 301 files, 13.5 MB, 0 failed.
  - Verified: 301 files on both sides, 0 mismatched.
  - The first count of 119 was wrong because `Get-ChildItem` hides hidden files like the `.git` folder unless you add `-Force`.
- **Loose Kandies files** from Downloads, Desktop and Documents: 84 copied and verified, plus a Downloads `index.html`.
- **Lessons:**
  - `/FFT` stops robocopy from recopying everything on FAT32 drives.
  - Eject the drive before unplugging it.
  - Keep the drive somewhere safe, because the upload key folder is on it.

## Dec 12: App bug, added to next update

- **Bug:** once a song plays, the media player stays open with no way to put it away, so it blocks the music videos.
- **Fix to build:** a down arrow or swipe that shrinks the player into a mini-player bar. The song keeps playing, and tapping the bar opens the full player again.
- **Already working:** starting a video pauses the song, and starting a song pauses the video.

## Open items
- RLS audit (Supabase)
- Android icon update (bigger candy logo)
- Google Play launch announcement to testers (BCC)
- Google Play badge on kandiesapp.com
- Apple prep: reactivate Workspace, kandiesapp.com email, enrollment
