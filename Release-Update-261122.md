# 22 November 2026 toolchain guide

[English](Release-Update-261122) · [한국어](Release-Update-261122-ko) · [日本語](Release-Update-261122-ja)

## Install the tools

Unpack the five COM files together. Keep MUC2MUB, MUCPLAY and MUBPLAY beside their matching MXR files. MUCEDIT and MUCVIEW call MUCPLAY. The ZIP includes 53 MUC scores under `MUCs` and 49 compiled songs under `MUBs`. Keep each song’s instrument and PCM banks with it.

## Play or export a song

From MSX-DOS 2 or Nextor, change to the song’s directory and run one of the commands below. Use MUCPLAY for a score and MUBPLAY for a compiled file. MUC2MUB runs without Makoto. Both players require the Makoto YM2608 cartridge, including for PSG-only songs.

```text
MUCPLAY SONG.MUC
MUC2MUB SONG.MUC /P
MUBPLAY SONG.MUB /L2
```

Give `#voice` and `#pcm` DOS 8.3 filenames. A longer name produces error 21. Without `/P`, keep the external PCM bank beside the MUB for playback. With `/P`, MUC2MUB embeds the bank.

## Browse from Multi Mente

On MSX2 or later, enter the following associations in MMRET.DAT using a literal tab. RETURN opens a score in the read-only viewer or plays a compiled song. For direct MUC playback, substitute `MUCPLAY $C` on the MUC line.

```text
.MUC	MUCVIEW $C
.MUB	MUBPLAY $C
```

In MUCVIEW press **F1, 2** to compile, **F1, 3** to play and **F1, 4** to export MUB. Export requires a compiled score and prompts for PCM inclusion. **F1, Q** returns to MM or DOS. Use MUCEDIT to change the score. On MSX1, use the three command-line tools.

## Timing and repeats

MSX1 playback follows Makoto’s YM2608 Timer B on 50 Hz and 60 Hz machines. MUBPLAY now switches at startup to 5.37 MHz on supported Panasonic MSX2+ models or to R800 on turbo R, covering the song read and PCM upload. On these machines `/N` keeps the caller’s CPU setting. OCM uses its own 8.06 MHz CPU and 3.58 MHz cartridge-slot setting during operation, including with `/N`. The original settings are restored on exit.

`/L2` requests two passes. A pass counts once every looping part has reached its repeat point. Non-looping songs play to their end. MUBScope and MUCScope use the same pass rule for ONCE.

Use MUCPlayground to edit FM voices, SCC waves and PCM banks or save VGM. The MSX tools export MUB.

[MUCVIEW](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCView/MUCViewE.md) · [MSX chip commands](https://github.com/ToughkidDev/MUCOMSX/blob/main/MucoMSXExtension/readme.md) · [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) · [Release notes](https://github.com/ToughkidDev/MUCOMSX/blob/main/shared/docs/RELEASE_NOTES.md)
