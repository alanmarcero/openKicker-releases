# openKicker

Tuned kick drum synthesizer plugin with 12 body models, two-stage pitch dive, transient click shaping, dual-collar note-snapped 3-band EQ, drive/compression/gated-reverb/filter/reverse effects, and 112 factory presets.

[Download latest release](https://github.com/alanmarcero/openKicker-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openKicker main kick editor and waveform view](docs/screenshots/preview.png)

## Features

- Tuned kick drum synthesis tracking MIDI pitch and velocity, with Pitch dive, Body & sub, Transient click sources (built-in Beater, Tick, Wood, Snap, or dropped custom short WAV sample), One-shot tail controls, and live 200 ms waveform readout.
- Twelve body models across six primary voices (`Classic`, `Resonant`, `FM`, `Wave morph`, `Membrane`, `Analog blend`) and six extended voices (`Wavetable`, `Cross FM`, `Coupled head`, `Twin-T`, `Modal drum`, `808/909 mix`), with `Advanced controls` exposing body color, detail, fold, damping, and sub-tail shaping.
- Hold MIDI notes mode switches to an ADSR synthesizer envelope with Mono mode support for playing pitched basslines or sustained hits without low-end voice stacking.
- Output section featuring a dual-collar note-snapped 3-band EQ (`+/-12 dB`), Top width, Output gain, Ceiling, lookahead brickwall Limiter (with 0-sample Zero-Latency mode in `Setup`), and peak hold meter.
- Effects page with multi-mode distortion/drive, parallel compressor, gated stereo reverb, high-pass and low-pass filters with velocity assignment and host-tempo sync sweeps, host-synced reverse swell, and performance MIDI CC activations.
- 112 factory presets spanning 13 electronic styles (Uplifting, Rolling, Progressive, Psy, Tech, Classic, House, Garage, Breaks, Electro, Dub, Minimal, and Hard Dance), Patch Library browser, Setup / Extended Settings, Drag hit WAV bounce, Undo/Redo, A/B comparison slots, right-click `Lock Param` / `MIDI CC` / `Value` menus, and backward-compatible recall of older `openEDMKick` sessions.

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install on Windows x64:

1. Download `openKicker-Windows.zip` from the [latest release](https://github.com/alanmarcero/openKicker-releases/releases/latest) (a legacy `openEDMKick-Windows.zip` archive is also provided for older setups).
2. Extract `openKicker.vst3` into `C:\Program Files\Common Files\VST3\`.
3. Optionally extract the CLAP (`C:\Program Files\Common Files\CLAP\`) or LV2 (`C:\Program Files\Common Files\LV2\`) bundle, or run the standalone executable directly.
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

All plugins in this suite are in beta. Prebuilt release downloads currently ship Windows x64 binaries (`VST3`, `CLAP`, `LV2`, and `Standalone`); macOS and Linux release builds are not kept up to date yet. Releases are unsigned, so Windows SmartScreen may ask for confirmation on first launch. Features and UI layouts can change between releases.

Source code is available at [alanmarcero/openKicker](https://github.com/alanmarcero/openKicker).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
