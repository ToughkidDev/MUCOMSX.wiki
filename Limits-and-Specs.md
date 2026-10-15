# Limits and Specs / 제한값과 사양 / 制限と仕様

Native targets use msPb0100; SCC/SCC+ SSG extension uses msPb0101. See [MSX targets](MSX-Targets), [SSG extension](SSG-Extend) and [release changes](Release-Update-261013). The muPb paragraphs below describe unprefixed OPNA output, not every container.

Updated 2026-10-13. These limits describe the current extended build, not every older binary on the Releases page. See [usage limits](Limits-and-Specs).

| Item / 항목 / 項目 | Limit / 한도 / 上限 |
| --- | --- |
| MUC2MUB / MUCPLAY source input | 65,536 bytes (64 KiB), including comments, tags and line endings |
| MUCEDIT document | 60,000 bytes after newline normalization, four 16 KiB mapper banks |
| Total compiled music DATA | 122,880 bytes (120 KiB), including structures and voices |
| One page event stream | OPNA 59,546 bytes; native MSX 59,106 bytes |
| Parts / pages | OPNA A–K, 0–9 (110); native MSXA–MSXK adds its own page group (up to 220 entries combined). Only documented hardware mappings produce sound |
| Minimum mapper | 512 KiB, with enough allocatable free segments |
| Complete MUB file | May exceed 120 KiB because header, tags and PCM are separate; not unlimited |

## 한국어

MUC 파일 크기, 에디터 내부 문서 크기, 컴파일한 음악 DATA, 최종 MUB 파일 크기는 서로 다릅니다. MUCEDIT의 일반 저장은 CRLF지만 컴파일용 임시 소스는 LF를 사용합니다. 매크로 전개로 작은 소스가 큰 DATA를 만들 수 있으며, 한 페이지의 한도와 전체 DATA의 한도를 각각 지켜야 합니다.

일반 곡은 MUB8을 유지하고 확장·대용량 곡은 muPb 0100을 사용합니다. MUB8을 muPb로 바꾸려면 다시 컴파일해야 하며 파일 이름이나 헤더만 바꾸어서는 안 됩니다. 여러 페이지는 같은 물리 음원을 공유합니다. 여러 YM2608이나 다른 칩까지 지원한다는 뜻은 아닙니다.

PCM은 사전에 준비한 은행 파일을 MUB export 단계에서 읽어 컨테이너에 붙입니다. 음악 DATA의 120 KiB 한도와 별개입니다. 임의로 큰 PCM·MUB를 모두 재생할 수 있다는 의미는 아닙니다.

512 KiB는 모든 곡과 편집 세션의 동시 적재를 보장하지 않습니다. 큰 세션을 유지하면 다음 문서의 안전한 로드에 필요한 임시 공간이 부족할 수 있습니다. 먼저 문서를 저장한 뒤 세션을 해제하거나 도구를 정상 종료하여 여유 메모리를 확보하세요.

## English

Source bytes, normalized editor bytes, compiled DATA and complete MUB size are different quantities. The editor saves normal documents with CRLF but uses LF for its compilation draft. Macro expansion can overflow a page or the total DATA area even when the source is small.

Ordinary songs retain MUB8; extended or large songs use muPb 0100. Recompile instead of renaming a file or patching its signature. Software pages share a single physical YM2608; this is not support for multiple chips.

Export appends a prepared PCM bank read from disk. PCM is separate from the 120 KiB music DATA allowance, but that does not mean arbitrary PCM/MUB sizes are playable.

512 KiB does not guarantee every large song fits alongside a retained editor session. Large retained sessions can also prevent transactional loading of the next document. Save your work before releasing the music session or normally exiting the tools to reclaim memory.

## 日本語

MUCファイル、改行正規化後の編集文書、コンパイル済みDATA、MUB全体は別のサイズです。通常保存はCRLF、コンパイル用一時ソースはLFです。小さいソースでもマクロ展開によって1ページまたはDATA合計の上限を超える場合があります。

通常曲はMUB8、拡張・大容量曲はmuPb 0100を使用します。名前やシグネチャの変更ではなく再コンパイルしてください。複数ページは単一の物理YM2608を共有し、複数チップ対応ではありません。

PCMは事前作成したバンクをexport時にディスクから読み、MUBに付加します。音楽DATA 120 KiBとは別ですが、任意サイズのPCM・MUBの再生を保証しません。

512 KiBは大容量曲と編集セッションの同時保持を保証しません。大きなセッション保持中は次の文書の安全ロード領域が不足する場合もあります。作業を保存してから音楽セッションを解放するか、ツールを正常終了してメモリを確保してください。

## More / 관련 문서 / 関連

- [한국어 확장 명령](MucomDotNET-Extensions-ko)
- [English extension reference](MucomDotNET-Extensions)
- [日本語拡張ガイド](MucomDotNET-Extensions-ja)
- [Memory and file limits](Limits-and-Specs)
