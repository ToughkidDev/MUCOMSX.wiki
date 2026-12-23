# MucoMSX v1.6.1-Stable 변경 사항

2026년 12월 24일 · [English](Release-Update-261224) · [한국어](Release-Update-261224-ko) · [日本語](Release-Update-261224-ja)

**OPNA와 MSX 확장 파트를 함께 쓰는 악보**를 이전 버전으로 컴파일했다면 원본 MUC를 보관하고 새 버전으로 다시 확인하세요. 이미 잘못 저장된 MUB는 자동으로 복구되지 않습니다. 정상적인 기존 MUB와 명령은 그대로 사용할 수 있습니다.

## 다운로드

| [MucoMSX - v1.6.1-Stable](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.1) | 구성 | SHA-256 |
|---|---|---|
| [MucoMSX_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MucoMSX_261224.zip) | COM 5개, MXR 3개, MUC 53개, MUB 53개 | `d7e9b94b4797e308c55129ebcb3a0c9052beb476f776e444e17d52e4925006bb` |
| [MucoMSX_Docs_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MucoMSX_Docs_261224.zip) | 한국어·영어·일본어 설명서와 오프라인 위키 | `4de7586368a228cde1fd40357bc2f1b11c4f61df26d41a8fb57ac159898c4e3b` |
| [MUCSCOPE_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MUCSCOPE_261224.zip) | [MUCScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCScope/MUCScope_User_Guide_KO.md) · MSX2 이상 · 53 MUC + 4 MUB | `603a8760665022448731a31b14eff93c2d4f71fa22b156f24e525b42f5cd7af1` |
| [MUBSCOPE_261224.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.1/MUBSCOPE_261224.zip) | [MUBScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUBScope/MUBScope_User_Guide_KO.md) · MSX2 이상 · 49 MUB | `2f42556aac511acdbdaa0f2be916965ce662470cc27dbd91efe5fadadd08f19b` |

## 한눈에 보기

| 항목 | v1.6 | v1.6.1 |
|---|---|---|
| 혼합 DATA가 16,384바이트 이상일 때 | 손상된 MUB가 저장될 수 있음 | 오류 18로 저장 전 중단 |
| PSG 믹서 초기화 | 일부 곡에서 톤이 들리지 않음 | 악보에 지정한 톤이 정상적으로 발음됨 |
| 재생기 4종의 출력 큐 엔진 코드 영역 | 2KiB | 4KiB |

## 바뀐 점

- **컴파일과 저장** — OPNA 데이터와 MSX 음악 객체를 합친 뒤 디렉터리·음색·종료 바이트까지 검사합니다. 내부 DATA는 최대 16,383바이트이고 MSX 음악 객체 자체는 공유 음색을 포함해 최대 4,096바이트입니다. 원본 MUC나 완성된 MUB의 전체 파일 크기는 이 기준과 다릅니다.
- **오류 대처** — `Mix >=16KiB`와 오류 18이 나오면 악보를 줄이거나 분할하세요. 곡 전체의 크기 오류이므로 특정 줄 번호는 표시되지 않습니다. MUC2MUB는 DOS 종료값 1을 반환하며 같은 이름의 파일을 보존합니다. 배치 작업에서는 파일이 있는지만 확인하면 이전 파일을 재생할 수 있습니다. 컴파일 성공 여부를 먼저 확인하세요.
- **PSG와 FM** — 일부 곡에서 PSG 톤이 들리지 않던 믹서 초기화 문제를 수정했습니다. 첫 틱에 FM 음색 설정과 키온이 몰릴 때 발음 간격이 짧아지는 문제를 줄였습니다. MUCPLAY·MUBPLAY·MUCScope·MUBScope의 큐 엔진 코드 공간을 늘렸습니다. 저장 가능한 이벤트 수가 두 배라는 뜻은 아닙니다.
- **샘플** — 동봉 MUC 53개를 이번 버전의 MUC2MUB로 `/P` 컴파일했습니다. MUB 49개는 `MUBs`에, 4개는 `MUCs` 하위 폴더에 있습니다. 이 중 44개에 PCM 뱅크가 들어 있습니다. 공백으로 시작하는 행은 기존과 같이 연주하지 않습니다.

## 처음 설치하기

처음 설치할 때는 이전 버전이 필요 없습니다. 아래 순서로 설치한 뒤 “업데이트 방법”은 건너뛰세요.

1. **필요한 것** — MSX-DOS 2 또는 Nextor, 매퍼 RAM 512KiB 이상, SD 카드나 HDD를 준비합니다. MUCEDIT·MUCVIEW는 80열 화면을 지원하는 MSX2 이상에서 사용합니다. OPNA 파트는 Makoto(YM2608), OPLL은 내장 MSX-MUSIC 또는 FM-PAC, SCC 계열은 곡에 맞는 SCC 또는 SCC+가 있어야 들립니다.
2. **툴체인** — `MucoMSX_261224.zip`의 COM 5개와 MXR 3개를 쓰기 가능한 한 폴더에 복사합니다. 예를 들어 `A:\MUCOMSX`에 설치했다면 `PATH + A:\MUCOMSX`로 검색 경로에 넣습니다. MSX에서 사용할 파일 이름은 DOS 8.3 형식으로 맞춥니다.
3. **샘플 실행** — `MUCs`와 `MUBs`를 하위 폴더째 복사하세요. `DIR`로 곡 폴더에서 파일명을 확인하고 아래 예시의 `SONG`을 실제 이름으로 바꿔 사용하세요. `MUCPLAY SONG.MUC`로 바로 연주하거나 `MUC2MUB SONG.MUC /P`로 컴파일한 뒤 `MUBPLAY SONG.MUB`로 연주할 수 있습니다. 편집할 때는 `MUCEDIT SONG.MUC`, 읽기 전용으로 열 때는 `MUCVIEW SONG.MUC`를 사용하세요.
4. **스코프(선택)** — `MUBSCOPE_261224.zip`과 `MUCSCOPE_261224.zip` 중 쓸 것을 각각 별도 폴더에 풉니다. COM·MXR·BIN과 `SKINS`의 하위 구조를 그대로 두고 `MUBSCOPE` 또는 `MUCSCOPE`를 실행합니다.
5. **설명서와 음색 편집** — PC에서 `MucoMSX_Docs_261224.zip`을 풀고 `START_HERE.md` 또는 `index.html`을 엽니다. FM 음색·SCC 파형·PCM은 [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)에서 편집해 MUC와 같은 폴더에 둡니다.

## 업데이트 방법

1. 악보와 설정을 백업하고 MUCEDIT·MUCVIEW를 종료합니다. 남은 세션은 **기존 버전**의 `MUCPLAY /RELEASE`로 해제합니다.
2. `MucoMSX_261224.zip`의 `MUCPLAY.COM`과 `MUCPLAY.MXR`, `MUBPLAY.COM`과 `MUBPLAY.MXR`, `MUC2MUB.COM`과 `MUC2MUB.MXR`을 각 쌍이 섞이지 않게 함께 교체합니다. `MUCEDIT.COM`과 `MUCVIEW.COM`은 v1.6과 같습니다. 새 MUCPLAY를 사용하면 컴파일·연주·EXPMUB에 변경 사항이 적용됩니다.
3. **MSX2 이상**에서 두 스코프는 각각의 ZIP에 들어 있는 COM·MXR·BIN을 모두 함께 교체합니다. 기존 스킨은 유지할 수 있습니다. 샘플을 직접 수정했다면 먼저 백업한 뒤 `MUBs`의 49곡과 `MUCs` 안의 MUB 4곡을 새 파일로 교체하세요.
4. **v1.6 이전 버전에서 올릴 때** — 셔플 `s`를 쓰면서 같은 음을 `&`로 이었거나, `^`로 길이를 늘렸거나, 중괄호 포르타멘토를 쓴 곡은 원본 MUC에서 다시 컴파일하세요. 포르타멘토 뒤에 같은 음을 이었다면 **셔플이 없어도** 다시 컴파일해야 합니다. 기존 MUB를 재생하는 것만으로 저장된 길이가 바뀌지는 않습니다.
5. v1.5.3-Stable보다 이전 버전에서 올린다면 [v1.5.3-Stable 업데이트 안내](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.5.3-Stable)의 FM 음색, `@255`와 `#pcm` 주의 사항도 확인하세요.

## 필요 환경과 알려진 제한

- **MSX1** — 두 스코프는 안내를 표시하고 키를 누르면 종료됩니다. MUCPLAY·MUBPLAY는 Makoto를 찾지 못하면 화면의 수직 귀선 신호(VBlank, 50/60Hz)를 사용합니다. 빠른 구간에서 여러 틱이 한 화면 주기에 몰릴 수 있습니다.
- **스코프 화면과 속도** — 일반 Z80(3.58MHz)은 파일 브라우저만 표시합니다. 지원 Panasonic의 Z80B(5.37MHz)와 turbo R의 R800은 전체 화면을 쓰며 `/N`으로 자동 가속을 끌 수 있습니다. 미리 계산하는 동안 첫 소리까지 시간이 걸릴 수 있고, 직접 출력으로 바뀌거나 부하가 큰 구간에서는 순간 지연이 남을 수 있습니다.
- **Sunrise IDE** — Nextor 2.0.1 커널은 배치 실행 중 이름 변경을 거부할 수 있습니다. 일괄 변환에는 2.1.4를 권장합니다. 2.0.1에서는 배치가 끝난 뒤 DOS 프롬프트에서 직접 실행하세요.
- **OCM·WebMSX** — OCM은 `/N`과 관계없이 CPU 8.06MHz, 슬롯 3.58MHz로 동작합니다. 표준 또는 Turbo Pana 모드에서 시작하면 저장한 사용자 지정 속도가 7단계로 바뀔 수 있습니다. WebMSX의 내장 SD에서 SCC+를 쓸 때는 `?MACHINE=OCM&OCM_DIP_SW=136`으로 시작하세요. OCMMFR에서 쓰기 오류가 나면 내장 SD에 저장하세요. 소리가 찌그러질 때는 URL에 `&VOL=0.4`를 추가해 보세요.

날짜별 변경 내역은 문서 ZIP의 `shared/docs/RELEASE_NOTES.md`에 있습니다. 두 스코프의 키와 화면 설명은 각 ZIP의 `MUCScope_User_Guide_KO.md`와 `MUBScope_User_Guide_KO.md`에서 확인하세요.

## 관련 문서

[MUC2MUB](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUC2MUB) · [MUCPLAY](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUCPlay) · [MUBPLAY](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUBPlay) · [MUCScope](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUCScope) · [MUBScope](https://github.com/ToughkidDev/MUCOMSX/tree/main/MUBScope)

[v1.6.0-Stable](Release-Update-261221-ko) · [Wiki](Home-ko)
