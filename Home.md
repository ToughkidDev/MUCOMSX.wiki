# MUCOMSX Wiki

## Current release

**[v1.6.1-Stable release notes](Release-Update-261224)** · 24 December 2026 · [v1.6.0-Stable](Release-Update-261221)

[Downloads](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.1) · Music DATA can occupy 96 KiB (98,304 bytes). The complete MUB can be larger when it includes tags and PCM. [Limits and specs](Limits-and-Specs)

For mixed OPNA and MSX extension scores, compilation stops with error 18 before saving if DATA reaches 16,384 bytes. Any existing MUB is preserved. Fixed PSG mixer initialization that muted tones in some songs. Notes are less likely to start too close together when FM voice setup and key-ons coincide on the first tick.

**MUCOM88 for MSX — composing guide**

The [repository manuals](https://github.com/ToughkidDev/MUCOMSX) tell you how to *drive the tools*: which key compiles, what an error code means, how a session works. This wiki is about *writing the music* — MML technique, and how to bring FM voices and PCM banks made on a PC over to the MSX.

🇰🇷 [한국어](Home-ko) · 🇯🇵 [日本語](Home-ja)

---

## The one thing to understand first

**Voices, SCC waves and PCM banks are edited in MUCPlayground.**

The MSX voice editor MUCVOICE has been removed from the toolchain. [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) runs in a web browser: its FM, SCC and PCM banks read and save `#voice` (VOICE.DAT), `#sccvoice` (SCCVOICE.DAT) and `#pcm` files, and its FM voice, SCC wave and PCM editors let you adjust them while listening. PCM banks can be built there from WAV files. Copy the saved files to the MSX beside the MUC. MML editing on the MSX remains MUCEDIT’s job. Buttons, keys and screens: [MUCPlayground user's guide — banks and editors](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/Manual/?lang=en#banks).

So the work splits in two:

| Where | What you do there |
|---|---|
| **PC (browser / Windows)** | Voice, SCC wave and PCM-bank editing in MUCPlayground; optional MUCOM88 Windows tools |
| **MSX** | MML editing/compilation/playback/export |

The assets cross once, as plain files. After that the MSX side is self-sufficient.

```mermaid
flowchart LR
  subgraph PC["PC"]
    T["MUCPlayground"]
    W["WAV"]
  end
  subgraph MSX["MSX"]
    S["SONG.MUC"]
    O["SONG.MUB"]
    S -- "compile — MUCPLAY / MUC2MUB" --> O
  end
  T -- "VOICE.DAT / SCCVOICE.DAT" --> S
  W --> T
  T -- "MUCOMPCM.BIN" --> S
```

See **[Workflow](Workflow)** for the whole path, step by step.

---

## Pages

| Page | What it covers |
|---|---|
| **[Workflow](Workflow)** | The full PC → MSX path, file naming, what to copy and when |
| **[mucomDotNET extensions](MucomDotNET-Extensions)** | Pages, FM3 slots, macros, branches, portamento and ADPCM effects |
| **[Native MSX targets](MSX-Targets)** | MSX-MUSIC, internal PSG and SCC/SCC+ channel mapping |
| **[SSG extension](SSG-Extend)** | `#SSGExtend`, `@I`, `@W`, `pe` and `#PCMInvert` |
| **[MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)** | FM voice, SCC wave and PCM-bank editing in the browser (replaces MUCVOICE) |
| **[Limits and specs](Limits-and-Specs)** | Source, editor, page, DATA and memory limits |
| [MUCScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCScope/MUCScope_User_Guide_EN.md) · [MUBScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUBScope/MUBScope_User_Guide_EN.md) | MSX2 or later. Standard Z80 shows the file browser. Z80B, R800 and OCM support the full display. |
| **[v1.6.1-Stable release notes](Release-Update-261224)** | Installation, score recompilation and playback changes |

---

## Before you start

Use MSX-DOS 2 or Nextor with at least 512 KiB of mapper RAM and enough free segments. MUC2MUB, MUCPLAY and MUBPLAY run on MSX1 or later. MUCEDIT, MUCVIEW and both Scope players require **MSX2 or later**.

MUCPLAY and MUBPLAY can play internal PSG parts without Makoto. If a chip is missing, the players show a warning and continue with the parts they can play. See [native MSX targets](MSX-Targets) for routing.

Edit FM voices, SCC waves and PCM banks in [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) (MUCVOICE is no longer included in the toolchain ZIP). **MUCOM88 Windows** from [ONION software](https://onitama.tv/mucom88/) and its PC FM editor remain an option.

---

## Contributing

Corrections and additions are welcome. If something here is wrong, or a technique is missing, open an issue on the [issue tracker](https://github.com/ToughkidDev/MUCOMSX/issues) — Korean, Japanese and English are all fine.
