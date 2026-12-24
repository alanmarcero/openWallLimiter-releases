# openWallLimiter

Mastering brickwall limiter with five response styles, pre-limiter high-pass and low-pass filters, true-peak protection, up to 16x oversampling, and BS.1770 loudness metering.

[Download latest release](https://github.com/alanmarcero/openWallLimiter-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openWallLimiter mastering limiter editor](docs/screenshots/preview.png)

## Features

- Five response styles tailored to different mastering material:

| Style | Character |
| --- | --- |
| Modern | Balanced response with fast transient recovery. |
| Smooth | Slower attack and rounded recovery for transparent limiting. |
| Aggressive | Fast recovery with higher transient clipping allowance. |
| Safe | Slow recovery with intentional clipping disabled. |
| Classic | Steady recovery profile. |

- Pre-limiter linear-phase high-pass (10 to 200 Hz) and Butterworth low-pass (8 to 24 kHz) filters with 12, 24, 48, 72, and 96 dB/oct slopes.
- Threshold and Ceiling controls (-30 to 0 dB) with optional linking, plus Input drive (-12 to +12 dB), Stereo width (0% to 200%), and Spectral tilt (-6 to +6 dB).
- Release multiplier (0.1x to 10x), Clip allowance (0% to 100%), Upward compression (0 to +10 dB), independent Transient link and Release link controls, and Lookahead (0 to 10 ms).
- True peak protection with Off, 2x, 4x, 8x, or 16x oversampling (True peak runs at 4x or higher). Reported host latency stays constant when switching lookahead, oversampling, or true peak.
- BS.1770 short-term and integrated LUFS metering, 8-second level and gain-reduction graph, True peak max readout, clip indicators, and Loudness target mode (Streaming -14 LUFS, Club -9 LUFS, or Custom) with Drive to target.
- Gain match, Delta monitoring, Bypass, and psychoacoustic noise-shaped TPDF dither (Off, 24-bit Shaped, 16-bit Shaped).
- 48 factory presets across seven dance genres (Uplifting, Rolling, Progressive, Psy, Tech, Bass & Breaks, and Classic), plus Undo/Redo, A/B comparison slots, user preset library with favorites, MIDI CC mapping, and a resizable interface.

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install on Windows x64:

1. Download `openWallLimiter-Windows-x64.zip` from the [latest release](https://github.com/alanmarcero/openWallLimiter-releases/releases/latest) (SHA-256 checksums are included in `SHA256SUMS.txt`).
2. Extract `openWallLimiter.vst3` into `C:\Program Files\Common Files\VST3\`.
3. Optionally extract the standalone executable to any folder.
4. Rescan plugins in your DAW.

Standard plugin folders if building or installing on other platforms:

| Platform | Format | Default folder |
| --- | --- | --- |
| Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| macOS | AU | `~/Library/Audio/Plug-Ins/Components/` |
| Linux | VST3 | `~/.vst3/` |

## Platform status

All plugins in this suite are in beta. Prebuilt release downloads currently ship Windows x64 binaries (`VST3` and `Standalone`); macOS and Linux release builds are not kept up to date yet. Releases are unsigned, so Windows SmartScreen may ask for confirmation on first launch. Features and UI layouts can change between releases.

Source code is available at [alanmarcero/openWallLimiter](https://github.com/alanmarcero/openWallLimiter).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
