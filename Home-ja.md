# MUCOMSX Wiki

## 現行版

**[v1.5.3-Stable の変更点](Release-Update-261212-ja)** · 2026年12月12日 · [前の版：v1.5.1-Stable](Release-Update-261201-ja)

[2026年11月22日版ツールチェーンの使い方](Release-Update-261122-ja) · コンパイルした音楽DATAの上限は96 KiB（98,304バイト）です。タグやPCMを含むMUBファイルはこれより大きくなることがあります。 [仕様](Limits-and-Specs)


**MUCOM88 for MSX — 作曲ガイド**

[リポジトリの説明書](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88)は*ツールの操作方法*を扱います。どのキーでコンパイルするのか、エラーコードが何を意味するのか、セッションはどう動くのか。この Wiki は*音楽の書き方*を扱います。MMLの書き方と、PCで作ったFM音色・PCMバンクをMSXへ持ち込む方法です。

🇺🇸 [English](Home) · 🇰🇷 [한국어](Home-ko)

---

## まず理解しておくこと

**音色・SCC波形・PCMバンクはMUCPlaygroundで編集します。**

MSX用音色エディタMUCVOICEはツールチェーンから削除しました。Webブラウザーで動く[MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)のFM・SCC・PCMバンクは`#voice`（VOICE.DAT）・`#sccvoice`（SCCVOICE.DAT）・`#pcm`のファイルを読み書きし、FM音色・SCC波形・PCMの各エディターで音を聴きながら直せます。WAVからのPCMバンク作成もここで行えます。保存したファイルをMSXのMUCと同じ場所にコピーしてください。MSXでのMML編集はMUCEDITが担当します。ボタン・ショートカット・画面は[MUCPlaygroundユーザーガイド — バンクとエディタ](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/Manual/?lang=ja#banks)を参照してください。

そこで作業は2つに分かれます。

| どこで | 何を |
|---|---|
| **PC（ブラウザー・Windows）** | MUCPlaygroundで音色・SCC波形・PCMバンク編集、任意のMUCOM88 Windowsツール |
| **MSX** | MML編集・コンパイル・演奏・出力 |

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
| **[MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)** | ブラウザーでFM音色・SCC波形・PCMバンク編集（MUCVOICEの代替） |
| **[制限と仕様](Limits-and-Specs)** | ソース・編集・ページ・DATA・メモリ上限 |
| **[更新ガイド](Release-Update-261013-ja)** | v0.81以降の変更、互換性、安全な更新 |

---

## 始める前に

まずMSX側が動く必要があります。要件は[リポジトリのREADME](https://github.com/ToughkidDev/MUCOMSX)にあります — MSX1以降（MUCEDITとMUCVIEWはMSX2以降）、MSX-DOS2またはNextor、十分な空きセグメントを持つ最低512 KiBのマッパー、再生にはMAKOTO(YM2608)カートリッジ。

FM音色・SCC波形・PCMバンクは[MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)で編集します（ツールチェーンZIPにMUCVOICEは含まれなくなりました）。[ONION software](https://onitama.tv/mucom88/)の**MUCOM88 Windows**とPCのFM音色エディタも選択できます。

---

## 貢献について

修正や追加を歓迎します。ここに誤りがある、あるいは書かれていない技法があれば、[Issue](https://github.com/ToughkidDev/MUCOMSX/issues)へお寄せください。韓国語・日本語・英語のいずれでも構いません。
