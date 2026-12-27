# atlas-071-lumen

Wavetable synth that turns images directly into playable tones

## Background

Built from [pixelsncodes/lumen](https://github.com/pixelsncodes/lumen) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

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
