# MUCOMSX 위키

## 현재 배포본

**[v1.5.3-Stable 변경 사항](Release-Update-261212-ko)** · 2026년 12월 12일 · [이전: v1.5.1-Stable](Release-Update-261201-ko)

[2026년 11월 22일 툴체인 사용 안내](Release-Update-261122-ko) · 컴파일된 음악 DATA의 한도는 96 KiB(98,304바이트)입니다. 태그와 PCM을 포함한 MUB 파일은 이보다 클 수 있습니다. [상세 사양](Limits-and-Specs)


**MUCOM88 for MSX — 작곡 가이드**

[저장소의 설명서](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88)는 *툴을 어떻게 다루는지*를 다룹니다. 어떤 키가 컴파일인지, 오류 코드가 무슨 뜻인지, 세션이 어떻게 동작하는지. 이 위키는 *음악을 어떻게 쓰는지*를 다룹니다. MML 작성 요령과, PC에서 만든 FM 음색·PCM 뱅크를 MSX로 가져오는 방법입니다.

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
  subgraph PC["PC / 윈도우"]
    T["FmToneEditor"]
    W["WAV 샘플"]
  end
  subgraph MSX["MSX"]
    S["SONG.MUC"]
    O["SONG.MUB"]
    S -- "컴파일 — MUCPLAY / MUC2MUB" --> O
  end
  T -- "VOICE.DAT" --> S
  W -- "MUCOMPCM.BIN" --> S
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
| **[업데이트 안내](Release-Update-261013-ko)** | v0.81 이후 변경, 호환성과 안전한 교체 |

MML 기본 문법과 컴파일 오류는 [MUCEdit 설명서](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEdit.md)를 확인하세요.

---

## 시작하기 전에

MSX 쪽이 먼저 동작해야 합니다. 요구 사항은 [저장소 README](https://github.com/ToughkidDev/MUCOMSX)에 있습니다 — MSX1 이상(MUCEDIT와 MUCVIEW는 MSX2 이상), MSX-DOS2 또는 Nextor, 충분한 여유 세그먼트가 있는 최소 512 KiB 매퍼, 연주하려면 MAKOTO(YM2608) 카트리지.

FM 음색·SCC 파형·PCM 뱅크는 [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)에서 편집합니다(툴체인 ZIP에는 MUCVOICE가 더 이상 들어 있지 않습니다). [ONION software](https://onitama.tv/mucom88/)의 **MUCOM88 Windows**와 PC FM 음색 에디터도 선택해 사용할 수 있습니다.

> **문법에 관한 참고.** MUCOMSX는 MUCOM88 v1.7 계열에 단일 YM2608용 mucomDotNET 기능을 추가했습니다. 일반 곡은 MUB8, 확장·대용량 곡은 muPb 0100을 출력합니다. MUCOM88용으로 쓰인 MML은 대부분 컴파일되지만, MUCOMSX가 모든 MUCOM88 파생본의 비트 단위 복제는 아닙니다. 이 위키가 제한이나 동작을 서술할 때는 **MUCOMSX**를 기준으로 합니다. 상류 프로젝트 자체의 레퍼런스는 [onitama/mucom88 위키](https://github.com/onitama/mucom88/wiki)를 보십시오.

---

## 기여

수정과 추가를 환영합니다. 여기 틀린 내용이 있거나 빠진 요령이 있으면 [이슈 게시판](https://github.com/ToughkidDev/MUCOMSX/issues)에 남겨 주세요. 한국어·일본어·영어 모두 괜찮습니다.
