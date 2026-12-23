# MucoMSX v1.6.1-Stable の変更点

2026年12月24日 · [English](Release-Update-261224) · [한국어](Release-Update-261224-ko) · [日本語](Release-Update-261224-ja)

**OPNA と MSX 拡張パートを併用する曲**を旧版でコンパイルした場合は、元の MUC を保管し、新版で再コンパイルして容量を確認してください。すでに破損した MUB は自動修復されません。正常な既存の MUB とコマンドは引き続き使用できます。

## ダウンロード

| [MucoMSX - v1.6.1-Stable](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.1) | 内容 | SHA-256 |
|---|---|---|
| [MucoMSX_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MucoMSX_261224.zip) | COM 5本、MXR 3本、MUC 53曲、MUB 53曲 | `d7e9b94b4797e308c55129ebcb3a0c9052beb476f776e444e17d52e4925006bb` |
| [MucoMSX_Docs_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MucoMSX_Docs_261224.zip) | 日本語・英語・韓国語のマニュアルとオフラインWiki | `4de7586368a228cde1fd40357bc2f1b11c4f61df26d41a8fb57ac159898c4e3b` |
| [MUCSCOPE_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MUCSCOPE_261224.zip) | [MUCScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCScope/MUCScope_User_Guide_JA.md) · MSX2以降 · 53 MUC + 4 MUB | `603a8760665022448731a31b14eff93c2d4f71fa22b156f24e525b42f5cd7af1` |
| [MUBSCOPE_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MUBSCOPE_261224.zip) | [MUBScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUBScope/MUBScope_User_Guide_JA.md) · MSX2以降 · 49 MUB | `2f42556aac511acdbdaa0f2be916965ce662470cc27dbd91efe5fadadd08f19b` |

## ひと目でわかる変更

| 項目 | v1.6 | v1.6.1 |
|---|---|---|
| 混合 DATA が 16,384 バイト以上の場合 | 破損した MUB を保存する可能性あり | 保存前にエラー 18 で停止 |
| PSG ミキサーの初期化 | 一部の曲でトーンが鳴らない | 楽譜で指定したトーンを再生 |
| 4 種類のプレーヤーの出力キューのコード領域 | 2 KiB | 4 KiB |

## 変更点

- **コンパイルと保存** — OPNA データと MSX 音楽オブジェクトを結合後、ディレクトリ、音色、終端を含めて検査します。混合 DATA の上限は 16,383 バイトです。MSX 音楽オブジェクト単体では共有音色を含めて 4,096 バイトまでです。どちらも MUC や完成した MUB 全体のファイルサイズとは異なります。
- **エラーへの対処** — `Mix >=16KiB` とエラー 18 が表示されたら、曲を短くするか分割してください。曲全体のサイズに関するエラーのため行番号は表示されません。MUC2MUB は DOS に終了コード 1 を返し、同名の既存ファイルを保持します。バッチ処理では古いファイルを再生しないよう、コンパイルの成功を確認してください。
- **PSG と FM** — 一部の曲で PSG のトーンが鳴らなくなるミキサーの初期化処理を修正しました。最初のティックに FM 音色設定とキーオンが集中する場合の発音間隔のずれを軽減しました。MUCPLAY、MUBPLAY、MUCScope、MUBScope のキューエンジンのコード領域を拡張しました。イベントの格納数が倍になるわけではありません。
- **サンプル** — 同梱の MUC 全 53 曲を本バージョンの MUC2MUB で `/P` を付けてコンパイルしました。MUB は `MUBs` に 49 曲、`MUCs` のサブフォルダーに 4 曲あり、計 44 曲が PCM バンクを内蔵しています。行頭に空白がある行は従来どおり演奏されません。

## 初めてインストールする場合

以前の版は必要ありません。以下の手順でインストールしたら、次の「更新方法」は飛ばしてください。

1. **必要なもの** — MSX-DOS 2またはNextor、512KiB以上のメモリーマッパーRAM、SDカードやHDDを用意します。MUCEDIT・MUCVIEWには80桁表示のできるMSX2以上が必要です。OPNAパートにはMakoto（YM2608）、OPLLには内蔵MSX-MUSICまたはFM-PAC、SCC系には曲に応じてSCCまたはSCC+を使います。
2. **ツールチェーン** — `MucoMSX_261224.zip` のCOM 5個とMXR 3個を、書き込み可能な同じフォルダーにコピーします。例えば `A:\MUCOMSX` に置く場合は `PATH + A:\MUCOMSX` で検索パスに追加します。MSXで使うファイル名はDOSの8.3形式にします。
3. **サンプルの実行** — `MUCs` と `MUBs` をサブフォルダーごとコピーします。曲のフォルダーで `DIR` を実行し、以下の `SONG` を実際のファイル名に置き換えてください。`MUCPLAY SONG.MUC` で直接演奏できます。コンパイルしてから演奏する場合は `MUC2MUB SONG.MUC /P`、`MUBPLAY SONG.MUB` の順に実行します。編集には `MUCEDIT SONG.MUC`、閲覧には `MUCVIEW SONG.MUC` を使います。
4. **スコープ（任意）** — `MUBSCOPE_261224.zip` と `MUCSCOPE_261224.zip` のうち使うものを、それぞれ専用のフォルダーに展開します。COM・MXR・BINと `SKINS` 以下の構成を保ち、`MUBSCOPE` または `MUCSCOPE` を実行します。
5. **説明書と音色編集** — PCで `MucoMSX_Docs_261224.zip` を展開し、`START_HERE.md` または `index.html` を開きます。FM音色・SCC波形・PCMは [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) で編集し、MUCと同じフォルダーに保存します。

## 更新方法

1. 楽譜と設定をバックアップしてMUCEDIT・MUCVIEWを終了します。残っているセッションは**交換前の版**の `MUCPLAY /RELEASE` で解放します。
2. `MucoMSX_261224.zip` の `MUCPLAY.COM` と `MUCPLAY.MXR`、`MUBPLAY.COM` と `MUBPLAY.MXR`、`MUC2MUB.COM` と `MUC2MUB.MXR` をそれぞれペアで交換します。`MUCEDIT.COM` と `MUCVIEW.COM` はv1.6と同じです。新しいMUCPLAYを使うとコンパイル・演奏・EXPMUBに変更が反映されます。
3. **MSX2以上**では両スコープのCOM・MXR・BINを各ZIPのものにまとめて交換します。既存のスキンは引き続き使えます。編集したサンプルは先にバックアップし、`MUBs` の49曲と `MUCs` 内のMUB 4曲を差し替えてください。
4. **v1.6 より前の版から更新する場合** — シャッフル `s` と、同音のタイ `&`、音長の延長 `^`、波括弧のポルタメントのいずれかを併用した曲は、元のMUCから作り直してください。ポルタメント直後に同音をタイでつないだ曲は、**シャッフルを使わない場合も**再コンパイルしてください。既存のMUBを再生するだけでは記録済みの音長は変わりません。
5. v1.5.3-Stableより古い版から更新する場合は、[v1.5.3-Stable更新ガイド](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.5.3-Stable) のFM音色、`@255`、`#pcm` に関する注意事項もご確認ください。

## 動作環境と既知の制限

- **MSX1** — 両スコープは案内を表示し、キーを押すと終了します。Makotoを検出できない場合、MUCPLAY・MUBPLAYは垂直帰線期間（VBlank、50/60Hz）を使います。速い箇所では1画面周期に複数のティックが集中することがあります。
- **スコープの画面と速度** — 通常のZ80（3.58MHz）はファイルブラウザーのみを表示します。対応Panasonic機のZ80B（5.37MHz）とturbo RのR800では全画面を使います。これらの機種では `/N` で自動加速を無効にできます。先読みのため最初の音まで少し待つ場合があります。負荷の高い箇所や直接出力に切り替わるときに一時的に遅れることがあります。
- **Sunrise IDE** — Nextor 2.0.1カーネルでは、バッチ実行中にファイル名の変更を拒否される場合があります。一括変換には2.1.4をお勧めします。2.0.1ではバッチ終了後にDOSプロンプトから直接実行してください。
- **OCM・WebMSX** — OCMでは `/N` の指定にかかわらずCPU 8.06MHz、スロット3.58MHzで動作します。標準またはTurbo Panaモードで開始すると保存済みのカスタム速度がレベル7に変わることがあります。WebMSXの内蔵SDでSCC+を使う場合は `?MACHINE=OCM&OCM_DIP_SW=136` で起動します。OCMMFRで書き込みエラーが出るときは内蔵SDに保存してください。音がひずむ場合はURLに `&VOL=0.4` を追加してみてください。

日付ごとの変更履歴は文書ZIPの `shared/docs/RELEASE_NOTES.md` にあります。スコープのキーと画面については、各ZIPの `MUCScope_User_Guide_JA.md` と `MUBScope_User_Guide_JA.md` をご覧ください。

## 関連ページ

[MUC2MUB](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUC2MUB) · [MUCPLAY](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUCPlay) · [MUBPLAY](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUBPlay) · [MUCScope](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUCScope) · [MUBScope](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUBScope)

[v1.6.0-Stable](Release-Update-261221-ja) · [Wiki](Home-ja)
