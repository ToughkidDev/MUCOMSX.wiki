# 2026年11月22日版ツールチェーンの使い方

[English](Release-Update-261122) · [한국어](Release-Update-261122-ko) · [日本語](Release-Update-261122-ja)

## インストール

5本のCOMファイルを同じフォルダーに展開します。MUC2MUB・MUCPLAY・MUBPLAYには同じ配布版の同名MXRファイルを添えます。MUCEDITとMUCVIEWはMUCPLAYを呼び出します。ZIPの `MUCs` にはMUCが53曲、`MUBs` にはコンパイル済みのMUBが49曲入っています。付属の音色・PCMファイルは曲のフォルダーに置きます。

## DOSから演奏・コンパイルする

MSX-DOS 2またはNextorで曲のディレクトリーへ移り、目的に合うコマンドを実行します。楽譜にはMUCPLAY、コンパイル済みファイルにはMUBPLAYを使います。MUC2MUBはMakotoがなくてもコンパイルできます。両プレイヤーの演奏には、PSGだけの曲でもMakoto（YM2608）が必要です。

```text
MUCPLAY SONG.MUC
MUC2MUB SONG.MUC /P
MUBPLAY SONG.MUB /L2
```

`#voice` と `#pcm` にはDOSの8.3形式のファイル名を指定します。長い名前はエラー21になります。外部PCMを使う場合はバンクをMUBと同じフォルダーに置きます。MUBに組み込むにはコンパイル時に `/P` を付けます。

## Multi Menteから開く

MSX2以降ではMMRET.DATに次の2行を追加します。拡張子とコマンドの間にはタブを1個入れます。RETURNでMUCは読み取り専用ビューアーで開き、MUBは演奏を開始します。MUCも直接演奏する場合は1行目のコマンドを `MUCPLAY $C` にします。

```text
.MUC	MUCVIEW $C
.MUB	MUBPLAY $C
```

MUCVIEWでは **F1, 2** でコンパイル、**F1, 3** で演奏、**F1, 4** でMUBを書き出します。書き出す前にコンパイルし、PCMを含めるか選びます。**F1, Q** でMMまたはDOSに戻ります。楽譜の編集にはMUCEDITを使います。MSX1では上記のコマンドラインツール3本を使えます。

## テンポと繰り返し

MSX1では50 Hz機・60 Hz機ともにMakotoのYM2608 Timer Bを演奏の基準にします。MUBPLAYは対応するPanasonic MSX2+で5.37 MHz、turbo RでR800に起動直後から切り替え、曲の読み込みとPCM転送も高速化します。これらの機種では `/N` が起動前のCPU設定を維持します。OCMでは `/N` 指定時も実行中はCPUが8.06 MHz、カートリッジスロットが3.58 MHzになります。終了時には元の設定に戻ります。

`/L2` は2回演奏します。ループするすべてのパートがそれぞれの反復位置を通過すると1回と数えます。ループしない曲は曲末で終了します。MUBScope・MUCScopeのONCEにも同じ数え方を使います。

FM音色・SCC波形・PCMバンクの編集とVGM保存にはMUCPlaygroundを使います。MSXのツールではMUBを書き出します。

[MUCVIEW](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCView/MUCViewJ.md) · [MSXチップ拡張コマンド](https://github.com/ToughkidDev/MUCOMSX/blob/main/MucoMSXExtension/readme.ja.md) · [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) · [変更履歴](https://github.com/ToughkidDev/MUCOMSX/blob/main/shared/docs/RELEASE_NOTES.md)
