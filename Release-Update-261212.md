# MucoMSX v1.5.3-Stable release notes

12 December 2026 · [English](Release-Update-261212) · [한국어](Release-Update-261212-ko) · [日本語](Release-Update-261212-ja)

## Compiling

A song can use up to 96 distinct FM voices instead of 32. The 97th voice gives error 4 "Too many voices (maximum 96)". The voice table and header of the MUB are laid out as in mucomDotNET. When MUCEDIT or MUCVIEW compiles a song with more than 32 voices again, it compiles from the start instead of using the quick recompile.

`@255` in an FM part is now error 1 "Invalid parameter". Earlier versions could not tell `@255` from an empty voice slot, and another voice sounded in its place. Define the voice under another number.

A MUB in a packed note format (msPb0103 to 010A) now keeps `#pcm`, `#composer`, `#author` and `#comment` in its tag area. Such a MUB made earlier without `/P` could not find its PCM file, and the ADPCM part stayed silent. The music data is the same.

## Playback

The players keep the first 32 voices in memory as before and read voice 33 and later from the song data when needed, so they use no more memory. **Play a MUB with 33 or more voices with the players of v1.5.3-Stable or later.**

MSXD, MSXE and MSXF rows without `?` extension commands write only the values that changed, with the same sound. The tick takes about a third less time at 3.58 MHz, and the software LFO (`M`) of these rows runs faster. The LFO of FM parts and OPNA SSG parts is unchanged. MUBPLAY and MUCPLAY fill their output buffer by bytes before they play, so short songs start a little sooner and long songs a little later.

When `/L<n>` or play-once reaches its count while a part without a loop point (`L`) is still playing, the song goes on until that part ends. A jingle whose music parts have no `L` while only its tempo part loops no longer stops in less than a second.

## MUBScope and MUCScope

Both scope players get the changes above. MUBScope no longer shows `NO PCM FILE` for a song that does not use the K (ADPCM) part. Keys pressed while MUBScope loads a song are dropped when the load ends (`Esc` is kept); press the key again once the song has started.

## Installation and use

Replace MUBPLAY, MUCPLAY and MUC2MUB together with the MXR from the same ZIP. MUCEDIT and MUCVIEW are unchanged and get the changes through MUCPLAY. For the scope players, replace all COM, MXR and BIN modules; the skins are unchanged. Most songs and MUBs need no rebuild: change `@255` to another number, and compile again a packed-format MUB made without `/P` that needs its `#pcm` file. First-time installation and the downloads are in the [v1.5.3-Stable update guide](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.5.3-stable). [Toolchain usage guide](Release-Update-261122)
