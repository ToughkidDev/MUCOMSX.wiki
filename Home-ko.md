# MUCOMSX 위키

## 최신 확장 기능과 한도

현재 지원 범위: 편집 정규화 60,000바이트, 입력 65,536, 음악 DATA 122,880, OPNA 페이지 59,546, 네이티브 페이지 59,106바이트입니다. 기존 MUB8/muPb를 유지하며 MSX 대상은 msPb0100, SCC/SCC+ SSG 확장은 msPb0101입니다. MSX 대상·연주 CPU 가속·/N은 공개 v0.81에도 포함되어 있습니다. [변경 안내](Release-Update-261013-ko), [SSG 확장](SSG-Extend-ko), [MUCVOICE](MUCVOICE-ko), [한계](Limits-and-Specs), [사용 제한](Limits-and-Specs)을 보세요.


**MUCOM88 for MSX — 작곡 가이드**

[저장소의 설명서](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88)는 *툴을 어떻게 다루는지*를 다룹니다. 어떤 키가 컴파일인지, 오류 코드가 무슨 뜻인지, 세션이 어떻게 동작하는지. 이 위키는 *음악을 어떻게 쓰는지*를 다룹니다. MML 작성 요령과, PC에서 만든 FM 음색·PCM 뱅크를 MSX로 가져오는 방법입니다.

🇺🇸 [English](Home) · 🇯🇵 [日本語](Home-ja)

---

## 먼저 이해할 것 하나

**이제 MSX에서도 FM·SCC/SCC+ 음색을 편집하고 들어볼 수 있습니다.**

[MUCVOICE](MUCVOICE-ko)는 DAT/TFI/MUC/VGM 가져오기, 기본 프리셋과 건반 미리 듣기를 제공하는 별도 Screen 2 음색 에디터입니다. MML 편집은 MUCEDIT가 맡습니다. WAV에서 PCM 뱅크를 만드는 작업은 여전히 PC에서 하며 MUCVOICE는 샘플 변환기가 아닙니다.

그래서 작업이 둘로 나뉩니다.

| 어디서 | 무엇을 |
|---|---|
| **PC (윈도우)** | 선택적 FM 설계 도구, WAV 변환과 PCM 뱅크 제작 |
| **MSX** | MML 편집·컴파일·연주·출력, MUCVOICE의 FM·SCC/SCC+ 음색 편집 |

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
| **[MUCVOICE v0.5beta](MUCVOICE-ko)** | FM/SCC 음색 편집, 프리셋, 파일 탐색과 미리 듣기 |
| **[제한값과 사양](Limits-and-Specs)** | 소스·편집·페이지·DATA·메모리 한도 |
| **[업데이트 안내](Release-Update-261013-ko)** | v0.81 이후 변경, 호환성과 안전한 교체 |

MML 기본 문법과 컴파일 오류는 [MUCEdit 설명서](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEdit.md)를 확인하세요.

---

## 시작하기 전에

MSX 쪽이 먼저 동작해야 합니다. 요구 사항은 [저장소 README](https://github.com/ToughkidDev/MUCOMSX)에 있습니다 — MSX2 이상, MSX-DOS2 또는 Nextor, 충분한 여유 세그먼트가 있는 최소 512 KiB 매퍼, 연주하려면 MAKOTO(YM2608) 카트리지.

FM/SCC 음색은 툴체인 ZIP에 포함된 MUCVOICE v0.5beta로 MSX에서 편집할 수 있습니다. WAV 변환과 PCM 뱅크 제작은 [ONION software](https://onitama.tv/mucom88/)의 **MUCOM88 Windows**를 사용합니다. PC FM 음색 에디터도 선택해 사용할 수 있습니다.

> **문법에 관한 참고.** MUCOMSX는 MUCOM88 v1.7 계열에 단일 YM2608용 mucomDotNET 기능을 추가했습니다. 일반 곡은 MUB8, 확장·대용량 곡은 muPb 0100을 출력합니다. MUCOM88용으로 쓰인 MML은 대부분 컴파일되지만, MUCOMSX가 모든 MUCOM88 파생본의 비트 단위 복제는 아닙니다. 이 위키가 제한이나 동작을 서술할 때는 **MUCOMSX**를 기준으로 합니다. 상류 프로젝트 자체의 레퍼런스는 [onitama/mucom88 위키](https://github.com/onitama/mucom88/wiki)를 보십시오.

---

## 기여

수정과 추가를 환영합니다. 여기 틀린 내용이 있거나 빠진 요령이 있으면 [이슈 게시판](https://github.com/ToughkidDev/MUCOMSX/issues)에 남겨 주세요. 한국어·일본어·영어 모두 괜찮습니다.
