# Cursed Kit

A hotel-room drum kit experiment. Use real sticks and an Android phone’s motion sensors to see whether a web app can tell three strike zones apart.

Open the [calibration page](https://alexhspitzer-alt.github.io/cursed-kit/) on your phone.

## Set up the kit

1. Lay your phone flat, screen-up, near the center of a mattress or on carpet. Point the top of the phone away from you so left and right stay consistent.
2. Place a lightweight hardcover book over the phone, centered so it covers the screen and edges. Keep the same phone and book position throughout the test.
3. Use light taps with your sticks. Tap the mattress or carpet just beyond the book on either side, and tap the middle of the book for the top zone. Keep the sticks away from exposed parts of the phone.

| Zone | Where to tap |
| --- | --- |
| Left | The mattress or carpet just left of the book |
| Top | The center of the book |
| Right | The mattress or carpet just right of the book |

## Calibrate

1. Tap **Start calibration** and center the book over the phone during the five-second countdown.
2. After **one tone**, tap the center of the book four times for **snare**.
3. After **two tones**, tap the surface to the left of the book four times for **hi-hat**.
4. After **three tones**, tap the surface to the right of the book four times for **bass**.

You have six seconds after each cue. After the last window, lift the book and tap **Download sensor log (CSV)**. The log tags each sample by zone and records the accelerometer and gyroscope readings your browser supplies. The samples stay on your phone. The page collects calibration data for this experiment without classifying taps or playing percussion yet.
