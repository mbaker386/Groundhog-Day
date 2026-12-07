# Groundhog Day

A flip-clock "clock radio" for the Groundhog Day card routine. The phone lies on the table showing 5:59 AM, FEB 2.

- **Tap anywhere:** the cards flip to 6:00, the radio clicks on, and I Got You Babe plays for 13 seconds, then fades over a second. The clock goes dark and resets to 5:59. Three seconds later it happens again by itself, three mornings in all.
- **Tap anywhere again:** the fourth morning, at 1.1× speed. This is the desperate phase.
- **Tap again:** the finale. The clock flips silently to 6:00 and the Rachmaninoff plays (5 seconds, then a 4-second fade). A beat after it starts, the date turns over to FEB 3.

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

These are the recordings the app is tuned for:

- **I Got You Babe:** Sonny & Cher's original 1965 recording, the one in the film. It starts at **1:49.85**.
- **Rhapsody on a Theme of Paganini:** the Royal Scottish National Orchestra version (John Debney) on the compilation *Great Movie Love Themes*, 3:09. It starts at **0:41.55**.

When you load either file, the app sets these start points automatically, as long as the file is long enough. A different recording can be loaded too: in that case set the start by ear, or use **Find the climax** for the Rhapsody.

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
3. Tap **Preview** to hear exactly what the audience will hear: the clock sounds (if they're on), the clip and the fade. On I Got You Babe, **Preview fast** plays the desperate-phase version.

With the recommended recordings, the start points are already set (1:49.85 and 0:41.55), so you can skip straight to Preview. **Find the climax** (Rhapsody only) jumps to where the loudest stretch of the recording swells in. That is usually the big orchestral statement of the theme. Treat it as a starting point and adjust by ear.

Each song has its own **Volume** (− / + in steps of 5%, up to 200%). The Rhapsody starts at 150%, so it lands with a little more weight than the mornings. A built-in limiter stops loud settings from distorting, so past a certain point turning a song up makes it denser rather than much louder. If you need a bigger difference, turn the other song down instead.

The bright part of the waveform is what plays, and the fading tail shows the fade. On I Got You Babe, the faint extension up to the dashed line is the extra stretch the fast morning gets through.

## Performing

- **Before the show:** just open the app. It's ready straight away, and the first tap starts the mornings. iOS only allows sound to begin with a tap, so the app unlocks the audio on that first tap and starts at once.
- **Every tap anywhere on the screen cues the next part.** There are no special areas to aim for.
- **Automatic mode (the default):** a tap anywhere starts the normal mornings, which then follow one another by themselves, 3 seconds apart. If your patter runs short, tap during a silence to start the next one straight away. When you're ready for the desperate phase, tap again for the fast morning. Then tap again for the finale.
- **Tap each mode:** each tap starts one part: the three normal mornings one at a time, then the fast morning, then the finale.
- **Page-turner mode:** the next button steps through the same sequence: three mornings, the fast morning, then the finale. The back button undoes the last cue, which is handy after an accidental press. Screen taps also work, as a backup.
- **A tap while music plays** fades it out early. It does not jump ahead. Taps in the first second after a cue starts are ignored, so a double-tap can't kill the music.
- **To start over,** hold one finger anywhere for one second, at any point in the routine. The clock dims briefly and returns to 5:59, FEB 2.
- **After the finale,** the clock stays on 6:00 FEB 3. A single tap then resets it for the next performance.

## Page-turners

Most Bluetooth page-turners and presentation clickers act as a keyboard. By default the app treats these keys as next: right/down arrow, Page Down, Space and Enter. Left/up arrow and Page Up count as back.

If yours sends something else, use **Learn** in setup and press the button. "Last button pressed" in setup shows what the phone is receiving, which is the quickest way to check a new clicker.

Some ring-style "TikTok remotes" imitate screen taps instead of keys. Those work in Tap mode.

## Before you perform (checklist)

- Turn on Do Not Disturb, so no notification banner appears over the clock.
- Turn the volume up. The silent switch doesn't matter, because the app plays through it.
- **If the clock flips but no music plays,** hold one finger for a second to reset, then tap again. iOS sometimes leaves a Home Screen app's sound silent after the phone has been locked or another app has used the sound, while reporting that all is well. So the app starts its sound engine afresh on the first tap of every routine, and on the next tap after any such interruption. If it's still silent, swipe the app away in the app switcher and reopen it.
- **To hide the status bar:** iOS shows the status bar (with the real time) in portrait. For a clean clock, turn off Rotation Lock, hold the phone in landscape while the app opens, and then lay it flat. iOS hides the status bar in landscape. If you keep Rotation Lock on, use Rotate 90° or 270° in setup instead, but the status bar will stay visible along one edge.
- Run a quick test morning before the audience arrives, then hold one finger for a second to reset.
- The screen stays awake while the app is open. If it ever dims, set Settings → Display & Brightness → Auto-Lock to Never.

## Settings reference

| Setting | Default |
|---|---|
| Normal mornings | 3 |
| Morning play time / fade | 13 s / 1.0 s |
| Fast morning | on, 11 s at 1.1× (pitch rises with speed), started by a tap |
| Finale play time / fade | 5 s / 4 s |
| Clock sounds: flip clatter and radio click (mornings, finale) | on, off |
| Show the date | on |
| Trigger mode | Automatic |
| Silence between mornings (Automatic) | 3 s |
| Volume: I Got You Babe / Rhapsody | 100% / 150% |
| Rotation | 90° |
| Cue dots | off |

Settings and music are saved on the phone and kept from one launch to the next. **Restore default settings**, at the bottom of setup, puts everything back to this table while keeping your music, start points and volumes.

## Updating the app

If you change any file, edit the `CACHE` name in `sw.js` (for example `groundhog-day-v2`). Phones then fetch the new version. Open the app twice to see it. Your loaded music and settings are kept.
