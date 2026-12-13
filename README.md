# oxideav-mod

[![CI](https://github.com/OxideAV/oxideav-mod/actions/workflows/ci.yml/badge.svg)](https://github.com/OxideAV/oxideav-mod/actions/workflows/ci.yml) [![crates.io](https://img.shields.io/crates/v/oxideav-mod.svg)](https://crates.io/crates/oxideav-mod) [![docs.rs](https://docs.rs/oxideav-mod/badge.svg)](https://docs.rs/oxideav-mod) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Amiga ProTracker / SoundTracker module (MOD) codec for oxideav.

Part of the [oxideav](https://github.com/OxideAV/oxideav-workspace) framework — a pure-Rust media transcoding and streaming stack. Codec, container, and filter crates are implemented from the spec (no C codec libraries linked or wrapped, no `*-sys` crates). Optional hardware-engine crates (`oxideav-videotoolbox` / `-audiotoolbox` / `-vaapi` / `-vdpau` / `-nvidia` / `-vulkan-video`) bridge to OS APIs via runtime `dlsym`; pass `--no-hwaccel` (or omit the `hwaccel` feature) to opt out.

[Engineering notes](ENGINEERING.md) cover tracker-specific effects, playback fidelity, regression checks and render throughput.

The MOD container buffers a complete file. Use the [format notes](ENGINEERING.md) to check which effects and tracker dialects the renderer supports.

## What it does

- **Container**: reads the whole `.mod` file (ProTracker / SoundTracker) into a
  single packet. Probes the 4-byte format tag at offset 1080 and maps it to a
  channel count — see the full catalogue in the [format notes](ENGINEERING.md).
  The container probe delegates to the parser's tag classifier
  (`header::is_known_signature`), so probe acceptance and parse acceptance can
  never drift apart. Populates stream metadata (title, sample names, pattern /
  channel counts, plus a `restart_position` key when the +951 restart byte
  is live — see the restart-byte bullet under *Real-world MOD fidelity*)
  and the **exact duration of one pass**: all four demuxers (`mod`,
  `stm`, `xm`, `it`) run their engine once without mixing at open time,
  so speed / tempo changes, jumps, breaks, pattern loops and delays are
  followed and the reported duration equals the frames the decoder
  emits (`tests/duration_exact.rs`). A pass longer than four hours falls
  back to the header-based estimate.
- **Decoder**: parses the header, patterns, and raw signed-8-bit sample
  bodies; drives a `PlayerState` (rows → ticks, Paula periods, Protracker
  sine-table vibrato / tremolo, sample-offset, tone portamento, pattern
  loop, note-delay / note-cut, pattern-delay, full 16-finetune × 36-note
  period table); mixes samples with linear interpolation.
- **15-sample Ultimate SoundTracker**: the original Karsten-Obarski
  layout (no `M.K.` signature, 15 sample slots, pattern data at +600) is
  parsed by `header::parse_ust_header` and plays through the same
  `PlayerState`. See [Ultimate SoundTracker](ENGINEERING.md).
- **Decode only** — there is no MOD encoder, by design.

## Output modes

Three decoder implementations are registered with distinct codec IDs:

| Codec id     | Output shape                                                   | Use case                               |
| ------------ | -------------------------------------------------------------- | -------------------------------------- |
| `mod`        | Mixed stereo, interleaved `S16` at 44.1 kHz                    | Drop-in playback                       |
| `mod_planar` | Planar `S16P` at 44.1 kHz, one plane per MOD tracker channel   | Per-channel mixing, analysis, DAW export |
| `stm`        | Interleaved `S16` at 44.1 kHz, all channels centred            | Scream Tracker 2 playback              |
| `xm`         | Mixed stereo, interleaved `S16` at 44.1 kHz                    | FastTracker 2 playback                 |
| `it`         | Mixed stereo, interleaved `S16` at 44.1 kHz                    | Impulse Tracker playback               |

The mixed mode applies the Amiga hard-pan convention (channels 0 & 3 left,
1 & 2 right; the pattern repeats every 4 for >4-channel files) and a
`1/(N/2)` headroom scale so a fully-saturated 4-channel MOD stays within
-1..1.

The planar mode emits each tracker channel post-volume but pre-pan and
pre-mix — consumers get the raw per-channel signal and can apply their own
panning / mixing / effects downstream.

Both modes are driven by the same `PlayerState` tick machinery, so they
sample each channel from the same engine; only the output projection
differs.

## Usage

```toml
[dependencies]
oxideav-core = "0.1"
oxideav-mod = "0.0.11"
```

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    use oxideav_core::{CodecId, Frame, RuntimeContext};

    let mut ctx = RuntimeContext::new();
    oxideav_mod::register(&mut ctx); // MOD / STM / XM / IT demuxers + player codecs

    let input: Box<dyn oxideav_core::ReadSeek> = Box::new(std::fs::File::open("song.mod")?);
    let mut dmx = ctx.containers.open_demuxer("mod", input, &ctx.codecs)?;

    // The demuxer emits the whole module as one packet under the mixed
    // stereo codec id `oxideav_mod::CODEC_ID_STR` ("mod"). For planar
    // per-channel output, switch the id to `CODEC_ID_PLANAR_STR`
    // ("mod_planar") before building the decoder.
    let mut params = dmx.streams()[0].params.clone();
    params.codec_id = CodecId::new(oxideav_mod::CODEC_ID_STR);
    let mut dec = ctx.codecs.first_decoder(&params)?;

    dec.send_packet(&dmx.next_packet()?)?;
    while let Ok(Frame::Audio(af)) = dec.receive_frame() {
        // af.data[0] is interleaved S16 stereo at 44.1 kHz.
        let _ = af;
    }
    Ok(())
}
```

## License

MIT — see [LICENSE](LICENSE).
