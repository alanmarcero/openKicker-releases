# openKicker

Tuned kick drum and layered percussion synthesizer plugin with 12 body models, four voice layers, a 4-scene pattern sequencer, beat-synced glitch effects, and 112 factory presets.

[Download latest release](https://github.com/alanmarcero/openKicker-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openKicker main kick editor and waveform view](docs/screenshots/preview.png)

## Features

- Tuned kick drum synthesis tracking MIDI pitch and velocity, with Pitch dive, Body & sub, Transient click sources (built-in Tick, Beater, Wood, Snap, or custom WAV sample), One-shot tail controls, and live waveform readout.
- Twelve body models across six primary voices (Classic, Resonant, FM, Wave morph, Membrane, Analog blend) and six extended voices (Wavetable, Cross FM, Coupled head, Twin-T, Modal drum, 808/909 mix), with advanced color, detail, fold, damping, and sub-tail shaping.
- Hold MIDI notes mode switches to an ADSR synthesizer envelope with Mono mode support for playing pitched baselines or sustained hits.
- Output section featuring a note-snapped 3-band EQ, Top width, Output gain, Ceiling, Limiter, Bypass, and peak meter.
- Four drum layers (A-D) for combining Kick, Snare, Clap, and Hat voices with independent pitch, decay, filters, pan, solo, polarity invert, velocity curves, and MIDI key/velocity zones.
- Four-scene pattern sequencer (A-D) with shared and per-layer lanes, up to 8 ratchets per step, host sync or internal clock, and 28 built-in trance fill presets.
- Beat-synced Reverse, Bitcrusher, Stutter, Gate, Filter pump, and High-pass/Low-pass sweep effects, with per-parameter and button-action MIDI CC mapping.
- 112 factory presets spanning 13 electronic styles (Uplifting, Rolling, Progressive, Psy, Tech, Classic, House, Garage, Breaks, Electro, Dub, Minimal, and Hard Dance), Drag hit WAV bounce, Undo/Redo, A/B comparison slots, section and parameter locks, and backward-compatible recall of older `openEDMKick` sessions.

## Screenshots

Held-note ADSR synthesizer mode:

![openKicker held-note MIDI envelope controls](assets/openKicker-held.png)

Drum layers A-D mixer, filters, response, and MIDI zones:

![openKicker layers mixer and MIDI zone controls](assets/openKicker-layers.png)

Four-scene pattern sequencer with per-layer lanes and step ratchets:

![openKicker pattern sequencer lanes](assets/openKicker-pattern.png)

Effects page with beat-synced reverse, bitcrusher, stutter, gate, pump, and MIDI CC bindings:

![openKicker effects and MIDI CC controls](assets/openKicker-fx.png)

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install on Windows x64:

1. Download `openKicker-Windows.zip` from the [latest release](https://github.com/alanmarcero/openKicker-releases/releases/latest) (a legacy `openEDMKick-Windows.zip` archive is also provided for older setups).
2. Extract `openKicker.vst3` into `C:\Program Files\Common Files\VST3\`.
3. Optionally extract the LV2 bundle to `C:\Program Files\Common Files\LV2\` or run the standalone executable directly.
4. Rescan plugins in your DAW.

Standard plugin folders if building or installing on other platforms:

| Platform | Format | Default folder |
| --- | --- | --- |
| Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| macOS | AU | `~/Library/Audio/Plug-Ins/Components/` |
| Linux | VST3 | `~/.vst3/` |
| Linux | LV2 | `~/.lv2/` |

## Platform status

All plugins in this suite are in beta. Prebuilt release downloads currently ship Windows x64 binaries (`VST3`, `LV2`, and `Standalone`); macOS and Linux release builds are not kept up to date yet. Releases are unsigned, so Windows SmartScreen may ask for confirmation on first launch. Features and UI layouts can change between releases.

Source code is available at [alanmarcero/openKicker](https://github.com/alanmarcero/openKicker).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
