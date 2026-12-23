# Workflow — from Windows to the MSX

## Current release

[v1.6.1-Stable release notes](Release-Update-261224) · [Downloads](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.1) · Music DATA can occupy 96 KiB (98,304 bytes). The complete MUB can be larger when it includes tags and PCM. [Limits and specs](Limits-and-Specs)

> **OPNA + MSX** — When a score combines OPNA and MSX extension parts, compiled DATA can occupy at most 16,383 bytes, including the directory, voices and end markers. At 16,384 bytes or more, compilation stops with `Mix >=16KiB` and error 18. The MSX music object has its own 4,096-byte limit including shared voices. These limits apply to internal data, not the size of the MUC or complete MUB file. Check that compilation succeeded before playing an existing MUB, which is left untouched on error.

🇰🇷 [한국어](Workflow-ko) · 🇯🇵 [日本語](Workflow-ja) · ⬅ [Home](Home)

This page follows one song from an empty folder to a `.MUB` playing on real hardware.

---

## The shape of it

```mermaid
flowchart LR
  subgraph PC["PC / Windows — MUCOM88 Windows"]
    direction TB
    V["FM tone editor"]
    P["PCM bank tool"]
    M["MML editor"]
  end
  subgraph MSX["MSX"]
    direction TB
    E["MUCEDIT<br>edit the MML"]
    C["MUCPLAY<br>compile · play · export MUB"]
    B["MUBPLAY<br>play the finished MUB"]
    E --> C --> B
  end
  V -- "VOICE.DAT" --> E
  P -- "PCM .BIN" --> E
  M -- "SONG.MUC" --> E
```

MUCVOICE has been removed from the toolchain. Edit FM voices, SCC waves and PCM banks (including building a PCM bank from WAV files) in [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) in a web browser, then copy the saved files to the MSX. MML editing on the MSX remains MUCEDIT’s job. See the [MUCPlayground user's guide](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/Manual/?lang=en#banks); save PCM as a BIN bank, because the MSX compiler does not convert WAVs from `#@pcm`.

File managers such as MM (Multi Mente) start the tools directly: put `.MUB<Tab>MUBPLAY $C` and `.MUC<Tab>MUCPLAY $C` in `MMRET.DAT`, and RETURN on a `.MUC` or `.MUB` plays it and MM comes back afterwards. The launcher `MUCOMSXE.COM` is no longer needed and was removed on 2026-11-19. MUCScope and MUBScope started from MM open their file browser. MUC2MUB, MUCPLAY and MUBPLAY run on an MSX1 too; MUCEDIT, MUCVIEW and both Scope players need an MSX2 or later. MUCVIEW (added on 2026-11-21) is a read-only MUC viewer that compiles, plays and exports through MUCPLAY from its F1 menu; to open a `.MUC` in the viewer from MM instead of playing it, use `.MUC<Tab>MUCVIEW $C` ([manual](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCView/MUCViewE.md)).

---

## Step 1 — Set up a folder per song

Keep one folder per song, on both machines. Everything the song needs lives beside it:

```text
SONG/
  SONG.MUC          the music
  VOICE.DAT         FM voices, if the song uses an external library
  MUCOMPCM.BIN      PCM bank, if the song uses channel K
```

This is not fussiness. On the MSX, **relative filenames in `#voice` and `#pcm` are resolved against the current working directory**, not against wherever the `.MUC` happens to sit. Compile from another directory and you can silently pick up a different album's `VOICE.DAT` — the song compiles, and sounds wrong.

Two albums with a same-named `VOICE.DAT` is completely normal. Keep them apart.

---

## Step 2 — Design the FM voices on the PC

Alternatively, edit the voices in the FM bank of [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/), save a VOICE.DAT or insert inline MUC voices, and recompile the song. The following MUCOM88 Windows path remains available.

MUCOM88 Windows ships an FM tone editor (`FmToneEditor.exe`). The part that makes it worth using is that it talks to the player: with the tone-editor link enabled from the menu, your edits are heard **in the currently playing MML**, so you adjust an operator and hear the result immediately.

Two ways to get a voice out of it:

- **Into a library file** — save to the voice data file (`voice.dat` by convention), and reference it from the song's header with `#voice`.
- **Into the MML itself** — copy in the editor with <kbd>Ctrl</kbd>+<kbd>C</kbd>, paste into the MML with <kbd>Ctrl</kbd>+<kbd>V</kbd>, and you get an `@n:{ ... }` definition block inline in the source.

Inline is often the better choice for MUCOMSX. A pasted definition travels with the `.MUC` — one file instead of two, nothing to mismatch. An **FM Voices** page will cover the formats and when a library still wins; until it is up, see the upstream [voice data and tone editor](https://github.com/onitama/mucom88/wiki/About-voice-data-files-and-voice-editor) page.

---

## Step 3 — Build the PCM bank on the PC

Channel K plays ADPCM samples out of a single bank file. You build that bank once, on the PC, from ordinary audio:

1. Prepare your samples as **16-bit mono** WAV files.
2. Write a plain text list file — `pcmlist.txt` is the usual name — naming the files to include, in order. The audio files must sit in the same folder as the list.
3. In MUCOM88 Windows: <kbd>F1</kbd> → **Tool** → **Create PCM data file**.

Out comes one bank, `mucompcm.bin` by default, or any name you like. Reference it from the song header with `#pcm`.

> **Know what the conversion does to your audio.** Samples are resampled to **16 kHz** during ADPCM conversion. Pitch-critical material and anything with a lot of high end will change character. Audition the converted bank before you build a whole song around it — and keep your original WAVs, because you will want to rebuild.

Existing PC-8801 ADPCM binaries can go into the list too, alongside WAV files.

---

## Step 4 — Move the files across

However you get files onto the MSX — SD card, DirAsDisk, floppy image — this is the step that quietly breaks songs. Three rules:

### Use 8.3 names, and use them everywhere

Name the files short from the start: `SONG.MUC`, `VOICE.DAT`, `PCM01.BIN`. `#pcm` and `#voice` take 8.3 file names only (a stem of up to 8 characters and an extension of up to 3). A header that says

```muc
#voice samplevoices.dat
```

is refused with error 21 (`Name not 8.3`). Rename the file to an 8.3 name such as `SAMPLEVO.DAT` and write the same name in the tag. Earlier versions cut the long name to its first eight characters; the current tools do not cut it, and they do **not** look up the `SHINOB~1.DAT` short-name alias that a file copied under a long name gets.

Rename on the PC, before you copy, and fix the tag to match.

### Keep the tags in the header

Place `#voice`, `#sccvoice` and `#pcm` in the initial header before any other text or blank lines. Tags outside the header may be ignored with a warning. If K contains a note, include `#pcm`. A tag without a bank name selects `MUCOMPCM.BIN`.

### Don't let the transfer touch the text

Line endings and character encoding both matter if you plan to compare a build byte-for-byte later. Transfer as binary where you can.

---

## Step 5 — Work on the MSX

### DOS on MSX1 or later

In the `MUCs` sample folder containing `SONG.MUC`, try the following commands. Use a writable copy of the folder to protect any MUB you have already made.

```dos
MUCPLAY SONG.MUC
MUC2MUB SONG.MUC /P
MUBPLAY SONG.MUB
```

`/P` embeds the PCM bank. Without it, keep the tagged PCM file alongside the MUB. To try a song without Makoto, use the [internal PSG example](MSX-Targets).

### Editing or viewing on MSX2 or later

```text
MUCEDIT SONG.MUC
```

Then, inside the editor: <kbd>F1</kbd> <kbd>2</kbd> to compile → read the result → <kbd>F1</kbd> <kbd>3</kbd> to play. <kbd>Ctrl</kbd>+<kbd>S</kbd> saves when you like what you hear.

For read-only access, run `MUCVIEW SONG.MUC`. Both programs call MUCPLAY. Use `F1 → 2` to compile, `F1 → 3` to play and `F1 → 4` to export a MUB. Answer `Y` to include the PCM bank. Update `MUCPLAY.COM` and `MUCPLAY.MXR` together even if you keep your v1.5.3 editor and viewer.

You do **not** need to save before compiling — the editor compiles the buffer in memory. But saving and compiling are different actions, and so is playing; see the [MUCEdit manual](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEditE.md) if that distinction is new.

For a whole album at once, `MUC2MUB` converts one `.MUC` per run from a DOS batch file, with no session and no playback — and it accepts sources up to 64 KiB, where the editor holds up to 60,000 bytes after newline normalization.

---

## Step 6 — Iterating

What you have to redo depends on what you changed:

| You changed | Redo |
|---|---|
| Notes, tempo, expression in the MML | Compile, play |
| An **inline** `@n:{...}` voice | Compile, play — it lives in the `.MUC` |
| A voice in the **library** file | Re-copy `VOICE.DAT` to the MSX, then compile |
| A sample in the PCM bank | Rebuild the bank on the PC, re-copy it, then compile |
| Nothing — you just reopened the file | Compile before playing; `Play` uses the last compile, not the current text |

The last row catches everyone once. Edit, press play, hear the old version, conclude the editor is broken. It isn't — nothing was compiled in between.

---

## Common traps, in one place

| Symptom | Usually |
|---|---|
| FM parts sound wrong, no error | Wrong `VOICE.DAT` picked up — check the working directory, and the 8.3 name |
| `19 PCM file in #pcm tag not found` | Check the current directory and the bank name. A bare `#pcm` looks for `MUCOMPCM.BIN`. |
| `20 K part needs a #pcm tag` | K has a note. Put `#pcm` in the header. |
| Song plays but a part is missing | Check for a missing-chip warning, then check that the uppercase part starts in column 1 followed by a space or tab. Leading whitespace disables the music row. |
| A MUB needs its PCM bank | Keep the tagged bank beside the MUB, or embed it with `MUC2MUB SONG.MUC /P`. |
| Edits don't take effect | Compiled? And if you edited on the PC, did you re-copy the `.MUC`? |

**MUB save errors** (MUC2MUB and MUCPLAY `/MUB`) — The compiler still writes and closes a temporary file, backs up the old MUB, then installs the new one. For each error below, both return DOS status 1. Before retrying, keep separate copies of the MUB and any remaining `M2MTEMP.$$$` and `M2MBACK.$$$` files.

| Message | What failed and what remains |
|---|---|
| `Cannot close output file` | The temporary file could not be closed. The old MUB has yet to be replaced. |
| `Cannot rename output file` | The old file could not be renamed as a backup or the new one could not take its final name. If restoration also failed, the original remains in `M2MBACK.$$$`. |
| `Cannot delete backup file` | The new MUB already has its final name. The backup of the old file remains. |

**Sunrise IDE** — The Nextor 2.0.1 kernel may reject renames during batch execution. We recommend the tested 2.1.4 kernel for batch conversion. On 2.0.1, let the batch finish and run the command directly at the DOS prompt.
