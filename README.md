# Intuitivity

An agent skill for controller-driven sound: gamepad sticks, triggers, paddles, jog wheels, encoders, touch strips, MIDI knobs — and any "amount" a person drives without looking.

**The law, in one sentence:** every continuous control is safe and musical at its edge — the edge is a strong musical extreme, never a cliff; loudness belongs to the fader, and expression changes tone, space or rhythm at the same level.

## Why it exists

A knob has a printed scale and a hard stop your fingers can feel. A stick, trigger or gesture has neither, so people push to the rim — that is where the controller stops. If the rim means "the song almost dies", the player learns to hover in fear and never uses the full travel.

Intuitivity is the set of rules HARP//MXR ships with so the edge feels right the first time: bounded stick maps, loudness make-up that follows the same curve, knobs that still reach the full end stop, hysteresis on axis lock, max-not-sum stacking, and a release that glides back to the song.

## Before / after

| | Before | After |
|---|---|---|
| Stick at its rim on the low-pass | ≈ 180 Hz, song nearly silent, level drops ~8 dB | ≈ 650 Hz, bass and mids still there, level held by a +4 dB make-up that follows the spring |
| Knob at 100 % on the same filter | 180 Hz (correct) | 180 Hz (still correct — a knob is not a stick, never bounded, never made up) |
| Fader / crossfader / encoder | — | unity loudness at every position; rate = deflection², exact stop at rest |
| Second gesture on the same FX send | sums to 1.5, clips or mutes | max wins: the strongest intent survives |

## What is in the skill

- `SKILL.md` — the law, 10 numbered rules (each with the failure it prevents and concrete number ranges), the HARP//MXR numbers, when **not** to apply it, a workflow, a test protocol, short examples, a failure gallery.
- `numbers.md` — the full reference numbers table with invariants.
- `examples.md` — three worked examples with code: bounded stick filter with make-up; knob full range; fader/encoder unity loudness.
- `checklist.md` — the automated checks, the harness tests and the listening pass to run before shipping a mapping.

## Install

One command (clone into the Claude Code skills folder):

```bash
git clone https://github.com/arbhlabs/intuitivity.git ~/.claude/skills/intuitivity
```

- **Claude Code:** `~/.claude/skills/intuitivity/`
- **Codex, Cursor, OpenCode, other agent skills loaders:** `~/.agents/skills/intuitivity/`

Copy `SKILL.md`, `numbers.md`, `examples.md` and `checklist.md` into the folder (the README and LICENSE are for humans).

## When it triggers

You map a controller or gesture to sound, FX, filter, volume or any amount; a stick pushed to its edge makes the music quieter, thinner or nearly silent; a filter dulls the song; an effect feels wrong at the limits; or someone says "it doesn't feel right", "make it intuitive", "the stick mutes the music" or "the knob doesn't reach".

It does **not** apply to on/off buttons, kill switches, menu navigation, or link/latency problems — the skill says so explicitly.

## Who it is for

People building mixer apps, DJ tools, audio plugins, synth or sampler UIs, HARP//MXR-style gamepad mixers, MIDI controllers, mobile music apps and anything where a hand that cannot see the screen still has to make the music feel right.

The numbers come from HARP//MXR, where they ship. Change the numbers for your DSP; keep the law.

## License

MIT — see [LICENSE](LICENSE).
