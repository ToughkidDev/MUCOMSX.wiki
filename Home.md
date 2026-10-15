# MUCOMSX Wiki

## Current extensions and limits

Updated 2026-10-13: 60,000 normalized editor bytes, 65,536 source bytes, 122,880 music DATA bytes; 59,546 per OPNA page and 59,106 per native page. MUB8/muPb remain supported; native targets use msPb0100 and SCC/SCC+ SSG extension uses msPb0101. Public v0.81 already contains native MSX targets and playback acceleration with /N. See [release changes](Release-Update-261013), [SSG extension](SSG-Extend), [MUCVOICE](MUCVOICE), [limits](Limits-and-Specs) and [usage limits](Limits-and-Specs).


**MUCOM88 for MSX — composing guide**

The [repository manuals](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88) tell you how to *drive the tools*: which key compiles, what an error code means, how a session works. This wiki is about *writing the music* — MML technique, and how to bring FM voices and PCM banks made on a PC over to the MSX.

🇰🇷 [한국어](Home-ko) · 🇯🇵 [日本語](Home-ja)

---

## The one thing to understand first

**MUCOMSX now also edits FM and SCC/SCC+ voices on the MSX.**

[MUCVOICE](MUCVOICE) is a separate Screen 2 voice editor with DAT/TFI/MUC/VGM import, presets and direct keyboard audition. MML editing remains MUCEDIT’s job. PCM-bank construction from WAV still needs a PC; MUCVOICE is not a sample converter.

So the work splits in two:

| Where | What you do there |
|---|---|
| **PC (Windows)** | Optional FM design tools; WAV conversion and PCM-bank construction |
| **MSX** | MML editing/compilation/playback/export, plus FM and SCC/SCC+ voice editing with MUCVOICE |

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
| **[MUCVOICE v0.5beta](MUCVOICE)** | FM/SCC voice editing, presets, file browsing and audition |
| **[Limits and specs](Limits-and-Specs)** | Source, editor, page, DATA and memory limits |
| **[Update guide](Release-Update-261013)** | Changes since v0.81, compatibility and safe updating |

---

## Before you start

You need a working MSX side first. The [repository README](https://github.com/ToughkidDev/MUCOMSX) covers the requirements — MSX2 or later, MSX-DOS2 or Nextor, at least 512 KiB mapper RAM with sufficient free segments, and a MAKOTO (YM2608) cartridge for playback.

FM/SCC voices can be edited on the MSX with MUCVOICE v0.5beta, included in the toolchain ZIP. For WAV conversion and PCM-bank construction, use **MUCOM88 Windows** from [ONION software](https://onitama.tv/mucom88/); its PC FM editor is also an option.

---

## Contributing

Corrections and additions are welcome. If something here is wrong, or a technique is missing, open an issue on the [issue tracker](https://github.com/ToughkidDev/MUCOMSX/issues) — Korean, Japanese and English are all fine.
