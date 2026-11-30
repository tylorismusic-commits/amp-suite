# Amp Suite

**Version 0.2.0 Alpha 10 — Linux x86_64** · GPL-3.0-or-later

> **Alpha 10.** [Download the Linux release](https://github.com/tylorismusic-commits/amp-suite/releases/tag/v0.2.0-alpha.10).
> Expect interface and preset changes before 1.0.

Seven guitar amps in one plugin, with an 808 boost, delay, reverb and a cab
section:

| Tab | Reference |
|---|---|
| Chorus Clean | JC-120-style solid-state clean |
| Chime | AC30-style top boost |
| Crunch | Rockerverb-style EL34 crunch |
| Hot Rod | Dookie-mod 1959-style lead |
| Block 120 | 5150 block-letter-style high gain |
| Stealth EL34 | 5150III-style EL34 high gain |
| Recto | Dual Rectifier-style modern high gain |

![Amp Suite — Block 120 amp page](docs/screenshots/amp-suite.png)

*The Block 120 amp page: the active amp name is printed large on the grille,
with the gate controls between the input meter and the cabinet.*

The panel follows the Comp Suite layout: amp tabs across the top, a shared amp
control grid, and header pills for **PEDALS**, **CAB**, **HQ** and **LOOP**.
The pedal and cabinet pages replace the body while open; the plugin never
changes size (1040×640, locked aspect, 0.5×–2× resize).

The plugin starts on **Block 120 — Rhythm** with the 808 off, delay and reverb
off, and the stock 1200 4×12 cab.

## Tuner

The header **TUNE** pill opens a chromatic input tuner with note, octave, cents,
frequency and an in-tune indicator. It analyses the raw input before the gate,
808 or amp, and only runs while the page is open.

## Install (alpha)

Download `amp-suite-0.2.0-alpha.7-linux-x86_64.zip`, unzip it, and run:

```sh
cd amp-suite-0.2.0-alpha.7-linux-x86_64
./install.sh
```

This installs the CLAP bundle to `~/.clap` and the LV2 bundle to `~/.lv2`.
Re-scan plug-ins in REAPER afterwards. Requirements: Linux x86_64, X11, and a
CLAP or LV2 host (REAPER is the primary target). Uninstall with
`./uninstall.sh`.

Alpha limitations: Linux/X11 only, no Windows or macOS binaries, and the
factory cabinets are first-pass synthesized IRs.

## Status

0.2.0 alpha status:

- ✅ CLAP and LV2 bundles build and load.
- ✅ 66-parameter host contract; CLAP state save/load (older 65-value sessions still load).
- ✅ Power button is a true dry bypass (input passes through untouched).
- ✅ 7 amp tabs, amp page, PEDALS page, CAB page, preset browser.
- ✅ User presets: save, duplicate, rename, delete, import by drag-and-drop
  and export to `~/Documents/Amp Suite Presets`.
- ✅ Default preset and a 24-preset factory bank with a scrolling browser.
- ✅ LV2 metadata generated from the parameter table.
- ✅ **M1:** Guitarix tube tables, `TubeStage`, passive tone stacks and
  per-model recipes, level-calibrated across all seven tabs.
- ✅ **M1:** Guitarix Plexi EL34 power-amp table, per-recipe supply sag and a
  clamped feedback loop; presence has a practical post-power shelf until the
  full NFB pass.
- ✅ **M1:** 2×/4× half-band oversampling around the power stage (HQ = 4×,
  Eco = 2×); the power-amp feedback and sag now keep state across blocks.
- ⏳ M1: full NFB/blocking and per-model reference tuning.
- ✅ **M1:** Guitarix TS9/808 circuit model; stereo tape-style delay; FDN
  reverb; pre-power/post-cab loop switch; free/host delay sync.
- ✅ **M1:** eight generated CC0 factory cabs (Hot Rod has a Greenback
  alternate), convolved in the engine (57 / ribbon / blend variants, 48/96 kHz).
- ✅ Comp Suite-style preset arrows, centered footer, LED output column,
  metering ticks, inset cab window and output limiter.
- ✅ Per-amp user IR loading from `$XDG_DATA_HOME/amp-suite/irs/user`, with a
  watched folder, filename selection, drag-and-drop, a built-in file browser,
  and CLAP state embedding; LV2 state copies selected WAVs into the host
  session via `state:makePath`. Factory/Custom clear the active user IR selection.
- ✅ Manual delay tempo (`tempo` control) for LV2 and non-transport hosts;
  CLAP transport and the LV2 `time:Position` atom port override it when the
  host supplies a timeline.
- ✅ Amp-section bypass: keep the 808, FX loop, cab IR and output/limiter
  active while skipping the preamp, tone stack and power amp.
- ✅ NAM loader: `.nam` and NAM-compatible WAV linear models in
  `~/.local/share/amp-suite/nam`, with a dedicated NAM page, file browser,
  drag-and-drop, worker-thread loading and host-rate resampling.
- ✅ Input noise gate with threshold/decay on the amp page, enabled by the
  high-gain factory presets.
- ✅ High-gain sustain compressor and DC blocking so notes decay musically
  instead of sticking to a bias offset.
- ✅ Stable, sample-rate-independent power-amp feedback; high-gain models no
  longer self-oscillate or warble at low Gain, and clean up below 4.5.
- ✅ Host-tempo delay sync with named note divisions, and a 40 ms dual-engine
  crossfade on amp-model and cab/IR changes.  A 50 ms fade-in masks first
  launch.
- ✅ Amp-faceplate grille with the active model name in the Jost logo style.
- ✅ Any factory cab can be paired with any amp; the cab page lists all eight
  in a centred factory-cab list.
- ✅ Input knob aligned with the gate column; master moved down clear of the EQ.
- ✅ **M1:** user IR loading and portable user IR state.

The current preamp uses the Guitarix-derived 12AX7/EL34/EL84/6L6 stages and
the Guitarix/CAPS tone-stack networks. EL34 models use the Guitarix Plexi
power-amp table; the others use a symmetric push-pull shaper until dedicated
tables are generated. The 808 is the Guitarix TS9 nonlinear model. Delay and
reverb are original implementations. The cab section loads the generated CC0
factory IRs from the bundle and convolves them; the fixed speaker filter is
only a fallback for builds without the assets.
See `docs/recipes.md` for the topology and `docs/params.md` for the host ABI.

## Formats

- **CLAP** — `build/clap/AmpSuite.clap` + `AmpSuite.resources/`.
- **LV2** — `build/lv2/amp-suite.lv2/` (plugin + X11 UI + generated preset
  banks).

The plugin URI is
`https://github.com/tylorismusic-commits/amp-suite`. It is part of the saved
session format: do not rename the repository or GitHub account after 1.0.0.

## Building

Requires CMake 3.16+, a C++17 compiler, and the Cairo, FreeType, X11,
libsamplerate, LV2 and lilv development packages. The NAM core needs a C++20
compiler.

```sh
cmake -S . -B build
cmake --build build -j
cd build && ctest --output-on-failure
```

Install for the current user. `LV2_DIR` matters: `~/.local/lib/lv2` is not on
the default LV2 search path.

```sh
cmake -S . -B build -DLV2_DIR="$HOME/.lv2" -DCLAP_DIR="$HOME/.clap"
cmake --build build -j
cmake --install build
```

Or copy the bundles by hand:

```sh
cp -r build/clap/AmpSuite.clap build/clap/AmpSuite.resources ~/.clap/
cp -r build/lv2/amp-suite.lv2 ~/.lv2/
```

Render every tab and page to PNG without a host:

```sh
build/amp_ui_preview assets/fonts /tmp/ampsuite-preview 1.0
```

## Cab IRs and TONE3000

Factory cabs are original CC0 IRs synthesized from grouped, level-normalized
reference magnitudes. The current set uses 1/12-octave minimum-phase synthesis
with 57 / ribbon / blend groups, not a copy of any reference capture. Reference
WAVs are **not** shipped and are gitignored under `refs/irs/`. Local Kazrog
AmpCraft IR sets are used only as unshipped analysis references for the Hot Rod,
Crunch, Recto and Hot Rod Greenback cabs.

TONE3000 captures are T3K-licensed: free to use, but not redistributable
without the author's permission. Amp Suite does not download, bundle or
redistribute them. The user IR loader reads local WAV files from
`$XDG_DATA_HOME/amp-suite/irs/user`; the Cab page lists the folder. Selected
user IRs are embedded in CLAP sessions and copied into LV2 state.

See `docs/ir-provenance.md` for the reference set and generation method.
The synthesizer and validator are offline-only; their Python dependencies are
in `tools/requirements.txt`. Generated factory IRs are CC0.

## Documentation

- `docs/params.md` — host parameter and state contract
- `docs/recipes.md` — amp topology and first-pass targets
- `docs/presets.md` — factory preset plan
- `docs/nam.md` — NAM model loader, folders and sample-rate handling
- `docs/ir-provenance.md` — cab reference and CC0 generation policy

## Roadmap

1. More amps, cabinets and artist-style recipes.
2. More factory preset packs and listening tests.
3. Windows CLAP/VST3 packaging, following the Pedal Suite reference port.

### Deferred until the Windows builds are out

- **Stereo input / bus operation.** Accept a true stereo input and process both
  channels independently, so the amp (and its cab/effects) can sit on a bus -
  drum bus, synth bus, mix bus - instead of only a single guitar. Needs
  per-channel amp and cab instances, stereo-linked controls and metering, and a
  clear rule for the mono-only blocks (gate, 808, some effects). The Pedal Suite
  tempo-sync work can be reused for this suite's delay and reverb afterwards.

## License

GPL-3.0-or-later. The Jost font is OFL. See `THIRD_PARTY_NOTICES.md`.
