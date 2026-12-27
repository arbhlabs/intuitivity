---
name: intuitivity
description: HARP's law for controls a person drives without looking — gamepad sticks and triggers, paddles, motion gestures, jog wheels, touch strips, encoders, and MIDI knobs mapped to sound, FX, filter, volume or any "amount". Use when you map a controller or gesture to audio; when a stick pushed to its edge makes the music quieter, thinner or nearly silent; when a filter dulls the song; when an effect feels wrong at the limits; or when the user says "it doesn't feel right", "make it intuitive", "the stick mutes the music" or "the knob doesn't reach". Trigger even for a single mapping inside HARP//MXR, HARP TV, HARP Remote, HARP Connect, a plugin or any gamepad- or MIDI-driven tool.
license: MIT (see LICENSE in the repository)
---

# Intuitivity: the law for controller-driven sound

**Every continuous control is safe and musical at its edge.** The edge of a stick, trigger or gesture is a strong musical extreme, never a cliff: loudness belongs to the fader, and expression changes tone, space or rhythm at the same level.

Read this page before mapping anything. Numbers for the shipped HARP//MXR mixer are below; long examples, the full numbers table and the review checklist live in the files linked at the end.

## Why sticks are not knobs

A knob has a printed scale and a hard stop the fingers can feel. A stick, trigger or gesture has neither for the hand, so people go to the rim — that is where the controller stops. If the rim means "the song almost dies", the player learns to hover in fear and never uses the full travel. The instrument must reward the gesture people really make: **push it all the way and it still sounds like the record, only more so.**

## Rules

Each rule names the failure it prevents. Numbers are starting points proven in HARP//MXR; sweep and listen when your DSP differs.

1. **Bound the stick before the cliff.**
   *Prevents:* a rim push that mutes the music.
   Map full stick travel to the musical range, not the DSP's full range. A low-pass on a stick should top out with the bass and mids still present and only the top gone (HARP//MXR: stick bound **0.72** ≈ LP 650 Hz / HP 1.2 kHz; at the edge at least half the song's energy must still come through). Test by sweeping and listening, not only by reading the cutoff number.

2. **A knob is not a stick.**
   *Prevents:* a knob that cannot reach the sound people expect from a knob.
   Knobs, faders, mouse drags and automation keep the full end stop (HARP//MXR: 180 Hz – 8 kHz) because the hand sees the scale and can stop anywhere. Never apply the stick bound to a knob. Never apply the knob range to a stick. Kill switches stay on buttons, where the gesture is a clear yes/no.

3. **Hold the level.**
   *Prevents:* a sweep that changes volume instead of tone.
   Any effect that removes energy gets a make-up gain that follows the same curve, so the sweep changes tone, not loudness (HARP//MXR: **+4 dB** at the low-pass bound, **+2 dB** at the high-pass bound, soft curve; low-pass loses more energy than high-pass). Effects that *add* (reverb, echo, space) stay additive and never fade the dry signal to zero on a stick. A rhythmic effect (gate, stutter) may dip because the dip is the rhythm, but the floor stays danceable (duty cycle never below **25%**). Level across the middle of a sweep stays within about **±2 dB**.

4. **Geometry before channels.**
   *Prevents:* pushing up for the filter and nudging the crossfader sideways.
   Direction picks the target, distance picks the amount. Use a radial deadzone and an axis lock (HARP//MXR: deadzone **0.15** stick, **0.08** trigger, **0.20** FX pad; dominant axis wins by **×1.25**). In a two-axis XY blend the angle morphs between effects and the radius is the depth, so circling the rim is one smooth musical gesture, not two knobs.

5. **Curve for the hand, not the data.**
   *Prevents:* a control that is jumpy in the middle and dead near the rim.
   Small moves gentle, outer half a sweep. Absolute controls use an expo curve (HARP//MXR **0.6**) and light smoothing (**60 ms**); rate controls (things that move a value over time) grow their speed with deflection squared. Always rescale after the deadzone so nothing jumps when the input leaves the centre.

6. **Hysteresis on every switch between states.**
   *Prevents:* axis lock and modes flickering near the diagonal.
   Once an axis or mode wins, it keeps winning until the other side is clearly ahead (HARP//MXR: **×1.25** dominance before the lock changes). A latch (tap-to-toggle) moves only on a clear deliberate gesture, never from a resting thumb.

7. **Stack with max, never sum.**
   *Prevents:* a second finger turning into a volume drop or a clipped mix.
   When several gestures, buttons or MIDI sources drive the same send or amount, take the largest per deck (HARP//MXR: `Math.Max`). The strongest intent wins and the sound stays predictable.

8. **The release is part of the gesture.**
   *Prevents:* half-on effects and cut-off tails after the hand leaves.
   A spring control glides back to the dry song in about **60 ms** and rings out naturally; a sticky control stops exactly at rest (no creep). After release nothing stays stuck, no parameter is left where the thumb was, and nothing clicks.

9. **Two speeds for two jobs.**
   *Prevents:* one feel for both momentary expression and set-and-leave controls.
   Momentary expression (filter sweep, FX amount, bend, riser) is absolute and springs back. Things you set and leave (crossfader, EQ, fine filter, tempo) are rate controls: speed = deflection² × max, and stop exactly at zero.

10. **Every extreme must have a reason.**
    *Prevents:* shipping an edge nobody checked.
    Push every control to its rim in every direction and say aloud what the player hears. If an edge makes the music quieter or thinner by accident, it is a bug. If it does it on purpose (filter, gate, brake, freeze), the player must hear it as an effect they chose, and the way back must be fast and obvious. Faders and encoders hold unity loudness at every position; only the fader is allowed to change level.

## HARP//MXR reference numbers (source of truth: code)

| Thing | Value |
|---|---|
| Stick filter bound (full push) | ±0.72 of knob range → LP ≈ 650 Hz, HP ≈ 1.2 kHz |
| Knob / mouse filter end stop | full range, 180 Hz – 8 kHz |
| Stick filter make-up | +4 dB at low-pass edge, +2 dB at high-pass edge, soft curve, only while the stick spring is active |
| Stick filter deadzone / expo / smoothing | 0.22 / 0.6 / 60 ms |
| Radial deadzone: stick / trigger / FX pad | 0.15 / 0.08 / 0.20 (smoothstep on FX radius) |
| Axis lock dominance | ×1.25 |
| FX stack rule | max per deck, never sum |
| Rate controls (crossfader, EQ, fine filter) | speed = deflection² × max, exact stop at rest |
| Filter glide | 10 ms step |

Full table with where each value lives: [numbers.md](numbers.md).

## When not to apply

- **On/off and step controls** — play/pause, cue pads, mode buttons, kill switches, preset select. A button press is a yes or a no, not an edge.
- **Menu navigation, cursor movement, text entry** — there is no musical edge to keep.
- **A printed-scale absolute control the user explicitly wants full-range on a stick** (for example a performance kill-fader on the stick) — allowed, but say it is deliberate, keep a fast way back, and never mix it into the same curve as the bounded controls.
- **Latency or link problems** — if the sound feels wrong because frames arrive late, fix the link; no curve will hide it.
- **Haptics and rumble** — separate concern.

## Workflow

1. **Classify** the input: stick or gesture (bounded, spring or expression) vs knob/fader/encoder (full range) vs button (on/off). The classification decides which rules apply.
2. **Pick the target and the geometry**: which deck/parameter, which axis or direction, deadzone, axis lock.
3. **Set the bound and the make-up**: start from the numbers above, then sweep the real song and check the edge is still a record and the middle stays within ±2 dB.
4. **Check the pure functions** with unit tests before touching audio: deadzone zero inside, bound at full tilt, sign preserved, monotonic, make-up 0 at rest and rising smoothly to its cap, hysteresis holds on noise.
5. **Run the release and stack checks**, then **say what you did not test** (offline tests do not replace ears on real speakers).

## Test protocol

Unit checks any agent can write for a new mapping:

1. `f(0) == 0` everywhere inside the deadzone (both easing and rate controls).
2. `|f(input)| <= bound` for every input up to full tilt; sign preserved; monotonic non-decreasing.
3. **Edge is not a cliff**: at the bound, a full-scale sine through the effect keeps at least half its energy relative to dry; the make-up at the bound equals the spec (+4 dB / +2 dB) within tolerance; make-up is 0 at rest and rises smoothly.
4. **Knob unaffected**: the knob path still reaches the end stop with the curve unchanged.
5. **Hysteresis**: feeding inputs that hover either side of the diagonal does not flip a held axis lock; a resting thumb does not move a latch.
6. **Stack**: two sources at 0.4 and 0.7 give 0.7, not 1.1.
7. **Release**: after the input returns to rest, the parameter returns to dry within about one glide and stays there.

The runnable version of this, plus a listening pass for the real device, is in [checklist.md](checklist.md).

## Worked examples (short)

- **Bounded stick filter with make-up** — a stick's low-pass maps 0..1 → 0..0.72 of the knob's range; make-up gain follows the same spring, +4 dB at the edge. Push to the rim: the song stays recognisable, the top rolls off, the level does not drop. The knob still reaches 180 Hz. Full code: [examples.md](examples.md#1-bounded-stick-filter-with-make-up-gain).
- **A knob must still reach full range** — the same filter on a knob or MIDI CC is never bounded and never gets make-up; a knob at 100 % reaches the end stop. Full code: [examples.md](examples.md#2-a-knob-is-not-a-stick--full-range-stays-full-range).
- **A fader or encoder holds unity loudness at every position** — absolute position, smoothstep or deflection² rate, unity gain wherever it rests. Full code: [examples.md](examples.md#3-a-fader-or-encoder-holds-unity-loudness-at-every-position).

## Failure gallery (what not to do)

- **Unbounded stick map**: stick → full DSP range, so the rim is near-silence and the player learns to hover.
- **Dropping level at the edge**: filter sweep with no make-up gain; the louder your expression, the quieter the music.
- **Stick and knob sharing one curve**: either the stick cannot leave the cliff or the knob cannot reach the end stop. Two paths, two curves.
- **No hysteresis on axis lock**: the lock flips near 45° and a push up for the filter jitters the crossfader.
- **Summing stacked gestures**: two fingers on one send add to 1.5 and clip, or add to a hole and mute.
- **Make-up left on the knob**: the knob's end stop gets +4 dB and clips; make-up follows the stick's spring only.
- **Rate creep at rest**: a sticky control drifting because a resting thumb value is not exactly zero.
- **Spring with no glide**: snapping to dry clicks and cuts the tail; 60 ms glide sounds musical.

## References

- [numbers.md](numbers.md) — the full HARP//MXR numbers table with code locations and invariants.
- [examples.md](examples.md) — three worked examples with code and what a test asserts.
- [checklist.md](checklist.md) — the full review checklist and the listening pass before shipping a mapping.

*Built from the HARP//MXR mixer, where these numbers ship. MIT licensed — use them, change the numbers for your DSP, keep the law.*
