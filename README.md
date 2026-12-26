# Air strings

A web page that turns your camera picture into a string instrument. You make a glowing string between your two index fingers, carry it into place, let go of it (open a hand, lower a finger, or take your hands out of the picture), then pluck or strum the strings with a fingertip. The number of strings picks the instrument, for example six strings make a guitar.

Live page: https://shivamgupta-yo.github.io/air-drawing/

Everything runs in the browser. The camera picture is not sent anywhere and nothing is recorded; the page asks for the camera only, not the microphone. The page needs no server and no account; GitHub Pages only hands out the files.

**No usage log.** The Google MediaPipe library this page uses has a built-in usage log that would send basic usage statistics (not video) to `odml.pa.googleapis.com` about once a minute. It is switched off in this copy (`build2.py` replaces the logger with one that sends nothing, and the build fails if that patch no longer applies). The page loads its tracker and model from its own site, not from Google's servers.

The repository is called `air-drawing` because it started as an air drawing page (drawing shapes and diagrams with hand gestures). On 26 December 2026 it was rebuilt to keep only the stretched glowing strings, which became Air strings.

## How to use it

Open the page in Chrome or Edge (laptop or Android phone), press **Start camera** and allow the camera. A short gesture guide shows the first time; show an open hand for a moment to close it.

| Gesture | What it does |
|---|---|
| Both index fingers up | A glowing string stretches between the two fingertips and stays in your hands; its ends pulse while you hold it. Carry it, stretch it and turn it wherever you like. |
| Let go: open a hand, lower an index finger for about a third of a second, or take a hand out of the picture | The string is placed and flashes once as it settles. It stays where your fingers last pointed, or, if a hand was lost or left the picture, where you last held it still. It is never stretched to the edge. |
| Both index fingers up again | Makes the next string. A hand that is still pointing after letting go has to lower its finger first, so hands coming back to pluck do not start a new string. |
| Fingertip across a string | Plucks it. Sweep across several strings to strum. A faster sweep plays louder. |
| Pinch a string (thumb and index finger) | Moves it. Drop it on the bin at the bottom right to remove it. |
| Pinch with both hands | Stretches, shortens and turns the string you hold. |
| Fingertip held on a button | Presses one of the air buttons along the top (Instrument, Undo, Clear, guide). Clear needs a longer hold. |
| Open hand | Rest. Nothing happens. |

There is no mouse or touch drawing on the live page; it is controlled by hand gestures only. Ctrl+Z undoes on a keyboard.

### Using the camera in Meet or another app at the same time

- **Laptop:** Air strings asks for the camera gently (only preferred sizes, stepping down to "any picture" if the camera is already running in another mode), so it can usually share the camera with Meet or another tab. If another app holds the camera, the page waits and tries again for a few seconds, then explains what happened. If the camera stops while you play (another app took it), the page tries to get it back. You can pick which camera to use under **Tracking and delay > Camera device**, for example a second webcam or a virtual camera.
- Whether two apps can use one webcam at once is decided by the computer, not the page. Two Chrome tabs usually can. A Mac usually lets different apps share. On Windows, some webcams allow only one app at a time; then the page shows a message and you need to close the camera in the other app or pick another camera.
- **Phone:** Android normally lets only one app use the camera at a time, so Air strings and the Meet app cannot both have it.
- Others in a call see your plain camera, not the strings. To show the strings, share the Air strings tab in the call.

## Instruments and tunings

Strings are tuned in order. Strings lying flat count from the top down; strings standing up count from the left. The Instrument button switches between the instruments that fit the current number of strings, and the choice is remembered for that number.

| Strings | Instruments (tuning in string order) |
|---|---|
| 1 | Single string: its length sets the note, longer is lower (chromatic steps) |
| 3 | Balalaika (E4 E4 A4) |
| 4 | Ukulele (G4 C4 E4 A4), Violin plucked (G3 D4 A4 E5), Mandolin (G3 D4 A4 E5), Bass guitar (E1 A1 D2 G2), Cello plucked (C2 G2 D3 A3) |
| 5 | Banjo (G4 D3 G3 B3 D4), Five-string bass (B0 E1 A1 D2 G2) |
| 6 | Guitar (E2 A2 D3 G3 B3 E4), Guitar drop D (D2 A2 D3 G3 B3 E4) |
| Any number | Harp: each string sounds by its length on a major scale, longer is lower. Scale strings: a C major scale from C3 in string order. |

Up to 16 strings can be placed. The strings and settings are kept in the browser's local storage, so they come back when the page is reopened on the same device.

## How it works

- **Hand tracking:** MediaPipe Tasks Vision 1.5.0, Hand Landmarker, in video mode with up to two hands. It runs on the graphics chip and falls back to the processor. Each hand gives 21 points per frame.
- **Gestures:** a finger counts as up when its tip is clearly farther from the wrist than its middle joint. A pinch is the thumb tip near the index tip. A gesture has to hold for two frames to start and three frames to end, so one odd frame does not start or drop anything.
- **Holding a string:** once both index fingers start a string, it stays held until a clear let-go: one hand open for three frames in a row, an index finger not pointing for 0.3 seconds, a fingertip within 5% of the picture's edge, or a hand lost near the edge. A finger that flickers down for a single frame does not end it. Each end follows its fingertip only while that finger points, so curling or opening the hand does not drag the string.
- **Where it is placed:** an open hand or lowered finger places the string where the fingers last pointed. When a hand leaves the picture or the tracker loses it, the page goes back through the last 1.5 seconds and places the string where both ends were last moving slower than about half the picture's width per second, skipping moments near the edge. Ends are kept inside the picture. After placing, a hand that is still pointing must lower its finger before it can start another string, and the new string ignores plucks for 0.35 seconds.
- **Dropouts:** if the tracker loses a hand for a moment (a missed frame, motion blur, a phone camera hiccup), the hand keeps what it was holding for up to 0.4 seconds and is picked up again when it reappears nearby. This grace applies only away from the edges; a hand lost near the edge lets go at once. While a hand is missing, its end of the string, or the string it was moving, stays where it was. This applies to new strings and to strings being moved with a pinch.
- **Smoothing:** a One Euro filter (Casiez et al., 2012) on the fingertip, set light so plucks stay quick.
- **Plucking:** a pluck is a fingertip path that crosses a string between two frames.
- **Sound:** made in the browser with the Web Audio API, no recordings. Each note is a Karplus-Strong plucked string with a fractional-delay all-pass filter for tuning and a few filters that shape the body sound of each instrument. A new pluck stops the old note on the same string.
- **Camera request:** the camera is asked for 640 × 480 (1280 × 720 with the Sharp setting) at 30 frames per second, all as preferences rather than requirements. Phones also use a lower drawing resolution, to keep tracking quick.
- **Delay figures:** the "Tracking and delay" panel shows, measured on the device while the camera runs, the time from camera frame to tracking done, the tracking time per frame, and the sound output delay the browser reports. Bluetooth headphones add delay the browser may not report.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: layout, page code, and the MediaPipe Tasks Vision JavaScript bundle inlined |
| `vision_wasm_internal.js`, `vision_wasm_internal.wasm` | MediaPipe's tracking runtime (WebAssembly) |
| `hand_landmarker.task` | MediaPipe's hand landmark model (7.8 MB) |
| `MEDIAPIPE-LICENSE.txt`, `MEDIAPIPE-NOTICE.txt` | Licence and notice for MediaPipe (Apache License 2.0) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

The first visit downloads about 22 MB (the runtime and the model); later visits load them from the browser's cache.

## Updating the page

The live site is published from the **`gh-pages`** branch. `main` holds the same files.

To update through the GitHub website:
1. Open the repository and switch the branch selector to `gh-pages`.
2. Add file > Upload files, drag in the new file (usually only `index.html`), then Commit changes.
3. Do the same on `main` to keep the two branches the same.
4. After a minute or two, open the page and do a hard reload (Ctrl+Shift+R on a computer; on a phone, close the tab and open the link again).

If a downloaded file arrives with another ending, rename it back before uploading: `vision_wasm_internal.js.txt` to `vision_wasm_internal.js`, `vision_wasm_internal.bin` to `vision_wasm_internal.wasm`, `hand_landmarker.bin` to `hand_landmarker.task`.

## What was tested and what was not (26 December 2026, updated after the usage-log and camera-sharing change)

Tested:
- Tuning: seven test notes, using six of the nine sound types (from a low E1 bass note to a high E5 violin note), were rendered and their pitch measured; each came out within about 6 cents of the target, which is the resolution of the check.
- In a headless Chrome browser, with simulated hand points fed to the page (no real hands), at laptop and phone screen sizes: a held string survived a one-frame finger flicker and one hand missing for about 200 ms, followed the hands as they carried it, and was placed only when a hand opened, exactly where it was let go; a pinched string stayed held through a 200 ms dropout and kept moving afterwards; stretching six strings made a guitar tuned E2 A2 D3 G3 B3 E4; one sweep of a fingertip played all six strings; pinching a string and dropping it on the bin removed it; the Instrument and Undo air buttons worked; an open hand closed the guide; the mouse did not create strings; no page errors.
- Let-go cases from the second phone test, simulated the same way at all three sizes: both hands pulled quickly out of the picture while pointing; both hands lost in the middle of a fast pull; the right hand dropping down out of view; an index finger lowered for about 0.4 seconds. In each case one string was placed at the position held before the hands moved away (length 0.30 of the picture width, as held), fully inside the picture. A one-frame finger flicker did not let go; pointing again with a hand that was still pointing did not start a new string; a fingertip plucked the placed string without making a new one; a fresh both-finger gesture made the next string.
- The real MediaPipe tracker loaded and ran on Chrome's fake camera picture.
- Network: with every request recorded, the page ran with the camera and tracker on for 70 seconds and made no request outside its own site. The previous version, run the same way, sent one usage-log request to `odml.pa.googleapis.com` in that time.
- Camera handling, with Chrome's fake camera and a simulated busy camera (the browser's camera call made to fail): the camera busy for the first attempts, then free, started normally; a camera busy the whole time showed the "another app is holding the camera" message; a camera that stopped while playing was picked up again; choosing a camera from the list switched to it; two tabs ran the camera and tracking at the same time.
- A pinch that starts and moves away at once still catches the string (it counts from the frame the pinch first showed).

Not tested yet:
- A real camera with real hands, so real tracking accuracy and delay are unknown.
- Sharing a real webcam with Meet or another app. That depends on the computer and the camera driver, and could not be tried here.
- Sound on a real phone or laptop speaker.
- Browsers other than Chrome.

## Licences

The page code was written for this project. MediaPipe (runtime, JavaScript bundle and hand landmark model) is by Google, under the Apache License 2.0; see `MEDIAPIPE-LICENSE.txt` and `MEDIAPIPE-NOTICE.txt`.
