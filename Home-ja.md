# MUCOMSX Wiki

## 最新の拡張と制限

2026-10-03更新：編集文書は改行正規化後60,000バイト、MUC入力65,536バイト、音楽DATA合計122,880バイト、1ページ列59,546バイトです。通常曲はMUB8、拡張・大容量曲はmuPb 0100を使用します。[mucomDotNET拡張](MucomDotNET-Extensions-ja)、[制限と仕様](Limits-and-Specs)、[ビルド区分・CPU性能・検証制約](Build-and-Verification)を参照してください。CPU自動高速化と/Nは別途CPU検証ビルドのみで、既存MucoMSX_261003.zipには含まれません。


**MUCOM88 for MSX — 作曲ガイド**

[リポジトリの説明書](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88)は*ツールの操作方法*を扱います。どのキーでコンパイルするのか、エラーコードが何を意味するのか、セッションはどう動くのか。この Wiki は*音楽の書き方*を扱います。MMLの書き方と、PCで作ったFM音色・PCMバンクをMSXへ持ち込む方法です。

🇺🇸 [English](Home) · 🇰🇷 [한국어](Home-ko)

---

## まず理解しておくこと

**MUCOMSXは音楽を再生します。サウンド素材を作ることはしません。**

MSX側にFM音色エディタもPCMサンプル変換器もありません。そもそもそういう設計ではないのです。YM2608の音色はオペレータのパラメータ25バイトで、いじりながら聴きたいものですし、ADPCMバンクは16ビットのWAVファイルから始まります。現在の編集容量は60,000バイトですが、こうした音色・サンプル制作はMSXでのMML編集とは別の作業です。

そこで作業は2つに分かれます。

| どこで | 何を |
|---|---|
| **PC (Windows)** | FM音色の設計、PCMバンクの作成、アイデアを素早く試聴 |
| **MSX** | MMLの記述と編集、コンパイル、実機のYM2608での再生、`.MUB` / `.VGM`の書き出し |

素材は普通のファイルとして一度だけ渡ります。そのあとMSX側は自己完結します。

```mermaid
flowchart LR
  subgraph PC["PC / Windows"]
    T["FmToneEditor"]
    W["WAVサンプル"]
  end
  subgraph MSX["MSX"]
    S["SONG.MUC"]
    O["SONG.MUB"]
    S -- "コンパイル — MUCPLAY / MUC2MUB" --> O
  end
  T -- "VOICE.DAT" --> S
  W -- "MUCOMPCM.BIN" --> S
```

全体の経路は**[作業の流れ](Workflow-ja)**で順を追って説明します。

---

## ページ一覧

### 公開中

| ページ | 内容 |
|---|---|
| **[作業の流れ](Workflow-ja)** | PC → MSXの全経路、ファイル名の規則、何をいつ複製するか |
| **[ツールとリンク](Tools-and-Links-ja)** | MUCOM88 Windows、変換ツール、上流のドキュメント |

### 作成中

まだ公開していません。以下は予定している見出しのため、あえてリンクにしていません。

| ページ | 扱う予定の内容 |
|---|---|
| MMLの基本 | ファイル構造、ヘッダタグ、チャンネルA–K、音符、音長、オクターブ、テンポ |
| MMLリファレンス | 表現コマンド、リピート、マクロ、ポルタメント、上級コマンド表 |
| FM音色 | PCでの音色設計、`@`の各形式、ライブラリ方式とインライン定義 |
| PCMとADPCM | WAVからバンクを作る、Kチャンネル、PCMが`.MUB`に入るまで |
| リズム | Gチャンネル、7値の音量形式、パターンの書き方 |
| 追加の問題解決例 | メモリ、ページ制限、再生負荷の具体例 |
| トラブルシューティング | 症状 → 原因。鳴らないチャンネル、違う音色、欠けたPCM |

それまでは[MUCEditの説明書](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEditJ.md)がMML文法とすべてのコンパイルエラーコードを扱い、上流の[onitama/mucom88 wiki](https://github.com/onitama/mucom88/wiki)がMUCOM88自体の正典リファレンスです。

---

## 始める前に

まずMSX側が動く必要があります。要件は[リポジトリのREADME](https://github.com/ToughkidDev/MUCOMSX)にあります — MSX2以降、MSX-DOS2またはNextor、十分な空きセグメントを持つ最低512 KiBのマッパー、再生にはMAKOTO(YM2608)カートリッジ。

PC側には[ONION software](https://onitama.tv/mucom88/)の**MUCOM88 Windows**が必要です。単独で動作し、音色エディタとPCMバンクの作成機能はここにあります。

> **文法についての注記。** MUCOMSXはMUCOM88 v1.7系に単一YM2608向けmucomDotNET機能を追加しました。通常曲はMUB8、拡張・大容量曲はmuPb 0100を出力します。MUCOM88向けに書かれたMMLはたいていコンパイルできますが、MUCOMSXはあらゆるMUCOM88派生のビット単位の複製ではありません。この Wiki が制限や挙動を述べるときは**MUCOMSX**を基準にしています。上流プロジェクト自身のリファレンスは[onitama/mucom88 wiki](https://github.com/onitama/mucom88/wiki)をご覧ください。

---

## 貢献について

修正や追加を歓迎します。ここに誤りがある、あるいは書かれていない技法があれば、[Issue](https://github.com/ToughkidDev/MUCOMSX/issues)へお寄せください。韓国語・日本語・英語のいずれでも構いません。
