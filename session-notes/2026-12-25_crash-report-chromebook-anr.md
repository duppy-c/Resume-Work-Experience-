# Crash Report — Kandies "isn't responding" (ANR) on Chromebook
Date/time: Fri Dec 25 2026, ~17:32 ET
Reporter: Devin (owner), own device
Status: OPEN — cause not known yet

## Device / build
- Acer Chromebook, ChromeOS, Kandies Android app installed from Google Play
- Play version 1.1 (Release 2), web code v80 inside the bundle (not v96)

## What happened (owner's words)
"it just crashed on my Google desktop app on my laptop. I pressed the weight and it popped back up and say Candy isn't responding and asked me to close up or wait. I'm a hit wait again cause the song has ended the song was playing. Wow it crashed now the song has stopped. I'm pressing wait again…. I've gotten the same error message to close app or to wait. So I'm choosing close app."

## Observed
- System dialog: "Kandies isn't responding" with Close app / Wait
- Window behind it was blank gray
- Song kept playing at first, then stopped around when it ended
- Wait pressed twice; dialog came back both times; Close app chosen
- Evidence: ev/1732_chromebook-anr-kandies-not-responding.jpg

## Type
ANR (Application Not Responding): the app's main thread stopped answering. Not a security issue.

## Code reviewed (v80, out80/index.html)
- Song-end handler (line ~5503) resets the player, then calls playNextInQueue() (line 1484).
- playNextInQueue() only loads the next song in the list; it has an exit for the last song. No endless loop seen.
- Animation loop tick() stops when nothing is playing.
- So far there's no clear cause in the web code. Next step is the real stack trace.

## Trigger (owner, 17:34 ET)
"So I pressed the rewind button and it was stuck in the middle of the play bar. Then I pressed the forward button and that's when it crashed."
- Song was 2:45 Allah Master, FIRST in the list, so rewind = restart (seekTo(0)), then forward = load the next song.
- After reopening, skip back/forward works normally (ev/1734).

- Owner confirms: new upload sits first in the list; Rewind should have restarted it. Code agrees (prevTrackBtn → seekTo(0)). The play bar stayed in the middle, so the restart never took effect. That's a sign the app was already stuck before Forward was pressed.

## Likely cause (hypothesis, not proven yet)
Each time a song starts, playTrackFromCloud() also calls drawWaveformFor(url). That function:
- downloads the WHOLE song file a second time (fetch), then
- decodes the full song into raw audio in memory (decodeAudioData) just to draw the waveform.
A 4-minute song decodes to roughly 80+ MB of raw audio. Earlier waveform jobs are never cancelled, so skipping stacks them up. On a low-memory Chromebook running Android apps, this can freeze the app (ANR).
Same code is still in v96 (line ~6064 / 6428), so the web app has it too.

## Proposed fix (v97)
- Cancel the old waveform job when the song changes (stale-token check + AbortController on the fetch).
- Skip the waveform for big files (file larger than a set limit) and on low-memory devices; playback doesn't need it.
- Exploit/regression test: rapid prev/next tapping in headless test; no stacked fetches.

## Next steps
1. Play Console → Kandies → Monitor and improve → Android vitals → Crashes and ANRs. Look for the Dec 25 ANR and its stack trace. Reports only arrive if the device shares usage & diagnostics, and can be delayed.
2. Try to reproduce on the Chromebook: play a song to the end, with and without a next song in the list.
3. Re-test after the next Play build (v96 web code), since 1.1 still runs v80.

## Play Console check (17:40 ET)
Crashes and ANRs, last 28 days: No results. Data last updated today 3:00 AM, which is before the freeze, so not captured yet. Re-check Dec 26. Proceeding with the v97 fix based on the code review.
