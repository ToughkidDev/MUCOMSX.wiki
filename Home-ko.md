# MUCOMSX 위키

## 현재 배포본

**[v1.6.1-Stable 변경 사항](Release-Update-261224-ko)** · 2026년 12월 24일 · [v1.6.0-Stable](Release-Update-261221-ko)

[다운로드](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.1) · 컴파일된 음악 DATA의 한도는 96 KiB(98,304바이트)입니다. 태그와 PCM을 포함한 MUB 파일은 이보다 클 수 있습니다. [상세 사양](Limits-and-Specs)

OPNA와 MSX 확장 파트를 함께 쓰는 곡은 내부 DATA가 16,384바이트 이상이면 저장 전에 오류 18로 중단합니다. 이전 MUB는 보존됩니다. 일부 곡에서 PSG 톤이 들리지 않던 믹서 초기화 문제를 수정했습니다. 첫 틱에 FM 음색 설정과 키온이 몰릴 때 발음 간격이 짧아지는 현상도 줄였습니다.

**MUCOM88 for MSX — 작곡 가이드**

[저장소의 설명서](https://github.com/ToughkidDev/MUCOMSX)는 *툴을 어떻게 다루는지*를 다룹니다. 어떤 키가 컴파일인지, 오류 코드가 무슨 뜻인지, 세션이 어떻게 동작하는지. 이 위키는 *음악을 어떻게 쓰는지*를 다룹니다. MML 작성 요령과, PC에서 만든 FM 음색·PCM 뱅크를 MSX로 가져오는 방법입니다.

🇺🇸 [English](Home) · 🇯🇵 [日本語](Home-ja)

---

## 먼저 이해할 것 하나

**음색·SCC 파형·PCM 뱅크는 MUCPlayground에서 편집합니다.**

MSX용 음색 에디터 MUCVOICE는 툴체인에서 빠졌습니다. 웹 브라우저에서 동작하는 [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)의 FM·SCC·PCM 뱅크는 `#voice`(VOICE.DAT)·`#sccvoice`(SCCVOICE.DAT)·`#pcm` 파일을 읽고 저장하며, FM 음색·SCC 파형·PCM 편집기로 소리를 들으며 고칠 수 있습니다. WAV에서 PCM 뱅크를 만드는 작업도 여기서 할 수 있습니다. 저장한 파일을 MSX의 MUC 옆에 복사하세요. MSX에서의 MML 편집은 MUCEDIT가 맡습니다. 버튼·단축키·화면은 [MUCPlayground 사용 설명서 — 뱅크와 편집기](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/Manual/?lang=ko#banks)를 보세요.

그래서 작업이 둘로 나뉩니다.

| 어디서 | 무엇을 |
|---|---|
| **PC (브라우저·윈도우)** | MUCPlayground에서 음색·SCC 파형·PCM 뱅크 편집, 선택적 MUCOM88 Windows 도구 |
| **MSX** | MML 편집·컴파일·연주·출력 |

에셋은 평범한 파일로 한 번 건너옵니다. 그다음부터 MSX 쪽은 자급자족합니다.

```mermaid
flowchart LR
  subgraph PC["PC"]
    T["MUCPlayground"]
    W["WAV 샘플"]
  end
  subgraph MSX["MSX"]
    S["SONG.MUC"]
    O["SONG.MUB"]
    S -- "컴파일 — MUCPLAY / MUC2MUB" --> O
  end
  T -- "VOICE.DAT / SCCVOICE.DAT" --> S
  W --> T
  T -- "MUCOMPCM.BIN" --> S
```

전체 경로는 **[Workflow](Workflow-ko)**에서 단계별로 다룹니다.

---

## 페이지

| 페이지 | 다루는 내용 |
|---|---|
| **[작업 흐름](Workflow-ko)** | PC → MSX 전체 경로, 파일명 규칙, 무엇을 언제 복사할지 |
| **[mucomDotNET 확장](MucomDotNET-Extensions-ko)** | 페이지, FM3 슬롯, 매크로, 분기, 포르타멘토와 ADPCM 효과 |
| **[MSX 대상](MSX-Targets-ko)** | MSX-MUSIC·내부 PSG·SCC/SCC+ 채널 배치 |
| **[SSG 확장](SSG-Extend-ko)** | `#SSGExtend`, `@I`, `@W`, `pe`, `#PCMInvert` |
| **[MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)** | 브라우저에서 FM 음색·SCC 파형·PCM 뱅크 편집 (MUCVOICE 대체) |
| **[제한값과 사양](Limits-and-Specs)** | 소스·편집·페이지·DATA·메모리 한도 |
| [MUCScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCScope/MUCScope_User_Guide_KO.md) · [MUBScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUBScope/MUBScope_User_Guide_KO.md) | MSX2 이상. 일반 Z80은 파일 브라우저, Z80B·R800·OCM은 전체 화면을 지원합니다. |
| **[v1.6.1-Stable 변경 사항](Release-Update-261224-ko)** | 설치, 악보 재컴파일과 연주 변경 사항 |

MML 기본 문법과 컴파일 오류는 [MUCEdit 설명서](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEdit.md)를 확인하세요.

---

## 시작하기 전에

MSX-DOS 2 또는 Nextor와 512 KiB 이상의 매퍼 RAM이 필요합니다. 여유 세그먼트도 확보하세요. MUC2MUB·MUCPLAY·MUBPLAY는 MSX1부터, MUCEDIT·MUCVIEW와 두 스코프는 **MSX2 이상**에서 사용합니다.

MUCPLAY와 MUBPLAY는 Makoto 없이도 내장 PSG 파트를 연주합니다. 음원 칩을 찾지 못하면 경고를 표시하고 사용 가능한 파트로 계속 연주합니다. [MSX 대상별 출력](MSX-Targets-ko)에서 파트 배정을 확인하세요.

FM 음색·SCC 파형·PCM 뱅크는 [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)에서 편집합니다(툴체인 ZIP에는 MUCVOICE가 더 이상 들어 있지 않습니다). [ONION software](https://onitama.tv/mucom88/)의 **MUCOM88 Windows**와 PC FM 음색 에디터도 선택해 사용할 수 있습니다.

> **문법에 관한 참고.** MUCOMSX는 MUCOM88 v1.7 계열에 단일 YM2608용 mucomDotNET 기능을 추가했습니다. 일반 곡은 MUB8, 확장·대용량 곡은 muPb 0100을 출력합니다. MUCOM88용으로 쓰인 MML은 대부분 컴파일되지만, MUCOMSX가 모든 MUCOM88 파생본의 비트 단위 복제는 아닙니다. 이 위키가 제한이나 동작을 서술할 때는 **MUCOMSX**를 기준으로 합니다. 상류 프로젝트 자체의 레퍼런스는 [onitama/mucom88 위키](https://github.com/onitama/mucom88/wiki)를 보십시오.

---

## 기여

수정과 추가를 환영합니다. 여기 틀린 내용이 있거나 빠진 요령이 있으면 [이슈 게시판](https://github.com/ToughkidDev/MUCOMSX/issues)에 남겨 주세요. 한국어·일본어·영어 모두 괜찮습니다.
