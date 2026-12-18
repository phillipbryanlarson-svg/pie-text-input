# Version history

Release numbers count the versions published here. The internal iteration number of each file is shown beside it.

| Release | Internal iteration | Date | Reference file | SHA-256 |
| --- | --- | --- | --- | --- |
| 1.2 | v37 | December 2026 | [`index.html`](index.html) | `3cb7f95d0e8cae4cc8de1bd7d939481174427159a31e9c4e15679ae271a80d35` |
| 1.1 | v34 | 18 December 2026 | [`versions/1.1/index.html`](versions/1.1/index.html) | `64e87b3d2426523903cf29802f2bf76a4e6fb13c0ffbf6df34c592d6296041a2` |
| 1.0 | v31 | 17 December 2026 | [`versions/1.0/index.html`](versions/1.0/index.html) | `543b45cc5c963377f74abe9ec5c2e33985e21deb56fe11ce3c3dd2886e19ee2f` |

Release 1.0 is the version described in the defensive publication on Technical Disclosure Commons: [Pie-Menu Text Entry for Round Touchscreen Watches, with Rotary Dialing and Three Ways to Reach a Second Character](https://www.tdcommons.org/dpubs_series/14099). The publication's SHA-256 fingerprint for `index.html` is the 1.0 fingerprint above.

## 1.2 (internal iteration v37)

Live demo: https://phillipbryanlarson-svg.github.io/pie-text-input/

### Cancel on the hub

- A touch that started on a slice, on a phrase or while dialing can now end on the centre hub. Lift there to cancel: nothing is typed and the pie stays open. A short "cancelled" message confirms it. In 1.1, lifting on the hub sent you back to the home screen.
- Drag onto the hub and hold for 0.6 seconds to go back to the home screen instead. This works from a dial too.
- While the finger is over the hub, the hub shows an ✕ with "lift to cancel" and "hold for home". Drag back out onto a slice and the hint goes away, so you can still pick something.
- Both work the same whether the pie stays open or returns home after a set number of entries.
- Holding the hub itself (a touch that starts there) now goes home in every return mode. In 1.1 it did that only when the pie stays open.
- Tapping the hub still deletes the last entry, and swipes from the hub work as before.

### Shift on the phrase screens

- Shift now swaps the big and small phrases instead of capitalising the first letter, the same way it works on the numbers, punctuation and emoji screens.
- Tap shift once: the two phrases on every slice trade places, and the next tap types the small phrase. Shift then turns off and the labels swap back. Double-tap shift to keep them swapped.
- With shift on, a long hold or a slide off the rim types the big phrase. When dialing with shift on, the top pointer gives the small phrase and the bottom pointer the big one.
- The caps lock option still gives phrases a capital first letter. Letters and accents still capitalise with shift, and emoji still swap.

### Phrase and emoji preview in the hub

- While you dial on a phrase screen, the hub shows the phrase under the pointer you are using, in large text with "lift to type" under it: the big phrase for the top pointer, the small phrase for the bottom pointer. It changes as each slice reaches the pointer.
- Resting a finger on a phrase slice, or dragging across slices, shows the preview too, after a short moment (0.14 seconds) so a quick tap doesn't make the hub flicker.
- With shift on, the preview shows exactly what will be typed. If you cancel or flick the wheel so it coasts, the preview goes and nothing is typed.
- Emoji screens get the same preview, with the emoji shown large. Letters, numbers and punctuation have no preview. Long phrases shrink to fit.

### New defaults

On a fresh start, **Swipe gestures** and **Extra modes** are now on, and **Swipe guide** is off. Anyone who already changed these settings keeps their own choices.

## 1.1 (internal iteration v34)

- Live demo of 1.1: https://phillipbryanlarson-svg.github.io/pie-text-input/versions/1.1/
- A byte-for-byte copy of the 1.1 file is kept at [`versions/1.1/index.html`](versions/1.1/index.html).

### Phrase labels on the dial

- Turning the wheel on the quick-phrase screens no longer swaps the big and small phrases. Each phrase stays on its own side of its slice and turns upright as the slice passes the top or bottom.
- On the left half of the dial the small phrase now sits above the big one. The big phrase is still larger and bolder.
- Only the labels changed. What gets typed is the same as in 1.0.

### Swipe gestures

- The **Swipe gestures** option is now remembered after a reload. In 1.0 every reload switched it off.
- Every swipe now starts on the centre hub, so a slide-off or a dial can't be taken for a swipe. A swipe counts when the finger heads out in one of eight directions (within 20 degrees) and gets a little past halfway to the rim within 0.9 seconds.

  | Swipe from the hub | Action |
  | --- | --- |
  | Left or right | Switch between punctuation, numbers and letters |
  | Up or down | Next or previous extra screen (or the next or previous main screen when extra modes are off) |
  | Up-left | Clear the preview |
  | Up-right | Send the preview to your notes |
  | Down-left or down-right | Space |

- Tapping the hub (delete the last entry) and holding it (go home) work as before. A swipe cancels both.

### Swipe guide

- With swipes on, the open pie shows the eight swipes: a small badge by the hub for each, a faint line out to a dashed arc just inside the rim, and an arrowhead. Each arc shows the range of directions that counts for that swipe.
- The guide is styled for all three themes and stays readable on the phrase screens.
- A new **Swipe guide** option turns it on or off, and is remembered.

### Bug fix

- With a mouse, dragging off the hub and letting go no longer sends you to the home screen a moment later. Touchscreens weren't affected.

## 1.0 (internal iteration v31)

First public release, published on 17 December 2026 in commit [`8d1eb37`](https://github.com/phillipbryanlarson-svg/pie-text-input/commit/8d1eb374ddcd012f9d3efbab2363d986ca62ba0f).

- Live demo of 1.0: https://phillipbryanlarson-svg.github.io/pie-text-input/versions/1.0/
- A byte-for-byte copy of the 1.0 file is kept at [`versions/1.0/index.html`](versions/1.0/index.html), so its fingerprint still matches the publication.
