# Review checklist and listening pass

Run this before saying a new mapping is done. Offline tests first, then ears on the real device, then say what you did not test.

## A. Automated checks

- [ ] `f(0) == 0` inside the deadzone for both the gesture and the rate control.
- [ ] `|f(input)| <= bound` for every input up to full tilt (stick), or full travel (knob), with sign preserved and monotonicity kept.
- [ ] Edge is not a cliff: full-scale sine through the effect at the bound keeps at least half the dry energy.
- [ ] Make-up at rest is exactly 0 dB; at the bound it equals the spec (+4 dB low-pass / +2 dB high-pass) within tolerance; the curve is smooth (no step).
- [ ] Knob and mouse path still reach the end stop with the same curve and 0 dB make-up.
- [ ] Stack: sources at 0.4 and 0.7 produce 0.7, not 1.1.
- [ ] Release: after input returns to rest, the parameter returns to dry within about 60 ms and stays; no stuck value.
- [ ] Hysteresis: inputs hovering either side of the diagonal do not flip a held axis lock; a resting thumb does not move a latch.
- [ ] Fader / encoder: unity loudness at the unity mark, deterministic at every position, exact stop at rest.

## B. Tests in the harness (for HARP//MXR itself)

- [ ] Pure functions in `GamepadTests`: deadzone, bound, sign, monotonic, make-up curve.
- [ ] DSP level in `DspTests`: rendered tone at the edge with and without make-up gives the expected dB; the bounded edge keeps far more level than the knob end stop; the knob path is unchanged.

## C. Listening pass on the real device (not replaceable by tests)

- [ ] Push every stick, trigger and paddle to its extreme in every direction. Is the result something you would play in a set?
- [ ] Circle sweep: push the stick to the rim in 8 directions and a few radii between. Level stays within about ±2 dB over the middle, the edge stays a record with bass intact, and no direction leaves a click, a drop-out or a stuck parameter after release.
- [ ] Does any gesture change the volume without that being the point of the gesture?
- [ ] Does a release return the song to where it was, with no tail cut?
- [ ] Two gestures that share a send: the louder one wins, nothing sums into a drop or a clip.
- [ ] Same feel across controllers for the same role (Xbox pad, remote pad, MIDI axes: same curves, same bounds)?
- [ ] Does the on-screen indicator show the same thing the ears hear?
- [ ] Is the knob / mouse still the full-range tool for the person who wants the end stop?

## D. Sign-off

- [ ] I say what I did **not** test (for example: "not heard on the TV", "only one controller model", "not tested on a HiDPI screen").
- [ ] If a number changed, the numbers table here was updated and the make-up was re-measured.
