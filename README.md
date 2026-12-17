# Pie Text Input

A pie-menu keyboard for round smartwatch screens, with rotary dialing and three ways to reach a second character on every key.

**Live demo:** https://phillipbryanlarson-svg.github.io/pie-text-input/
**Technical disclosure:** on Technical Disclosure Commons (link added once it is posted)

![Letters screen](docs/figures/fig02-letters.png)

The whole keyboard is one self-contained web page, [`index.html`](index.html). Open it in any current browser, on a phone, a watch or a computer. Nothing to install, no network needed.

## How it works

The home screen shows the text you are writing and three buttons: **letters**, **numbers** and **punctuation**. Each button opens a full-screen pie of 13 slices. Every slice carries two characters: a large **primary** character near the centre and a small **secondary** character near the rim.

| To type | Do this |
| --- | --- |
| The primary (big) character | Tap the slice, or drag over the slices and lift on one |
| The secondary (small) character | Hold the slice for half a second without moving |
| | Slide off the edge of the screen from the slice (also across a rim button) |
| | Tap ⇧ at the top of the rim first |
| By dialing | Slide sideways round the outer edge: the pie turns like a wheel. Start on the top half to type the slice under the top pointer (primary), or on the bottom half for the bottom pointer (secondary). Lift to type |

### The screens

- **Letters:** all 26 letters at once. The 13 most used letters in English (e t a o i n s h r d l c u) are primary; each pairs with one of the 13 least used letters of similar shape: a·v, c·g, d·b, e·f, h·y, i·j, l·k, n·m, o·q, r·p, s·z, t·x, u·w.
- **Numbers and punctuation:** two sets of 13 slices each. Dragging clockwise across a slice boundary shows one set and counter-clockwise shows the other; a coloured line marks the boundary that would swap them. That gives 52 characters per screen.
- **Optional extra screens** (Options → Extra modes): quick phrases behind letters, nine emoji sets behind numbers, accented letters behind punctuation. Hold ⇧ for the next one and hold ▼ for the previous one.

### Around the rim

- **Four buttons** at 12, 3, 6 and 9 o'clock: ⇧ shift (tap = one capital or one swap, double-tap = lock, hold = next screen), ◀ ▶ neighbouring screens, ▼ space.
- **Word suggestions** on four curved strips between the buttons: tap one to use it, hold one for four more.
- **The centre hub** previews what you typed; tap it to delete the last entry, or to go back when nothing is typed.

### Dialing in more detail

- The wheel follows your finger, a little faster when you move quickly, and keeps turning when you pass over the rim buttons.
- The slice passing under the pointer in use lights up, with a small vibration for each slice where the device supports it.
- Let go to type. Slide off the edge while dialing for the secondary character. Let go over the hub to cancel.
- A quick flick spins the wheel on with momentum and types nothing; touch it to catch it.
- Options → Rotation lock turns dialing off.

### Options

Hold the space half-circle on the home screen for options: themes (rainbow, dark, rustic paper), 12- or 24-hour clock, word suggestions, layout, caps lock, input mode (drag, tap, or tap + drag), endless mode, swipe gestures, extra modes, rotation lock and more.

## Screenshots

| | |
| --- | --- |
| ![Home screen](docs/figures/fig01-home.png) Home screen | ![Letters](docs/figures/fig02-letters.png) Letters |
| ![Numbers, clockwise set](docs/figures/fig03-numbers-clockwise.png) Numbers, clockwise set | ![Numbers, counter-clockwise set](docs/figures/fig04-numbers-counterclockwise.png) Numbers, counter-clockwise set |
| ![Dialing, top pointer](docs/figures/fig06-dial-top.png) Dialing with the top pointer | ![Dialing, bottom pointer](docs/figures/fig07-dial-bottom.png) Dialing with the bottom pointer |
| ![Word suggestions](docs/figures/fig08-suggestions.png) Word suggestions | ![Slide-off](docs/figures/fig10-slide-off.png) Sliding off the edge |

![Shift](docs/figures/fig05-shift.png)
Shift: (a) letters with shift lock, (b) numbers with the labels swapped.

![Extra screens](docs/figures/fig09-extra-screens.png)
Optional extra screens: (a) quick phrases, (b) emoji.

![Themes](docs/figures/fig11-themes.png)
Themes: (a) dark, (b) rustic paper.

## Public disclosure

This repository is a public, dated disclosure of the text-entry method it implements, published by Phillip Bryan Larson II. Its first commit date is its publication date. A full technical description, with figures and variations, is being published on Technical Disclosure Commons (link added once it is posted).

The reference file `index.html` has SHA-256 fingerprint
`543b45cc5c963377f74abe9ec5c2e33985e21deb56fe11ce3c3dd2886e19ee2f`.

## License

Copyright © 2026 Phillip Bryan Larson II. All rights reserved. See [LICENSE](LICENSE).
