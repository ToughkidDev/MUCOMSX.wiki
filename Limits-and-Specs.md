# Limits and Specs / 제한값과 사양 / 制限と仕様

Native compatibility rows use msPb0100, SCC-based SSG extension uses msPb0101, dedicated SCC rows use msPb0102, and packed MSX chip extensions use msPb0103–010A. See [native targets](MSX-Targets) and [SSG extension](SSG-Extend).

**MucoMSX v1.6.1-Stable** · 2026-12-24 · [English](Release-Update-261224) · [한국어](Release-Update-261224-ko) · [日本語](Release-Update-261224-ja)

| Item / 항목 / 項目 | Limit / 한도 / 上限 |
| --- | --- |
| MUC2MUB / MUCPLAY / MUBPLAY | MSX1 or later · MSX-DOS 2 / Nextor |
| MUCEDIT / MUCVIEW | MSX2 or later · 80 columns |
| MUCScope / MUBScope | MSX2 or later · 3.58 MHz Z80 browser only · Z80B / R800 / OCM full display |
| MUC2MUB / MUCPLAY source input | 65,536 bytes (64 KiB), including comments, tags and line endings |
| MUCEDIT document | 60,000 bytes after newline normalization, four 16 KiB mapper banks |
| Compiled music DATA (general limit) | 98,304 bytes (96 KiB), including structures and voices |
| Mixed OPNA + MSX extension DATA | 16,383 bytes including the directory, voices and end markers. Error 18 at 16,384 bytes or more. |
| MSX music object in a mixed score | 4,096 bytes including shared voices |
| FM voices in one song / 한 곡의 FM 음색 / 1曲のFM音色 | 96 (error 4 at the 97th). A MUB with 33 or more voices needs the v1.5.3-Stable players or later |
| One page event stream | OPNA 59,546 bytes; native MSX 59,106 bytes |
| Parts / pages | OPNA A–K, 0–9 (110); native MSXA–MSXK adds its own page group (up to 220 entries combined). Only documented hardware mappings produce sound |
| Minimum mapper | 512 KiB, with enough allocatable free segments |
| Complete MUB file | May exceed 96 KiB because header, tags and PCM are separate; not unlimited |

## 한국어

**OPNA + MSX** — OPNA와 MSX 확장 파트를 함께 쓰는 곡은 컴파일한 내부 DATA가 최대 16,383바이트입니다. 디렉터리·음색·종료 바이트를 포함해 16,384바이트 이상이면 `Mix >=16KiB`와 오류 18이 표시됩니다. MSX 음악 객체 자체는 공유 음색을 포함해 최대 4,096바이트입니다. 원본 MUC나 최종 MUB의 파일 크기로 판정하지 않습니다. 기존 MUB는 그대로 남으므로 컴파일 성공 여부를 확인한 뒤 연주하세요.

60 Hz 화면에서 두 스코프의 갱신 목표는 Z80B는 초당 15회, R800·OCM은 초당 30회입니다. 부하가 크면 키 입력과 연주를 먼저 처리하고 화면 갱신을 건너뛸 수 있습니다.

Makoto가 없어도 내장 PSG를 연주할 수 있습니다. 빠진 음원은 경고 후 해당 파트의 시간만 처리합니다. MSX1에서 Makoto가 있으면 Timer B로 출력하고 없으면 50/60 Hz 수직 귀선을 기준으로 연주하므로 한 프레임에 여러 틱이 겹칠 수 있습니다.

MUC 파일 크기, 에디터 내부 문서 크기, 컴파일한 음악 DATA, 최종 MUB 파일 크기는 서로 다릅니다. MUCEDIT의 일반 저장은 CRLF지만 컴파일용 임시 소스는 LF를 사용합니다. 매크로 전개로 작은 소스가 큰 DATA를 만들 수 있으며, 한 페이지의 한도와 전체 DATA의 한도를 각각 지켜야 합니다.

OPNA 악보에서 일반 곡은 MUB8을 유지하고 확장·대용량 곡은 muPb 0100을 사용합니다. MUB8을 muPb로 바꾸려면 다시 컴파일해야 하며 파일 이름이나 헤더만 바꾸어서는 안 됩니다. 여러 OPNA 페이지가 하나의 YM2608을 공유합니다. 네이티브 MSX 파트와 함께 연주할 수 있습니다.

MUC2MUB는 `/P`를 주면 PCM 뱅크를 MUB에 포함합니다. 기본 설정에서는 외부 뱅크를 사용합니다. 음악 DATA의 96 KiB 한도와 별개입니다. 임의로 큰 PCM·MUB를 모두 재생할 수 있다는 의미는 아닙니다.

512 KiB는 모든 곡과 편집 세션의 동시 적재를 보장하지 않습니다. 큰 세션을 유지하면 다음 문서의 안전한 로드에 필요한 임시 공간이 부족할 수 있습니다. 먼저 문서를 저장한 뒤 세션을 해제하거나 도구를 정상 종료하여 여유 메모리를 확보하세요.

## English

**OPNA + MSX** — When a score combines OPNA and MSX extension parts, compiled DATA can occupy at most 16,383 bytes, including the directory, voices and end markers. At 16,384 bytes or more, compilation stops with `Mix >=16KiB` and error 18. The MSX music object has its own 4,096-byte limit including shared voices. These limits apply to internal data, not the size of the MUC or complete MUB file. Check that compilation succeeded before playing an existing MUB, which is left untouched on error.

On a 60 Hz display, the Scope players target 15 updates per second on Z80B and 30 on R800 or OCM. They can skip a redraw to handle input first and keep music playing.

The internal PSG plays without Makoto. A warning identifies a missing chip and the player keeps time for its parts. On MSX1 the players use Timer B with Makoto. Without it they use 50/60 Hz VBlank, which can group several ticks into one frame.

Source bytes, normalized editor bytes, compiled DATA and complete MUB size are different quantities. The editor saves normal documents with CRLF but uses LF for its compilation draft. Macro expansion can overflow a page or the total DATA area even when the source is small.

For OPNA scores, ordinary songs retain MUB8 and extended or large songs use muPb 0100. Recompile instead of renaming a file or patching its signature. The OPNA pages share one physical YM2608. Native MSX parts can play alongside them.

With `/P`, MUC2MUB embeds the prepared PCM bank. By default the tagged bank stays external. PCM is separate from the 96 KiB music DATA allowance, but that does not mean arbitrary PCM/MUB sizes are playable.

512 KiB does not guarantee every large song fits alongside a retained editor session. Large retained sessions can also prevent transactional loading of the next document. Save your work before releasing the music session or normally exiting the tools to reclaim memory.

## 日本語

**OPNA + MSX** — OPNA と MSX 拡張パートを併用する曲では、内部 DATA の上限はディレクトリ・音色・終端を含めて 16,383 バイトです。16,384 バイト以上では `Mix >=16KiB` とエラー 18 が表示されます。MSX 音楽オブジェクト単体では共有音色を含めて 4,096 バイトまでです。MUC や完成した MUB のファイルサイズは判定に使いません。既存の MUB はそのまま残るので、再生前にコンパイルの成功を確認してください。

60 Hz表示時、両スコープの画面更新の目安はZ80Bで毎秒15回、R800・OCMで毎秒30回です。負荷が高いときはキー入力と演奏を優先し、画面更新を省くことがあります。

Makotoがなくても内蔵PSGを演奏できます。音源が見つからない場合は警告を表示し、そのパートの時間処理を続けます。MSX1ではMakotoがあればTimer B、なければ50/60 Hzの垂直帰線期間を使うため、後者では1フレームに複数のティックが重なることがあります。

MUCファイル、改行正規化後の編集文書、コンパイル済みDATA、MUB全体は別のサイズです。通常保存はCRLF、コンパイル用一時ソースはLFです。小さいソースでもマクロ展開によって1ページまたはDATA合計の上限を超える場合があります。

OPNA楽譜では通常曲はMUB8、拡張・大容量曲はmuPb 0100を使用します。名前やシグネチャの変更ではなく再コンパイルしてください。複数のOPNAページで1個のYM2608を共有します。ネイティブMSXパートとも同時に演奏できます。

MUC2MUBでは `/P` を指定するとPCMバンクがMUBに入ります。既定では外部バンクを使います。音楽DATA 96 KiBとは別ですが、任意サイズのPCM・MUBの再生を保証しません。

512 KiBは大容量曲と編集セッションの同時保持を保証しません。大きなセッション保持中は次の文書の安全ロード領域が不足する場合もあります。作業を保存してから音楽セッションを解放するか、ツールを正常終了してメモリを確保してください。

## More / 관련 문서 / 関連

- [한국어 확장 명령](MucomDotNET-Extensions-ko)
- [English extension reference](MucomDotNET-Extensions)
- [日本語拡張ガイド](MucomDotNET-Extensions-ja)
- [Home](Home) · [홈](Home-ko) · [ホーム](Home-ja)
