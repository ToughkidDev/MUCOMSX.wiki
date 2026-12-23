# MUCOMSX Wiki

## 現行版

**[v1.6.1-Stable の変更点](Release-Update-261224-ja)** · 2026年12月24日 · [v1.6.0-Stable](Release-Update-261221-ja)

[ダウンロード](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.1) · コンパイルした音楽DATAの上限は96 KiB（98,304バイト）です。タグやPCMを含むMUBファイルはこれより大きくなることがあります。 [仕様](Limits-and-Specs)

OPNA と MSX 拡張パートを併用する曲で内部 DATA が 16,384 バイト以上になると、保存前にエラー 18 で停止します。既存の MUB は保持されます。 一部の曲で PSG のトーンが鳴らなくなるミキサーの初期化処理を修正しました。最初のティックに FM 音色設定とキーオンが集中した際に発音間隔が短くなる現象も軽減しました。

**MUCOM88 for MSX — 作曲ガイド**

[リポジトリの説明書](https://github.com/ToughkidDev/MUCOMSX)は*ツールの操作方法*を扱います。どのキーでコンパイルするのか、エラーコードが何を意味するのか、セッションはどう動くのか。この Wiki は*音楽の書き方*を扱います。MMLの書き方と、PCで作ったFM音色・PCMバンクをMSXへ持ち込む方法です。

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
  subgraph PC["PC"]
    T["MUCPlayground"]
    W["WAVサンプル"]
  end
  subgraph MSX["MSX"]
    S["SONG.MUC"]
    O["SONG.MUB"]
    S -- "コンパイル — MUCPLAY / MUC2MUB" --> O
  end
  T -- "VOICE.DAT / SCCVOICE.DAT" --> S
  W --> T
  T -- "MUCOMPCM.BIN" --> S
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
| [MUCScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCScope/MUCScope_User_Guide_JA.md) · [MUBScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUBScope/MUBScope_User_Guide_JA.md) | MSX2以降。通常のZ80はファイルブラウザー、Z80B・R800・OCMは全画面表示に対応します。 |
| **[v1.6.1-Stable の変更点](Release-Update-261224-ja)** | インストール、楽譜の再コンパイル、再生の変更点 |

---

## 始める前に

MSX-DOS 2またはNextor、512 KiB以上のマッパーRAMと十分な空きセグメントが必要です。MUC2MUB、MUCPLAY、MUBPLAYはMSX1以降、MUCEDIT、MUCVIEWと両スコープは**MSX2以降**で動作します。

MUCPLAYとMUBPLAYはMakotoがなくても内蔵PSGパートを演奏できます。音源が見つからない場合は警告を表示し、使える音源で演奏を続けます。[MSXパートの割り当て](MSX-Targets-ja)も参照してください。

FM音色・SCC波形・PCMバンクは[MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)で編集します（ツールチェーンZIPにMUCVOICEは含まれなくなりました）。[ONION software](https://onitama.tv/mucom88/)の**MUCOM88 Windows**とPCのFM音色エディタも選択できます。

---

## 貢献について

修正や追加を歓迎します。ここに誤りがある、あるいは書かれていない技法があれば、[Issue](https://github.com/ToughkidDev/MUCOMSX/issues)へお寄せください。韓国語・日本語・英語のいずれでも構いません。
