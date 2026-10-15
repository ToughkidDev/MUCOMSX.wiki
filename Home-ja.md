# MUCOMSX Wiki

## 最新の拡張と制限

現在の対応範囲：編集正規化60,000バイト、入力65,536、音楽DATA122,880、OPNAページ59,546、ネイティブページ59,106バイトです。MUB8/muPbを維持しMSX対象はmsPb0100、SCC/SCC+ SSG拡張はmsPb0101です。MSX対象・演奏CPU高速化・/Nは公開v0.81にも含まれます。[変更案内](Release-Update-261013-ja)・[SSG拡張](SSG-Extend-ja)・[MUCVOICE](MUCVOICE-ja)・[制限](Limits-and-Specs)・[使用制限](Limits-and-Specs)へ。


**MUCOM88 for MSX — 作曲ガイド**

[リポジトリの説明書](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88)は*ツールの操作方法*を扱います。どのキーでコンパイルするのか、エラーコードが何を意味するのか、セッションはどう動くのか。この Wiki は*音楽の書き方*を扱います。MMLの書き方と、PCで作ったFM音色・PCMバンクをMSXへ持ち込む方法です。

🇺🇸 [English](Home) · 🇰🇷 [한국어](Home-ko)

---

## まず理解しておくこと

**MSXでもFM・SCC/SCC+音色を編集・試聴できるようになりました。**

[MUCVOICE](MUCVOICE-ja)はDAT/TFI/MUC/VGM読込み、プリセット、鍵盤試聴を備えた別のScreen 2音色エディタです。MML編集はMUCEDITが担当します。WAVからPCMバンクを作る作業は引き続きPC側で行い、MUCVOICEはサンプル変換器ではありません。

そこで作業は2つに分かれます。

| どこで | 何を |
|---|---|
| **PC (Windows)** | 任意のFM設計ツール、WAV変換・PCMバンク作成 |
| **MSX** | MML編集・コンパイル・演奏・出力、MUCVOICEによるFM/SCC/SCC+音色編集 |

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

| ページ | 内容 |
|---|---|
| **[作業の流れ](Workflow-ja)** | PC → MSXの全経路、ファイル名の規則、何をいつ複製するか |
| **[mucomDotNET拡張](MucomDotNET-Extensions-ja)** | ページ、FM3スロット、マクロ、分岐、ポルタメントとADPCM効果 |
| **[MSXターゲット](MSX-Targets-ja)** | MSX-MUSIC・内蔵PSG・SCC/SCC+のチャンネル配置 |
| **[SSG拡張](SSG-Extend-ja)** | `#SSGExtend`、`@I`、`@W`、`pe`、`#PCMInvert` |
| **[MUCVOICE v0.5beta](MUCVOICE-ja)** | FM/SCC音色編集、プリセット、ファイル選択と試聴 |
| **[制限と仕様](Limits-and-Specs)** | ソース・編集・ページ・DATA・メモリ上限 |
| **[更新ガイド](Release-Update-261013-ja)** | v0.81以降の変更、互換性、安全な更新 |

---

## 始める前に

まずMSX側が動く必要があります。要件は[リポジトリのREADME](https://github.com/ToughkidDev/MUCOMSX)にあります — MSX2以降、MSX-DOS2またはNextor、十分な空きセグメントを持つ最低512 KiBのマッパー、再生にはMAKOTO(YM2608)カートリッジ。

FM/SCC音色はツールチェーンZIP同梱のMUCVOICE v0.5betaでMSX上で編集できます。WAV変換とPCMバンク作成には[ONION software](https://onitama.tv/mucom88/)の**MUCOM88 Windows**を使います。PCのFM音色エディタも選択できます。

---

## 貢献について

修正や追加を歓迎します。ここに誤りがある、あるいは書かれていない技法があれば、[Issue](https://github.com/ToughkidDev/MUCOMSX/issues)へお寄せください。韓国語・日本語・英語のいずれでも構いません。
