# 작업 흐름 — 윈도우에서 MSX까지

## 현재 배포본

[v1.6.1-Stable 변경 사항](Release-Update-261224-ko) · [다운로드](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.1) · 컴파일된 음악 DATA의 한도는 96 KiB(98,304바이트)입니다. 태그와 PCM을 포함한 MUB 파일은 이보다 클 수 있습니다. [상세 사양](Limits-and-Specs)

> **OPNA + MSX** — OPNA와 MSX 확장 파트를 함께 쓰는 곡은 컴파일한 내부 DATA가 최대 16,383바이트입니다. 디렉터리·음색·종료 바이트를 포함해 16,384바이트 이상이면 `Mix >=16KiB`와 오류 18이 표시됩니다. MSX 음악 객체 자체는 공유 음색을 포함해 최대 4,096바이트입니다. 원본 MUC나 최종 MUB의 파일 크기로 판정하지 않습니다. 기존 MUB는 그대로 남으므로 컴파일 성공 여부를 확인한 뒤 연주하세요.

🇺🇸 [English](Workflow) · 🇯🇵 [日本語](Workflow-ja) · ⬅ [홈](Home-ko)

이 페이지는 빈 폴더에서 시작해 실기에서 `.MUB`가 울릴 때까지 곡 하나를 따라갑니다.

---

## 전체 모양

```mermaid
flowchart LR
  subgraph PC["PC / 윈도우 — MUCOM88 Windows"]
    direction TB
    V["FM 음색 에디터"]
    P["PCM 뱅크 도구"]
    M["MML 편집기"]
  end
  subgraph MSX["MSX"]
    direction TB
    E["MUCEDIT<br>MML 편집"]
    C["MUCPLAY<br>컴파일 · 연주 · MUB 내보내기"]
    B["MUBPLAY<br>완성된 MUB 재생"]
    E --> C --> B
  end
  V -- "VOICE.DAT" --> E
  P -- "PCM .BIN" --> E
  M -- "SONG.MUC" --> E
```

MUCVOICE는 툴체인에서 빠졌습니다. FM 음색, SCC 파형, PCM 뱅크(WAV에서 PCM 뱅크 만들기 포함)는 웹 브라우저의 [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)에서 편집하고, 저장한 파일을 MSX로 복사하세요. MSX에서의 MML 편집은 MUCEDIT가 맡습니다. [MUCPlayground 사용 설명서](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/Manual/?lang=ko#banks)를 참고하고, MSX 컴파일러는 `#@pcm`의 WAV 변환을 하지 않으므로 PCM은 BIN 뱅크로 저장하세요.

MM(Multi Mente) 같은 파일 관리자에서는 도구를 바로 실행합니다. `MMRET.DAT`에 `.MUB<탭>MUBPLAY $C`, `.MUC<탭>MUCPLAY $C`를 넣으면 `.MUC`·`.MUB`에서 RETURN을 눌러 연주하고, 끝나면 MM으로 돌아옵니다. 실행기 `MUCOMSXE.COM`은 필요하지 않아 2026-11-19에 뺐습니다. MM에서 MUCScope·MUBScope를 실행하면 파일 브라우저로 시작합니다. MUC2MUB·MUCPLAY·MUBPLAY는 MSX1에서도 동작하고, MUCEDIT·MUCVIEW와 두 스코프는 MSX2 이상이 필요합니다. MUCVIEW(2026-11-21 추가)는 MUC를 읽기 전용으로 열고 F1 메뉴에서 MUCPLAY를 불러 컴파일·연주·MUB 내보내기를 하는 뷰어입니다. MM에서 `.MUC`를 바로 연주하지 않고 뷰어로 열려면 `.MUC<탭>MUCVIEW $C`를 씁니다([설명서](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCView/MUCView.md)).

---

## 1단계 — 곡마다 폴더 하나

두 기계 모두에서 곡마다 폴더를 하나씩 두십시오. 곡에 필요한 모든 것이 그 옆에 있습니다.

```text
SONG/
  SONG.MUC          음악
  VOICE.DAT         외부 음색 라이브러리를 쓰는 곡이라면
  MUCOMPCM.BIN      K 채널을 쓰는 곡이라면 PCM 뱅크
```

까다롭게 구는 게 아닙니다. MSX에서는 **`#voice`와 `#pcm`의 상대 파일명이 현재 작업 디렉터리를 기준으로 해석됩니다.** `.MUC`가 어디에 있든 상관없습니다. 다른 디렉터리에서 컴파일하면 다른 앨범의 `VOICE.DAT`를 조용히 집어올 수 있습니다. 곡은 컴파일되고, 소리만 틀립니다.

이름이 같은 `VOICE.DAT`가 두 앨범에 있는 것은 아주 흔한 일입니다. 떼어 놓으십시오.

---

## 2단계 — PC에서 FM 음색 설계

[MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)의 FM 뱅크에서 음색을 편집해 VOICE.DAT로 저장하거나 MUC 안의 인라인 음색으로 넣은 뒤 곡을 다시 컴파일해도 됩니다. 아래 MUCOM88 Windows 작업도 선택할 수 있습니다.

MUCOM88 Windows에는 FM 음색 에디터(`FmToneEditor.exe`)가 들어 있습니다. 이걸 쓸 가치가 있는 이유는 플레이어와 연동된다는 점입니다. 메뉴에서 음색 에디터 연동을 켜면 편집한 내용이 **지금 연주 중인 MML에** 반영돼서, 오퍼레이터를 만지면 결과가 바로 들립니다.

음색을 꺼내는 방법은 두 가지입니다.

- **라이브러리 파일로** — 음색 데이터 파일(관례상 `voice.dat`)에 저장하고, 곡 헤더의 `#voice`로 참조합니다.
- **MML 안으로** — 에디터에서 <kbd>Ctrl</kbd>+<kbd>C</kbd>, MML에 <kbd>Ctrl</kbd>+<kbd>V</kbd> 하면 `@n:{ ... }` 정의 블록이 소스 안에 인라인으로 들어갑니다.

MUCOMSX에서는 인라인이 나은 경우가 많습니다. 붙여넣은 정의는 `.MUC`와 함께 움직입니다. 파일이 둘이 아니라 하나이고, 어긋날 것이 없습니다. 형식과, 그래도 라이브러리가 나은 경우는 **FM 음색** 페이지에서 다룰 예정입니다. 올라오기 전까지는 상류의 [음색 데이터와 음색 에디터](https://github.com/onitama/mucom88/wiki/About-voice-data-files-and-voice-editor) 문서를 참고하십시오.

---

## 3단계 — PC에서 PCM 뱅크 만들기

K 채널은 하나의 뱅크 파일에서 ADPCM 샘플을 꺼내 연주합니다. 그 뱅크는 PC에서 평범한 오디오로부터 한 번 만듭니다.

1. 샘플을 **16비트 모노** WAV로 준비합니다.
2. 포함할 파일을 순서대로 나열한 평범한 텍스트 목록 파일을 씁니다 — 보통 `pcmlist.txt`라는 이름을 씁니다. 오디오 파일은 목록과 같은 폴더에 있어야 합니다.
3. MUCOM88 Windows에서 <kbd>F1</kbd> → **Tool** → **Create PCM data file**.

뱅크 하나가 나옵니다. 기본 이름은 `mucompcm.bin`이고, 원하는 이름을 써도 됩니다. 곡 헤더의 `#pcm`으로 참조합니다.

> **변환이 오디오에 무슨 짓을 하는지 알아 두십시오.** ADPCM 변환 과정에서 샘플은 **16 kHz로 리샘플링**됩니다. 음정이 중요한 소재나 고역이 많은 소리는 성격이 달라집니다. 곡 전체를 그 위에 쌓기 전에 변환된 뱅크를 먼저 들어 보시고, 원본 WAV는 반드시 남겨 두십시오. 다시 만들 일이 생깁니다.

기존 PC-8801 ADPCM 바이너리도 WAV와 함께 목록에 넣을 수 있습니다.

---

## 4단계 — 파일 옮기기

SD 카드든 DirAsDisk든 플로피 이미지든, 곡을 조용히 망가뜨리는 단계가 여기입니다. 규칙 셋.

### 8.3 이름을 쓰고, 어디서나 일관되게

처음부터 짧게 지으십시오. `SONG.MUC`, `VOICE.DAT`, `PCM01.BIN`. `#pcm`과 `#voice`에는 8.3 형식의 파일 이름만 쓸 수 있습니다(이름 8자, 확장자 3자까지). 헤더에

```muc
#voice samplevoices.dat
```

라고 적혀 있으면 오류 21(`Name not 8.3`)로 컴파일하지 않습니다. 파일 이름을 `SAMPLEVO.DAT` 같은 8.3 이름으로 바꾸고 태그에도 같은 이름을 적으십시오. 이전 판은 긴 이름을 앞 여덟 글자로 잘라 열었지만, 지금은 자르지 않으며 긴 이름으로 복사한 파일에 붙는 `SHINOB~1.DAT` 같은 짧은 이름 별칭을 찾아 주지도 **않습니다.**

복사하기 전에 PC에서 이름을 바꾸고, 태그도 맞춰 고치십시오.

### 태그는 헤더 안에

`#voice`·`#sccvoice`·`#pcm`은 파일 맨 위의 헤더에 연속해서 적으세요. 빈 줄이나 다른 내용 뒤로 밀린 태그는 경고와 함께 무시될 수 있습니다. K 파트에 음표가 있으면 `#pcm`이 필요합니다. 파일명 없이 `#pcm`만 쓰면 `MUCOMPCM.BIN`을 사용합니다.

### 전송이 텍스트를 건드리지 않게

나중에 빌드를 바이트 단위로 비교할 생각이라면 개행과 문자 인코딩 둘 다 중요합니다. 가능하면 바이너리로 전송하십시오.

---

## 5단계 — MSX에서 작업

### MSX1 이상에서 DOS로 실행

`MUCs` 아래 `SONG.MUC`가 있는 폴더에서 다음 명령을 실행하세요. 기존 MUB를 보존하려면 쓰기 가능한 폴더에 복사해 시험하세요.

```dos
MUCPLAY SONG.MUC
MUC2MUB SONG.MUC /P
MUBPLAY SONG.MUB
```

`/P`는 PCM 뱅크를 MUB에 포함합니다. 생략하면 태그에 지정한 PCM 파일을 MUB와 같은 폴더에 두세요. Makoto 없이 들으려면 [내장 PSG 예제](MSX-Targets-ko)를 사용하세요.

### MSX2 이상에서 편집 또는 열람

```text
MUCEDIT SONG.MUC
```

에디터 안에서 <kbd>F1</kbd> <kbd>2</kbd>로 컴파일 → 결과 확인 → <kbd>F1</kbd> <kbd>3</kbd>으로 연주. 마음에 들면 <kbd>Ctrl</kbd>+<kbd>S</kbd>로 저장합니다.

읽기 전용으로 열려면 `MUCVIEW SONG.MUC`를 실행하세요. 두 프로그램 모두 MUCPLAY를 호출합니다. `F1 → 2`로 컴파일하고 `F1 → 3`으로 연주한 뒤 `F1 → 4`로 MUB를 내보냅니다. PCM 뱅크를 포함하려면 `Y`를 누르세요. v1.5.3의 에디터와 뷰어를 그대로 써도 `MUCPLAY.COM`과 `MUCPLAY.MXR`은 함께 교체하세요.

컴파일 전에 저장할 필요는 **없습니다.** 에디터는 메모리의 버퍼를 컴파일합니다. 다만 저장과 컴파일은 다른 동작이고, 연주도 또 다른 동작입니다. 이 구분이 낯설다면 [MUCEdit 설명서](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEdit.md)를 보십시오.

앨범 전체를 한 번에 처리하려면 `MUC2MUB`가 DOS 배치 파일에서 한 번에 `.MUC` 하나씩 변환합니다. 세션도 연주도 없고, 에디터가 개행 정규화 후 60,000바이트까지 받는 것과 달리 **64 KiB까지의 소스**를 받습니다.

---

## 6단계 — 반복 작업

무엇을 다시 해야 하는지는 무엇을 바꿨는지에 달려 있습니다.

| 바꾼 것 | 다시 할 것 |
|---|---|
| MML의 음표·템포·표현 | 컴파일, 연주 |
| **인라인** `@n:{...}` 음색 | 컴파일, 연주 — `.MUC` 안에 있으므로 |
| **라이브러리** 파일의 음색 | `VOICE.DAT`를 MSX로 다시 복사한 뒤 컴파일 |
| PCM 뱅크의 샘플 | PC에서 뱅크를 다시 만들고, 다시 복사한 뒤 컴파일 |
| 아무것도 — 파일만 다시 열었음 | 연주 전에 컴파일. `Play`는 현재 텍스트가 아니라 마지막 컴파일 결과를 씁니다 |

마지막 줄에는 누구나 한 번은 걸립니다. 편집하고, 연주를 누르고, 예전 버전이 들리고, 에디터가 고장 났다고 결론짓습니다. 아닙니다. 그 사이에 컴파일한 것이 없을 뿐입니다.

---

## 자주 걸리는 함정

| 증상 | 대개는 |
|---|---|
| 오류는 없는데 FM 파트 소리가 이상함 | 엉뚱한 `VOICE.DAT`를 집어옴 — 작업 디렉터리와 8.3 이름 확인 |
| `19 PCM file in #pcm tag not found` | 현재 폴더와 뱅크 이름을 확인하세요. 이름 없는 `#pcm`은 `MUCOMPCM.BIN`을 찾습니다. |
| `20 K part needs a #pcm tag` | K 파트에 음표가 있습니다. 헤더에 `#pcm`을 추가하세요. |
| 곡은 나오는데 한 파트가 빠짐 | 음원 미검출 경고를 확인하세요. 대문자 파트명은 1열에서 시작하고 그 뒤를 공백이나 탭으로 구분합니다. 행 앞에 공백이 있으면 그 행을 연주하지 않습니다. |
| MUB에서 PCM을 들을 수 없음 | 태그에 지정한 뱅크를 MUB 옆에 두거나 `MUC2MUB SONG.MUC /P`로 포함하세요. |
| 수정이 반영되지 않음 | 컴파일했는지, 그리고 PC에서 고쳤다면 `.MUC`를 다시 복사했는지 |

**문제 해결** 페이지에서 제대로 다룰 예정입니다. 올라오기 전까지는 [MUCEdit 설명서](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCEdit/MUCEdit.md)의 오류·경고 레퍼런스를 참고하십시오.

**MUB 저장 오류** (MUC2MUB·MUCPLAY `/MUB`) — 임시 파일을 먼저 쓰고 닫은 뒤 기존 MUB를 백업하고 새 파일을 설치하는 순서를 유지합니다. 아래 세 오류 중 하나가 발생하면 두 프로그램 모두 DOS 종료 코드 1을 반환합니다. 다시 시도하기 전에 기존 MUB와 남은 `M2MTEMP.$$$`·`M2MBACK.$$$`를 따로 보관하세요.

| 메시지 | 실패한 단계와 파일 상태 |
|---|---|
| `Cannot close output file` | 임시 파일을 닫지 못했습니다. 기존 MUB를 교체하기 전입니다. |
| `Cannot rename output file` | 기존 파일을 백업 이름으로 바꾸거나 새 파일에 최종 이름을 붙이지 못했습니다. 복원까지 실패했다면 `M2MBACK.$$$`에 원본이 남습니다. |
| `Cannot delete backup file` | 새 MUB는 이미 최종 이름으로 저장됐고 이전 파일의 백업만 남았습니다. |

**Sunrise IDE** — Nextor 2.0.1 커널은 배치 실행 중 이름 변경을 거부할 수 있습니다. 일괄 변환에는 검증한 2.1.4를 권장합니다. 2.0.1에서는 배치가 끝난 뒤 DOS 프롬프트에서 직접 실행하세요.
