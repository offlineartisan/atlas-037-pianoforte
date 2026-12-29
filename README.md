# atlas-037-pianoforte

**Felt hammer** · Shape hammer noise and inharmonic piano strings.

![Atlas 037 Felt hammer CLAP editor with Felt, Stretch, Unison and Decay controls](docs/screenshot.png)

[More in Keys and strings](https://github.com/offlineartisan/gedk-atlas#keys-and-strings) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [tesserato/PianoForte](https://github.com/tesserato/PianoForte) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Neural piano plugin powered by ONNX Runtime

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-037-pianoforte/releases) page:

- **Linux (`x86_64`)**: `atlas-037-pianoforte-linux-x86_64.clap.tar.gz` — extract `atlas-037-pianoforte.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-037-pianoforte-macos-arm64.clap.tar.gz` — extract `atlas-037-pianoforte.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=37 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_037_pianoforte.so` to `atlas-037-pianoforte.clap`.
On macOS, package `target/release/libatlas_037_pianoforte.dylib` into `atlas-037-pianoforte.clap/Contents/MacOS/atlas-037-pianoforte`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
