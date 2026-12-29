# atlas-108-lili-4

**Four petals** · Animate four pulse oscillators with a Lorenz system.

![Atlas 108 Four petals CLAP editor with Chaos, Spread, Swirl and Nectar controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [kristianfreeman/lili-4](https://github.com/kristianfreeman/lili-4) (BSD-3-Clause) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Four-petal garden drone synth modulated by a Lorenz-attractor 'BEE' with a Blender-rendered glowing PCB UI

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-108-lili-4/releases) page:

- **Linux (`x86_64`)**: `atlas-108-lili-4-linux-x86_64.clap.tar.gz` — extract `atlas-108-lili-4.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-108-lili-4-macos-arm64.clap.tar.gz` — extract `atlas-108-lili-4.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=108 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_108_lili_4.so` to `atlas-108-lili-4.clap`.
On macOS, package `target/release/libatlas_108_lili_4.dylib` into `atlas-108-lili-4.clap/Contents/MacOS/atlas-108-lili-4`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
