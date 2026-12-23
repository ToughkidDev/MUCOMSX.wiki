# MucoMSX v1.6.1-Stable release notes

24 December 2026 · [English](Release-Update-261224) · [한국어](Release-Update-261224-ko) · [日本語](Release-Update-261224-ja)

**If you compiled a mixed OPNA and MSX extension score with an earlier version**, keep its source and recompile it to check the size. This update cannot repair an already damaged MUB. Existing valid MUBs and commands remain supported.

## Downloads

| [MucoMSX - v1.6.1-Stable](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.1) | Contents | SHA-256 |
|---|---|---|
| [MucoMSX_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MucoMSX_261224.zip) | 5 COM, 3 MXR, 53 MUC and 53 MUB | `d7e9b94b4797e308c55129ebcb3a0c9052beb476f776e444e17d52e4925006bb` |
| [MucoMSX_Docs_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MucoMSX_Docs_261224.zip) | Manuals and offline wiki in English, Korean and Japanese | `4de7586368a228cde1fd40357bc2f1b11c4f61df26d41a8fb57ac159898c4e3b` |
| [MUCSCOPE_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MUCSCOPE_261224.zip) | [MUCScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCScope/MUCScope_User_Guide_EN.md) · MSX2 or later · 53 MUC + 4 MUB | `603a8760665022448731a31b14eff93c2d4f71fa22b156f24e525b42f5cd7af1` |
| [MUBSCOPE_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MUBSCOPE_261224.zip) | [MUBScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUBScope/MUBScope_User_Guide_EN.md) · MSX2 or later · 49 MUB | `2f42556aac511acdbdaa0f2be916965ce662470cc27dbd91efe5fadadd08f19b` |

## At a glance

| Item | v1.6 | v1.6.1 |
|---|---|---|
| Mixed DATA at or above 16,384 bytes | Could save a corrupt MUB | Stops before saving with error 18 |
| PSG mixer initialization | Some tones were muted | Restores the tones specified in the score |
| Output queue engine code area in all four players | 2 KiB | 4 KiB |

## Changes

- **Compilation and saving** — The final size check includes directory entries, voices and end markers after merging the OPNA data and MSX music object. Mixed DATA can occupy up to 16,383 bytes. The separate limit for the MSX object is 4,096 bytes including shared voices. Neither limit applies to the size of the source MUC or the entire MUB file.
- **Handling errors** — If you see `Mix >=16KiB` and error 18, shorten or split the score. The error covers the whole song, so there is no specific line number. MUC2MUB returns DOS status 1 and leaves any existing output untouched. Batch jobs should check for success before playing the file to avoid using a stale MUB.
- **PSG and FM** — Fixed a PSG mixer initialization issue that muted tones in some songs. Reduced note spacing errors when FM voice setup and key-ons coincide on the first tick. The larger queue engine code area in MUCPLAY, MUBPLAY, MUCScope and MUBScope does not double event capacity.
- **Samples** — All 53 sources were compiled with this release’s MUC2MUB using `/P`. Find 49 MUBs under `MUBs` and four under `MUCs`. Of the 53 files, 44 include PCM banks. Lines beginning with spaces remain inactive.

## Installing for the first time

No earlier version is required. Follow these steps and skip “Updating” below.

1. **What you need** — MSX-DOS 2 or Nextor, at least 512 KiB of mapper RAM and storage such as an SD card or HDD. MUCEDIT and MUCVIEW need an MSX2 or later with an 80-column display. OPNA parts use Makoto (YM2608). For OPLL use built-in MSX-MUSIC or an FM-PAC. For SCC parts use the SCC or SCC+ the song calls for.
2. **Toolchain** — Copy the five COM and three MXR files from `MucoMSX_261224.zip` to one writable folder. If you use `A:\MUCOMSX`, add it to the search path with `PATH + A:\MUCOMSX`. Use DOS 8.3 names for files on the MSX.
3. **Try a sample** — Copy `MUCs` and `MUBs` with their subfolders. Run `DIR` in a song folder and replace `SONG` with the actual name. Play the source with `MUCPLAY SONG.MUC`, or run `MUC2MUB SONG.MUC /P` followed by `MUBPLAY SONG.MUB`. Use `MUCEDIT SONG.MUC` to edit or `MUCVIEW SONG.MUC` to open it read-only.
4. **Scope players (optional)** — Extract `MUBSCOPE_261224.zip` or `MUCSCOPE_261224.zip`, giving each player its own folder. Keep the COM, MXR and BIN files together with the full `SKINS` tree. Run `MUBSCOPE` or `MUCSCOPE`.
5. **Manuals and voice editing** — Extract `MucoMSX_Docs_261224.zip` on a PC and open `START_HERE.md` or `index.html`. Edit FM voices, SCC waves and PCM in [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) and save the files alongside the MUC.

## Updating

1. Back up your scores and settings and exit MUCEDIT and MUCVIEW. Release any remaining session by running `MUCPLAY /RELEASE` with the **old** version.
2. Replace all three pairs from `MucoMSX_261224.zip` together. Keep `MUCPLAY.COM` with `MUCPLAY.MXR`, `MUBPLAY.COM` with `MUBPLAY.MXR`, and `MUC2MUB.COM` with `MUC2MUB.MXR`. `MUCEDIT.COM` and `MUCVIEW.COM` are unchanged from v1.6. They use the new MUCPLAY for compilation, playback and EXPMUB.
3. On **MSX2 or later**, replace all COM, MXR and BIN files of each Scope player from its own ZIP. You can keep your skins. Back up any samples you edited before replacing the 49 MUBs in `MUBs` and the four in `MUCs`.
4. **When upgrading from a version older than v1.6** — Rebuild MUBs from the original scores if they combine shuffle `s` with same-pitch ties `&`, length extensions `^` or braced portamento. Recompile a score with a same-pitch tie after a slide **even without shuffle**. Playing an existing MUB leaves its encoded durations unchanged.
5. For versions earlier than v1.5.3-Stable, also check the notes on FM voices, `@255` and `#pcm` in the [v1.5.3-Stable update guide](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.5.3-Stable).

## Requirements and known limits

- **MSX1** — Both Scope players display a message and exit on a key press. If Makoto is unavailable, MUCPLAY and MUBPLAY use vertical blanking (VBlank, 50/60 Hz). Several ticks can fall in one video frame during fast passages.
- **Scope display and speed** — A standard Z80 (3.58 MHz) shows only the file browser. Supported Panasonic models in Z80B mode (5.37 MHz) and the turbo R in R800 mode use the full display. Use `/N` to disable automatic acceleration on those machines. Filling the queue may delay the first sound. Heavy passages or a switch to direct output can still cause brief delays.
- **Sunrise IDE** — The Nextor 2.0.1 kernel may reject renames during batch execution. We recommend the 2.1.4 kernel for batch conversion. On 2.0.1, let the batch finish and run the command directly at the DOS prompt.
- **OCM and WebMSX** — OCM uses an 8.06 MHz CPU clock and a 3.58 MHz slot clock even with `/N`. Starting in standard or Turbo Pana mode can change the saved custom speed to level 7. For SCC+ with the internal SD in WebMSX, start with `?MACHINE=OCM&OCM_DIP_SW=136`. If OCMMFR reports write errors, save to the internal SD. If the audio clips, try adding `&VOL=0.4` to the URL.

For changes by date, see `shared/docs/RELEASE_NOTES.md` in the documentation ZIP. For keys and display modes, see `MUCScope_User_Guide_EN.md` and `MUBScope_User_Guide_EN.md` in the respective Scope ZIPs.

## Related pages

[MUC2MUB](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUC2MUB) · [MUCPLAY](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUCPlay) · [MUBPLAY](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUBPlay) · [MUCScope](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUCScope) · [MUBScope](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUBScope)

[v1.6.0-Stable](Release-Update-261221) · [Wiki](Home)
