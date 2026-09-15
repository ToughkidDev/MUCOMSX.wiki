# ツールとリンク

🇺🇸 [English](Tools-and-Links) · 🇰🇷 [한국어](Tools-and-Links-ko) · ⬅ [ホーム](Home-ja)

---

## MUCOMSX本体

| | |
|---|---|
| [リポジトリ](https://github.com/ToughkidDev/MUCOMSX) | MSX側ツールの本体 |
| [説明書](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88) | MUCEdit、MUCPlay、MUC2MUB、MUBPlay — それぞれ韓国語・日本語・英語 |
| [リリース](https://github.com/ToughkidDev/MUCOMSX/releases) | 4つの`.COM`ファイルのビルド |
| [Issue](https://github.com/ToughkidDev/MUCOMSX/issues) | 質問、バグ報告、アイデア |
| [プロジェクトサイト](https://toughkiddev.github.io/MUCOMSX/) | 概要ページ |

---

## PC側

### MUCOM88 Windows

**[onitama.tv/mucom88](https://onitama.tv/mucom88/)** — ONION software

実際に必要なのはこれです。ほかに何も入れずに単独で動作し、**FM音色エディタ**と**PCMバンクの作成**機能はここにあります。MUCOMSXの利用者にとっては何より素材の工房です。音色を設計し、バンクを作り、コンパイルと転送を待つ代わりに数秒でアイデアを試聴できます。

### OpenMucom88 — ソースとドキュメント

**[github.com/onitama/mucom88](https://github.com/onitama/mucom88)**

上流のプロジェクトです。[Wiki](https://github.com/onitama/mucom88/wiki)がMUCOM88自体の正典リファレンスであり、[音色データと音色エディタ](https://github.com/onitama/mucom88/wiki/About-voice-data-files-and-voice-editor)、[ADPCMデータ](https://github.com/onitama/mucom88/wiki/About-ADPCM-data)、[MMLリファレンス](https://github.com/onitama/mucom88/wiki/MMLReference)のページがあります。

この Wiki と上流の Wiki で制限値が食い違う場合は、上流がMUCOM88を、こちらがMUCOMSXを述べていると考え、MUCOMSXの説明書で確かめてください。

### 元のプロジェクト

**[ancient.co.jp/~mucom88](https://www.ancient.co.jp/~mucom88/)** — Copyright Yuzo Koshiro 2018

MUCOM88の本拠地です。PC-8801のディスクイメージ、ALPHA-DOS、VoiceEditor、SDKがあります。

---

## 変換ツールと周辺ツール

### FM-SoundConvertor

**[github.com/DM-88/FM-SoundConvertor](https://github.com/DM-88/FM-SoundConvertor)**

MUCOM88、FMP、PMD、VOPMのあいだでFM音色を相互変換します。早いうちに知っておく価値があります。数十年分のPC-88・PC-98の音色ライブラリがそれらの形式で存在しており、これがその入り口です。PMDの曲で気に入った音色をMUCOM88の音色へ、さらに`.MUC`内のインラインの`@n:{...}`ブロックへ持ち込めます。

再配布の前に、ライセンスと、元の音色を作った方の意向を確認してください。

### MDPlayer / mucomMD2vgm

**[MDPlayer](https://github.com/kuma4649/MDPlayer)** · **[mucomMD2vgm](https://github.com/kuma4649/mucomMD2vgm/releases)** — kumatan

MUCOM88の`.muc`ファイルを解釈するプレイヤーと、VGMへの変換ツールです。MSXを経由せずPCで曲を確認したいときに便利です。

### MucomWeb.Play

**[aosoft.github.io/MucomWeb.Play](https://aosoft.github.io/MucomWeb.Play/)** — aosoft

ブラウザで動くMUCOM88です。何も導入せずにMMLのアイデアを試す、最も手早い方法です。

### リズム入力の補助ツール

YukinyanさんによるOPNAのリズムパート入力用の小道具で、上流の[関連ツール](https://github.com/onitama/mucom88/wiki/MUCOM88-related-tool)のページに掲載されています。

---

## ほかのMUCOM88移植

このドライバがどこまで広がったか気になる方へ:

- **[MUCOM88mdz](https://github.com/KuSunda/MUCOM88mdz)** — SGDKによるメガドライブ/ジェネシス
- **[MUCOM88 Extended Memory](https://github.com/MUCOM88/mucom88)** — メモリを拡張した派生版
- **[秀丸エディタのマクロ](https://github.com/overgo256/MUCOM88)** — 秀丸でのMML編集支援

MUCOMSXは同じ系譜のMSX版であり、MAKOTOカートリッジのYM2608を対象としています。

---

## ハードウェア

| | |
|---|---|
| **MAKOTO** | MUCOMSXが対象とするYM2608カートリッジ。再生に必要で、コンパイルには不要 |
| **Neotron-B** | YM2610Bカートリッジ。別のMUCOMSXビルドを準備中 — MAKOTO用と混同しないこと |
| **MegaFlashROM SCC+ SD**、**Carnivore2** | ストレージと512 KB級のマッパー。MUCOMSXが検証に用いている構成 |
| **openMSX** | プロジェクト自身の回帰検査に使用しているエミュレータ |

---

## 音楽を公開するときに

これらのツールで作った曲を公開される場合、`.MUB`の中に他の方の音色ライブラリや他の方のサンプルが入っていることがある点を心に留めてください。とくに商用ゲームから採った音色やサンプル音源について、何を再配布してよいかを確認されることをおすすめします。
