# MUCOMSX Wiki

## Current release

**[v1.5.3-Stable release notes](Release-Update-261212)** · 12 December 2026 · [previous: v1.5.1-Stable](Release-Update-261201)

[22 November 2026 toolchain guide](Release-Update-261122) · Music DATA can occupy 96 KiB (98,304 bytes). The complete MUB can be larger when it includes tags and PCM. [Limits and specs](Limits-and-Specs)


**MUCOM88 for MSX — composing guide**

The [repository manuals](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88) tell you how to *drive the tools*: which key compiles, what an error code means, how a session works. This wiki is about *writing the music* — MML technique, and how to bring FM voices and PCM banks made on a PC over to the MSX.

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
  subgraph PC["PC / Windows"]
    T["FmToneEditor"]
    W["WAV samples"]
  end
  subgraph MSX["MSX"]
    S["SONG.MUC"]
    O["SONG.MUB"]
    S -- "compile — MUCPLAY / MUC2MUB" --> O
  end
  T -- "VOICE.DAT" --> S
  W -- "MUCOMPCM.BIN" --> S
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
| **[Update guide](Release-Update-261013)** | Changes since v0.81, compatibility and safe updating |

---

## Before you start

You need a working MSX side first. The [repository README](https://github.com/ToughkidDev/MUCOMSX) covers the requirements — MSX1 or later (MUCEDIT and MUCVIEW: MSX2 or later), MSX-DOS2 or Nextor, at least 512 KiB mapper RAM with sufficient free segments, and a MAKOTO (YM2608) cartridge for playback.

Edit FM voices, SCC waves and PCM banks in [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) (MUCVOICE is no longer included in the toolchain ZIP). **MUCOM88 Windows** from [ONION software](https://onitama.tv/mucom88/) and its PC FM editor remain an option.

---

## Contributing

Corrections and additions are welcome. If something here is wrong, or a technique is missing, open an issue on the [issue tracker](https://github.com/ToughkidDev/MUCOMSX/issues) — Korean, Japanese and English are all fine.
