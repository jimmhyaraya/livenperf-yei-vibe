# LIVEnPERF Yei Edition, built with the VIBE FM SDK

**Sound first: a professional-sounding instrument made for playing live.** Eleven vintage-inspired synths, seven tuned using
the originals' service documents. By Jimmhy Araya. Free and open source (GPL-3.0-only), built on
[Jr-106](https://github.com/fabiolopesmusic/Jr-106) by FLM Firmware Lab (Fabio Lopes Music), which is built on
[Felucca](https://github.com/hugelton/Felucca) by Leo Kuroshita (Hügelton Instruments).

![The eleven synths, their knobs and their pads](docs/screens-vibe.png)

> **Beta (0.6.6).** Tested on a computer only: it has not been tried on VIBE hardware, which is not on sale yet.

One `.wasm` file for every host of the [VIBE FM SDK](https://github.com/Vibe-FM-SDK/vibe-fm-sdk): the browser and the
plugin today. This is not the keyboard firmware: for the M-VAVE SMK-37 Pro and Elite go to
[livenperf-yei](https://github.com/jimmhyaraya/livenperf-yei).

## Play it

Download from the [releases](https://github.com/jimmhyaraya/livenperf-yei-vibe/releases):

- **In the browser:** drop `livenperf-yei.wasm` onto the device in the
  [VIBE FM Playground](https://play.thefirmwarehub.com/).
- **In your DAW:** drop `livenperf-yei.zip` onto the window of the VIBE FM plugin.

## Sound first

- **Tuned from the documents.** For seven of the eleven synths we studied the service documents of the instrument that
  inspired them, applied the circuit values to our engine and corrected what did not match. What was done for each synth, and
  what is still pending: [the Yei Edition's page](https://livenperf.jimmhy.band/yei/).
- **Even levels.** The factory presets are matched in level, across all eleven synths.
- **Made for playing live.** The same knobs, pads and pages on every synth; saving asks first; your last sound comes back.

## The synths

| Synth | What it is | Presets |
| --- | --- | --- |
| J-106 | the six-voice DCO polysynth of 1984 and its 1982 sibling | 256 |
| J-MINI | a three-oscillator synth, mono or poly | 24 |
| J-PRO | a five-voice polysynth with poly-mod | 24 |
| J-FISA | a 60s transistor combo organ | 24 |
| J-C80 | a dual-layer polysynth | 24 |
| J-CZ1 | phase distortion, after the digital synths of the mid-1980s | 24 |
| J-B3 | a tonewheel organ with a rotary speaker | 24 |
| J-BEAT | electronic drums, every hit synthesized | 24 |
| J-8 | the eight-voice, two-oscillator polysynth of 1981 | 64 |
| J-DX7 | six-operator FM, 32 algorithms | 64 |
| J-OBX | the eight-voice polysynth of 1980, 12 dB filter or 4 POLE | 48 |

Up to 32 favourites of any synth go to **J-FAV**. Your edits and favourites are kept by the host.

## The controls

| Control | What it does |
| --- | --- |
| A | the synth |
| B | the preset |
| Encoders 1-4 | the lit row of the page's eight knobs; the page's key again, or a tap on the other row, takes the other four |
| DATA | the tempo; pushed: PRESETS; held: SAVE (it asks) |
| F1, F2 | the synth's own two pages |
| F3, F4 | the synth before, the next one |
| F5, F6 | PADS, PRESETS |
| K1-K6 | first page, ENV, the synth's own switch (rotary speed, SYNC ...), ARP, FX, HOLD |
| 16 pads | the synth's switches, lit by their state; pad 16 is TAP |
| PLAY, STOP, REC | arpeggiator, silence, tap tempo |
| ENTER held | FOCUS: move through the screen with DATA |
| SHIFT tapped | SAVE, J-FAV, FACTORY, LEARN, ALL, MENU on F1-F6 |
| HOME | the help |

The tabs, the knobs and the lists also answer to touch.

## What it adds over the keyboard version

- Its own screens for the 480 x 320 display: the eight knobs of a page with their values at once, the 16 pads by name and
  colour, 16 presets a page, every parameter of a synth on one page.
- Touch, and four encoders with captions.
- Parameters for your DAW's automation, and the arpeggiator and delay at your DAW's tempo.
- The audio in its own flow, at the host's rate.

## Build it

Python 3 with Pillow and fontTools, Zig 0.13.0 and a checkout of the VIBE FM SDK:

```
sh tests/yei_render.sh                                      # once: the fonts and tables, in build/gen
VIBE_SDK=/path/to/vibe-fm-sdk ZIG=zig sh targets/vibe/build.sh
node /path/to/vibe-fm-sdk/tools/vibe-check.mjs build/vibe/livenperf-yei.wasm
```

The result is `build/vibe/livenperf-yei.wasm` and `.zip`. The version's own code is `targets/vibe/livenperf-yei`; the sound
engines are `firmware/shared_engines`. The rest is the keyboard firmware it comes from, with that project's notes.

## Thanks and licences

GPL-3.0-only as a whole ([LICENSE](LICENSE)). It stands on the work of others, all named in [CREDITS.md](CREDITS.md),
[LICENSING.md](LICENSING.md) and [UPSTREAM-YEI.txt](UPSTREAM-YEI.txt), and in the instrument under MENU > CREDITS:

- **Jr-106** by Fabio Lopes Music (FLM Firmware Lab), **Felucca** and **Felucca-Engines** by Leo Kuroshita (Hügelton
  Instruments)
- **Ultramaster KR-106** by Karl LaRocca and David Mansfield: J-106's groups A-D use its patch data
- **Mini-Ju08** by Stephane Schmitz: J-8's voice and patches
- **msfa** by Google Inc. and Pascal Gauthier, from **Dexed**: J-DX7
- **MAME**'s upd933 by Devin Acker: the arithmetic J-CZ1 follows
- the **VIBE FM SDK** by Sven Trogus (Apache-2.0; notices in `targets/vibe/third-party`)

The names of instruments and makers belong to their owners. This project is not affiliated with any of them.
