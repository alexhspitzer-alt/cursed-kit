# Cursed Kit

A hotel-room drum kit experiment. Use real sticks and an Android phone’s motion sensors to see whether a web app can tell three strike zones apart.

Open the [calibration page](https://alexhspitzer-alt.github.io/cursed-kit/) on your phone.

## Set up the kit

1. Lay your phone flat, screen-up, near the center of a mattress or on carpet. Point the top of the phone away from you so left and right stay consistent.
2. Place a lightweight hardcover book over the phone, so it covers the whole phone and leaves room above the phone’s top edge for the hi-hat. Keep the same phone and book position throughout the test.
3. Use light taps with your sticks. Tap the mattress or carpet just beyond the book on either side, and tap the middle of the book for the top zone. Keep the sticks away from exposed parts of the phone.

| Drum | Where to tap |
| --- | --- |
| Snare | The mattress or carpet just left of the book |
| Hi-hat | The upper third of the book just above the phone |
| Bass | The mattress or carpet just right of the book |

## Calibrate

1. Tap **Start calibration** and cover the phone with the book during the five-second countdown.
2. After **one tone**, tap the surface to the left of the book four times for **snare**.
3. After **two tones**, tap the upper third of the book just above the phone four times for **hi-hat**.
4. After **three tones**, tap the surface to the right of the book four times for **bass**.

Wait until each cue finishes. You have six seconds to make four light taps, about one per second. Then keep still and listen for the next cue.

After the bass window, listen for **two beeps, a pause, and two more beeps**. Then lift the book and tap **Calculate hit profiles**. The page looks for four distinct motion peaks per zone and averages their sensor patterns. It also checks how often each tap matches its own zone using the other taps. If a zone has a different number of candidate taps or the signatures overlap, run calibration again.

## Play

Once the app has a profile for each zone, tap **Rock!**, put the book back in the same position, and wait for the tone. Tap left for snare, on the upper third of the book for hi-hat, and right for bass. The app plays a built-in drum sample when a motion event matches a zone clearly enough. **Stop playing** keeps your profiles ready for another run.

**Download sensor log (CSV)** saves the raw samples tagged by zone. All analysis happens on your phone.
