# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.14](https://github.com/OxideAV/oxideav-mod/compare/v0.0.13...v0.0.14) - 2026-12-27

### Other

- Require oxideav-core 0.3

## [0.0.13](https://github.com/OxideAV/oxideav-mod/compare/v0.0.12...v0.0.13) - 2026-12-24

### Other

- Move the reference-player test to dlsym 0.2

## [0.0.12](https://github.com/OxideAV/oxideav-mod/compare/v0.0.11...v0.0.12) - 2026-12-13

### Other

- Use iterator-based loops for strict Clippy on Rust 1.100
- separate mod usage from engineering notes
- Repair rustdoc links and mark literal notation as code
- exact one-pass durations for MOD/STM/XM/IT — the engine runs mix-free at open time
- per-tick block resolution in every mixer — MOD 2.2x, XM 2x, IT 1.4-1.7x, STM 1.3x, bit-identical PCM
- resonant filter — Zxx/SFx through the MIDI-macro table (embedded or default), IFC/IFR, staged two-pole low-pass per voice
- decompress block-compressed (IT 2.14+) sample bodies — 30/30 bodies of the staged tracker-written modules close every block exactly
- one finite pass for MOD/XM/IT (flow-state repeat detection) + XM Bxx/Dxx asymmetry and restart position per the FT 2.08 trace
- rebuild on the staged Scream Tracker 2 documents — measured layout, lettered command set, ST 2.21 jump/break trace lockstep
- Bxx target masked to 7 bits + EEx skips the jump destination row — ProTracker 2.3a resolution facts 3 and 7
- API hygiene: non_exhaustive parsed-module and player-state records

### Performance

- Mixer hot loops no longer redo per-tick work per output frame — bit-identical PCM (hash-checked on every benchmark input, plus two unit tests against the per-frame reference paths). MOD: per-frame scratch allocation removed and the LFO / pan / pitch-step / loop-bound derivation resolved once per tick block (2.2–2.3× faster). Shared mixer: `MixerVoice::resolve_block` + `render_resolved` hoist source length, loop bounds and the frequency division (STM 1.3×, IT 1.4–1.7×); XM additionally mixes voice-major (1.95–2.24×). New `benches/throughput.rs` (`cargo bench --bench throughput`) and a README table with the before → after numbers.

### Changed

- **STM rebuilt on the staged first-party Scream Tracker 2 material** (`docs/audio/trackers/stm/`: `TECH.DOC`, the user manual, the measured layout arbitration and the black-box ST 2.21 jump / break trace). The previous reader used a third-party description whose order table and pattern offsets are 64 bytes early for ST 2.21 files, and played the command nibble as ProTracker effects.
  - Layout: 128-byte order table at `0x410` (99 = unused / end), patterns at `0x490`, one-byte cells for note bytes 251–253 (packed songs), 7-bit volume field with 65 = none, 8-bit **unsigned** sample bodies padded to 16 bytes, type-1 songs carry no bodies (`StmSampleBody::from_unsigned` attaches external instrument files). `stm::parse_patterns_with_end`, `StmHeader::song_length`, `StmHeader::is_st221`, `StmCell::{from_bytes, to_bytes, has_volume}`, `StmInstrument::is_looped` are new; `ORDER_TABLE_OFFSET` / `ORDER_TABLE_SIZE` / `PATTERN_DATA_OFFSET` take the measured values; `StmCell::default()` is the empty cell.
  - Commands: the lettered set `A`–`O` (tempo with ticks-per-row in the high nibble and 20 ms ticks, deferred `B` jump, `C` break, `D` volume slide, `E` / `F` portamento, `G` note portamento, `H` vibrato, `I` tremor, `J` arpeggio, `K` / `O` combinations, `L` / `M` / `N` no-ops), C2SPD referenced to octave 2, manual cell rules for instrument / volume defaults, all channels centred. The ProTracker `Exy` sub-commands, `9xx` and `Fxx` paths are gone — STM cannot encode them.
  - Order flow per the ST 2.21 trace: `B` only replaces the order that follows the current pattern, `C` breaks immediately (to a same-row `B`'s target in either channel order), a jump to an unused order restarts at order 0. 7 / 7 staged probe modules replay in row-by-row lockstep (`tests/stm_st221_probes.rs`, fixtures vendored under `tests/fixtures/st221-jump-probes/`), and `STBAUD.STM`'s two pitch regimes each last exactly one 7.68 s pattern.
  - One finite pass: the song ends when the order list runs out, on a jump to an unused order, or when an order is re-entered (`StmPlayerState::stop_on_repeat`, default on; `loops` counts restarts).
  - `StmPlayerState` / `StmChannel` fields changed accordingly (`speed`, the ProTracker memories and scheduling fields removed; `tempo` is the raw tempo byte).
- Container: STM metadata gains `tracker_version` and the file type / order count in `extra_info`; the duration estimate uses the traced 20 ms tick.

### Added

- **Exact durations**: the `mod`, `stm`, `xm` and `it` demuxers report the true length of one pass, measured by running the engine without mixing at open time (hidden `dry_run` flag on the four player states, `ItModule::for_flow`); the header-based estimates remain as the fallback for passes longer than four hours. `tests/duration_exact.rs` pins reported duration == decoded frames for all four formats across speed / tempo changes, breaks, deferred jumps, pattern loops and delays.
- **IT resonant filter**: `Zxx` / `SFx` go through the MIDI-macro table (`it::ItMidiMacros`: the embedded configuration when `Special` bit 3 is set, else the shipped default — `Z00`–`Z7F` cutoff via `SF0`, `Z80`–`Z8F` resonance), instruments apply `IFC` / `IFR` (bit 7 = use), and every voice runs the staged two-pole low-pass (`it_player::filter_coefficients`; cutoff `7F` + resonance 0 = bypass). A pitch envelope flagged as a filter envelope (flag bit 7, `ItEnvelope::is_filter_envelope`) no longer bends the pitch. `Zxx` was a no-op before. The printed formula's `r` term is not a frequency ratio; the dimensionally consistent reading is used and documented, and the black-box oracle's different corner placement is recorded as an observation (`oracle_resonant_filter_cutoff_and_resonance`).
- **IT: block-compressed sample bodies are decompressed** (`it::decompress_it214`, `It214Output`; the double-delta "IT215" variant included) per the description staged in `docs/audio/trackers/it/multimedia-cx-impulse-tracker.html`, with its two loose points (middle-width escape band, current-width skip) settled by measurement: all 30 compressed bodies of the two Impulse-Tracker-written modules staged under `docs/audio/trackers/it/fixtures/it214v5-distribution/` decode with every block ending exactly on its declared length (asserted by `tests/it_smoke.rs` when the docs tree is present). Previously such bodies were left silent, i.e. most real IT 2.14+ modules played nothing. New `it214_decompress` fuzz target.
- **One finite pass for MOD, XM and IT**: the players record their flow state (order, row, per-channel pattern-loop start / counter, XM start-row latch) on every row arrival and raise `ended` the first time a state repeats, so songs that loop with a backward `Bxx`, an out-of-range `Bxx` wrap or an inescapable pattern loop no longer render forever through the decoders. Capped at 2¹⁸ states per pass. New public `stop_on_repeat` field on `PlayerState`, `XmPlayerState` and `ItPlayerState` (default `true`; clear to loop like the tracker); hidden `pass::PassTracker`.
- XM: FastTracker 2.08 jump / break trace lockstep — 7 / 7 staged probe modules (`tests/xm_ft208_probes.rs`, fixtures vendored under `tests/fixtures/ft208-jump-probes/`).
- Hidden `stm_writer` (module and packed-song output) for tests and fuzzing; `stm_player_steered` fuzz target (recipe → always-valid STM → render to the end of the pass); `stm_decode` corpus reseeded with two staged probe modules and a packed song.

### Fixed

- XM `Dxx` left of a same-row `Bxx`: the jump now discards the earlier break's row and lands on row 0 (previously the two merged in either channel order); `Bxx` left of `Dxx` still merges. Per the FT 2.08 trace in `docs/audio/trackers/xm/xm-jump-break-precedence.md` (probes `XBD` / `XDB`).
- XM end of song / out-of-range `Bxx`: the position always moves to the header's restart position (order 0 if that is outside the song) instead of replaying from it once and then leaving the position past the order list.
- MOD `Bxx`: the target order is masked to 7 bits before the song-length bound (`B81` behaves as `B01`; `B84` on a 3-order song continues at order 0), per the ProTracker 2.3a resolution staged in `docs/audio/trackers/mod/mod-position-jump-pattern-break.md`. The order-0 wrap for a target at or past the song length is now the documented behaviour rather than a working assumption; residue orders past the song length stay unreachable (pinned with the note's worked example).
- MOD `EEx` + same-row `Bxx` / `Dxy`: with a delay of one or more row-times the jump lands one row past its destination (the destination row is skipped; off the pattern end it takes the ordinary next-order advance), per fact 7 of the same resolution. `EE0` is unaffected.

### Changed

- `#[non_exhaustive]`: the `ModVariant` enum; the parsed module records `ModHeader`, `Sample`, `SampleBody`, `ItHeader`, `ItSample`, `ItInstrument`, `ItEnvelope`, `ItPattern`, `ItModule`, `StmHeader`, `StmInstrument`, `StmPattern`, `StmSampleBody`, `XmHeader`, `XmPattern`, `XmEnvelope`, `XmSampleHeader` and `XmInstrument`; the player-state records `PlayerState`, `Channel`, `DelayedTrigger`, `StmPlayerState`, `StmChannel`, `XmPlayerState`, `XmChannel`, `ItPlayerState`, `ItChannel`, `ItVoice`, `EnvState` and `MixerVoice`. All are produced by the parsers / players; their fields stay readable and assignable. The format-fixed enums (IT NNA / DCT / DCA / vibrato waveform / volume column, XM volume column / loop mode / frequency table, STM file type / note kind, `LoopKind`, `XmPitchTable`) and the pattern-cell / pitch-model value types (`Note`, `ItCell`, `XmCell`, `StmCell`, `Pattern`, `Waveform`, `AmigaPeriodPitch`, `StmC3Pitch`, `XmPitch`, `ItLoopView`) are unchanged.

## [0.0.11](https://github.com/OxideAV/oxideav-mod/compare/v0.0.10...v0.0.11) - 2026-10-23

### Other

- hardware-engine crates load OS APIs through dlsym, not libloading
- edition 2024, MSRV 1.95
- README examples use the current registry API
- ureq without default features — drop the flate2/miniz_oxide gzip layer
- steered XM/IT player targets + daily Fuzz workflow; README: XM oracle-gate table, LFO/autovibrato/Lxy bullets, fuzz table
- per-tick voice/pan resolution in the XM and IT renders + frozen IT loop view — byte-identical PCM, IT 256-voice render 35% faster
- 9xx at or past the sample end silences the voice, even on loops — oracle-pinned offset gate; 38 XM oracle gates enabled
- ping-pong loops play as a 2×span mirrored waveform (end frames doubled at the turns) — oracle-pinned XM loops gate, IT battery unchanged
- out-of-range keymap entries play sample 0 and tone-porta targets keep the playing sample — oracle-pinned keymap gate
- FT2 order flow — jump/break beat a same-row loop, Dxx past the pattern lands on row 0, F00 ignored, pattern-loop latch + exhausted-loop break state machine — oracle-pinned flow gates
- volume-column slides have no memory of their own but seed the Axy memory — oracle-pinned vol_column_slides gate
- Rxy never fires on tick 0 of a note row, continuing rows do — oracle-pinned retrig gate
- arpeggio counts down from the row end — tick 0 base, then (speed - tick) % 3 selects x / y — oracle-pinned across speeds
- tremor evaluates on ticks > 0 only and latches its gate past the effect's end — oracle-pinned tremor gate
- fadeout subtracts twice the header word per tick from the key-off tick — oracle-pinned fadeout + keyoff gates
- drop needless mut on unmodified XM oracle writers (clippy unused_mut)
- collapse the vol-column tone-porta latch arm (clippy 1.97 collapsible_match)
- envelope advance-before-read with in-place trigger/Lxx reads and key-off-tick hold; EDx defers the whole cell through a shared fire path — oracle-pinned envelope + note-delay gates
- instrument autovibrato — advance-then-read, wave×depth period units, negative-first sine/square, type 1 = square / 2 = ramp — oracle-pinned autovib gates
- vibrato/tremolo advance by speed per tick with depth/16 and depth/32 scales, FT2 ramp shape rises from zero — oracle-pinned vibrato, vibrato_depth, tremolo gates
- E5x finetune nibble is an unsigned offset from 8 (E58 = 0, E50 = -128) — oracle-pinned tuning gates on both frequency tables
- Amiga frequency table addressed as (note+1)*8 + finetune/16 with the *32 scale — C-4 = period 1712 = 8363 Hz (oracle-pinned scale + slides gates)
- hidden fixture writer + black-box oracle render harness (7 gates: slides, envelope loop, global volume, volume effects, panning, timing, glissando)
- unit pins — compat-Gxx text rules, old-effects hold, panbrello period, S00/S6x/T0x/T1x, note fade, S7x, instrument column, pan-envelope scaling
- oracle batch 3 — old-effects period-domain vibrato + row-tick hold, panbrello 256-step/4x-slower table, compat-Gxx gate scoped to text-agreeing rows
- it_decode fuzz target + corpus seeds; README Impulse Tracker coverage section
- black-box oracle harness + fixes — Pxy direction, pan-envelope scaling, Qxy counter continuity, vibrato phase, sample-mode note-off, ViR unclamped
- framework registration — IMPM probe, demuxer + metadata, "it" playback decoder, writer helper, smoke test
- row/tick engine, sample + instrument modes, NNA voices, envelopes, linear/Amiga slides, Axx..Zxx
- packed pattern rows — channel masks, previous-value memories, volume column, module bundle
- instruments — old + new headers, keymap, vol/pan/pitch envelopes, NNA/DCT/DCA, fadeout
- sample headers + bodies — 8/16-bit, signed/unsigned, byte order, delta, normal + sustain loops
- IMPM header — counts, flags, channel pan/vol, orders, offset tables, song message

### Changed

- edition 2024, MSRV 1.95; tests load their black-box reference (libmodplug) through dlsym instead of libloading

### Added

- Fuzz: structure-aware `xm_player_steered` / `it_player_steered` targets (fuzz bytes read as a recipe for the hidden writers, so the players' state machines get the budget the raw-parser targets reject) and a daily `Fuzz` workflow (`.github/workflows/fuzz.yml`, six targets, 30-minute budget). Round 458 foreground runs: steered 3.4 M / 6.4 M executions in 420 s, raw `xm_decode` / `it_decode` 3.7 M / 4.5 M in 300 s, all clean.
- README: XM oracle-gate table (every rule the staged texts leave open, with its pinned behaviour), reworked E4x / E7x, `Lxy` and autovibrato bullets, fuzz-target table.
- Mixer depth: the XM and IT renders resolve per-voice routing once per tick block instead of per frame (XM: instrument / sample lookup + the `FinalPan` formula; IT: the sounding-voice list, the pan share and a frozen loop view `ItLoopView::frozen` that stops re-resolving the sustain / normal loop three times per frame). Output is byte-identical (PCM hash pinned across the change); measured on a 60 s synthetic render: XM 92 ms → 76 ms, IT at the 256-voice NNA ceiling 2.29 s → 1.48 s.
- Hidden `xm_writer` fixture assembler (header / packed patterns / instruments with the extended header / 40-byte sample headers / delta-coded 8- and 16-bit bodies) and `tests/xm_oracle_compare.rs`: black-box FastTracker 2 render gates against an installed command-line player (`openmpt123 --render` / `xmp -o`, PCM only; clean SKIP when absent) comparing per-row / per-tick pitch, level, balance and flow traces.
- Impulse Tracker (`.it`) `IMPM` header parser (`it::parse_header`): counts, flags (stereo / instruments / linear slides / old effects / compatible Gxx), special bits, global + mix volume, speed / tempo, pan separation, per-channel pan + volume, order list, instrument / sample / pattern offset tables, song message (`it::extract_message`).
- IT sample headers + bodies (`it::parse_samples`): 8/16-bit, signed/unsigned, Intel/Motorola byte order, delta storage, normal + sustain loops (forward / ping-pong) validated against the decoded body, sample vibrato fields, `ItLoopView` mixer source that swaps sustain → normal loop on release. Compressed bodies (flag bit 3) are recognised and left empty — the staged text names the flag only.
- IT instruments (`it::parse_instruments`): old 1.x layout (flag byte, node-number loop points, per-tick table + node pairs, fadeout 0-64/512 rescaled) and 2.x layout (NNA / DCT / DCA, fadeout, pitch-pan separation + centre, global volume, default pan, random volume / pan, filter + MIDI bytes, 120-entry note→sample keymap, volume / panning / pitch envelopes with loop + sustain-loop node points); `ItEnvelope::value_at_x256` linear interpolation.
- IT packed patterns (`it::parse_patterns`): channel-marker / mask-byte walk with the per-channel previous-mask and last-note / instrument / volume / command memories, volume-column decoding (`ItVolumeColumn`), row-count clamp, truncation tolerance; `it::parse_module` bundle + `it::estimate_duration_micros`.
- IT playback engine (`it_player::ItPlayerState`): row/tick scheduler, sample mode and instrument mode (volume / panning / pitch envelopes with loop + sustain loop, fadeout, NNA virtual channels with cut / continue / note-off / fade, DCT / DCA duplicate checks, pitch-pan separation, random volume), linear (`2^(n/768)`) and Amiga (ST3 period) slide modes, sample vibrato, the `PitchTable` / `FineSineData` / `FineRampDownData` tables, and the effect set `Axx`..`Zxx` incl. every `Sxx` sub-command and the volume-column forms.
- IT framework registration: `it` container (probe on the `IMPM` magic, single-packet demuxer with title / message / tracker / sample-name / extra_info metadata and a duration estimate) and the `"it"` codec id (`CODEC_ID_IT_STR`, `decoder::make_it_decoder`) emitting interleaved S16 stereo at 44.1 kHz; hidden `it_writer` fixture assembler; `tests/it_smoke.rs` registry-path pipeline pin.
- `tests/it_oracle_compare.rs`: black-box render gates against an installed command-line IT player (`openmpt123 --render` / `xmp -o`, PCM only; clean SKIP when absent) — 18 fixtures pin the pitch table, linear slides, vibrato depth + phase, tremolo, tremor, volume / channel / global slides, envelopes + fadeout, pitch-envelope units (½ semitone), pan commands + pan-envelope scaling, NNA / DCT, retrig, arpeggio, sample vibrato, offsets, tempo + tempo slides, sample-mode note-off, `Sxx` memory and absolute mix level.
- Oracle batch 3 (25 fixtures total): Amiga-slides mode, Old Effects (period-domain vibrato sign + row-tick hold, tremor `+1`), order-flow timing (`SBx` / `SEx` / `S6x` / `SDx` / `SCx` / `Bxx` / `Cxx` / `+++`), `S7x` past-note controls, note-fade cells, instrument-only column, DCT sample / instrument, panbrello (256-entry table stepped by `x`, depth/32), note-off against a looping volume envelope.
- Unit pins for the text-pinned rules the oracle cannot gate: compatible-`Gxx` `NewC5/OldC5` retune + E/F↔G memory link + envelope retrigger, Old-Effects vibrato hold, panbrello period, `S00` memory, `S6x` tick delay, `T0x`/`T1x`, note-fade cells, `S70`/`S72`/`S73`, instrument-only column, pan-envelope edge scaling.
- `it_decode` fuzz target (parser + bounded player render) with three writer-built corpus seeds; 7.7M executions / 540 s clean at round 455.
- README: Impulse Tracker coverage section (format surface, player semantics, oracle gates, known gaps).

## [0.0.10](https://github.com/OxideAV/oxideav-mod/compare/v0.0.9...v0.0.10) - 2026-08-24

### Other

- multi-sample keymap routing + STM song-file pipeline pins
- Lxy evaluates at the jumped-to envelope position from the first tick
- close two fuzz findings — row-count allocation bomb + truncated-instrument panic
- volume-column values apply after the trigger's default load, before standard effects
- STM + XM reference-compare conformance gates
- sample headers stride at the fixed 40 bytes — the stored dword is metadata only
- E90 single tick-0 retrig + exhaustive Rxy counter-reset cases
- UST looped bodies trim to the loop area at extraction
- surface the live +951 restart position as metadata
- describe the sample-name metadata grouping on its own terms
- pin EEx pattern-delay composition with Bxx/Dxy/E6x transitions
- honour the +951 restart byte on the song-end wrap
- name the oracle's published C interface without citing its header file
- ST2.6 decode smoke over the public registry path
- seed the ST2.6 parse path + refresh the mod_decode pipeline notes
- SoundTracker 2.6 / IceTracker (MTN\0 / IT10) support
- stored-pattern count scans the entire order table, capped at 128
- order-flow conformance — §5.14 overflow wrap, Bxx OOB diagnostic, E6x row-only rewind
- untrack generated corpus entries, keep only the minimal.* seeds
- pin B00+D00 clean-restart symmetry + unconditional backward B+D loop
- reset E6x loop state on every Bxx/Dxy jump, including same-order self-jumps
- Bxx+Dxy same-row precedence — two-variable jump model with channel-order quirk
- README — document ED0 immediate-trigger + n_patterns overflow hardening
- harden n_patterns derivation against u8 overflow on 0xFF order entries
- pin arpeggio's finetune-aware period-table walk with a regression test
- ED0 note-delay triggers immediately on tick 0 instead of dropping the note
- add CI / crates.io / docs.rs / MIT-license badges
- sample-header finetune retunes every note, not only E5x notes
- 9xx without a note retriggers the playing sample to the offset
- lock Axy both-nibbles-set volume-slide direction (x wins)
- tone-porta target resolves through the channel finetune table
- end-to-end decode-pipeline PCM checkpoint
- rendered-PCM checkpoints for the planar driver + loop sustain
- rendered-PCM checkpoint regression net for the mix/render driver
- README — document shared-mixer loop boundary for STM + XM
- ping-pong loop coverage in the shared mixer
- shared mixer forward-loop wraps at loop_end, not buffer end
- README — note E6x loop-point cross-pattern reset
- reset E6x pattern-loop point on pattern transition
- README — document fine-slide memory, note-delay + Kxy consistency
- Kxy key-off matches note-97 voice-silence on envelope-less instruments
- note-delay (EDx) fire mirrors tick-0 note-on LFO/counter resets
- last-non-zero memory for E1x/E2x/EAx/EBx/X1x/X2x fine slides
- E4x/E7x downward-saw vibrato/tremolo waveform over the full 64-step cycle
- Bxx out-of-range position jump wraps to order 0 (PT quirk)
- EC0 note-cut silences on tick 0 ("nothing will be heard")
- F00 halts playback (Protracker Set-speed param 0)
- complete offset-1080 format-tag channel map (2CHN/dCHN/xxCN/TDZx/OKTA/M&K!)
- refresh to current status, drop per-round changelog cruft
- honour UST +471 song-speed byte in the tick scheduler
- implement EFx invert-loop (funkrepeat) effect
- state Amiga LED-filter pole from hardware behaviour, drop external citation
- 15-sample Ultimate SoundTracker layout + UST effect translation
- Startrekker FLT8 paired-pattern layout + order-table halving
- honour E4x/E7x vibrato + tremolo waveform control
- typed Note::has_period + has_sample + has_effect + is_empty predicates
- typed XmSampleHeader::finetune_semitones + transpose_semitones
- typed XmSampleHeader::is_looped + loop_region_frames + length_frames
- drop release-plz.toml — use release-plz defaults across the workspace
- implement E3x glissando control
- typed Sample::is_looped + loop_region accessors on header parser
- Rxy per-nibble memory — y=0 reuses last speed, x=0 reuses last volume modifier
- implement E9x retrigger-note effect
- implement 9xx set-sample-offset effect with PT memory + out-of-range quirk
- implement E6x pattern loop + EEx pattern delay
- paraphrase remaining third-party-renderer narrative prose
- promote codec id "xm" from stub to full playback decoder
- promote codec id "stm" from stub to full playback decoder

### Added

- **Multi-sample keymap routing + STM song-file coverage**
  (`src/xm_player.rs`, `src/stm.rs`). Directed tests now pin the
  96-entry "Sample number for all notes" table routing notes to
  distinct samples (observable via per-sample default volume and the
  relative-note pitch shift), the clamp of a nonsense map entry to
  the last real sample, and the STM file-type-1 "song (contains no
  samples)" pipeline parsing + rendering silence end-to-end.
- **STM + XM reference-compare conformance gates**
  (`tests/stm_xm_reference_compare.rs`). The black-box side-by-side
  harness that has long covered MOD now extends to the other two
  formats: synthetic fixtures exercising `Dxy` pattern break, `Bxx`
  order jump, and an `Fxx` speed change are rendered by both our
  engines and the runtime-loaded reference dylib. The XM gate asserts
  `(order, row, speed)` lockstep at all 240 probes of a 30-second
  trace (measured green: 0 mismatches). The STM gate asserts the
  reference accepts the staged header layout and that our engine
  traverses the whole 3-order flow audibly; the reference's own STM
  playback is recorded as an unattributable observation (it renders
  every fixture variant as ~0.12 s of silence — see the README's
  reference-compare section).

- **Restart byte (+951) honoured on the song-end wrap**
  (`src/header.rs`, `src/player.rs`). The header byte at offset 951 is
  a song-restart position in the NoiseTracker / FastTracker lineage
  and a filler everywhere else — `mod-spec-eblong.txt` +951
  ("Noisetracker uses this byte for restart, ProTracker doesn't"),
  `Pro-Noise-Soundtracker-rev4.txt` / `Sound-Noise-Protracker-mod.txt`
  header table ("Historically set to 127 … Noisetracker uses this byte
  to indicate restart position"), `multimedia-cx-protracker.html`
  header list ("Traditionally $78 in SoundTracker … ProTracker uses
  $7F. FastTracker uses it as a restart point"). New typed accessor
  `ModHeader::restart_position()` returns the live restart order or
  `None` for the `$7F` / `$78` filler conventions, values at/past the
  song length (the §5.14 bound), and the UST / ST2.6 layouts (whose
  byte at that surface is a BPM / absent). The player's natural
  run-off and `Dxy`-overflow wraps now land on
  `PlayerState::restart_order` (the accessor's value, 0 when `None`)
  instead of a hardcoded order 0, so a caller that clears `ended` to
  keep looping resumes where the module authored its loop. The
  out-of-range-`Bxx` wrap stays pinned to order 0 — the erratum in
  `docs/audio/trackers/mod/mod-position-jump-pattern-break.md` records
  that working assumption from ProTracker-replayer evidence, where the
  +951 byte is a filler by definition. Seven new tests pin the
  accessor (filler / range / variant rules, including the $78-inside-
  range carve-out on a 121-order song) and the player wraps (natural
  run-off + break overflow land on the restart order; fillers and
  out-of-range bytes keep the order-0 wrap; `Bxx` OOB ignores a live
  restart and still counts its diagnostic).
- **`restart_position` container-metadata key** (`src/container.rs`).
  The MOD demuxer's metadata now carries the live +951 restart order
  (via `ModHeader::restart_position()`) so metadata reporters and
  player UIs can see where the module authored its song-end loop. The
  key is emitted only when the byte is a real restart position — the
  ProTracker `$7F` / SoundTracker `$78` fillers and out-of-range
  values stay silent, so ordinary modules gain no spurious key. New
  `container::tests` unit test covers both sides.
- **EEx × order-flow interaction battery** (`src/player.rs`). Three
  directed tests pin the composition of the pattern delay with the
  jump machinery, which had no coverage: a same-row `Dxy` + `EE2`
  parks the position through both repeat passes and then breaks
  exactly once (the repeats skip tick-0 dispatch, so the one break
  cannot advance the order per pass); a same-row `Bxx` + `EE1` defers
  the position jump the same way; and an `E61` + `EE1` row defers the
  loop rewind until the delay expires, then rewinds — with the loop
  counter consumed once per *entered* row, not once per repeat pass,
  so the second visit exhausts the loop and falls through after one
  more delay. Grounded in `Protracker-effects-MODFIL12.txt` EE ("the
  next line will be delayed … before it is executed" — with a same-row
  transition, the "next line" IS the transition target) and
  `FireLight-MOD-Player-Tutorial.txt` §5.30 ("not playing the note or
  incrementing the row for x number of notes … When it is 0 the mod
  should keep playing as if nothing had happened"). No behaviour
  change — the deferral already fell out of the delay check running
  before jump consumption in `next_row` — but the ordering is now
  load-bearing and refactor-proof.

- **SoundTracker 2.6 / IceTracker (`MTN\0` / `IT10`) support**
  (`src/header.rs`, `src/player.rs`, `src/container.rs`). The staged
  `docs/audio/trackers/mod/Soundtracker-v2.6-IceTracker-st26.txt`
  layout is now decoded end to end: magic at +1464, pattern-list size
  at +950, stored-track count at +951, the 128×4 track-index table at
  +952, 256-byte single-channel tracks at +1468, then sample bodies.
  The parser normalises the pattern list to an identity order table
  with one synthesized logical pattern per position (assembled from the
  four tracks the position names), so the entire order-flow engine —
  `Bxx`/`Dxy` same-row rules, §5.14 overflow wrap, `E6x` interactions —
  runs unchanged on ST2.6 modules. The unused ST2.6 finetune byte is
  ignored; track cells decode with the standard event layout (the
  ST2.6 effect table is a subset, and its `e` set-filter writes the
  same `E0y` bytes the standard dispatch routes to the LED filter). A
  recognised offset-1080 tag always wins over a coincidental +1464
  magic; the container probe accepts the ST2.6 magic at the same
  confidence as the tag catalogue. Tests cover header
  parsing/normalisation for both magics, tag-precedence, truncation,
  track-to-channel pattern assembly, out-of-range track indices,
  order-flow over the synthesized list, an end-to-end render, a
  hostile saturated-list fixture in the no-panic battery, a public
  registry-path decode smoke (`tests/mixing_smoke.rs`), and a fuzz
  corpus seed (`fuzz/corpus/mod_decode/minimal.st26`).

### Fixed

- XM `9xx` sample offset at or past the sample's end plays nothing at all — also on looped samples (the manual's "9FF -> Nothing!"). Oracle-pinned (`offset` gate; `scale_linear` gate now pins the relative level only, the v2.04 formula's `Scale` factor being unspecified).
- Shared mixer ping-pong loops (MOD-family `MixerVoice`, used by STM / XM / IT): the loop now plays as a `2 × span` virtual waveform — body, then body mirrored with the end frames doubled at each turn — so a `span`-frame bidirectional loop repeats every `2 × span` frames; reflecting around `loop_end - 1` lost two frames per cycle and played ping-pong samples ~3% sharp. Oracle-pinned (XM `loops` gate: 16-bit and 8-bit ping-pong, loop length 0 = one-shot, tail past `loop_end` discarded); the IT oracle battery is unchanged.
- XM keymap edges: a sample-map entry past the instrument's sample count plays sample 0 (not the last sample), and a tone-portamento note keeps the playing sample — its target is computed with the current sample's relative note and finetune even when the keymap routes that note elsewhere. Oracle-pinned (`keymap` gate: split routing, out-of-range entry, instrument-only column, `3xx` across the split).
- XM order flow: `Bxx` / `Dxx` on any channel of a row win over a pattern-loop jump on that row; a `Dxx` row past the next pattern's length starts it at row 0; `F00` is ignored (it is not an end-of-song marker). Pattern loops follow FT2's state machine: every loop jump latches the loop-start row as the next pattern's start row and a finished loop leaves it there (the following pattern starts on that row; the latch is consumed by the advance), while a further `E6x` after a loop ran out in the same pattern (no new `E60`) plays `x - 1` passes and then breaks to the next pattern's row 0 without consuming the latch. Oracle-pinned (`loop_then_jump`, `jump_then_loop`, `loop_then_break`, `break_then_loop`, `loop_plain`, `jump_break_combos`, `speed_zero` gates + twelve loop-shape probes).
- XM volume-column slides (`+x` / `-x`, `Ux` / `Dx`): a zero amount is a no-op (the column has no memory of its own), while a non-zero `+x` / `-x` seeds the `Axy` memory so a later `A00` keeps sliding at the column's rate. Oracle-pinned (`vol_column_slides` gate).
- XM `Rxy` multi retrig: a row that carries a note never fires on its tick 0 (the note-on is the trigger; `R71` with a note halves from tick 1), while a continuing `R00` row fires on tick 0 as soon as the counter reaches `y`. Oracle-pinned (`retrig` gate: `E9x`, `Rxy` memory, note cut).
- XM arpeggio order: FT2 counts the arpeggio down from the row end — tick 0 is the base note and tick t selects by `(speed - t) % 3` (1 → +x, 2 → +y, 0 → base), so speed 6 plays base, +y, +x, base, +y, +x and speed 4 plays base, base, +y, +x. Oracle-pinned across speeds 3..=9 (`arpeggio` gate).
- XM tremor: the counter is evaluated-then-advanced on ticks > 0 only (tick 0 keeps the previous gate), and the gate is a latch — an effect that ends inside its "off" phase leaves the channel silent until the next note trigger (`Cxx` and the volume column do not re-open it). Oracle-pinned (`tremor` gate).
- XM fadeout: the header's "Volume fadeout" word is subtracted twice per tick from the 65536 register (fadeout 1024 = 32 ticks to silence), starting on the key-off tick. Oracle-pinned (`fadeout`, `keyoff` gates: note 97 and `Kxx` on envelope-less, envelope-off and envelope+fadeout instruments).
- XM envelope tick order and note delay: the envelope position advances before each read except on the tick that set it (a trigger reads position 0, `Lxx` reads `xx`, both on that very tick); a key-off tick still counts as held so a sustained cursor moves on the tick after; the segment cursor is gone (positions are evaluated directly). `EDx` now defers the whole cell — instrument column re-read, volume column, pitch and key-off all land on tick x through the same `fire_cell` path as a tick-0 cell, a delay of `speed` or more never fires, and the delayed fire runs ahead of that tick's envelope read. Oracle-pinned (`env_sustain_vs_loop`, `vol_env_delayed`, `pan_env_autovib_delayed`, `note_delay`, `envpos` gates).
- XM instrument autovibrato: the 256-step position advances by `rate` before each read (every tick, including tick 0); the offset is `wave × depth` linear period units with the sine and square starting negative (pitch rises first); the instrument type byte maps 1 → square and 2 → ramp (the in-tree note's assumption that the `E4x` numbering carries over does not hold); the sweep scales the depth linearly over `sweep` ticks. Oracle-pinned (`autovib_shapes`, `autovib_depth` gates); type values ≥ 3 stay unpinned.
- XM vibrato / tremolo LFO cadence and scale: the 64-step position advances by `speed` per tick (not `speed × 4`), so a full cycle is `64 / speed` effect ticks; vibrato depth is `lfo × depth / 16` period units (±119 at depth 15) and tremolo `lfo × depth / 32` volume units; the `E4x` / `E7x` ramp shape (1) starts at 0, rises to +124 at the half cycle and wraps to -128. FT2's channel LFO is now its own `ft2_lfo` helper (the shared ProTracker helper stays for STM). Oracle-pinned (`vibrato`, `vibrato_depth`, `tremolo` gates; the tick gate accepts the oracle's two-tick volume ramp).
- XM `E5x` set finetune: the nibble is an unsigned offset from 8 on the signed-byte scale (`E58` = 0, `E50` = -128, `E5F` = +112), not a ProTracker signed nibble. Oracle-pinned (`tuning_linear` / `tuning_amiga` gates: sample finetune + relative note + `E5x` across both frequency tables).
- XM Amiga frequency table: the printed 96-entry `PeriodTab` starts at B (907), not C, and the row is addressed by `(RealNote + 1) * 8 + FineTune/16` with octave = that / 96 and a `* 32` scale — C-4 is now period 1712 = 8363 Hz (the literal `(Note MOD 12)*8 ... *16` reading played every Amiga-mode note 1.89× too high). Negative finetunes reach the B entries below C; the interpolation partner of entry 95 is the next octave's entry 0. Oracle-pinned (`scale_amiga`, `slides_amiga`).
- **XM `E90` now retrigs the sample once, on tick 0** (`src/xm_player.rs`).
  `multimedia-cx-fasttracker-2.html` §2.1.15.10: "If the parameter x is
  0, this effect retrigs the sample only once - on tick 0." A bare `E90`
  on a row without a note previously did nothing; it now restarts the
  playing sample from the top at tick 0 (on a row with a note the tick-0
  note-on already restarts the voice, so that case is unchanged). The
  non-zero leg keeps its except-tick-0 cadence.
- **XM `Rxy` counter reset scope narrowed to the documented three cases**
  (`src/xm_player.rs`). §2.1.22 lists the multi-retrig counter's resets
  exhaustively: song start, a row whose channel carries an instrument
  number (with or without a note), and a non-tick-0 `E9x` retrig. The
  player previously also reset the counter on every note trigger and on
  the `EDx` delayed fire; both extra resets are removed, so a bare note
  with no instrument byte now leaves the counter running. The tick-0
  `E90` retrig honours the same section's carve-out ("it resets it
  whenever a retrig occurs, *except* on tick 0") and preserves the
  counter. Five directed tests in `xm_player::tests` pin the matrix.
- **XM volume-column values survive the note trigger and yield to
  standard effects** (`src/xm_player.rs`). Per
  `FastTracker-2-v2.04-xm.txt` "The volume column is interpreted
  before the standard effects", but a note+instrument cell's trigger
  loads the sample's default volume/panning — and our row-entry ran
  the volume column BEFORE the trigger, so the default clobbered a
  same-cell vol-col `SetVolume`/`SetPanning`/fine-slide. The pipeline
  now runs default-load → volume-column value writes → standard
  effects; parameter-memory latches (vol-slide, vibrato speed/depth,
  vol-col tone-porta speed) stay in the pre-trigger pass. Directed
  tests pin `Cxx` overriding the vol-col and the vol-col overriding
  the sample default.
- **XM `Lxy` evaluates at the jumped-to envelope position immediately**
  (`src/xm_player.rs`). `tick_envelope` now re-aligns its segment
  cursor with the tick BEFORE evaluating; previously the first
  evaluation after an `Lxy` (set envelope position) interpolated
  inside the stale segment clamped to its right edge — an `Lxy` past
  the final point returned the second point's value for one tick
  instead of the last point's. Three new corner pins cover Lxy past
  the end (hold last value, cursor clamps), inverted loop points
  (degrade to forward walk + hold), and a sustain index past the
  points vector (clamp to last point).
- **XM pattern row counts are bounded to the spec's 1..=256**
  (`src/xm.rs`). Both staged spec texts bound the pattern header's
  row count; an unclamped u16 was also an allocation bomb — the
  `packed_size == 0` branch synthesizes `num_rows * num_channels`
  default cells with no file bytes backing them, so 256 declared
  patterns of 65535 rows x 32 channels turned a ~2 KB input into
  multi-GB of transient allocations. Found as sustained RSS creep
  (2.6 GB, ~75 exec/s) by the `xm_decode` fuzz target; post-fix the
  target holds ~0.5 GB at ~6500 exec/s. Regression test pins 0 /
  257 / 0xFFFF rejected and 256 accepted.
- **XM truncated-instrument slice-index panic fixed** (`src/xm.rs`).
  With `num_samples > 0`, a hostile instrument `header_size` of
  29..=32 passed the `cur + header_size` bound while the file ended
  before the `sample_header_size` dword at cur+29..cur+33, and the
  bare `read_u32_le` panicked on the slice index. Found by the
  `xm_decode` fuzz target (crash-bb1e627e) within minutes of the
  row-count fix unlocking ~100x fuzz throughput; now errors cleanly
  and is pinned by a regression test.
- **XM parser ignores the stored `sample_header_size` dword**
  (`src/xm.rs`). Sample headers now stride at the fixed on-disk 40
  bytes; the dword is surfaced on `XmInstrument::sample_header_size`
  for metadata fidelity only. `multimedia-cx-fasttracker-2.html` §File
  Format: the field "is completely ignored by Fast Tracker 2" and
  modules in the wild (Sk@le Tracker exports are called out) carry
  broken values — previously a value < 40 hard-rejected the whole
  file and a value > 40 mis-strode every subsequent sample header and
  PCM body. Regression test covers both broken shapes through PCM
  extraction.

- **UST looped samples now play only the loop area** (`src/samples.rs`).
  `Ultimate-Soundtracker-mod.txt` §"Notes on playing repeat-samples" is
  explicit: "Unlike PT only the loop-area is played … Hence: Sample
  Start = Repeat Start, Sample Length = Repeat Length. UST modules
  often (!) sound screwed if repeat-samples are played incorrectly."
  The extraction path previously handed UST bodies to the mixer under
  the PT rule (play from the start to the repeat end, then loop), so a
  looped UST sample audibly played its discarded pre-loop head on every
  trigger. `extract_samples` now trims a looped UST sample's body to
  its (already PCM-clamped) loop region and rebases the loop to
  `[0, len)` — a single normalisation point that makes every trigger
  site conform at once (note-on, note-delay fire, retrig). One-shot UST
  samples and every 31-sample layout are untouched. Four new tests:
  the trim + rebase, the one-shot pass-through, a 31-sample control
  keeping the pre-loop head, and a rendered pin that a UST module with
  an all-negative head and all-positive loop area emits no negative
  frame at all.

- **Stored-pattern count now scans the ENTIRE 128-byte order table**
  (`src/header.rs`). Three staged sources pin the loader rule — the
  `FireLight-MOD-Player-Tutorial.txt` §2.5 pseudocode ("loop 128 times …
  the highest value found is stored as the number of patterns"), the
  `Protracker-effects-MODFIL12.txt` §2.7 annotation ("Be sure to scan
  ALL the values (128 of them) and to increment the highest pattern nr
  once"), and `Ultimate-Soundtracker-mod.txt` ("pattern data (1024
  bytes) for each pattern number that can be found in entire pattern
  table") — but the derivation had scanned only the live `song_length`
  window since the original scaffold. Trackers do not clear the
  order-table residue past the song length, and a pattern referenced
  only by residue is still physically stored, so the old scan misplaced
  the sample-data offset of every residue-bearing module (the same
  module population as the position-jump erratum). Both the 31-sample
  and UST paths now share one documented derivation, additionally
  capped at 128 patterns per the §2.7 annotation "The nr of patterns is
  limited to 128 (from 0 to 127)" (hostile 0xFF tables previously
  demanded 255). New header tests pin the residue scan (both paths) and
  the cap.

### Added

- **Order-list overflow now wraps to order 0, and out-of-range `Bxx`
  jumps are surfaced as a diagnostic** (`src/player.rs`). A `Dxy`
  pattern break past the last order — and the natural run-off row 63 of
  the last order — now leave the position at order 0 (row per the break
  argument), exactly as the `FireLight-MOD-Player-Tutorial.txt` §5.14
  pseudocode pins it (`if (ORDER >= SONGLENGTH) ORDER = 0`); previously
  the index saturated past the end of the order list. The `ended`
  song-over flag still rises on wrap-around, so render loops terminate
  as before, but a caller that clears `ended` to keep looping now
  resumes at the documented restart point instead of indexing the
  order-table residue. Separately, the erratum added to
  `docs/audio/trackers/mod/mod-position-jump-pattern-break.md` (the
  `Bxx`-past-the-end question) records wrap-to-0 as a working assumption
  the staged sources do not agree on, and directs implementations to
  treat every `Bxx` whose parameter is ≥ the song length as a
  diagnostic: the new public `PlayerState::oob_position_jumps` counter
  increments on each such wrap. New tests cover the break-overflow wrap,
  the natural run-off wrap, and the counter.
- **Erratum residue-window conformance for `Bxx`** (`src/player.rs`).
  The erratum's worked example — song length 4, order table
  `[03, 01, 02, 06, 05, 07, …]` with live editing residue at orders 4–5
  — is pinned by two new tests built on a fixture whose song length and
  order table are set independently: `B04` (an index the file genuinely
  contains, but past the song length) wraps to order 0 and counts as a
  divergence diagnostic — it must not play the residue entry, clamp to
  the last order, or be ignored — while `B02` stays an ordinary in-range
  jump. This locks the *bound* to the header song-length byte (offset
  950), not the 128-byte order-table extent and not the stored-pattern
  count.
- **`E6x` loop rewind now writes only the row destination variable**
  (`src/player.rs`). `FireLight-MOD-Player-Tutorial.txt` §5.22's rewind
  is "row = stored row number" — unlike `Bxx` it never supplies an
  order, and unlike `Dxy` it never increments one — and §4.3 has all
  flow effects share a single ORDER/ROW variable pair with channels
  processed left to right. The rewind therefore merges its loop-start
  row into any pending same-row jump instead of replacing it: `Bxx`
  (earlier channel) + firing `E6x` lands at the `Bxx` order, loop row;
  `Dxy` (earlier channel) + firing `E6x` lands at the next order, loop
  row. Previously the rewind overwrote the whole pending jump with a
  same-order target, discarding the earlier channel's order/increment.
  `E6x` alone, and `Bxx`/`Dxy` on a channel right of the `E6x`, are
  unchanged. Also pinned by new tests: two same-row `Dxy` advance the
  order exactly once (§5.14's break flag), an `E6x` rewind with no prior
  `E60` targets row 0 (`Protracker-effects-MODFIL12.txt` E6 default
  start point), and an `E60`/`E61`/`E61` column loops forever
  (`multimedia-cx-protracker.html` §E6x: the loopback point and counter
  survive rewinds).
- **`Bxx`/`Dxy` doc-example pins: clean restart + unconditional backward
  loop** (`src/player.rs`). Two more directed tests lock the remaining
  worked examples of
  `docs/audio/trackers/mod/mod-position-jump-pattern-break.md`:
  `B00`+`D00` restarts at order 0 row 0 in either channel order, and a
  backward B+D self-loop fires unconditionally every time its row is
  reached — a 1-second render request is satisfied in full with the
  song-over flag still down while playback cycles the looped rows.
- **`Axy` both-nibbles-set volume-slide direction is locked to a regression
  test** (`src/player.rs`). When a `Axy` (or `5xy` / `6xy`) volume slide
  has BOTH nibbles non-zero — documented as "illegal" — the ProTracker
  replayer still resolves it deterministically: `Pro-Noise-Soundtracker-rev4.txt`
  (line 227) and `aes-modformat.html` (line 240) both state "If both x and
  y are non-zero, then the y value is ignored (assumed to be 0)", i.e. the
  volume slides UP by x. (The `multimedia-cx-protracker.html` minority
  reading is "do nothing"; the two clean-room docs that agree win.) The
  crate already implemented x-wins; the new
  `volume_slide_both_nibbles_nonzero_slides_up` test pins the choice so a
  future refactor can't silently flip to the down nibble.
- **Rendered-PCM checkpoint regression net for the MOD mix/render driver**
  (`src/player.rs`). Five new `player::tests` assert the interleaved S16
  output at named frame offsets bit-for-bit, locking the multi-channel
  mixing driver against silent refactor drift — previously every effect
  test asserted only channel *state* (period / volume / LFO position),
  never the rendered audio. Coverage: a plain hard-left note (anti-click
  ramp from silence, full-scale `(±6399, ±2133)` LRRL frame with the
  default `0.5`-separation quarter-bleed, left-magnitude == 3× right),
  `Cxx` set-volume linear amplitude scaling (`20/64` → `(±1999, ±666)`),
  a two-channel left+right sum (centred `8533` when both voices are in
  their positive half-wave, diverging once the faster right voice flips),
  a `3xy` tone-portamento that bends the rendered waveform phase on row 1
  (asserted unequal to the held-note reference render), and an `EAx`
  fine-volume-slide that raises the amplitude mid-song
  (`20`→`25`/64 → `(±2499, ±833)`).
- **Rendered-PCM checkpoints for the planar output mode + loop sustain**
  (`src/player.rs`). Two more `player::tests` extend the regression net to
  the second render driver and the loop path: the `mod_planar`
  `render_per_channel` driver is asserted to emit each tracker channel's
  *un-panned* signal at full S16 scale (`±25599` for a full-volume
  `±100/128` square plateau, anti-click ramp opening from silence, an
  untouched channel's plane bit-for-bit silent); and a looped sample is
  asserted to still be sounding ~17 raw-length passes into the render
  (`>1000` non-zero left frames in `[1000, 3500)`, amplitude preserved at
  `±6399`), pinning the loop-wrap through the real render loop rather than
  only the unit-level `mix_one`.
- **End-to-end decode-pipeline PCM checkpoint** (`tests/mixing_smoke.rs`).
  A bit-exact assertion on the *public* decode path — container packet →
  registry decoder → S16 frames — locks the decoded output of a
  full-volume C-2 channel-0 note (`±5119`/`±1706` LRRL frame for the
  `±80/128` square sample, anti-click ramp from silence, loop-preserved
  plateau at frame 3000). Complements the in-`player` render checkpoints
  by covering the registry/decoder wrapper that consumers actually call,
  upgrading the prior "audible-vs-silent" smoke coverage to exact values.
- **Ping-pong loop coverage in the shared mixer** (`src/mixer.rs`). The
  `MixerVoice` ping-pong path previously had no unit tests at all. Two
  new `mixer::tests` pin it: one asserts a whole-buffer ping-pong loop
  bounces (direction reverses) and stays active over a long run, and one
  poisons the PCM past `loop_end` with a sentinel and asserts the
  reflecting cursor never reads a tail frame (confirming the same
  `loop_end`-anchored boundary the forward-loop fix introduced also
  holds for ping-pong reflection).

### Fixed

- **MOD `Bxx` + `Dxy` on the same row now combine per the ProTracker
  two-variable model** (`src/player.rs`). ProTracker keeps two independent
  jump-destination variables — a target *order* and a target *row* —
  processed channel-left-to-right on tick 0
  (`docs/audio/trackers/mod/mod-position-jump-pattern-break.md`). A `Bxx`
  left of a `Dxy` therefore lands on **row `x*10+y` of the pattern at order
  `xx`**; previously the `Dxy` handler overwrote the whole pending jump, so
  the `Bxx` order was discarded and playback broke to *next-order* row
  `x*10+y` — the "restart the song at position N, row M" idiom jumped to
  the wrong pattern. The asymmetric quirk is preserved and now pinned by
  tests: a `Bxx` RIGHT of a `Dxy` re-sets the order and clears the pending
  break row back to 0 (the `Dxy` row is lost), because a bare `Bxx` "also
  performs a pattern-break" (`mod-spec-eblong.txt` Cmd B). `E6x` rewinds
  keep their established last-channel-wins interaction with `Dxy` (a later
  `Dxy` still replaces a pattern-loop jump outright). Six new
  `player::tests` cover: B-left-of-D combine, D-left-of-B row loss,
  D/B/D triple (last row right of the B wins), lone-`Dxy` decimal decode
  (`D32` → row 32, not 50), out-of-range-`Bxx` + `Dxy` composition (order
  wraps to 0, row survives), and the backward `B00`+`D05` song-loop idiom.
- **MOD `Dxy` break row past the 64-row pattern starts at row 0, not
  row 63** (`src/player.rs`). A pattern-break argument decoding to a row
  `> 63` (`D64`..`D99`) is out of range for a 64-row pattern; ProTracker
  starts the destination pattern at row 0 in practice
  (`mod-position-jump-pattern-break.md`, argument edge cases). The old
  `.min(63)` clamp landed on the *last* row of the destination — one
  spurious row followed by an immediate pattern advance. Pinned at both
  boundary values (`0x64` → 64 and `0x99` → 99).
- **MOD `E6x` loop state now resets on EVERY `Bxx`/`Dxy` jump, including
  same-order self-jumps** (`src/player.rs`).
  `multimedia-cx-protracker.html` §E6x says the loopback point resets "for
  every Bxx or Dxx or pattern transition"; the old reset fired only when
  the order index actually changed, so a same-order self-jump (e.g. a
  `B00` restart, or `B00`+`D03` re-entering the current pattern at a
  later row) carried a stale `E60` loop-start row and a half-consumed
  loop counter across the jump — a later `E61` then anchored at a row the
  jump had skipped over. The reset now also fires when the consumed jump
  was an explicit `Bxx`/`Dxy` (an `E6x` rewind itself still never resets,
  preserving the documented "play row 0 twice" loop semantics). Pinned by
  `same_order_bxx_jump_resets_pattern_loop_state`.
- **MOD sample-header finetune now retunes every note, not only E5x notes**
  (`src/player.rs`). A sample whose header finetune nibble (byte 44, signed
  -8..+7) is non-zero must retune *every* note played with that instrument —
  the period that fixes playback frequency is looked up "in a table based on
  the finetune setting" (`Protracker-effects-MODFIL12.txt` §3.3 + §3.2). The
  normal-note trigger path only re-derived the period through the finetune
  table when an `E5x` set-finetune appeared on the same row; a plain note on
  a finetuned sample stored the cell's *finetune-0* period verbatim, so the
  instrument played a few cents/one period-unit off pitch on every note
  (e.g. a C-2 on a finetune-+1 sample sounded at period 428 instead of the
  correct 425). The trigger path now always resolves the note index through
  the channel's current finetune row, and the `EDx` note-delay fire path
  does the same (a delayed note is still a note-on and must honour the
  instrument finetune). Out-of-table cell periods (hostile rips) keep their
  raw value. Two new `player::tests` pin the plain-note retune and the
  delayed-note retune; the existing E5x test is unchanged because the shared
  re-derivation subsumes its old special-case.
- **MOD `9xx` sample-offset now retriggers a playing sample on a row with no
  note** (`src/player.rs`). `Protracker-effects-MODFIL12.txt`
  9:Set-sample-offset (lines 1226-1228) + `aes-modformat.html` (220-223):
  "If no sample is specified with the effect, but one is currently playing
  on the channel, then the sample currently playing is retriggered to offset
  specified." The `9xx` handling lived entirely inside the note-trigger
  branch, so a bare `9xx` (offset, no note) was a no-op — the playing sample
  kept streaming linearly instead of seeking. The no-note path now seeks the
  live cursor to `param * 0x100`, latches the `9xx` memory (so a later `900`
  reuses the offset), re-arms the per-trigger anti-click ramp for the
  discontinuous jump, and honours the same out-of-range "NO NOTE" quirk an
  offset-with-note does (an offset at/past the body end silences the channel
  rather than wrapping a looped cursor). Two new `player::tests` pin both the
  in-range backward seek and the out-of-range silence.
- **MOD tone-portamento target now resolves through the channel finetune
  table** (`src/player.rs`). A `3xy` / `5xy` tone-porta to a note on a
  finetuned instrument was gliding toward the note's *finetune-0* period
  (the value the pattern cell literally carries) instead of that note's
  period in the channel's current finetune row. Per
  `Protracker-effects-MODFIL12.txt` §3.3 (lines 757-762) the period that
  decides "what frequency to play a sample at" is looked up "in a table
  based on the finetune setting", so a finetuned voice must slide toward
  its own finetuned period. Example: an A-2 cell (period 254) on a
  finetune-+1 instrument must reach `PERIOD_TABLE[1][21] = 253`, one
  period unit sharper than the cell's printed 254. The normal-note
  trigger path already re-derived the period through the finetune row;
  the tone-porta target path did not, so finetuned slides clamped one
  unit short of pitch (audible as a slightly off-key landing note on
  finetuned lead voices). A new `player::tests` regression
  (`tone_porta_target_uses_channel_finetune_table`) pins the resolved
  target to the finetuned period, with a table sanity assertion so the
  fixture can't silently drift. Out-of-table cell periods (hostile rips)
  fall back to the raw value, so the change is inert for non-table
  periods.
- **Shared mixer forward-loop never reads the discarded one-shot tail**
  (`src/mixer.rs`). The generic `MixerVoice` (used by the STM and XM
  players) wrapped both the playback cursor and the linear-interpolation
  partner index at the *buffer* end (`len`) instead of at `loop_end`.
  When a forward-looping sample declares a loop region shorter than its
  PCM body (`loop_end < len` — the canonical case where the bytes past
  `loop_end` are a one-shot tail the loop must discard, per
  `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt` §2.2 + §2.8),
  the voice played through that tail before wrapping and the interpolation
  partner at the loop boundary sampled a tail frame, producing audible
  glitches on STM/XM samples. The MOD player's own mixing loop already
  wrapped at `loop_end`; this brings the shared core in line. The cursor
  now wraps on `loop_end` for a forward loop, and the interpolation
  partner folds back to `loop_start` when `i + 1 >= loop_end`. Two new
  `mixer::tests` poison the tail with a sentinel and assert no tail frame
  is ever emitted.
- **MOD `E6x` pattern-loop point now resets on a pattern transition**
  (`src/player.rs`). `multimedia-cx-protracker.html` §E6x: "The
  loopback point is reset to -1 for every Bxx or Dxx or pattern
  transition." The per-channel loop-start row and loop counter were
  persistent state that survived across order changes, so a dangling
  `E60` (or a half-consumed `E6x` counter) from one pattern could
  anchor a loop in the next pattern. `next_row` now clears the
  per-channel `loop_rows` / `loop_counts` whenever the order index
  actually changes — via a `Bxx`/`Dxy` jump that lands in a new order
  or a natural run-off into the next pattern — so a later pattern's
  `E6x` establishes its own fresh loop point (defaulting to the top of
  the pattern) instead of reusing leftover state. An `E6x` loop that
  stays inside one pattern is untouched (its order index does not
  change between the looped rows). New test
  `pattern_loop_e6_start_resets_across_pattern_transition`.

- **XM `Kxy` key-off-as-effect now matches note-97 exactly**
  (`src/xm_player.rs`). `multimedia-cx-fasttracker-2.html` documents
  `Kxy` as "Key off. Same as note number 97", but the effect only
  released the key (`key_on = false`) and never applied the note-97
  rule that silences the voice immediately when the instrument has no
  volume envelope (with an envelope the fadeout takes over instead).
  The handler now mirrors that rule, so a `Kxy` on a single-sample
  (envelope-less) instrument cuts the voice exactly like a note-97
  cell. New test `kxy_silences_envelopeless_voice_like_note_97`.

- **XM note-delay (`EDx`) trigger now mirrors the tick-0 note-on**
  (`src/xm_player.rs`). A deferred note is still a note-on, but the
  delayed-fire path unconditionally reset the vibrato / tremolo /
  autovibrato LFO phase, ignoring the waveform "don't retrigger" flag
  (bit 2, set by `E4x` / `E7x` +4 and by the instrument vibrato-type
  +4). It also failed to reset the multi-retrig (`Rxy`) and tremor
  (`Txy`) counters that a tick-0 trigger clears. The delayed fire now
  gates `vib_pos` / `trem_pos` / `auto_vib_pos` resets on the same
  bit-2 flags as `enter_row`, and zeroes the retrig / tremor counters
  and the autovibrato sweep counter. New tests
  `note_delay_resets_vibrato_phase_when_retrigger_flag_clear` and
  `note_delay_preserves_vibrato_phase_when_retrigger_flag_set` pin the
  gating across a 2-tick note delay.

- **XM fine-slide last-non-zero parameter memory** for `E1x` / `E2x`
  (fine porta up/down), `EAx` / `EBx` (fine volume slide up/down), and
  `X1x` / `X2x` (extra-fine porta up/down) in `src/xm_player.rs`. The FT2
  format description (`FastTracker-2-v2.04-xm.txt`) marks all six with
  `(*)` — "If the command byte is zero, the last nonzero byte for the
  command should be used" (line 233) — but the player previously treated
  a zero parameter as a no-op for each. Each of the six now carries its
  own independent memory slot (up and down do **not** share a pool, since
  the spec effect table lists them as separate commands), latched on the
  last non-zero amount and reused when the cell's nibble is zero. Ten new
  unit tests in `xm_player::tests` pin the reuse and the up/down slot
  independence (`e1x_zero_reuses_last_nonzero_fine_porta_up`,
  `e2x_zero_reuses_last_nonzero_fine_porta_down`,
  `e1x_and_e2x_keep_independent_memory`,
  `eax_zero_reuses_last_nonzero_fine_vol_up`,
  `ebx_zero_reuses_last_nonzero_fine_vol_down`,
  `eax_and_ebx_keep_independent_memory`,
  `x1x_zero_reuses_last_nonzero_extra_fine_porta_up`,
  `x2x_zero_reuses_last_nonzero_extra_fine_porta_down`).

- **MOD vibrato / tremolo `E4x` / `E7x` downward-saw waveform** is now a
  true falling sawtooth over the full 64-step cycle (`src/player.rs`).
  Shape 1 ("downwards saw" per `multimedia-cx-protracker.html` §4xy and
  `Protracker-2.3A-misc-info.txt` lines 387/390) previously generated a
  `|pos|`-mirrored magnitude that *rose* then jumped, rather than the
  documented monotonic descent from `+y` to `-y`. The square wave
  (shape 2, "starting from +y") and sine (shape 0) keep their prior
  numeric behaviour; random (shape 3, no documented PRNG) falls back to
  the sine table. The vibrato/tremolo offset computation is refactored
  onto a shared `lfo_waveform(shape, pos)` helper that returns the signed
  ±255 value, so the saw carries its own monotonic sign across the cycle
  instead of relying on the magnitude/`pos<0` split that cannot express a
  saw. New unit tests: `lfo_sine_matches_mirrored_table`,
  `lfo_downward_saw_descends_monotonically`,
  `lfo_square_is_plus_then_minus_full`,
  `vibrato_saw_offset_descends_over_cycle`, and
  `tremolo_square_flips_full_amplitude`.
- **`Bxx` out-of-range position jump wraps to order 0** (`src/player.rs`).
  A `Bxx` whose target order is at or past the song length previously fell
  into the same end-of-song path as a natural run-off the order list, so a
  module using a high `Bxx` as its loop-back point stopped instead of
  restarting. ProTracker wraps an out-of-range target back to order 0 and
  keeps playing. `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt`
  B:Position-Jump pins the replayer reality ("If you do Bxx where xx is
  order_num or more, then it simply jumps to order 0. And yes, I have
  tested this in ProTracker."). The natural run-off the end (and a `Dxy`
  pattern break overflowing past the last order) still raise the song-over
  `ended` flag — only an explicit out-of-range `Bxx` target wraps. New unit
  test `bxx_out_of_range_wraps_to_order_zero_not_ended` pins the wrap and
  that `ended` stays false.
- **`EC0` note-cut now silences on tick 0** (`src/player.rs`). The note-cut
  effect (`ECx`) cuts the channel volume to 0 at tick `y`, but the per-tick
  handler only fired for `tick == y && y != 0`, so `EC0` was a silent no-op
  and the freshly-triggered note sounded at full volume for the whole row —
  the exact opposite of the documented behaviour. `Protracker-effects-
  MODFIL12.txt` EC:Cut-sample is explicit: "if yyyy is 0, nothing will be
  heard." `EC0` now zeroes the channel volume at row-start (tick 0), right
  after the note-on volume load, so the row is silent. A new unit test
  (`note_cut_ec0_silences_on_tick0`) pins the tick-0 cut and that the cut
  persists across the remaining ticks of the row; the existing
  `note_cut_ec_zeros_volume_at_tick` continues to cover the `y != 0`
  mid-row cut.

### Added

- **`F00` halts playback** (`src/player.rs`). A `Set speed` command with
  parameter `0x00` now stops the song instead of being silently ignored.
  `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt` F:Set-speed
  is explicit ("A value of xxxxyyyy=0 should technically cause playback
  to stop … ++ F00 stops the playback on ProTracker too. ++"). `F00`
  raises the existing song-over `ended` flag, so both `render` and
  `render_per_channel` terminate at the end of the current tick batch —
  the same path taken when the order list runs off its end. The row
  carrying `F00` is still entered (its notes / tick-0 effects apply) and
  `speed` / `bpm` are left untouched, so `F00` never collides with a
  live speed/BPM dual-set on the same row. Two new unit tests in
  `player.rs` pin the halt and the speed-vs-BPM independence
  (`f00_halts_playback`, `fxx_speed_and_bpm_both_apply_across_channels`).

- **Complete offset-1080 format-tag channel map** (`src/header.rs`,
  `src/container.rs`). The channel-count classifier previously handled
  only `M.K.` / `M!K!` / `FLT4` / `FLT8` / `OCTA` / `CD81` / `4CHN` /
  `6CHN` / `8CHN` and the two-digit `xxCH` form. It now resolves every tag
  documented in `docs/audio/trackers/mod/multimedia-cx-protracker.html`
  (corroborated by `archiveteam-amiga-module.html`): `M&K!` (4-channel
  one-off variant), `OKTA` (8-channel Oktalyzer), the single-digit `dCHN`
  forms `2CHN` plus the TakeTracker `5CHN` / `7CHN` / `9CHN`, the
  TakeTracker `xxCN` spelling of `xxCH` (10..32), and `TDZ1` / `TDZ2` /
  `TDZ3` (TakeTracker 1/2/3-channel). Out-of-range tags (`0CHN`, `99CH`,
  `TDZ4`) are rejected. The container probe now delegates to a new public
  `header::is_known_signature` classifier instead of a hardcoded tag list,
  so probe acceptance and parse acceptance can no longer drift apart — the
  prior probe list claimed `M&K!` / `OKTA` / `16CN` / `32CN`, none of
  which the parser could decode (a positive-probe-then-parse-error
  mismatch), and omitted `2CHN` / `5CHN` / `7CHN` / `9CHN` / `TDZx` /
  most `xxCH`. Eight new unit tests pin the catalogue and the
  probe-vs-parse lockstep.
- **Ultimate SoundTracker (15-sample) tick-rate from the +471 song-speed
  byte** (`src/player.rs`). Previously a documented follow-up: UST modules
  played at the standard MOD default tempo while the +471 byte was merely
  surfaced on `ModHeader::restart`. UST has no `Fxx` tempo command — the
  whole-song tick rate comes solely from that byte via the Amiga Timer-IRQ
  formula `freq = 716 kHz / ((240-bpm)*122)` per
  `docs/audio/trackers/mod/Ultimate-Soundtracker-mod.txt` §"Song speed in
  beats per minute". Added `UST_TIMER_BASE_HZ` / `UST_TIMER_DIVISOR` /
  `UST_TIMER_BPM_BASE` / `UST_DEFAULT_BPM_BYTE` constants and a
  `PlayerState::ust_tick_hz_from_byte` helper; `PlayerState::new` now
  pre-computes the per-song tick rate for UST-variant headers into a new
  `ust_tick_hz` field, and `samples_per_tick` uses `sample_rate / tick_hz`
  for UST instead of the standard `sample_rate * 2.5 / BPM`. At the
  documented UST default `0x78 = 120` BPM the IRQ is ~48.9 Hz, yielding 901
  samples per tick at 44.1 kHz — distinct from the standard MOD's 882. The
  716 kHz base is read as `716 * 1000` (the doc's closest match to its
  nominal "120 BPM = 48 Hz" point); an out-of-`1..=239`-range byte falls
  back to the `0x78` default. The standard 31-sample path is gated on
  `is_ust()` and is unchanged. Six unit tests cover the formula at default
  / non-default BPM, out-of-range clamping, the UST samples-per-tick
  derivation, and that standard MODs keep the 882 value.
- **EFx invert-loop ("funkrepeat") effect** (`src/player.rs`). Previously
  the only unimplemented MOD effect. Added the 16-entry `FUNK_TABLE`
  per-tick counter-increment table (`0,5,6,7,8,10,11,13,16,19,22,26,32,
  43,64,128` from `multimedia-cx-protracker.html` §EFx), per-channel
  `funk_speed` / `funk_counter` / `funk_pos` state, and `funkrepeat_step`
  which runs on every tick: it accumulates the counter, and on reaching
  128 inverts a single loop byte (`pcm[loop_start + funk_pos] ^= 0xFF`),
  advances the position mod loop length, and resets the counter. `EF0`
  resets the channel's counter and position (speed → 0); a fresh sample
  on the channel resets the position to 0. Loopless samples (loop length
  ≤ 2) are left untouched. Five unit tests cover the table, EFx tick-0
  set/reset, the invert cadence at two speeds, position wrap, and the
  off state. This completes the full 16-base + 16-Exy effect matrix.
- **15-sample Ultimate SoundTracker (UST) layout** (`src/header.rs`,
  `src/player.rs`). Added `header::parse_ust_header` for the original
  Karsten-Obarski layout — 15 sample slots (vs 31), no `M.K.`
  signature, a 600-byte fixed header, song length @+470, BPM byte
  @+471, order table @+472, and pattern data @+600. The new
  `ModVariant` field on `ModHeader` makes `pattern_data_offset` /
  `sample_data_offset` layout-aware, so the existing pattern parse,
  sample extraction, and `PlayerState` run unchanged. UST field
  conventions are normalised on parse: the loop start is read in
  *bytes* (not words, unlike PT/NT/ST-2.5), there is no finetune
  nibble (fixed to 0), and `restart` carries the +471 song-speed BPM
  byte. The two UST-only effects are translated in-place during
  `player::parse_patterns` via `Note::translate_ust_effect`: `1xy`
  arpeggio → PT `0xy`; pitchbend `20y` (up) → PT slide-up `1·0y`,
  `2x0` (down) → PT slide-down `2·0x`, `200` → no-op. Cited in
  `docs/audio/trackers/mod/Ultimate-Soundtracker-mod.txt` (layout
  table, sample-header notes, and "Conversion of UST effects to PT").
  Twenty new unit tests cover the header layout, sample-field
  normalisation, every effect-translation branch, and an end-to-end
  parse-and-render smoke test.
- **Startrekker `FLT8` paired-pattern layout** (`src/header.rs`,
  `src/player.rs`). `FLT8` modules keep the normal 4-channel
  0x400-byte stored-pattern layout and pair two consecutive stored
  patterns into one logical 8-channel pattern — stored `2k` carries
  channels 1-4 and stored `2k+1` carries channels 5-8 for every row,
  while the on-disk order table references the even stored-pattern
  indices. Per `docs/audio/trackers/mod/Startrekker-mod.txt` (the
  format author's own description: "the patterns are PAIRED … in a 8
  track FLT8 module, patterns 00 and 01 is 'really' pattern 00", and
  the format summary's "Divide all patterns in the orderlist by 2").
  `parse_header` now halves the `FLT8` order entries so `order` /
  `n_patterns` are in logical-pattern terms (which also fixes the
  sample-body offset — the previous flat read over-counted the
  pattern region whenever the order table held the doubled indices),
  exposes the new `ModHeader::is_flt8()` predicate, and
  `player::parse_patterns` resolves the paired layout into logical
  64-row × 8-channel patterns. `8CHN` / `OCTA` / `CD81` keep the flat
  interleaved read. Four tests pin the surface: order-halving +
  byte-count identity (`flt8_order_entries_are_halved_to_logical_patterns`),
  the 8CHN non-pairing control
  (`non_flt8_eight_channel_signature_is_not_paired`), the paired
  cell remap incl. the row/channel math inside the second stored
  pattern (`flt8_pairs_stored_patterns_into_one_logical_pattern`),
  and a playback smoke asserting voices fire on both halves of the
  pair (`flt8_playback_triggers_both_pattern_halves`).

- **STM `E4x` / `E7x` vibrato + tremolo waveform control**
  (`src/stm_player.rs`). The Scream Tracker v1 player now honours the
  ProTracker "set vibrato waveform" / "set tremolo waveform"
  sub-commands per `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt`
  E4/E7 — STM declares its effect column as "in ProTracker format" per
  `docs/audio/trackers/stm/ScreamTracker-v1.0-stm.txt`, so the PT
  semantics carry across verbatim. Two new sticky per-channel
  selectors (`vib_waveform` / `trem_waveform`) are latched by the
  tick-0 Exy dispatcher; the 4xy/6xy vibrato and 7xy tremolo LFO
  lookups now route through the shared
  `crate::xm_player::waveform_lfo` helper (made `pub(crate)`; the
  STM-local 64-entry sine table is removed since shape 0 of the
  shared catalogue is the identical table) — 0 sine (default),
  1 ramp down, 2 square, 3 random (deterministic sine fallback, no
  PRNG documented). Bit 2 (+4) is the "No Retrigger" flag: per the
  E4 doc table ("A 'retriggered' waveform will be reset to the start
  of a cycle at the beginning of each new note. If a wave is
  selected 'without retrigger', the previous waveform will be
  continued"), the LFO phase reset is now gated on that bit at all
  three realignment sites — row-entry note-on, EDx delayed trigger,
  and the E9x per-tick retrigger (whose previous unconditional reset
  was justified by the waveform flags not being honoured yet). Four
  unit tests in `stm_player::tests` pin the surface:
  `e4x_square_vibrato_shifts_pitch_at_phase_zero` (square at LFO
  phase 0 sits at its +127 peak and deviates the pitch on the
  row's first tick, while the default sine is zero-deviation),
  `e4x_no_retrigger_bit_preserves_vibrato_phase_across_notes`
  (E44 keeps `vib_pos = 20` across a fresh note-on and the
  continued phase audibly deviates tick-0 pitch; E40 resets to 0),
  `e7x_square_tremolo_lifts_volume_at_phase_zero` (square tremolo
  lifts a 32/64 baseline to ~1.0 at phase 0; sine leaves it at
  0.5), and `e9x_retrig_respects_no_retrigger_waveform_bit` (the
  E9 cursor rewind still happens but the +4 bit keeps both LFO
  phases). README STM effect table picks up the row.

- **Typed MOD pattern-row predicates on `player::Note`**
  (`src/player.rs`). Four purely additive `#[inline]` methods fold
  the field-vs-zero idioms scattered across the playback engine
  into one canonical surface, mirroring the
  `header::Sample::is_looped` / `loop_region` pair and the XM
  sample-header accessors already shipping in the crate:
  - `Note::has_period()` — true when the 12-bit period field is
    non-zero, i.e. the row carries a new note to trigger. The
    "no new note" semantics come straight from
    `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt` §3.4
    where each of effects 1 (Slide up), 2 (Slide down) and 3 (Slide
    to note) closes with "at the beginning of the next line, if
    there is not a new note to be played the period is again
    decremented…" — a zero period field is the canonical
    placeholder that lets the prior channel state continue.
  - `Note::has_sample()` — true when the 8-bit sample number is
    non-zero. Per the same spec §2.7 "If sample number is
    specified on a channel (sample #0), then the last sample used
    on that channel will be remembered if new notes come along."
    Counts 1..=31 are valid sample indices into the header's
    sample table.
  - `Note::has_effect()` — true when either the command nibble or
    the parameter byte is non-zero. The joint test is needed
    because command 0 with a non-zero param is the `0xy` arpeggio
    effect (not "no effect") and command 0 with a zero param is
    the canonical "no effect" placeholder — single-field tests
    would mis-classify both edges.
  - `Note::is_empty()` — true iff every field is zero. Models the
    `0000 0000-0000` idle row from the `Protracker-mod.txt` §"Pattern
    data" sample table; pattern walkers can fast-skip per-channel
    branches when the row contributes nothing.
  Internal call sites in `player.rs` (the row-dispatch path around
  the tone-portamento, note-delay and normal-trigger branches) now
  consume these accessors instead of open-coding
  `note.period != 0` / `note.sample != 0` against the struct
  fields directly, so the typed surface is exercised by the
  existing playback test suite rather than only the new unit
  tests. Five unit tests in `player::tests` pin the surface:
  `note_has_period_keys_on_period_field`,
  `note_has_sample_keys_on_sample_field`,
  `note_has_effect_keys_on_both_command_and_param`,
  `note_is_empty_requires_every_field_zero`, and
  `note_predicates_agree_on_decoded_pattern_row` (which feeds a
  synthetic 4-byte cell through `Note::decode` and checks the
  predicates agree with direct field inspection).

- **Typed XM sample-header pitch-transpose accessors** (`src/xm.rs`).
  Two purely additive methods on `XmSampleHeader` fold the FT2
  pitch-field conventions into floating-point surfaces, mirroring
  the byte-vs-frame split already shipping for the loop accessors:
  - `XmSampleHeader::finetune_semitones()` converts the signed-byte
    `finetune` field at +13 of the sample header
    (`docs/audio/trackers/xm/FastTracker-2-v2.04-xm.txt` +13 —
    "Finetune (signed byte)") to a fractional-semitone offset by
    dividing by 128. The divisor comes straight from the Linear
    period formula on +96 of the same doc
    (`Period = 10*12*16*4 - Note*16*4 - FineTune/2`), where 64
    period units = 1 semitone and 2 finetune units = 1 period
    unit, so 128 finetune units = 1 semitone. Documents the
    discrepancy between the spec's UI-range wording ("signed byte
    -16..+15", echoed verbatim by the multimedia-cx aggregator on
    +213) and the on-disk -128..+127 byte range — the period
    formula is the load-bearing definition.
  - `XmSampleHeader::transpose_semitones()` sums the integer-
    semitone `relative_note` field (+16 of the sample header) with
    the fractional `finetune_semitones()` result, returning the
    total pitch offset relative to the cell's note as a single
    `f32`. The xm_player engine keeps the two fields separate
    because `note_to_period` consumes them at different sub-unit
    scales (16 sub-units per semitone for the note term, 2
    sub-units per period for the finetune term); this accessor
    is the canonical metadata surface for tuning UIs and
    transcription tools.
  Five unit tests in `xm::tests` pin the surface:
  `xm_sample_finetune_semitones_is_zero_at_neutral` (finetune 0
  → 0.0 semitones),
  `xm_sample_finetune_semitones_scales_at_one_over_128`
  (finetune 64 → 0.5 semitones, finetune -128 → -1.0 semitone),
  `xm_sample_finetune_semitones_symmetric_around_zero`,
  `xm_sample_transpose_semitones_sums_relative_note_and_finetune`
  (relative_note=12 + finetune=64 → 12.5 semitones), and
  `xm_sample_transpose_semitones_pure_relative_note` (zero
  finetune passes through unchanged).

- **Typed XM sample-header accessors** (`src/xm.rs`). Three purely
  additive methods on `XmSampleHeader` fold the byte-vs-frame and
  loop-mode bookkeeping into one canonical surface, mirroring the
  `header::Sample::is_looped` / `loop_region` pair already shipping
  for the MOD parser:
  - `XmSampleHeader::is_looped()` returns `true` for `Forward` and
    `PingPong` loop modes, `false` for `None` — keyed on the type
    byte's bits 0-1 per the FT2 sample-header field table at
    `docs/audio/trackers/xm/FastTracker-2-v2.04-xm.txt` +14
    ("Bit 0-1: 0 = No loop, 1 = Forward loop, 2 = Ping-pong loop").
    Unlike MOD's `repeat_length == 2` sentinel, FT2 keys loop
    presence on the type byte alone, so a length-zero loop is still
    classified as looped here (the mixer's `SampleSource::loop_end`
    impl owns the PCM-aware clamp).
  - `XmSampleHeader::loop_region_frames()` returns
    `Some((start_frames, length_frames))` when looped, `None`
    otherwise. The on-disk `loop_start` / `loop_length` fields are
    **byte** offsets per the +4 / +8 entries of the same field
    table; this accessor divides by 2 when `is_16_bit` is set so
    callers reading the header land in the same frame-index space
    as the `SampleSource` cursor. No clamp against the extracted
    PCM body — that's still the trait impl's job, because the
    extracted body length can be shorter than the declared
    `length` on truncated rips.
  - `XmSampleHeader::length_frames()` returns the frame count
    (`length` divided by 2 for 16-bit samples), folding the same
    width conversion into a single canonical surface so callers
    reasoning in frame indices don't repeat the conditional.
  Seven unit tests in `xm::tests` pin the surface:
  `xm_sample_is_looped_tracks_loop_mode_enum` (None / Forward /
  PingPong classification), `xm_sample_loop_region_none_when_not_looped`
  (typed view returns None even when raw byte fields carry leftover
  values — the type byte is authoritative),
  `xm_sample_loop_region_passes_through_8bit_bytes_as_frames`,
  `xm_sample_loop_region_halves_16bit_bytes_into_frames`,
  `xm_sample_loop_region_returns_header_pair_unclamped` (raw values
  pass through even when start + length exceed declared length),
  `xm_sample_length_frames_handles_both_widths`, and
  `xm_sample_pingpong_is_classified_as_looped`.

- **STM `E3x` glissando control** (`src/stm_player.rs`). The Scream
  Tracker v1 player now honours the ProTracker `E3x` "set glissando
  on/off" sub-command per
  `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt` E3 ("If
  glissando is on, then the 'Slide to note' will slide a half note
  at a time. Otherwise, it will perform the default smooth slide.")
  — STM declares its effect column as "in ProTracker format" per
  `docs/audio/trackers/stm/ScreamTracker-v1.0-stm.txt`, so the PT
  semantics carry across verbatim. A new `glissando: bool` flag on
  `StmChannel` is set by `E3y` (y != 0 → on, y == 0 → off) and is
  sticky across rows until a subsequent `E3y` overwrites it. The
  tone-porta tick handlers for `3xy` and `5xy` now go through a
  shared `tone_porta_step` helper that, when the flag is on,
  quantises `cur_semis` to the nearest whole semitone via
  `.round()` after every linear-slide increment. Six tests pin
  the surface in `stm_player::tests`: `e3x_set_glissando_latches_flag_on`,
  `e30_clears_glissando_flag`,
  `glissando_snaps_tone_porta_to_nearest_semitone` (`tone_porta_step`
  walking 48.0 → 50.0 at speed 4 = 0.25 semis/tick produces only
  integer-semitone values when glissando is on),
  `no_glissando_lets_tone_porta_walk_fractional_semitones` (the
  same walk produces fractional values when off),
  `glissando_works_with_5xy_tone_porta_plus_volume_slide` (the
  combined-effect path snaps too while the volume-slide piece
  still increments), and `glissando_persists_across_rows_until_cleared`
  (an `E31` flag survives an empty intermediate row and is cleared
  by a later `E30`). README STM effect table picks up the row.
- **`header::Sample::is_looped` + `loop_region` typed accessors**
  (`src/header.rs`). Two purely-additive methods on the public
  `Sample` struct that fold the "repeat_length of `0` or `2` means
  no loop" sentinel rule into one place: `is_looped()` returns
  `true` iff `repeat_length > 2`, and `loop_region()` returns
  `Some((repeat_start, repeat_length))` when the sample loops or
  `None` when it does not. Per
  `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt`
  lines 357-365 ("A sample is only looped if this value is greater
  than 2 bytes"), so callers (metadata reporters, tracker UIs,
  diagnostics) that previously had to spell `s.repeat_length > 2`
  inline at every check site now have one canonical accessor.
  The accessors deliberately return the header-side raw values
  without PCM-bounded clamping — `samples::extract_samples` still
  owns the PCM-aware clamp when it builds the mixer-facing
  `SampleBody`, because the extracted body length can be shorter
  than the declared `length` on truncated rips and the two views
  are documented as serving different consumers. Four unit tests
  in `header::tests` pin the surface:
  `sample_is_looped_rejects_repeat_length_zero_and_two` (both
  no-loop sentinels return `false`),
  `sample_is_looped_accepts_repeat_length_above_two` (length 3 +
  4 + 256 all loop),
  `sample_loop_region_none_when_not_looped` (`Option` shape
  matches `is_looped`, and a non-zero `repeat_start` with the
  no-loop length sentinel still returns `None` because PT
  consults the length, not the start), and
  `sample_loop_region_returns_header_pair_unclamped` (the raw
  `(start, length)` pair passes through even when the values
  exceed the declared `length`, which is the contract that lets
  the PCM-aware path do its own clamp).

- **XM `Rxy` multi-retrig per-nibble memory** (`src/xm_player.rs`).
  The two nibbles of `Rxy` carry **independent** memories per the FT2
  wiki snapshot at
  `docs/audio/trackers/xm/multimedia-cx-fasttracker-2.html` §2.1.22:
  `y = 0` reuses the last nonzero retrig speed seen on the channel,
  and `x = 0` reuses the last nonzero volume modifier seen on the
  channel — the wiki explicitly flags the FT2 manual's "None"
  wording for `x = 0` as wrongly documented (the actual behaviour is
  "reuse last nonzero modifier", NOT "leave volume unchanged"). Two
  new per-channel state fields, `multi_retrig_x_mem` and
  `multi_retrig_y_mem`, are latched at row entry on a nonzero nibble
  (a zero nibble does NOT clobber its memory). The per-tick resolver
  in `advance_tick` now consults the per-nibble memories instead of
  the combined-byte fallback: `rx = row_x != 0 ? row_x : x_mem` and
  `ry = row_y != 0 ? row_y : y_mem`. When a memory slot has never
  been seeded, the `x` fallback walks through the existing modifier
  table entry 0 ("leave volume unchanged") and the `y` fallback
  short-circuits the retrig fire entirely (the `ry > 0` gate). The
  combined-byte `multi_retrig_mem` field is preserved for legacy
  callers. Five unit tests in `xm_player::tests` pin the surface:
  `rxy_speed_nibble_zero_reuses_last_nonzero_speed` (R01 on row 0
  seeds y_mem = 1, R00 on row 1 must reuse it and retrig every
  tick), `rxy_volume_nibble_zero_reuses_last_nonzero_modifier` (R51
  on row 0 seeds x_mem = 5 with modifier −16, R01 on row 1 must
  reuse the −16 modifier and drop the volume further),
  `rxy_x_zero_without_memory_is_inert_on_volume` (R03 with no prior
  nonzero x leaves volume at 64),
  `rxy_y_zero_without_memory_does_not_retrigger` (R50 with no prior
  nonzero y never retriggers), and
  `rxy_x_and_y_have_independent_memories` (a row with `(x=0, y=3)`
  updates only y_mem, leaving x_mem at the previous row's value).
  Spec source: `docs/audio/trackers/xm/multimedia-cx-fasttracker-2.html`
  §2.1.22 ("If y is 0, use the last nonzero retrig speed value …" +
  "Values for x: 0 — Use the last nonzero volume modifier …
  Wrongly documented as: None").

- **STM `E9x` retrigger-note effect** (`src/stm_player.rs`). On each row
  entry the `E9y` cell latches `y` as the per-channel retrigger period;
  the per-tick handler in `advance_tick` then rewinds the active voice's
  sample cursor to `0.0` (and resets the vibrato + tremolo LFO phases)
  whenever the current tick is a non-zero multiple of `retrig_ticks`.
  Tick 0 is the row's initial note-on so the modulo schedule starts from
  tick 1; `E90` (explicit zero period) is documented as the inert /
  no-op selection and leaves the cursor alone. The schedule is gated on
  `voice.active`, so a silenced channel isn't resurrected by a residual
  retrig schedule. The period register is row-scoped: row entry zeroes
  `retrig_ticks` before the tick-0 effect handler captures a fresh `E9y`
  value, so a row without `E9` cannot inherit the previous row's period.
  Spec source: `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt`
  E9 ("re-trigger a specified sample at a particular note after yyyy
  ticks during the line … This effect is used mostly with samples of
  hi-hats") — STM declares its effect column as "in ProTracker format"
  per `docs/audio/trackers/stm/ScreamTracker-v1.0-stm.txt`, so the PT
  semantics carry across verbatim. Five tests pin the surface:
  `e9x_retrigger_resets_sample_cursor_every_y_ticks` (E91 rewinds on
  ticks 1 and 2), `e90_does_not_retrigger` (E90 captures period = 0 and
  performs no rewind), `e9x_only_fires_on_tick_y_multiples` (E93 leaves
  ticks 1, 2, 4 alone and rewinds tick 3),
  `e9x_does_not_retrigger_on_inactive_voice` (silenced channel is not
  resurrected), and `e9x_period_does_not_leak_into_next_row` (a fresh
  row without E9 clears `retrig_ticks` so no spurious rewind fires).

- **STM `9xx` set-sample-offset effect** (`src/stm_player.rs`). On a
  note-trigger row, `9xx` places the channel's playback cursor at
  `xx * 0x100` bytes into the sample body. A non-zero `xx` is latched
  into a per-channel `mem_sample_offset` register so a subsequent
  `900` row reuses the same offset (per the canonical PT reading in
  `Protracker-effects-MODFIL12.txt` 9:Set-sample-offset: "9xx has its
  own memory. 900 plays the sample at 9xx_memory*0x100"). If the
  resulting offset lands at or past the end of the sample, the
  channel is silenced rather than letting the mixer wrap the cursor
  (the spec's "if the effect is out of range … NO NOTE WILL BE
  PLAYED!" quirk). The note's pitch metadata still latches so a
  follow-up tone-porta / arpeggio row anchors to the intended
  semitone. STM declares its effect column as "in ProTracker format"
  per `docs/audio/trackers/stm/ScreamTracker-v1.0-stm.txt`, so the PT
  semantics carry across verbatim. Five tests pin the surface:
  `nine_xx_starts_sample_at_param_times_0x100` (basic in-range
  landing), `nine_xx_param_zero_reuses_memory` (900 reuses latched
  `xx` and does not overwrite memory with zero),
  `nine_xx_out_of_range_plays_no_note` (offset past sample end
  silences but still latches pitch), `nine_xx_at_exact_end_plays_no_note`
  (boundary == sample_len also silences), and
  `nine_xx_just_inside_end_plays` (offset < sample_len still
  triggers, cursor lands exactly on the requested frame).

- **STM `E6x` pattern loop + `EEx` pattern delay**
  (`src/stm_player.rs`). E6x is per-channel: `y=0` records the
  current row as the channel's loop-start; a later `y>0` seeds an
  iteration counter and schedules a rewind back to the recorded
  start row inside the same pattern, decrementing on each visit
  until exhausted. EEx is song-level: it stalls `next_row` for `y`
  additional row-equivalents while suppressing `enter_row` on the
  repeated tick-0 (so held notes don't retrigger, tick-0 effects
  don't re-fire, and fine-volume slides don't compound). Per-tick
  effects (vibrato, volume slides, arpeggio, tone porta) keep
  animating across the delay. Six tests pin the surface:
  `e6x_pattern_loop_rewinds_to_recorded_start_row`,
  `e60_without_followup_does_not_loop`,
  `e6x_loop_state_is_per_channel`,
  `eex_pattern_delay_repeats_row_without_retriggering`,
  `eex_zero_param_is_inert`, `eex_and_e6x_compose_predictably`
  (the last covers the EE-inside-E6 composition). Spec sources:
  `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt`
  E6 ("If yyyy=0 … specifies the loop's start point") + EE
  ("forces a small delay … all notes and effects continue during
  this delay") — STM declares its effect column as "in ProTracker
  format" per `docs/audio/trackers/stm/ScreamTracker-v1.0-stm.txt`,
  so the PT semantics carry across verbatim.

### Changed

- **Clean-room: paraphrase remaining third-party-renderer narrative
  prose** across `src/player.rs`, `tests/cyber_diag.rs`,
  `tests/halluc_diag.rs`, `tests/halluc_url_regression.rs`,
  `tests/realworld_harness.rs`, `tests/rhmst_diag.rs`,
  `tests/rhmst_url_regression.rs`, `README.md`, `CHANGELOG.md`,
  `Cargo.toml`, `fuzz/Cargo.toml`, and `INVESTIGATION_SCRAMBLED.md`,
  plus rename `tests/libmodplug_compare.rs` →
  `tests/tracker_reference_compare.rs` with all comparator test
  function names + log-tag prefixes paraphrased to neutral
  "trace reference impl" / "reference" / `[ref_compare]` /
  `[ref_calibration]` / `[row_align]` wording. The headline
  mix-bus-headroom calibration comment block in
  `PlayerState::sample_all_channels` is rewritten to frame the
  black-box behaviour oracle in implementation-agnostic terms while
  preserving every numeric calibration value (`n_ch / 2 + 1`
  divisor; 8500 / 32767 = 0.2594 reference peak; 1.506× → 1.0× peak
  ratio; ~38 % residual RMS divergence). The on-disk binary
  filenames (`*.dylib`, `*.so`) and the legacy `LIBMODPLUG_PATH` /
  `LIBMODPLUG_DUMP_WAV` env var names are retained as mechanical
  filesystem / shell-environment identifiers, with explicit inline
  notes that they are the on-disk identity of the published-ABI
  black-box binary and are not citations to source code. A new
  `OXIDEAV_TRACKER_REF_PATH` env-var path probe is added with
  higher priority than the legacy `LIBMODPLUG_PATH` so future CI
  setups can use the neutral name. No behaviour change: the prose
  scrub leaves the player engine, the comparator harness's
  `dlopen` flow, and every assert intact (133 lib unit tests +
  every non-`--ignored` integration test continue to pass).

- **XM codec id is now a full playback decoder** — `CODEC_ID_XM_STR`
  = `"xm"` no longer returns `unsupported` on `send_packet`. The new
  `XmDecoder` consumes the whole-file packet from the `xm` container,
  parses the header / patterns / instruments / delta-encoded sample
  bodies, builds an `XmPlayerState` over the shared `MixerVoice` core
  + `XmPitch` pitch model (both Amiga and Linear frequency tables
  supported), and emits interleaved S16 stereo `AudioFrame`s at
  `OUTPUT_SAMPLE_RATE` until the song ends — mirroring the `ModDecoder`
  and `StmDecoder` shape so a generic player can swap between `"mod"`,
  `"stm"`, and `"xm"` without reshaping its audio pipeline. The
  `is_xm` light validation still rejects non-XM payloads with
  `InvalidData` rather than panicking `parse_header` on arbitrary
  bytes; `reset()` drops the player so a subsequent `send_packet`
  restarts the song from the top. Four new unit tests in
  `decoder::tests` pin the contract: non-silent PCM out of the new
  `build_ping_xm` fixture, `InvalidData` on a zero blob, `Other` on a
  duplicate `send_packet` without `reset()`, and reset-then-resend
  acceptance. The `xm_smoke` integration test that previously
  asserted `Err(Unsupported)` is rewritten to drain audio frames and
  assert the interleaved S16 stereo plane width. Effect coverage is
  unchanged — every FT2 standard effect listed in the
  `docs/audio/trackers/xm/FT2-effects-list.txt` table plus the eleven
  volume-column kinds plus the instrument auto-vibrato waveform-shape
  + don't-retrigger flag was already implemented in `XmPlayerState`;
  this change simply removes the stub gate that was hiding the engine
  from registry consumers.

- **STM codec id is now a full playback decoder** — `CODEC_ID_STM_STR`
  = `"stm"` no longer returns `unsupported` on `send_packet`. The new
  `StmDecoder` consumes the whole-file packet from the `stm` container,
  parses the header / patterns / sample bodies, builds an
  `StmPlayerState` over the shared `MixerVoice` core + `StmC3Pitch`
  pitch model, and emits interleaved S16 stereo `AudioFrame`s at
  `OUTPUT_SAMPLE_RATE` until the song ends — mirroring the `ModDecoder`
  shape so a generic player can swap between `"mod"` and `"stm"` without
  reshaping its audio pipeline. The `is_stm` light validation still
  rejects non-STM payloads with `InvalidData` rather than panicking
  `parse_header` on arbitrary bytes; `reset()` drops the player so a
  subsequent `send_packet` restarts the song from the top. Three new
  unit tests in `decoder::tests` pin the contract: non-silent PCM out
  of the `build_ping_stm` fixture, `InvalidData` on a zero blob, and
  reset-then-resend acceptance. The `stm_smoke` integration test that
  previously asserted `Err(Unsupported)` is rewritten to drain audio
  frames and assert the interleaved S16 stereo plane width. Effect
  coverage is unchanged — every effect Scream Tracker v1 lists as "in
  ProTracker format" (`0xy` arpeggio, `1xy`/`2xy` portamento, `3xy`/
  `5xy` tone porta, `4xy`/`6xy` vibrato, `7xy` tremolo, `Axy` volume
  slide, `Bxy` position jump, `Cxx` set volume, `Dxy` pattern break,
  `Fxx` speed/tempo split, and the `E1x`/`E2x`/`EAx`/`EBx`/`ECx`/`EDx`
  Exy subcommands) was already implemented in `StmPlayerState`; this
  change simply removes the stub gate that was hiding the engine from
  registry consumers.

## [0.0.9](https://github.com/OxideAV/oxideav-mod/compare/v0.0.8...v0.0.9) - 2026-05-30

### Other

- honour instrument auto-vibrato waveform shape + don't-retrigger flag

### Fixed

- XM **instrument auto-vibrato waveform** — the per-instrument
  auto-vibrato LFO now honours the `vibrato_type` byte's
  waveform-shape selector (low two bits) and the +4 "don't retrigger"
  flag (bit 2). Previously the LFO was hardcoded to a sine shape
  regardless of the type byte, and a new note always reset
  `auto_vib_pos` to 0. The autovibrato block now routes through the
  same `waveform_lfo` helper used by E4x / E7x — `0 = Sine`,
  `1 = Ramp down`, `2 = Square` (3 falls back to the deterministic
  sine, per the in-tree note's "FT2 documents only three
  waveforms" finding). When `vibrato_type & 0x04` is set, the LFO
  phase carries across note triggers; the sweep counter
  (`auto_vib_sweep_cnt`) still resets on every trigger because
  the sweep is a separate ramp-in envelope, not a phase register.
  Source for the numeric mapping + the +4 flag semantics + the
  retrigger gating: the new in-tree clean-room note
  `docs/audio/trackers/xm/xm-instrument-autovibrato.md` (which
  cites the `FastTracker-2.08-manual.doc` §3.15.4 / §4.2.1 / §4.2.6
  passages and the `FastTracker-2-v2.04-xm.txt` field table at
  +235..+238). Four unit tests in `xm_player::tests` pin the
  contract: trigger resets `auto_vib_pos` to 0 when bit 2 is
  clear, trigger preserves accumulated phase when bit 2 is set,
  shape 2 (square) at phase 0 lowers `voice.freq` relative to
  shape 0 (sine) at phase 0 (square is +127, sine is 0 → period
  is pushed up → freq down), and `depth == 0 || rate == 0` keeps
  the autovib block dormant.

## [0.0.8](https://github.com/OxideAV/oxideav-mod/compare/v0.0.7...v0.0.8) - 2026-05-29

### Other

- scrub decorative third-party-implementation attributions
- cargo-fuzz harness for MOD / STM / XM parsers; fix xm slice-index panic
- MOD 9xx out-of-range plays no note (PT replayer quirk)
- STM 7xy tremolo — sine LFO on output volume (PT contract)
- implement 0xy arpeggio in the .stm playback engine
- honour E4x/E7x vibrato + tremolo waveform shapes
- implement E3x glissando + Lxy set-envelope-position
- 8xx + E8x: per-channel pan (FastTracker extensions)

### Changed

- **Clean-room: scrub decorative external-implementation attributions**
  in `src/lib.rs` + `src/player.rs` doc-comments. The MOD player's
  default pan separation, ramp length, always-on RC stage cutoff, and
  LED-filter cutoff were previously rationalised by parenthetical
  mentions of named third-party tracker renderers. Rephrased in-place
  to "modern PT rendering convention" / "black-box reference render"
  so the empirical observations are preserved without naming
  third-party implementations. The trace-reference-impl calibration
  block in `sample_all_channels` is preserved as written — it is
  explicitly framed as a black-box behaviour oracle measured through a
  runtime-`dlopen`'d published C ABI (the
  `tests/tracker_reference_compare.rs` harness), which the workspace
  clean-room policy allows. Citations to the in-tree wiki snapshot
  under `docs/audio/trackers/mod/` are likewise retained — that is
  staged documentation per the IMPLEMENTOR allow-list. Cleared the
  stale "we tolerate it as a no-op for now" comment on vol-col
  `$d0-$ef` / `$e0-$ef` panning slides in `xm_player.rs::enter_row`
  — the per-tick step is in fact wired through `apply_tickn_effect`'s
  `vol_col` arm.

### Added

- XM volume-column **panning-slide unit tests** in `xm_player::tests`
  pinning the per-tick `$d0-$df` (slide left) and `$e0-$ef` (slide
  right) semantics under `apply_tickn_effect`: nibble-magnitude step,
  `0`/`255` clamps, and per-tick repeat. Cited from
  `docs/audio/trackers/xm/FastTracker-2-v2.04-xm.txt` §"Effects in
  volume column" lines 257-258 + the prelude "All effects in the
  volume column should work as the standard effects".
- **`cargo-fuzz` harness** under `fuzz/` driving the three parser
  pipelines (MOD / STM / XM) against arbitrary attacker-controlled
  bytes. Three targets: `mod_decode` runs `header::parse_header` →
  `player::parse_patterns` → `samples::extract_samples` →
  `player::PlayerState::new` → 2048-frame `render`; `stm_decode`
  runs the equivalent STM pipeline through `stm_player::
  StmPlayerState::render`; `xm_decode` runs the equivalent XM
  pipeline including `xm::parse_instruments` and
  `xm::extract_sample_bodies` through `xm_player::
  XmPlayerState::render`. Each target ships a minimal valid-header
  seed (`fuzz/corpus/<target>/minimal.{mod,stm,xm}`) so libfuzzer's
  coverage hill-climb starts from a parser-accepting input rather
  than coin-flipping for the signature byte. Per the
  workspace clean-room rule the harness asserts "the call returns"
  rather than cross-decoding against an external oracle. Bootstrap
  session caught one XM bug, fixed below.

### Fixed

- XM **`parse_patterns` slice-index panic on hostile `header_length`**
  — a pattern whose declared `header_length` pushed `data_start`
  past EOF would slice `&bytes[data_start..data_end]` and panic
  with "slice index 0xFFFF out of bounds" rather than clamping. The
  prior `.min(bytes.len())` on `data_end` only protected the upper
  bound; the lower bound is now also clamped against `bytes.len()`,
  so a hostile header_length collapses to an empty packed-data
  slice and `decode_packed_cell` returns the default cell with
  zero consumed bytes. Caught by `oxideav-mod-fuzz/xm_decode`
  (crash `212b2111`) in the harness bootstrap session above; pinned
  by a new unit test (`parse_patterns_hostile_header_length_does_
  not_panic` in `src/xm.rs`) that constructs a 1-pattern XM whose
  pattern header declares `header_length = 0xFFFF` and asserts the
  parser returns `Ok` with a single default-cell row rather than
  panicking.

- MOD **9xx out-of-range quirk** — a `9xx` sample-offset that lands at
  or past the end of the sample now plays **no note at all** on that
  channel, matching the ProTracker replayer behaviour documented in
  `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt`
  9:Set-sample-offset (lines 1240-1242: "Note that if the effect is out
  of range (e.g. if it tries to jump beyond the end of the sample) NO
  NOTE WILL BE PLAYED!"). Previously the player set `sample_pos` to the
  over-range offset unconditionally, which silenced a one-shot sample on
  the first mix call but let a **looped** sample's over-range cursor wrap
  back into the loop region — audibly retriggering the loop from a fresh
  note, exactly the artefact the spec says must not happen. The check
  runs at note-trigger time in `enter_row`: when a `9xx` is present and
  `offset >= sample.pcm.len()`, the channel is left inactive
  (`active = false`, `sample_pos = 0`) and the sample cursor / per-trigger
  ramp / LFO retrigger are skipped. The `9xx` parameter memory is still
  latched (the note info is updated; only playback is suppressed). Three
  unit tests pin the contract: a far-out-of-range offset renders silence
  (no wrapped-loop artefact), an offset landing exactly at the sample
  length is suppressed (`>= end`), and an offset comfortably inside the
  sample still triggers.
- STM **7xy tremolo** — the Scream Tracker v1 (`.stm`) player now
  honours effect 7 with a sine LFO on the output volume, parallel
  to the existing 4xy vibrato pipeline. New `trem_pos` / `trem_speed`
  / `trem_depth` state on `StmChannel` (independent of vibrato's
  so 4xy + 7xy on the same channel don't share phase), per-nibble
  parameter memory (zero nibble = reuse last non-zero value, per
  `Protracker-effects-MODFIL12.txt` 7:Tremolo "If either xxxx or
  yyyy are 0, then values from the most recent prior tremolo will
  be used"), phase reset on note-trigger and note-delay trigger
  (matching the vibrato retrigger contract), and `[0, 64]` volume
  clamping per `multimedia-cx-protracker.html` 7xy ("Like vibrato,
  except we modify the output volume … clamped to 0 <= vol <= 64").
  The offset is added on top of the live `ch.volume` baseline so
  Cxx / Axy / EAx / EBx continue to control the centre value the
  tremolo modulates around. Three unit tests pin the contract:
  symmetric swing below and above baseline at depth 15, memory
  reuse on a `700` continuation row, and inert behaviour when both
  nibbles are zero with empty memory.
- STM **0xy arpeggio** — the Scream Tracker v1 (`.stm`) player now
  honours effect 0: with at least one non-zero nibble it cycles the
  pitch through note / note+x / note+y half-steps across the row's
  ticks (`counter mod 3`), then back to the note, matching the
  `Protracker-effects-MODFIL12.txt` 0:Arpeggio algorithm STM inherits
  via its "ProTracker format" effect column. The offset is a pure
  additive shift on the live semitone position, so porta / vibrato
  continue underneath and `cur_semis` is left unmodified (no drift).
  A zero parameter (`000`) is inert per the spec. Cited in
  `docs/audio/trackers/mod/Protracker-effects-MODFIL12.txt` lines
  1000-1045 and `docs/audio/trackers/stm/ScreamTracker-v1.0-stm.txt`
  ("Effect command in ProTracker format").
- XM **E4x / E7x vibrato + tremolo waveform shapes** — the LFO shape
  selected by E4x (vibrato) / E7x (tremolo) is now applied to the
  modulation, not just the bit-2 retrigger flag. New `waveform_lfo`
  helper returns the per-cycle value on the same ±127 scale as the
  sine table: shape 0 sine, 1 downward saw, 2 square ("starting from
  +y"), 3 random (deterministic sine fallback — no PRNG documented).
  Both the vibrato and tremolo motion paths now route through it
  instead of the hardcoded sine table. Cited in
  `multimedia-cx-protracker.html` §4xy (64-step shape catalogue),
  `Protracker-effects-MODFIL12.txt` E4/E7, and
  `Protracker-2.3A-misc-info.txt` lines 387/390.
- XM **E3x glissando control** — when on, tone-porta (3xy / 5xy /
  vol-col Mx) snaps the period to the nearest semitone after each
  tick's linear slide step. Works in both Linear and Amiga pitch
  tables (Linear snaps to the 64-unit semitone grid; Amiga walks
  `XmPitch::PERIOD_TAB_PUB` across the 10-octave span and picks the
  nearest table entry by absolute period error). Cited in
  `FastTracker-2-v2.04-xm.txt` line 222.
- XM **Lxy set envelope position** (effect 0x15) — moves the volume
  envelope tick cursor to `param`; segment index is reset to 0 so the
  next `tick_envelope` call re-aligns from the segment chain. Pan
  envelope is left untouched, matching the FT2 reading. Cited in
  `FastTracker-2-v2.04-xm.txt` line 226 and
  `multimedia-cx-fasttracker-2.html` §2.1.20.
- `tone_porta_step` / `snap_to_semitone` helpers, factored out of
  `apply_tickn_effect` so the 3xy, 5xy, and volume-column Mx
  branches share the same single-step + glissando-snap path.
- `glissando: bool` field on `XmChannel` (default off).
- `8xx` Set FINE Panning (FT extension): per-channel `pan: u8`
  (0 = hard LEFT, 255 = hard RIGHT) overwrites the Amiga LRRL
  hard-pan default. Cited in `Protracker-effects-MODFIL12.txt`
  lines 1201-1207.
- `E8x` Set ROUGH Panning (FT extension): per-channel pan from
  the nibble replicated into both halves of the byte (`E80` →
  0x00, `E8F` → 0xFF). Cited in `Protracker-effects-MODFIL12.txt`
  lines 1503-1505 and `multimedia-cx-protracker.html` E8x.
- New `pan_gains(p, s)` helper that derives per-channel L/R gains
  from the 8-bit pan and the global `pan_separation`. Collapses to
  the prior hard-LRRL formula at the endpoints (pan = 0 or 255)
  so the trace-reference-impl-calibrated headroom divisor is preserved
  bit-for-bit on MODs that don't use 8xx / E8x. Centred channels
  (pan = 128) split evenly regardless of separation.

## [0.0.7](https://github.com/OxideAV/oxideav-mod/compare/v0.0.6...v0.0.7) - 2026-05-06

### Other

- reframe FFI claim — HW-engine crates use OS FFI by necessity
- drop stale REGISTRARS / with_all_features intra-doc links
- drop dead `linkme` dep
- registry calls: rename make_decoder/make_encoder → first_decoder/first_encoder
- auto-register via oxideav_core::register! macro (linkme distributed slice)
- unify entry point on register(&mut RuntimeContext) ([#502](https://github.com/OxideAV/oxideav-mod/pull/502))

## [0.0.6](https://github.com/OxideAV/oxideav-mod/compare/v0.0.5...v0.0.6) - 2026-05-03

### Other

- replace never-match regex with semver_check = false
- migrate to centralized OxideAV/.github reusable workflows
- round 19 — close standard-effect coverage gaps
- pin Sadness.mod (infinite-stream MOD) URL regression
- adopt slim VideoFrame/AudioFrame shape
- fix arpeggio base period persistence across no-note rows

## [0.0.5](https://github.com/OxideAV/oxideav-mod/compare/v0.0.4...v0.0.5) - 2026-04-26

### Other

- fix mix-bus headroom calibration vs trace-reference-impl oracle
- re-tune Amiga LED filter + pan separation to match reference
- pin 2-pole filter + per-trigger ramp on rhmst.mod fixture
- configurable pan separation + 2-pole Amiga output filter
- fix EE pattern-delay note-retrigger + add real-world harness
- implement Amiga LED filter, extended period range, plus PT-fidelity tests
- fix loop-boundary + sample-swap PT quirks for real-world fidelity
- pin release-plz to patch-only bumps

## [0.0.4](https://github.com/OxideAV/oxideav-mod/compare/v0.0.3...v0.0.4) - 2026-04-25

### Other

- fix clippy 1.95 lints
- drop oxideav-codec/oxideav-container shims, import from oxideav-core
- add decoder-path playback tests covering vibrato / break / vol slide / speed
- replace "main effects" blurb with spec-coverage matrix
- fill in full ProTracker 1.1B effect coverage
- add vibrato, tone porta, pattern jumps + Exy fine effects
- add vibrato, tone porta, pattern jumps, restart + fine effects
- add volume+panning envelopes, fadeout, and key-off handling
- shared tracker mixer + STM & XM basic playback
- add FastTracker 2 (.xm) structural parser + container
- add Scream Tracker v1 (.stm) structural parser + container
- bump oxideav-container dep to "0.1"
- drop Cargo.lock — this crate is a library
- bump to oxideav-core 0.1.1 + codec 0.1.1
- migrate register() to CodecInfo builder
- bump oxideav-core + oxideav-codec deps to "0.1"
- thread &dyn CodecResolver through open()
