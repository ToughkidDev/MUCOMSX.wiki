# MUCOMSX Wiki

## Current extensions and limits

Updated 2026-10-03: editor 60,000 normalized bytes; MUC input 65,536 bytes; total music DATA 122,880 bytes; one page stream 59,546 bytes. Ordinary songs retain MUB8; extensions/large output use muPb 0100. Read [mucomDotNET extensions](MucomDotNET-Extensions), [limits and specs](Limits-and-Specs), and [build availability, CPU performance and verification](Build-and-Verification). CPU auto-acceleration and /N are in the separate CPU validation build, not the existing MucoMSX_261003.zip.


**MUCOM88 for MSX — composing guide**

The [repository manuals](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88) tell you how to *drive the tools*: which key compiles, what an error code means, how a session works. This wiki is about *writing the music* — MML technique, and how to bring FM voices and PCM banks made on a PC over to the MSX.

🇰🇷 [한국어](Home-ko) · 🇯🇵 [日本語](Home-ja)

---

## The one thing to understand first

**MUCOMSX plays music. It does not create sound assets.**

There is no FM voice editor and no PCM sample converter on the MSX side — and there was never meant to be. A YM2608 voice is 25 bytes of operator parameters that you want to hear while you tweak them, and an ADPCM bank starts life as a 16-bit WAV file. These are asset-authoring jobs, separate from the MSX MML editor even with its current 60,000-byte document capacity.

So the work splits in two:

| Where | What you do there |
|---|---|
| **PC (Windows)** | Design FM voices, build the PCM bank, audition ideas quickly |
| **MSX** | Write and edit MML, compile, play on real YM2608 hardware, export `.MUB` / `.VGM` |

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

### Available now

| Page | What it covers |
|---|---|
| **[Workflow](Workflow)** | The full PC → MSX path, file naming, what to copy and when |
| **[Tools and Links](Tools-and-Links)** | MUCOM88 Windows, converters, upstream documentation |

### Being written

Not published yet — the titles below are the plan, so they are deliberately not links.

| Page | What it will cover |
|---|---|
| MML Basics | File structure, header tags, channels A–K, notes, lengths, octaves, tempo |
| MML Reference | Expression commands, repeats, macros, portamento, the advanced table |
| FM Voices | Designing voices on a PC, the `@` formats, libraries vs. inline definitions |
| PCM and ADPCM | Building a bank from WAV files, the K channel, how PCM ends up inside a `.MUB` |
| Rhythm | The G channel, its seven-value volume form, writing patterns |
| Additional troubleshooting examples | Worked examples for memory, page limits and playback load |
| Troubleshooting | Symptom → cause, for silent channels, wrong voices, missing PCM |

Until those land, the [MUCEdit manual](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEditE.md) documents the MML syntax and every compile error code, and the upstream [onitama/mucom88 wiki](https://github.com/onitama/mucom88/wiki) is the canonical MUCOM88 reference.

---

## Before you start

You need a working MSX side first. The [repository README](https://github.com/ToughkidDev/MUCOMSX) covers the requirements — MSX2 or later, MSX-DOS2 or Nextor, at least 512 KiB mapper RAM with sufficient free segments, and a MAKOTO (YM2608) cartridge for playback.

On the PC side you want **MUCOM88 Windows** from [ONION software](https://onitama.tv/mucom88/). It runs standalone and is where the voice editor and the PCM bank builder live.

> **A note on syntax.** MUCOMSX builds on MUCOM88 v1.7 and adds selected single-YM2608 mucomDotNET features. Ordinary songs retain MUB8; extended or large songs use muPb 0100. Most MML you find written for MUCOM88 will compile, but MUCOMSX is not a bit-for-bit clone of every MUCOM88 derivative. Where this wiki states a limit or a behaviour, it describes **MUCOMSX**. For the upstream project's own reference, see [onitama/mucom88 wiki](https://github.com/onitama/mucom88/wiki).

---

## Contributing

Corrections and additions are welcome. If something here is wrong, or a technique is missing, open an issue on the [issue tracker](https://github.com/ToughkidDev/MUCOMSX/issues) — Korean, Japanese and English are all fine.
