# Line In Mixer

**English** | [日本語](README.ja.md)

**Bring external audio into a track without using its sound generator slot.**

An Audio FX for [Schwung](https://github.com/charlesvestal/schwung) on Ableton Move.
It **adds** Move's audio input (the 3.5 mm LINE IN, or audio sent over USB-C from an
iPad or a computer) to the sound of a Schwung slot's sound generator.

Schwung's built-in "Line In" is a sound generator, so loading it means that slot cannot
hold a synth. Line In Mixer is an Audio FX: the synth stays where it is, and the external
audio is layered on top of it in the same slot.

- The slot's sound generator keeps playing. The external input takes one Audio FX
  position, not the sound generator's.
- The knobs only change the external input. The sound generator's level and tone are
  untouched (with the external input at 0, the output is bit-identical to the original).
- Audio FX placed after it (reverb, delay, ...) and Master FX apply to both the sound
  generator and the external input.
- **Before you use it, switch Move's own sampling input source to LINE IN or USB-C.**
  The module cannot switch it for you (see [Usage](#usage)).

```text
A Schwung slot (e.g. Track 4)
  sound generator ─▶ FX 1: Line In Mixer ─▶ FX 2: reverb / delay … ─▶ Master FX ─▶ output
                          ▲
                          └─ Move's audio input (either LINE IN or USB-C)
```

## Installation

### From a release (recommended)

1. Download the latest `line-in-mixer-module.tar.gz` from [Releases](../../releases).
2. Upload it in Schwung Manager (`http://<Move's IP>:7700`) under Modules →
   "Install custom".
3. **Power-cycle Move once.**

### Building from source

You need an aarch64 cross compiler (`gcc-aarch64-linux-gnu`), Python 3, and the source
of the Schwung version running on your Move (only its headers are used).

```bash
git -C ../schwung archive v1.7.3 src | tar -x -C /path/to/schwung-1.7.3
export SCHWUNG_ROOT=/path/to/schwung-1.7.3

scripts/build.sh arm64                               # creates dist/line-in-mixer-module.tar.gz
python3 scripts/install.py http://<Move's IP>:7700   # upload through Schwung Manager
```

> **Always power-cycle Move after an update.** A DSP that has been loaded is not
> replaced by reloading the slot.

## Usage

1. Put a sound generator in a Schwung slot.
2. Put Line In Mixer in **FX 1** of the same slot. Reverb and the like go in FX 2 and later.
3. In **Move's own settings**, switch the sampling input source to LINE IN or USB-C.
4. Set Line In Mixer's **SOURCE** to the same thing as Move (ANALOG or USB-C).
5. Set the level with MIX and LEVEL / GAIN.

For USB-C input, send audio from a device that sees Move as a USB audio device, such as an
iPad, iPhone or computer. Connecting an ordinary audio interface to Move's USB-C is not
supported.

## Knobs

### Page 1: MIX (the screen title is "Main")

| Knob | Label | What it does | Range (default) |
|---|---|---|---|
| 1 | MIX | How much external input to add | 0–100 % (100 %) |
| 2 | AN LVL | ANALOG level | 0–100 % (100 %) |
| 3 | USB LVL | USB-C level | 0–100 % (100 %) |
| 4 | SOURCE | Which settings to use: ANALOG / USB-C | ANALOG |
| 5 | AN GN | ANALOG gain | −24 to +24 dB (0 dB) |
| 6 | USB GN | USB-C gain | −24 to +24 dB (0 dB) |
| 7 | MUTE | Silences the external input only | off / on (off) |

### Page 2: TONE

| Knob | Label | What it does | Range (default) |
|---|---|---|---|
| 1 | AN HPF | ANALOG low cut (12 dB/oct). No effect at 20 Hz | 20–1000 Hz (20 Hz) |
| 2 | USB HPF | USB-C low cut. No effect at 20 Hz | 20–1000 Hz (20 Hz) |
| 3 | AN LPF | ANALOG high cut (12 dB/oct). No effect at 20 kHz | 1–20 kHz (20 kHz) |
| 4 | USB LPF | USB-C high cut. No effect at 20 kHz | 1–20 kHz (20 kHz) |
| 5 | AN PAN | ANALOG left/right balance | −100 to +100 (0) |
| 6 | USB PAN | USB-C left/right balance | −100 to +100 (0) |

Knob changes are applied smoothly over 20 ms, so turning them does not click. Switching
SOURCE crossfades over 15 ms. All settings are saved and restored by Schwung's slot
autosave and User Presets.

## LINE IN and USB-C cannot be used at the same time

Move's audio input reaches Schwung from the XMOS audio chip inside Move as **one stereo
signal**. XMOS decides whether that signal carries LINE IN (the built-in microphone when
no cable is plugged in) or USB-C, and the choice is held by Move's own sampling input
source setting.

As a result:

- LINE IN and USB-C **cannot sound at the same time**.
- Line In Mixer can neither tell which input is arriving nor switch it.
  **Switch the input on Move itself.** SOURCE only picks which set of knobs (gain, level,
  filters, pan) to use: the ANALOG set or the USB-C set.

This was confirmed on the device too. Move's Linux side has no audio devices (ALSA) at
all, its only USB function is USB Ethernet, and all USB-C audio and MIDI are handled by
XMOS. Schwung's built-in Line In and other input modules read the same single signal.

By the time the USB-C signal reaches Schwung it is already at Move's 44.1 kHz on the same
clock as Move's processing. This module therefore has no sample rate conversion and no
buffering, and nothing in it can drop out or drift. Unplugging USB-C just silences the
external input; the sound generator keeps playing.

## The built-in microphone is never used

With no cable in LINE IN, Move passes the built-in microphone instead. ANALOG is meant for
the physical LINE IN, so with SOURCE on ANALOG the external input only passes **while a
cable is plugged into LINE IN**. Without a cable it is silenced automatically, on the
speaker and on headphones alike (nothing is shown on screen). This also prevents feedback
through the speaker. USB-C is not a microphone, so it is not affected.

## When no sound comes in

**First check Move's own sampling input source.** This is by far the most common cause.

Only the input selected as Move's sampling input source reaches Schwung. If you used USB-C
before, for example, Move's setting stays on USB-C and Move does not pass the analogue
input even with a cable in LINE IN. Setting Line In Mixer's SOURCE to ANALOG does not
switch Move's input.

1. In Move's sampling settings, set the input source to the one you want (LINE IN or USB-C).
2. Set Line In Mixer's SOURCE to the same one.
3. If it is still silent, try sampling on Move itself and see whether Move's input level
   meter moves. If it does not, the cause is on Move's side or in the cable or the sending
   device.

Other things to check:

- MUTE is off, and MIX and LEVEL are not at 0.
- With ANALOG, the external input is silenced unless a cable is plugged into LINE IN (see
  "The built-in microphone is never used" above).
- After updating the module, Move was power-cycled.

## Notes

- If Schwung's native Resample bridge is enabled in Global Settings, the input carries
  Schwung's own sound and that gets added back in. Turn it off when using this module.
- The module is set not to stop processing (`requires_continuous_processing`) so the
  external input keeps flowing while the slot is silent.

## How it works

```c
ext   = (1 - w) * strip(ANALOG) + w * strip(USB)   // w = SOURCE (15 ms crossfade)
strip = pan( level * gain * LPF( HPF(input) ) )
outL  = internalL + extL * MIX * (MUTE ? 0 : 1) * (mic ? 0 : 1)
outR  = internalR + extR * MIX * (MUTE ? 0 : 1) * (mic ? 0 : 1)
// mic = SOURCE is ANALOG and no cable is in LINE IN
```

The filters are second-order Butterworth (TPT state variable filters). The sum clips to
the 16-bit range (there is no limiter).

## Tests

```bash
scripts/test.sh
```

Runs functional tests through the real Schwung Audio FX v2 interface (with a dummy input),
AddressSanitizer / UBSan, the mic-silencing behaviour without a cable, a check of the page
layout against Schwung itself, and the ARM64 build.

## Licence

MIT (`LICENSE`). Copyright (c) 2026 Hiro Ikezawa.
See `THIRD_PARTY_LICENSES.md` for third-party components.
