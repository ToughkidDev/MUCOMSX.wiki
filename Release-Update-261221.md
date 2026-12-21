# MucoMSX v1.6.0-Stable release notes

21 December 2026 · [English](Release-Update-261221) · [한국어](Release-Update-261221-ko) · [日本語](Release-Update-261221-ja)

With v1.6 you can play a song written for the built-in MSX PSG without a Makoto cartridge. If a song uses several chips, you hear the parts for the chips you have. **Both Scope players now require an MSX2 or later.** MUC2MUB, MUCPLAY and MUBPLAY still run on MSX1.

## Downloads

| [MucoMSX - v1.6.0-Stable](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.0) | Contents | SHA-256 |
|---|---|---|
| [MucoMSX_261221.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.0/MucoMSX_261221.zip) | 5 COM, 3 MXR, 53 MUC and 53 MUB | `49e70bc7f1b225dc435264230e997799a882f24c5a244f1f10d73aa3471af8b6` |
| [MucoMSX_Docs_261221.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.0/MucoMSX_Docs_261221.zip) | Manuals and offline wiki in English, Korean and Japanese | `ca8ac7f9e8c47582e7f9d81aa17bc0cd67cda06254738b78a5617118f29d86c4` |
| [MUCSCOPE_261221.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.0/MUCSCOPE_261221.zip) | [MUCScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCScope/MUCScope_User_Guide_EN.md) · MSX2 or later · 53 MUC + 4 MUB | `c10a149d8fd96ebd750e06a463e70c29822bb530d45ca48db919496883257c47` |
| [MUBSCOPE_261221.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.0/MUBSCOPE_261221.zip) | [MUBScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUBScope/MUBScope_User_Guide_EN.md) · MSX2 or later · 49 MUB | `8513c52ea49409fb43a5bfce66d371fdeb1446591f42cd02a867d8d1445e4024` |

## At a glance

| Item | v1.5.3-Stable | v1.6 |
|---|---|---|
| MUCPLAY or MUBPLAY without Makoto | Even PSG-only songs would not start | A warning appears and the song plays |
| MSX1 with Makoto | Calculate and output each tick on Timer B | Calculate ahead and use Timer B to send queued data |
| Shuffle `s` with `&`, `^` or `{ }` | Some durations skipped both the adjustment and the switch to the next sign | Each duration takes its turn in the alternating pattern |
| Shuffled duration outside 1–255 ticks | A part could end early or a note could have the wrong length | Compile error 1, `Invalid parameter` |
| Same-pitch tie after a slide | Could extend the preceding note or drop notes | Extends the slide |
| Stop key while `Buffer` is displayed | Could wait until the buffer filled | Checked until just before the first output |
| Minimum machine for both Scope players | MSX1 | **MSX2** |
| Changing folder or drive in a Scope player | Only a standard Z80 paused playback | Every supported machine pauses and resumes at the same position |
| MUB save errors | A rename failure could appear as a close failure | Separate messages for closing, renaming and deleting the backup |
| Programs that changed | | MUC2MUB, MUCPLAY, MUBPLAY, MUBScope, MUCScope |
| Bundled MUBs | 53 files | All 53 rebuilt from the included MUC sources with v1.6 |
| Unchanged | | MUCEDIT and MUCVIEW executables, MUC sources, voice and PCM files, skins |

## Changes

- **Sample MUBs** — All 53 were rebuilt from the included MUC files with v1.6 `MUC2MUB`. Using `/P` embedded the banks in the 44 songs that use PCM. Each Scope package includes the same MUBs as the corresponding toolchain folder.
- **Differences from earlier samples** — The leading space on line 18 of `stk004` disables part G. Ten former MUB8 files now compile to muPb. Their FM pitch register values differ from those in the previous samples, including `bos010`.
- **Missing sound chips** (MUCPLAY, MUBPLAY and both Scope players) — If a song uses OPNA, PSG and SCC+ and only Makoto is missing, the PSG and SCC+ parts play in time. The player still reads the commands and durations for the missing parts. If none of the chips the song uses are available, the song advances in silence.
- **Reading the warnings** — MUCPLAY and MUBPLAY display `Makoto (OPNA) not detected.` at startup if Makoto is absent. When a song first requests an unavailable OPLL or SCC, you see `MSX-MUSIC (OPLL) not detected.` or `SCC/SCC+ not detected.`. The Scope players list only missing chips the song uses, for example `NOT DETECTED OPLL SCC` before the title. Playback continues without waiting for a key.
- **Extended SSG waveforms** — With `#SSGExtend On`, if neither SCC nor SCC+ is detected but Makoto is available, parts D, E and F play through the standard SSG. Extended waves use SCC hardware. Noise and hardware envelopes use Makoto. MSXD, MSXE and MSXF still use the built-in PSG.
- **Shuffle and note lengths** (MUC2MUB, MUCPLAY and MUCScope) — The alternating adjustment now includes same-pitch ties with `&` and length extensions with `^`. A braced portamento takes one adjustment after its duration is known. Rests leave the next sign unchanged. Each example starts with `C96 l16 s1`. The numbers are note lengths in ticks.

  | Score | v1.5.3-Stable | v1.6 |
  |---|---|---|
  | `{f8g} d+` | 12, 7 | 13, 5 |
  | `c&c d c` | 13, 5, 7 | 12, 7, 5 |
  | `c8^8 d c` | 25, 5, 7 | 24, 7, 5 |

- **Shuffle range check** — In `C96 l32 s3 c d` the second note would last zero ticks. Zero marks the end of a part in a MUB, so the compiler reports error 1. Reducing the shuffle to `s2` gives 5 and 1 ticks. Negative shuffle such as `s-1` still works when the resulting durations are in range.
- **Ties after portamento** — Even without shuffle, the final `f` of `c {f8f+}& f` could extend the earlier `c`. A combined length of 128 ticks or more could drop both the preceding note and the slide. The fix moves 12 ticks from the preceding note to the slide in parts B, E and H of *Black Bird* “05 Violence Energy”. It restores the missing 48-tick note and slide in parts B, F and H of “08 Danbai”.
- **Playback on a standard Z80** (MUCPLAY and MUBPLAY) — The players skip repeated checks for empty parts and effects the song has yet to use. They read songs under 64 KiB spanning two to four mapper segments in one slot more efficiently. MUBPLAY skips page traversal for eligible single-page `muPb0100` songs. MUCPLAY now uses the fast software FM LFO routine from MUBPLAY.
- **Sound chip writes** — The players skip redundant OPNA SSG volume writes and keep writes that restart an envelope even when the value is unchanged. They also preserve a raw `y` write of 255 that could previously be lost. The players also check for scheduled output while processing groups of OPLL rhythm and effect commands.
- **FM ties and ADPCM** (MUCPLAY, MUBPLAY and both Scope players) — Changing pitch across a tie now preserves the software FM LFO counter. At the start of ADPCM playback, internal base levels 250–255 become zero before any per-voice adjustment. The range of `v` in a score is unchanged.
- **MSX1 and turbo R** — On MSX1 with Makoto, Timer B schedules output from the queue. The players fall back to direct output if they cannot allocate a mapper segment for it. On turbo R they also check the 4 kHz timer during lengthy voice changes and page reads so that notes already due can play.
- **Starting, stopping and switching songs** (MUCPLAY and MUBPLAY) — The players check the stop key once more after `Buffer 100%` and before the first output. Stopping there leaves the first note silent and the DOS keyboard buffer clear. At a song change the players reset the level and release of all 24 OPNA FM operators before key-off so a sustained note cannot carry into the next song.
- **Ending a loop** — For paged songs the players check the end condition on the tick that reaches the `/L<n>` count. In the `/L2` test of *Fantasy Zone II DX* “27 L or R? [Ranking B]”, the song now ends at tick 1,635. It could previously run 2–5 ticks longer depending on playback order. Parts without `L` still get to finish.
- **Continuous playback in both Scope players** — Fixed a stall when an empty queue switched to direct output. On faster CPUs a full queue could send FM key-off too early and leave a long gap. Also fixed an interrupt during a mapper switch that could overwrite the score in memory.
- **Opening notes and chords in both Scope players** — Songs using MSX chip extensions can also use the queue with Makoto. The players prepare some display data before the first note and group short SCC+ writes to reduce slot changes. They also restore the interrupt state after SCC writes to avoid delaying the next output. On a standard Z80 they send the notes of a chord in order, then save the values needed to restore playback after a pause.
- **Tone and volume in the Scope players** — Both players set the MSX-MUSIC drum pitches before the first beat of an `MSXG` part. MUCScope now applies volume changes that could be lost on MSX-MUSIC channel 6 after a voice change. On a standard Z80 both players now restore FM level and pan and SSG level correctly after a pause, a speed change or a fade.
- **Scope controls** — Key input comes first, followed by playback and screen updates. Busy frames can skip a redraw. Moving the cursor or paging with `+` and `-` keeps the song playing. Folder and drive changes discard all keys pressed during the switch, including `Esc`, `←` and `Backspace`. In full-screen mode, switching between channels and spectrum with `Tab` or changing chip pages with `Shift+Tab` or `C` also pauses playback and discards keys pressed during the switch. Speed, fade and playback state return afterwards. A song you paused stays paused.
- **DOS exit status** — Run directly from DOS, MUCPLAY and MUBPLAY return 0 on a normal end or key stop and 1 on file, format, compilation or playback startup errors. A missing-chip warning alone still gives 0. A call from MUCEDIT or MUCVIEW returns to that program.
- **MUB save errors** (MUC2MUB and MUCPLAY `/MUB`) — The compiler still writes and closes a temporary file, backs up the old MUB, then installs the new one. For each error below, both return DOS status 1. Before retrying, keep separate copies of the MUB and any remaining `M2MTEMP.$$$` and `M2MBACK.$$$` files.

  | Message | What failed and what remains |
  |---|---|
  | `Cannot close output file` | The temporary file could not be closed. The old MUB has yet to be replaced. |
  | `Cannot rename output file` | The old file could not be renamed as a backup or the new one could not take its final name. If restoration also failed, the original remains in `M2MBACK.$$$`. |
  | `Cannot delete backup file` | The new MUB already has its final name. The backup of the old file remains. |

## Installing for the first time

No earlier version is required. Follow these steps and skip “Updating” below.

1. **What you need** — MSX-DOS 2 (tested with 2.20) or Nextor, at least 512 KiB of mapper RAM and storage such as an SD card or HDD. MUCEDIT and MUCVIEW need an MSX2 or later with an 80-column display. OPNA parts use Makoto (YM2608). For OPLL use built-in MSX-MUSIC or an FM-PAC. For SCC parts use the SCC or SCC+ the song calls for.
2. **Toolchain** — Copy the five COM and three MXR files from `MucoMSX_261221.zip` to one writable folder. If you use `A:\MUCOMSX`, add it to the search path with `PATH + A:\MUCOMSX`. Use DOS 8.3 names for files on the MSX.
3. **Try the samples** — Copy `MUCs` (53 songs) and `MUBs` (49 songs) with their subfolders. Four more MUB files are in the folder for `THE_SUPER_SHINOBI_MML_msPb0102_Improved` under `MUCs`. In the folder under `MUCs` that contains `BOS010.MUC`, run `MUCPLAY BOS010.MUC`, `MUC2MUB BOS010.MUC /P` and `MUBPLAY BOS010.MUB` in that order. To edit, run `MUCEDIT BOS010.MUC`. For read-only access use `MUCVIEW BOS010.MUC`.
4. **Scope players (optional)** — Extract `MUBSCOPE_261221.zip` or `MUCSCOPE_261221.zip`, giving each player its own folder. Keep the COM, MXR and BIN files together with the full `SKINS` tree. Run `MUBSCOPE` or `MUCSCOPE`.
5. **Manuals and voice editing** — Extract `MucoMSX_Docs_261221.zip` on a PC and open `START_HERE.md` or `index.html`. Edit FM voices, SCC waves and PCM in [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) and save the files alongside the MUC.

## Updating

1. Back up your scores and settings and exit MUCEDIT and MUCVIEW. Release any remaining session by running `MUCPLAY /RELEASE` with the **old** version.
2. Replace all three pairs from `MucoMSX_261221.zip` together. Keep `MUCPLAY.COM` with `MUCPLAY.MXR`, `MUBPLAY.COM` with `MUBPLAY.MXR`, and `MUC2MUB.COM` with `MUC2MUB.MXR`. `MUCEDIT.COM` and `MUCVIEW.COM` are unchanged from v1.5.3-Stable. They use the new MUCPLAY for compilation, playback and EXPMUB.
3. On **MSX2 or later**, replace all COM, MXR and BIN files of each Scope player from its own ZIP. You can keep your skins. Back up any samples you edited before replacing the 49 MUBs in `MUBs` and the four in `MUCs`.
4. **Which scores to recompile** — Rebuild MUBs from the original scores if they combine shuffle `s` with same-pitch ties `&`, length extensions `^` or braced portamento. Recompile a score with a same-pitch tie after a slide **even without shuffle**. Playing an existing MUB leaves its encoded durations unchanged.
5. For versions earlier than v1.5.3-Stable, also check the notes on FM voices, `@255` and `#pcm` in the [v1.5.3-Stable update guide](Release-Update-261212).

## Requirements and known limits

- **MSX1** — Both Scope players display a message and exit on a key press. If Makoto is unavailable, MUCPLAY and MUBPLAY use vertical blanking (VBlank, 50/60 Hz). Several ticks can fall in one video frame during fast passages.
- **Scope display and speed** — A standard Z80 (3.58 MHz) shows only the file browser. Supported Panasonic models in Z80B mode (5.37 MHz) and the turbo R in R800 mode use the full display. Use `/N` to disable automatic acceleration on those machines. Filling the queue may delay the first sound. Heavy passages or a switch to direct output can still cause brief delays.
- **Sunrise IDE** — The Nextor 2.0.1 kernel may reject renames during batch execution. We recommend the tested 2.1.4 kernel for batch conversion. On 2.0.1, let the batch finish and run the command directly at the DOS prompt.
- **OCM and WebMSX** — OCM uses an 8.06 MHz CPU clock and a 3.58 MHz slot clock even with `/N`. Starting in standard or Turbo Pana mode can change the saved custom speed to level 7. For SCC+ with the internal SD in WebMSX, start with `?MACHINE=OCM&OCM_DIP_SW=136`. If OCMMFR reports write errors, save to the internal SD. If the audio clips, try adding `&VOL=0.4` to the URL.

For changes by date, see `shared/docs/RELEASE_NOTES.md` in the documentation ZIP. For keys and display modes, see `MUCScope_User_Guide_EN.md` and `MUBScope_User_Guide_EN.md` in the respective Scope ZIPs.

---

[Home](Home) · [Workflow](Workflow) · [Limits and specs](Limits-and-Specs)
