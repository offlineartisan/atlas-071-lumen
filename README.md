# atlas-071-lumen

**Light trace** · Scan keyframes with a tempo-synced LFO.

![Atlas 071 Light trace CLAP editor with Contrast, Smear, Edge and Scan controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [pixelsncodes/lumen](https://github.com/pixelsncodes/lumen) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Wavetable synth that turns images directly into playable tones

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-071-lumen/releases) page:

- **Linux (`x86_64`)**: `atlas-071-lumen-linux-x86_64.clap.tar.gz` — extract `atlas-071-lumen.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-071-lumen-macos-arm64.clap.tar.gz` — extract `atlas-071-lumen.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=71 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_071_lumen.so` to `atlas-071-lumen.clap`.
On macOS, package `target/release/libatlas_071_lumen.dylib` into `atlas-071-lumen.clap/Contents/MacOS/atlas-071-lumen`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
