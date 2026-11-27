# Groundhog Day

A flip-clock "clock radio" for the Groundhog Day card routine. The phone lies on the table showing 5:59 AM, FEB 2.

- **Tap the time:** the cards flip to 6:00, the radio clicks on, and I Got You Babe plays for 10 seconds, then fades. The clock goes dark and resets to 5:59. This happens three times.
- **Tap the time a fourth time:** the same thing at 1.5× speed. This is the desperate phase.
- **Tap AM or the date:** the finale. The clock flips to 6:00 and the radio clicks on, but the Rachmaninoff plays (15 seconds, then a fade). A beat after it starts, the date turns over to FEB 3.

The app contains no music. Each performer loads their own copies of the two recordings, and the app stores them on the phone. That is why the repository can be shared freely.

## Put it online (GitHub Pages)

1. Create a repository, for example `groundhog-day`, and upload every file in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, the three icons and this README).
2. In the repository, go to Settings → Pages. Under "Build and deployment" choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
3. After a minute the app is live at `https://<your-username>.github.io/groundhog-day/`.

## Install it on the iPhone

1. Open the address in Safari.
2. Tap Share → Add to Home Screen. Make sure "Open as Web App" is on.
3. Open it from the Home Screen. On first launch the setup screen opens by itself.

## Where the music files go

Anywhere in the iPhone's Files app, with any names. A folder called "Groundhog Day" in iCloud Drive keeps things tidy.

The app never looks for files by name. Each song is loaded into its own slot with **Load file**, and the app copies the audio into its own storage on the phone. After that, the original file isn't needed. You can rename, move or delete it, and the app keeps working offline.

Load the music from inside the **Home Screen app**, not from a Safari tab. iOS gives a Home Screen web app its own storage, separate from Safari's, so music loaded in Safari won't be there in the installed app. Don't put the recordings in the GitHub repository.

## Get clean recordings

- **Buy the tracks from the iTunes Store.** Purchases are DRM-free files. Streaming-service downloads (Apple Music, Spotify and the like) are copy-protected and will not load. The file has to be a purchase.
- **Buy just the 18th variation.** Many recordings of the Rhapsody sell "Variation 18" as a separate track. For I Got You Babe, the film uses the original 1965 Sonny & Cher recording.
- **Move the files to the iPhone.** On a Mac, open the Music app and go to Account → Purchased. Download the songs, then right-click each one → Show in Finder. Drag the files into iCloud Drive, and they will appear in the iPhone's Files app.
- **Amazon is an alternative.** Its digital music store sells MP3 downloads that work the same way.
- **Voice memos work too.** Share them from Voice Memos → Save to Files, then load them like any other file.

## Set up the music

Open setup by holding two fingers on the clock for one second, or one finger for four seconds.

For each song:

1. Tap **Load file** and choose the file.
2. Tap the waveform near where you want playback to start. Then use −1 / −0.1 / +0.1 / +1 to get exactly to the right spot, for example "Then put your little hand in mine…".
3. Tap **Preview** to hear exactly what the audience will hear: the radio click, the clip and the fade. On I Got You Babe, **Preview fast** plays the desperate-phase version.

**Find the climax** (Rhapsody only) jumps to where the loudest stretch of the recording swells in. That is usually the big orchestral statement of the theme. Treat it as a starting point and adjust by ear.

The bright part of the waveform is what plays, and the fading tail shows the fade. On I Got You Babe, the faint extension up to the dashed line is the extra stretch the fast morning gets through.

## Performing

- **Before the show:** open the app and **tap once to arm it.** The clock brightens from dim to full when it's ready. If it is dim, it isn't armed.
- **The tap zones:** the left part of the clock (the time, and the dial below it) is the mornings zone. The right part (AM/PM, the date, and the dial below them) is the finale zone. Taps on the black space around the clock also count, split the same way.
- **Tap mode:** tap the time for each morning: three normal ones, then the fast one. Further taps on the time do nothing. Tap AM or the date for the finale. The finale fires even if not all the mornings have been played, so you can skip ahead if a performance calls for it.
- **Page-turner mode:** the next button steps through the same sequence: three mornings, the fast morning, then the finale. The back button undoes the last cue, which is handy after an accidental press. Screen taps also work, as a backup.
- **Timed mode:** one tap on the time (or a press of next) starts the first morning. The others follow automatically, with a longer silence before the fast one for the "novelty wears off" patter. The finale waits for a tap on AM or the date, or a press of next.
- **A tap while music plays** fades it out early. It does not jump ahead. Taps in the first second after a cue starts are ignored, so a double-tap can't kill the music.
- **Hold one finger for one second** to reset to the first morning. The clock dims briefly to confirm.
- **After the finale,** the clock stays on 6:00 FEB 3 until you reset.

## Page-turners

Most Bluetooth page-turners and presentation clickers act as a keyboard. By default the app treats these keys as next: right/down arrow, Page Down, Space and Enter. Left/up arrow and Page Up count as back.

If yours sends something else, use **Learn** in setup and press the button. "Last button pressed" in setup shows what the phone is receiving, which is the quickest way to check a new clicker.

Some ring-style "TikTok remotes" imitate screen taps instead of keys. Those work in Tap mode.

## Before you perform (checklist)

- Turn on Do Not Disturb, so no notification banner appears over the clock.
- Turn the volume up. The silent switch doesn't matter, because the app plays through it.
- **To hide the status bar:** iOS shows the status bar (with the real time) in portrait. For a clean clock, turn off Rotation Lock, hold the phone in landscape while the app opens, and then lay it flat. iOS hides the status bar in landscape. If you keep Rotation Lock on, use Rotate 90° or 270° in setup instead, but the status bar will stay visible along one edge.
- Arm the app with one tap and run a quick test morning before the audience arrives. Hold one finger to reset afterwards.
- The screen stays awake while the app is open. If it ever dims, set Settings → Display & Brightness → Auto-Lock to Never.

## Settings reference

| Setting | Default |
|---|---|
| Normal mornings | 3 |
| Morning play time / fade | 10 s / 0.6 s |
| Fast morning | on, 10 s at 1.5× (pitch rises with speed) |
| Finale play time / fade | 15 s / 3 s |
| Radio click (mornings, finale) | on, on |
| Show the date | on |
| Trigger mode | Tap screen |
| Silence between mornings (timed) | 8 s |
| Silence before the fast morning (timed) | 15 s |
| Rotation | 0° |
| Cue dots | off |

## Updating the app

If you change any file, edit the `CACHE` name in `sw.js` (for example `groundhog-day-v2`). Phones then fetch the new version. Open the app twice to see it. Your loaded music and settings are kept.
