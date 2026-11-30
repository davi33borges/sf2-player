# Graph Report - sf2-player  (2026-11-30)

## Corpus Check
- 19 files · ~33,318 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: .xml 6, (none) 1, .properties 1)

## Summary
- 921 nodes · 1718 edges · 52 communities (45 shown, 7 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 70 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `9d851263`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- engine.cpp
- MainScreen.kt
- Composable
- Engine
- tsf
- Splash.kt
- tsf.h
- Engine
- Controls.kt
- Slot
- tsf_region
- MidiHub.kt
- MainActivity.kt
- tsf_voice
- TargetType
- with
- tsf_hydra
- Biquad
- Event
- tsf_channel
- tsf_load
- tsf_u16
- Reverb
- Pad
- Comb
- tsf_hydra_shdr
- .onAudioReady
- tsf_channel_init
- tsf_hydra_imod
- SlotState
- Delay
- .handle
- tsf_preset
- AudioDecoder.kt
- Model.kt
- Mapping
- Compressor
- tsf_envelope
- tsf_voice_envelope
- tsf_hydra_phdr
- Theme.kt
- tsf_hydra_pmod
- Scene
- tsf_riffchunk
- tsf_channels
- tsf_stream_memory
- tsf_voice_lfo
- TSFOutputMode
- SonarKeys

## God Nodes (most connected - your core abstractions)
1. `tsf` - 68 edges
2. `Engine` - 54 edges
3. `Slot` - 41 edges
4. `tsf_region` - 32 edges
5. `Engine` - 32 edges
6. `TargetType` - 31 edges
7. `Target` - 23 edges
8. `tsf_voice` - 20 edges
9. `tsf_hydra` - 19 edges
10. `Java_com_rarodoce_sf2player_Engine_nativeLoad()` - 18 edges

## Surprising Connections (you probably didn't know these)
- `loadMapped()` --calls--> `tsf_load_memory()`  [INFERRED]
  app/src/main/cpp/engine.cpp → app/src/main/cpp/tsf.h
- `Java_com_rarodoce_sf2player_Engine_nativeLoad()` --calls--> `tsf_channel_set_pitchrange()`  [INFERRED]
  app/src/main/cpp/engine.cpp → app/src/main/cpp/tsf.h
- `Java_com_rarodoce_sf2player_Engine_nativeLoad()` --calls--> `tsf_channel_set_presetindex()`  [INFERRED]
  app/src/main/cpp/engine.cpp → app/src/main/cpp/tsf.h
- `Java_com_rarodoce_sf2player_Engine_nativeLoad()` --calls--> `tsf_get_presetname()`  [INFERRED]
  app/src/main/cpp/engine.cpp → app/src/main/cpp/tsf.h
- `Java_com_rarodoce_sf2player_Engine_nativeLoad()` --calls--> `tsf_set_max_voices()`  [INFERRED]
  app/src/main/cpp/engine.cpp → app/src/main/cpp/tsf.h

## Import Cycles
- None detected.

## Communities (52 total, 7 thin omitted)

### Community 0 - "engine.cpp"
Cohesion: 0.09
Nodes (34): Java_com_rarodoce_sf2player_Engine_nativeControl(), Java_com_rarodoce_sf2player_Engine_nativeCpuLoad(), Java_com_rarodoce_sf2player_Engine_nativeLoad(), Java_com_rarodoce_sf2player_Engine_nativeNoteOff(), Java_com_rarodoce_sf2player_Engine_nativeNoteOn(), Java_com_rarodoce_sf2player_Engine_nativePadLoad(), Java_com_rarodoce_sf2player_Engine_nativePadRelease(), Java_com_rarodoce_sf2player_Engine_nativePadSet() (+26 more)

### Community 1 - "MainScreen.kt"
Cohesion: 0.05
Nodes (3): dbLabel(), panLabel(), velocityLabel()

### Community 2 - "Composable"
Cohesion: 0.14
Nodes (39): faderDb(), PadState, Target, Knob(), LearnChip(), SmallButton(), Stepper(), VerticalFader() (+31 more)

### Community 3 - "Engine"
Cohesion: 0.06
Nodes (8): cutoffHz(), cutoffLabel(), delayMs(), Engine, faderGain(), releaseMul(), trimDb(), trimGain()

### Community 4 - "tsf"
Cohesion: 0.09
Nodes (39): tsf, tsf_active_voice_count(), tsf_bank_get_presetname(), tsf_bank_note_off(), tsf_bank_note_on(), tsf_channel_get_pan(), tsf_channel_get_pitchrange(), tsf_channel_get_pitchwheel() (+31 more)

### Community 5 - "Splash.kt"
Cohesion: 0.07
Nodes (3): drawLogo(), LogoMark(), SplashScreen()

### Community 6 - "tsf.h"
Cohesion: 0.10
Nodes (22): tsf_cents2Hertz(), tsf_channel_get_volume(), tsf_channel_setup_voice(), tsf_decibelsToGain(), tsf_gainToDecibels(), tsf_note_on(), tsf_set_volume(), tsf_stream (+14 more)

### Community 7 - "Engine"
Cohesion: 0.06
Nodes (28): Engine, bufferMul, curOut, deviceId, dualMono, loadPeak, lock, master (+20 more)

### Community 9 - "Slot"
Cohesion: 0.06
Nodes (31): Slot, active, comp, compressor, curGain, cutoff, delay, delayMix (+23 more)

### Community 10 - "tsf_region"
Cohesion: 0.06
Nodes (32): tsf_region, ampenv, attenuation, delayModLFO, delayVibLFO, end, freqModLFO, freqVibLFO (+24 more)

### Community 11 - "MidiHub.kt"
Cohesion: 0.09
Nodes (11): AudioOut, AudioOutputs, connect(), disconnect(), MidiHub, MidiSource, Parser, refresh() (+3 more)

### Community 12 - "MainActivity.kt"
Cohesion: 0.08
Nodes (4): MainActivity, LearnMode, Control, KeyRange

### Community 13 - "tsf_voice"
Cohesion: 0.07
Nodes (28): tsf_voice, ampenv, heldSustain, loopEnd, loopStart, tsf_voice_lowpass, a0, a1 (+20 more)

### Community 14 - "TargetType"
Cohesion: 0.07
Nodes (27): TargetType, MASTER_VOLUME, OUT_L_MUTE, OUT_L_VOLUME, OUT_R_MUTE, OUT_R_VOLUME, PAD_TRIGGER, PADS_STOP (+19 more)

### Community 15 - "with"
Cohesion: 0.07
Nodes (26): runs-on, steps, KEYSTORE_BASE64, KEYSTORE_PASSWORD, jobs, build, name, on (+18 more)

### Community 16 - "tsf_hydra"
Cohesion: 0.11
Nodes (19): tsf_hydra, ibagNum, ibags, igenNum, igens, imodNum, imods, instNum (+11 more)

### Community 17 - "Biquad"
Cohesion: 0.13
Nodes (9): Biquad, a1, a2, active, b0, b1, b2, z1 (+1 more)

### Community 18 - "Event"
Cohesion: 0.13
Nodes (15): Event, a, b, ch, type, value, EvType, EV_CC (+7 more)

### Community 19 - "tsf_channel"
Cohesion: 0.14
Nodes (14): tsf_channel, bank, gainDB, midiData, midiExpression, midiPan, midiRPN, midiVolume (+6 more)

### Community 20 - "tsf_load"
Cohesion: 0.20
Nodes (12): tsf_decode_ogg(), tsf_decode_sf3_samples(), tsf_load(), tsf_load_filename(), tsf_load_memory(), tsf_load_presets(), tsf_load_samples(), tsf_region_clear() (+4 more)

### Community 21 - "tsf_u16"
Cohesion: 0.14
Nodes (13): tsf_hydra_ibag, instGenNdx, instModNdx, tsf_hydra_igen, genAmount, genOper, tsf_hydra_pbag, genNdx (+5 more)

### Community 22 - "Reverb"
Cohesion: 0.18
Nodes (9): Reverb, al, ar, cl, cr, damp, feedback, level (+1 more)

### Community 23 - "Pad"
Cohesion: 0.15
Nodes (13): Pad, fadeIn, fadeOut, frames, gain, mode, output, pitch (+5 more)

### Community 24 - "Comb"
Cohesion: 0.17
Nodes (7): Allpass, buf, idx, Comb, buf, idx, store

### Community 25 - "tsf_hydra_shdr"
Cohesion: 0.17
Nodes (11): tsf_hydra_shdr, end, endLoop, originalPitch, pitchCorrection, sampleLink, sampleName, sampleRate (+3 more)

### Community 27 - "tsf_channel_init"
Cohesion: 0.35
Nodes (10): tsf_channel_applypitch(), tsf_channel_init(), tsf_channel_midi_control(), tsf_channel_set_pan(), tsf_channel_set_pitchrange(), tsf_channel_set_pitchwheel(), tsf_channel_set_presetindex(), tsf_channel_set_sustain() (+2 more)

### Community 28 - "tsf_hydra_imod"
Cohesion: 0.18
Nodes (10): tsf_hydra_genamount, range, shortAmount, wordAmount, tsf_hydra_imod, modAmount, modAmtSrcOper, modDestOper (+2 more)

### Community 29 - "SlotState"
Cohesion: 0.22
Nodes (3): SlotState, slotsToJson(), Timbre

### Community 30 - "Delay"
Cohesion: 0.20
Nodes (8): Delay, buf, curTime, feedback, len, mix, timeSamples, w

### Community 31 - ".handle"
Cohesion: 0.24
Nodes (5): tsf_channel_note_off(), tsf_channel_note_on(), tsf_channel_sounds_off_all(), tsf_reset(), tsf_voice_endquick()

### Community 32 - "tsf_preset"
Cohesion: 0.20
Nodes (9): tsf_hydra_inst, instBagNdx, instName, tsf_preset, bank, preset, presetName, regionNum (+1 more)

### Community 34 - "Model.kt"
Cohesion: 0.33
Nodes (5): listFromJson(), mappingsFromJson(), OutputState, padsFromJson(), slotsFromJson()

### Community 35 - "Mapping"
Cohesion: 0.24
Nodes (6): Mapping, mappingsToJson(), noteName(), SourceKind, CC, NOTE

### Community 36 - "Compressor"
Cohesion: 0.22
Nodes (8): Compressor, amount, attack, env, makeup, ratio, release, thresholdDb

### Community 37 - "tsf_envelope"
Cohesion: 0.22
Nodes (9): tsf_envelope, attack, decay, delay, hold, keynumToDecay, keynumToHold, release (+1 more)

### Community 38 - "tsf_voice_envelope"
Cohesion: 0.22
Nodes (9): tsf_voice_envelope, isAmpEnv, level, midiVelocity, parameters, samplesUntilNextSegment, segment, segmentIsExponential (+1 more)

### Community 39 - "tsf_hydra_phdr"
Cohesion: 0.25
Nodes (8): tsf_hydra_phdr, bank, genre, library, morphology, preset, presetBagNdx, presetName

### Community 41 - "tsf_hydra_pmod"
Cohesion: 0.33
Nodes (6): tsf_hydra_pmod, modAmount, modAmtSrcOper, modDestOper, modSrcOper, modTransOper

### Community 42 - "Scene"
Cohesion: 0.40
Nodes (3): listToJson(), ReverbState, Scene

### Community 43 - "tsf_riffchunk"
Cohesion: 0.40
Nodes (3): tsf_riffchunk, id, size

### Community 44 - "tsf_channels"
Cohesion: 0.50
Nodes (4): tsf_channels, activeChannel, channelNum, channels

### Community 45 - "tsf_stream_memory"
Cohesion: 0.50
Nodes (4): tsf_stream_memory, buffer, pos, total

### Community 46 - "tsf_voice_lfo"
Cohesion: 0.50
Nodes (4): tsf_voice_lfo, delta, level, samplesUntil

### Community 47 - "TSFOutputMode"
Cohesion: 0.50
Nodes (4): TSFOutputMode, TSF_MONO, TSF_STEREO_INTERLEAVED, TSF_STEREO_UNWEAVED

### Community 48 - "SonarKeys"
Cohesion: 0.50
Nodes (3): Como instalar, Como ligar o teclado, SonarKeys

## Knowledge Gaps
- **322 isolated node(s):** `b0`, `b1`, `b2`, `a1`, `a2` (+317 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 495 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **7 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `SlotState` connect `SlotState` to `MainScreen.kt`, `Model.kt`, `Engine`, `Composable`, `Scene`, `MainActivity.kt`?**
  _High betweenness centrality (0.125) - this node is a cross-community bridge._
- **What connects `b0`, `b1`, `b2` to the rest of the system?**
  _322 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `engine.cpp` be split into smaller, more focused modules?**
  _Cohesion score 0.08619777895293496 - nodes in this community are weakly interconnected._
- **Should `MainScreen.kt` be split into smaller, more focused modules?**
  _Cohesion score 0.0512987012987013 - nodes in this community are weakly interconnected._
- **Should `Composable` be split into smaller, more focused modules?**
  _Cohesion score 0.13574660633484162 - nodes in this community are weakly interconnected._
- **Should `Engine` be split into smaller, more focused modules?**
  _Cohesion score 0.06387921022067364 - nodes in this community are weakly interconnected._
- **Should `tsf` be split into smaller, more focused modules?**
  _Cohesion score 0.09230769230769231 - nodes in this community are weakly interconnected._