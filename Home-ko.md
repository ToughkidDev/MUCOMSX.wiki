# MUCOMSX 위키

## 최신 확장 기능과 한도

2026-10-03 갱신: 편집 문서는 정규화 후 60,000바이트, MUC 입력은 65,536바이트, 음악 DATA 전체는 122,880바이트, 한 페이지 스트림은 59,546바이트입니다. 일반 곡은 MUB8, 확장·대용량 곡은 muPb 0100을 사용합니다. [mucomDotNET 확장 명령](MucomDotNET-Extensions-ko), [제한값과 사양](Limits-and-Specs), [빌드 구분·CPU 성능·검증 제약](Build-and-Verification)을 함께 보세요. CPU 자동 가속과 /N은 별도 CPU 검증 빌드에만 있으며 기존 MucoMSX_261003.zip에는 없습니다.


**MUCOM88 for MSX — 작곡 가이드**

[저장소의 설명서](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88)는 *툴을 어떻게 다루는지*를 다룹니다. 어떤 키가 컴파일인지, 오류 코드가 무슨 뜻인지, 세션이 어떻게 동작하는지. 이 위키는 *음악을 어떻게 쓰는지*를 다룹니다. MML 작성 요령과, PC에서 만든 FM 음색·PCM 뱅크를 MSX로 가져오는 방법입니다.

🇺🇸 [English](Home) · 🇯🇵 [日本語](Home-ja)

---

## 먼저 이해할 것 하나

**MUCOMSX는 음악을 연주합니다. 사운드 에셋을 만들지는 않습니다.**

MSX 쪽에는 FM 음색 에디터도, PCM 샘플 변환기도 없습니다. 애초에 그럴 의도가 아니었습니다. YM2608 음색은 오퍼레이터 파라미터 25바이트인데 만지면서 바로 들어봐야 하고, ADPCM 뱅크는 16비트 WAV 파일에서 출발합니다. 현재 편집 용량은 60,000바이트이지만, 이런 사운드 에셋 제작은 MSX의 MML 편집과 별개의 작업입니다.

그래서 작업이 둘로 나뉩니다.

| 어디서 | 무엇을 |
|---|---|
| **PC (윈도우)** | FM 음색 설계, PCM 뱅크 제작, 아이디어를 빠르게 들어보기 |
| **MSX** | MML 작성·편집, 컴파일, 실제 YM2608 하드웨어에서 연주, `.MUB` / `.VGM` 내보내기 |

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

### 지금 볼 수 있는 문서

| 페이지 | 다루는 내용 |
|---|---|
| **[작업 흐름](Workflow-ko)** | PC → MSX 전체 경로, 파일명 규칙, 무엇을 언제 복사할지 |
| **[도구와 링크](Tools-and-Links-ko)** | MUCOM88 Windows, 변환 도구, 상류 문서 |

### 작성 중

아직 올라오지 않았습니다. 아래는 예정된 제목이라 일부러 링크를 걸지 않았습니다.

| 페이지 | 다룰 내용 |
|---|---|
| MML 기본 | 파일 구조, 헤더 태그, 채널 A–K, 음표, 길이, 옥타브, 템포 |
| MML 레퍼런스 | 표현 명령, 반복, 매크로, 포르타멘토, 고급 명령표 |
| FM 음색 | PC에서 음색 설계, `@` 형식들, 라이브러리 방식과 인라인 정의 |
| PCM과 ADPCM | WAV로 뱅크 만들기, K 채널, PCM이 `.MUB` 안으로 들어가는 과정 |
| 리듬 | G 채널, 일곱 값 음량 형식, 패턴 작성 |
| 추가 문제 해결 예제 | 메모리, 페이지 크기, 연주 부하 문제를 실제 예제로 설명 |
| 문제 해결 | 증상 → 원인. 소리가 안 나는 채널, 이상한 음색, 빠진 PCM |

그때까지는 [MUCEdit 설명서](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEdit.md)가 MML 문법과 모든 컴파일 오류 코드를 담고 있고, 상류의 [onitama/mucom88 위키](https://github.com/onitama/mucom88/wiki)가 MUCOM88 자체의 정본 레퍼런스입니다.

---

## 시작하기 전에

MSX 쪽이 먼저 동작해야 합니다. 요구 사항은 [저장소 README](https://github.com/ToughkidDev/MUCOMSX)에 있습니다 — MSX2 이상, MSX-DOS2 또는 Nextor, 충분한 여유 세그먼트가 있는 최소 512 KiB 매퍼, 연주하려면 MAKOTO(YM2608) 카트리지.

PC 쪽에는 [ONION software](https://onitama.tv/mucom88/)의 **MUCOM88 Windows**가 필요합니다. 단독으로 동작하며, 음색 에디터와 PCM 뱅크 제작 기능이 여기 들어 있습니다.

> **문법에 관한 참고.** MUCOMSX는 MUCOM88 v1.7 계열에 단일 YM2608용 mucomDotNET 기능을 추가했습니다. 일반 곡은 MUB8, 확장·대용량 곡은 muPb 0100을 출력합니다. MUCOM88용으로 쓰인 MML은 대부분 컴파일되지만, MUCOMSX가 모든 MUCOM88 파생본의 비트 단위 복제는 아닙니다. 이 위키가 제한이나 동작을 서술할 때는 **MUCOMSX**를 기준으로 합니다. 상류 프로젝트 자체의 레퍼런스는 [onitama/mucom88 위키](https://github.com/onitama/mucom88/wiki)를 보십시오.

---

## 기여

수정과 추가를 환영합니다. 여기 틀린 내용이 있거나 빠진 요령이 있으면 [이슈 게시판](https://github.com/ToughkidDev/MUCOMSX/issues)에 남겨 주세요. 한국어·일본어·영어 모두 괜찮습니다.
