# MucoMSX v1.5.1-Stable release notes

1 December 2026 · [English](Release-Update-261201) · [한국어](Release-Update-261201-ko) · [日本語](Release-Update-261201-ja)

## Compiling

An MSX chip or SCC row can now call a macro before the first explicit chip extension command. The compiler recognizes extension commands inside the macro, so there is no need to reorder the rows. Installing the updated MUCPLAY also fixes compilation from MUCEDIT and MUCVIEW. The release regression test produced byte-identical MUBs for all 1,128 previously compiling samples.

## Playback

On MSX-MUSIC rows in songs using chip extensions, a tie (`&`) or `M` vibrato crossing a pitch block boundary now keeps the correct octave. The players clear the volume of all three MSX PSG channels when playback stops and before the next song starts, preventing notes from carrying over.

## MUBScope and MUCScope

Channel note names follow sounding pitch (C4 = 261.6 Hz). Supported mixed-chip songs show their active channels on one page. Restarting in LOOP mode clears the channel and spectrum displays. Each drum indicator lights immediately after its instrument label. A standard 3.58 MHz Z80 uses the browser screen during playback.

## Installation and use

Install the matching COM and MXR from this release for each of MUC2MUB, MUCPLAY and MUBPLAY. Use the respective release packages for the two scopes. [Toolchain usage guide](Release-Update-261122)
