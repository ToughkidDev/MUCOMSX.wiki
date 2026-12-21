# MucoMSX v1.6.0-Stable 변경 사항

2026년 12월 21일 · [English](Release-Update-261221) · [한국어](Release-Update-261221-ko) · [日本語](Release-Update-261221-ja)

v1.6부터는 Makoto가 없어도 MSX 내장 PSG로 만든 곡을 들을 수 있습니다. 여러 칩을 함께 쓰는 곡은 장착된 칩의 파트만 들립니다. **두 스코프는 MSX2 이상에서 사용하세요.** MSX1에서는 MUC2MUB·MUCPLAY·MUBPLAY를 계속 쓸 수 있습니다.

## 다운로드

| [MucoMSX - v1.6.0-Stable](https://github.com/ToughkidDev/MUCOMSX/releases/tag/v1.6.0) | 구성 | SHA-256 |
|---|---|---|
| [MucoMSX_261221.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.0/MucoMSX_261221.zip) | COM 5개, MXR 3개, MUC 53개, MUB 53개 | `49e70bc7f1b225dc435264230e997799a882f24c5a244f1f10d73aa3471af8b6` |
| [MucoMSX_Docs_261221.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.0/MucoMSX_Docs_261221.zip) | 한국어·영어·일본어 설명서와 오프라인 위키 | `ca8ac7f9e8c47582e7f9d81aa17bc0cd67cda06254738b78a5617118f29d86c4` |
| [MUCSCOPE_261221.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.0/MUCSCOPE_261221.zip) | [MUCScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCScope/MUCScope_User_Guide_KO.md) · MSX2 이상 · 53 MUC + 4 MUB | `c10a149d8fd96ebd750e06a463e70c29822bb530d45ca48db919496883257c47` |
| [MUBSCOPE_261221.zip](https://github.com/ToughkidDev/MUCOMSX/releases/download/v1.6.0/MUBSCOPE_261221.zip) | [MUBScope](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUBScope/MUBScope_User_Guide_KO.md) · MSX2 이상 · 49 MUB | `8513c52ea49409fb43a5bfce66d371fdeb1446591f42cd02a867d8d1445e4024` |

## 한눈에 보기

| 항목 | v1.5.3-Stable | v1.6 |
|---|---|---|
| Makoto가 없는 MUCPLAY·MUBPLAY | PSG만 쓰는 곡도 시작하지 못함 | 경고를 표시하고 연주를 계속함 |
| MSX1에서 Makoto 사용 | Timer B에 맞춰 계산한 뒤 바로 출력 | 미리 계산한 데이터를 출력 대기열에 넣고 Timer B에 맞춰 출력 |
| 셔플 `s`와 `&`·`^`·`{ }` | 일부 길이에서 셔플과 다음 음의 가감 순서가 빠짐 | 각 길이에 적용하고 다음 차례로 넘어감 |
| 셔플 결과가 1–255틱 범위를 벗어날 때 | 파트가 일찍 끝나거나 음 길이가 달라질 수 있음 | 컴파일 오류 1 `Invalid parameter` |
| 포르타멘토 뒤 같은 음 이음 | 중괄호 앞 음이 길어지거나 음이 빠질 수 있음 | 슬라이드 음이 길어짐 |
| 재생 전 `Buffer` 표시 중 정지 키 | 채우기가 끝날 때까지 기다릴 수 있음 | 첫 음을 내기 전까지 정지 키를 확인 |
| 두 스코프의 최소 기종 | MSX1 | **MSX2** |
| 스코프에서 폴더·드라이브 변경 | 일반 Z80에서만 연주를 잠시 멈춤 | 모든 지원 기종에서 잠시 멈췄다가 같은 위치에서 재개 |
| MUB 저장 오류 | 이름 변경 실패도 파일 닫기 실패로 표시 | 닫기·이름 변경·백업 삭제를 구분 |
| 바뀐 프로그램 | | MUC2MUB, MUCPLAY, MUBPLAY, MUBScope, MUCScope |
| 동봉 MUB | 기존 53곡 | 동봉한 MUC 53곡을 v1.6에서 다시 컴파일 |
| 그대로인 것 | | MUCEDIT·MUCVIEW 본체, MUC 원본과 음색·PCM 파일, 스킨 |

## 바뀐 점

- **샘플 MUB** — 동봉한 MUC 53곡을 v1.6의 `MUC2MUB`로 모두 다시 컴파일했습니다. `/P` 옵션을 사용해 PCM을 쓰는 44곡에 뱅크를 넣었습니다. 툴체인과 두 스코프의 같은 곡은 파일 내용도 같습니다.
- **이전 샘플과의 차이** — `stk004`는 원본 18행의 선두 공백 때문에 G 파트를 연주하지 않습니다. 이전에 MUB8이었던 10곡은 이번에 muPb로 생성되며, `bos010` 등에서 FM 음정 레지스터에 쓰는 값이 이전 샘플과 다릅니다.
- **음원 칩이 일부 없을 때** (MUCPLAY·MUBPLAY·두 스코프) — 예를 들어 OPNA·PSG·SCC+를 함께 쓰는 곡에서 Makoto만 없으면 PSG와 SCC+가 원래 순서대로 연주됩니다. 빠진 파트의 명령과 시간도 처리하므로 다른 파트의 박자가 유지됩니다. 곡에 쓰인 음원이 하나도 없으면 무음으로 진행합니다.
- **경고를 읽는 법** — MUCPLAY·MUBPLAY는 시작할 때 Makoto가 없으면 `Makoto (OPNA) not detected.`를 표시합니다. OPLL이나 SCC를 처음 쓸 때 해당 칩이 없으면 `MSX-MUSIC (OPLL) not detected.` 또는 `SCC/SCC+ not detected.`가 나옵니다. 스코프는 제목 앞에 `NOT DETECTED OPLL SCC`처럼 곡에 필요한 칩 중 없는 것만 표시합니다. 확인 키를 누를 필요가 없습니다.
- **SSG 확장 파형** — `#SSGExtend On`에서 SCC와 SCC+를 모두 찾지 못해도 Makoto가 있으면 D·E·F의 음을 기본 SSG로 들을 수 있습니다. 확장 파형은 SCC 계열, 노이즈와 하드웨어 엔벌로프는 Makoto를 사용합니다. MSXD·MSXE·MSXF는 내장 PSG 파트입니다.
- **셔플과 음 길이** (MUC2MUB·MUCPLAY·MUCScope) — 같은 음을 `&`로 이을 때와 `^`로 길이를 더할 때도 더하기와 빼기가 교대로 적용됩니다. 중괄호 포르타멘토는 길이가 정해진 뒤 한 번만 적용합니다. 쉼표는 차례를 바꾸지 않습니다. 아래 예는 모두 `C96 l16 s1`로 시작하며 숫자는 음 길이(틱)입니다.

  | 악보 | v1.5.3-Stable | v1.6 |
  |---|---|---|
  | `{f8g} d+` | 12, 7 | 13, 5 |
  | `c&c d c` | 13, 5, 7 | 12, 7, 5 |
  | `c8^8 d c` | 25, 5, 7 | 24, 7, 5 |

- **셔플 범위 검사** — `C96 l32 s3 c d`에서 두 번째 음은 0틱이 됩니다. MUB에서 0은 파트 끝을 뜻하므로 컴파일할 때 오류 1로 알립니다. `s2`로 줄이면 두 음은 5틱과 1틱이 됩니다. `s-1`과 같은 음수 셔플도 계산 결과가 범위 안이면 쓸 수 있습니다.
- **포르타멘토 뒤의 이음** — 셔플을 쓰지 않아도 `c {f8f+}& f`의 마지막 `f`가 앞의 `c`에 더해지던 문제를 고쳤습니다. 합친 길이가 128틱 이상일 때 앞 음과 슬라이드가 함께 빠지던 경우도 고쳤습니다. *Black Bird*의 「05 Violence Energy」는 B·E·H 파트에서 12틱이 앞 음에서 슬라이드로 옮겨졌고, 「08 Danbai」는 B·F·H 파트에서 빠졌던 48틱 음과 슬라이드가 복원됐습니다.
- **일반 Z80의 연주 부하** (MUCPLAY·MUBPLAY) — 처음부터 빈 파트와 아직 사용하지 않은 효과의 반복 검사를 줄였습니다. 같은 슬롯의 매퍼 세그먼트 2–4개에 걸친 64KiB 미만의 곡은 데이터를 더 짧은 경로로 읽습니다. MUBPLAY는 조건에 맞는 단일 페이지 `muPb0100` 곡에서 페이지 순회를 생략하고, MUCPLAY도 MUBPLAY의 빠른 FM 소프트웨어 LFO 처리를 사용합니다.
- **칩에 쓰는 횟수와 시점** — OPNA SSG의 같은 음량을 되풀이해 쓰는 일을 줄였습니다. 같은 값을 써도 엔벌로프를 다시 시작하는 쓰기는 유지합니다. 직접 쓰기 명령 `y`의 값 255가 빠질 수 있던 경우도 고쳤습니다. OPLL 리듬·효과를 한꺼번에 처리하는 도중에도 다음 출력 시각을 확인합니다.
- **FM 이음과 ADPCM** (MUCPLAY·MUBPLAY·두 스코프) — FM에서 음을 끊지 않고 음높이를 바꿔도 소프트웨어 LFO의 카운터가 처음으로 돌아가지 않습니다. ADPCM은 재생 시작 시 내부 기본 음량이 250–255이면 0으로 처리한 뒤 음색별 음량 보정을 적용합니다. 악보의 `v` 입력 범위는 그대로입니다.
- **MSX1과 turbo R** — MSX1에서 Makoto와 매퍼 공간이 있으면 미리 계산한 데이터를 Timer B에 맞춰 내보냅니다. 대기열 공간을 확보하지 못하면 직접 출력합니다. turbo R은 음색 설정이나 페이지 읽기가 길어질 때도 4kHz 타이머를 확인해 시간이 된 음을 내보냅니다.
- **시작·정지·곡 전환** (MUCPLAY·MUBPLAY) — `Buffer 100%` 표시 직후에도 첫 출력 전에 정지 키를 확인합니다. 이때 정지하면 첫 음이 나지 않고 누른 키도 DOS에 남지 않습니다. 곡 전환 시 OPNA FM 오퍼레이터 24개의 음량과 릴리스를 초기화한 뒤 키를 꺼서 앞 곡의 잔음이 다음 곡에 남는 문제를 고쳤습니다.
- **반복 종료** — 페이지 방식 곡은 `/L<n>`의 횟수에 도달한 틱에 종료 조건을 다시 확인합니다. *Fantasy Zone II DX* 「27 L or R? [Ranking B]」의 `/L2` 시험에서 실행 순서에 따라 끝이 2–5틱 길어지던 문제가 사라져 1,635틱에 끝났습니다. `L`이 없는 파트가 아직 연주 중이면 그 파트가 끝날 때까지 기다립니다.
- **스코프의 연속 재생** — 대기열이 비어 직접 출력으로 바뀔 때 연주가 멈추거나, 반대로 대기열이 꽉 찬 고속 기종에서 FM 음이 일찍 꺼지고 긴 공백이 생기던 문제를 고쳤습니다. 매퍼 전환 중 인터럽트가 겹쳐 메모리 안의 악보를 덮어쓰던 경우도 고쳤습니다.
- **스코프의 첫 음과 화음** — Makoto 사용 시 MSX 칩 확장 음표도 대기열에 넣을 수 있습니다. 첫 음의 화면 표시 정보 중 일부를 미리 계산하고, 짧은 SCC+ 쓰기를 묶어 슬롯 전환을 줄였습니다. SCC에 쓴 뒤 인터럽트가 꺼진 채로 남아 다음 출력이 늦어지던 경우도 고쳤습니다. 일반 Z80에서는 화음을 구성하는 음을 연달아 출력하고, 일시정지 복원에 필요한 값은 모아서 기록합니다.
- **스코프의 음색과 음량** — MSX-MUSIC 리듬(`MSXG`)의 첫 드럼이 울리기 전에 음정을 설정합니다. MUCScope에서 음색을 바꾼 뒤 MSX-MUSIC 6번 채널의 음량 변경이 빠지던 경우와, 일반 Z80에서 일시정지·배속·페이드 조작 뒤 FM 음량·좌우 배치와 SSG 음량이 제대로 돌아오지 않던 경우를 고쳤습니다.
- **스코프 조작** — 키 입력, 연주, 화면 갱신 순으로 처리합니다. 부하가 크면 화면을 건너뜁니다. 목록에서 커서를 움직이거나 `+`·`-`로 페이지를 넘길 때는 연주가 계속됩니다. 폴더·드라이브를 바꾸는 동안에는 `Esc`·`←`·`Backspace`까지 모두 버립니다. 전체 화면에서 `Tab`으로 채널·스펙트럼을 바꾸거나 `Shift+Tab`·`C`로 칩 페이지를 바꿀 때도 잠시 멈추고 전환 중 입력을 버립니다. 전환 후에는 배속·페이드와 재생 상태가 돌아옵니다. 사용자가 일시정지한 곡은 계속 멈춰 있습니다.
- **DOS 종료 코드** — DOS에서 직접 실행한 MUCPLAY·MUBPLAY는 정상 종료와 키 정지에 0, 파일·형식·컴파일·연주 시작 오류에 1을 돌려줍니다. 음원 미감지 경고만 있으면 0입니다. MUCEDIT·MUCVIEW에서 호출한 경우에는 해당 화면으로 돌아옵니다.
- **MUB 저장 오류** (MUC2MUB·MUCPLAY `/MUB`) — 임시 파일을 먼저 쓰고 닫은 뒤 기존 MUB를 백업하고 새 파일을 설치하는 순서를 유지합니다. 아래 세 오류 중 하나가 발생하면 두 프로그램 모두 DOS 종료 코드 1을 반환합니다. 다시 시도하기 전에 기존 MUB와 남은 `M2MTEMP.$$$`·`M2MBACK.$$$`를 따로 보관하세요.

  | 메시지 | 실패한 단계와 파일 상태 |
  |---|---|
  | `Cannot close output file` | 임시 파일을 닫지 못했습니다. 기존 MUB를 교체하기 전입니다. |
  | `Cannot rename output file` | 기존 파일을 백업 이름으로 바꾸거나 새 파일에 최종 이름을 붙이지 못했습니다. 복원까지 실패했다면 `M2MBACK.$$$`에 원본이 남습니다. |
  | `Cannot delete backup file` | 새 MUB는 이미 최종 이름으로 저장됐고 이전 파일의 백업만 남았습니다. |

## 처음 설치하기

처음 설치할 때는 이전 버전이 필요 없습니다. 아래 순서로 설치한 뒤 “업데이트 방법”은 건너뛰세요.

1. **필요한 것** — MSX-DOS 2(2.20에서 확인) 또는 Nextor, 매퍼 RAM 512KiB 이상, SD 카드나 HDD를 준비합니다. MUCEDIT·MUCVIEW는 80열 화면을 지원하는 MSX2 이상에서 사용합니다. OPNA 파트는 Makoto(YM2608), OPLL은 내장 MSX-MUSIC 또는 FM-PAC, SCC 계열은 곡에 맞는 SCC 또는 SCC+가 있어야 들립니다.
2. **툴체인** — `MucoMSX_261221.zip`의 COM 5개와 MXR 3개를 쓰기 가능한 한 폴더에 복사합니다. 예를 들어 `A:\MUCOMSX`에 설치했다면 `PATH + A:\MUCOMSX`로 검색 경로에 넣습니다. MSX에서 사용할 파일 이름은 DOS 8.3 형식으로 맞춥니다.
3. **샘플로 확인** — `MUCs`(53곡)와 `MUBs`(49곡)를 하위 폴더째 복사합니다. `MUCs` 안의 `THE_SUPER_SHINOBI_MML_msPb0102_Improved` 폴더에는 MUB 4개가 별도로 들어 있습니다. `MUCs`에서 `BOS010.MUC`가 있는 폴더로 이동한 뒤 `MUCPLAY BOS010.MUC`, `MUC2MUB BOS010.MUC /P`, `MUBPLAY BOS010.MUB` 순으로 실행합니다. 편집은 `MUCEDIT BOS010.MUC`, 읽기 전용으로 열 때는 `MUCVIEW BOS010.MUC`를 사용합니다.
4. **스코프(선택)** — `MUBSCOPE_261221.zip`과 `MUCSCOPE_261221.zip` 중 쓸 것을 각각 별도 폴더에 풉니다. COM·MXR·BIN과 `SKINS`의 하위 구조를 그대로 두고 `MUBSCOPE` 또는 `MUCSCOPE`를 실행합니다.
5. **설명서와 음색 편집** — PC에서 `MucoMSX_Docs_261221.zip`을 풀고 `START_HERE.md` 또는 `index.html`을 엽니다. FM 음색·SCC 파형·PCM은 [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/)에서 편집해 MUC와 같은 폴더에 둡니다.

## 업데이트 방법

1. 악보와 설정을 백업하고 MUCEDIT·MUCVIEW를 종료합니다. 남은 세션은 **기존 버전**의 `MUCPLAY /RELEASE`로 해제합니다.
2. `MucoMSX_261221.zip`의 `MUCPLAY.COM`과 `MUCPLAY.MXR`, `MUBPLAY.COM`과 `MUBPLAY.MXR`, `MUC2MUB.COM`과 `MUC2MUB.MXR`을 각 쌍이 섞이지 않게 함께 교체합니다. `MUCEDIT.COM`과 `MUCVIEW.COM`은 v1.5.3-Stable과 같습니다. 새 MUCPLAY를 사용하면 컴파일·연주·EXPMUB에 변경 사항이 적용됩니다.
3. **MSX2 이상**에서 두 스코프는 각각의 ZIP에 들어 있는 COM·MXR·BIN을 모두 함께 교체합니다. 기존 스킨은 유지할 수 있습니다. 샘플을 직접 수정했다면 먼저 백업한 뒤 `MUBs`의 49곡과 `MUCs` 안의 MUB 4곡을 새 파일로 교체하세요.
4. **다시 컴파일할 곡** — 셔플 `s`를 쓰면서 같은 음을 `&`로 이었거나, `^`로 길이를 늘렸거나, 중괄호 포르타멘토를 쓴 곡은 원본 MUC에서 다시 컴파일하세요. 포르타멘토 뒤에 같은 음을 이었다면 **셔플이 없어도** 다시 컴파일해야 합니다. 기존 MUB를 재생하는 것만으로 저장된 길이가 바뀌지는 않습니다.
5. v1.5.3-Stable보다 이전 버전에서 올린다면 [v1.5.3-Stable 업데이트 안내](Release-Update-261212-ko)의 FM 음색, `@255`와 `#pcm` 주의 사항도 확인하세요.

## 필요 환경과 알려진 제한

- **MSX1** — 두 스코프는 안내를 표시하고 키를 누르면 종료됩니다. MUCPLAY·MUBPLAY는 Makoto를 찾지 못하면 화면의 수직 귀선 신호(VBlank, 50/60Hz)를 사용합니다. 빠른 구간에서 여러 틱이 한 화면 주기에 몰릴 수 있습니다.
- **스코프 화면과 속도** — 일반 Z80(3.58MHz)은 파일 브라우저만 표시합니다. 지원 Panasonic의 Z80B(5.37MHz)와 turbo R의 R800은 전체 화면을 쓰며 `/N`으로 자동 가속을 끌 수 있습니다. 미리 계산하는 동안 첫 소리까지 시간이 걸릴 수 있고, 직접 출력으로 바뀌거나 부하가 큰 구간에서는 순간 지연이 남을 수 있습니다.
- **Sunrise IDE** — Nextor 2.0.1 커널은 배치 실행 중 이름 변경을 거부할 수 있습니다. 일괄 변환에는 검증한 2.1.4를 권장합니다. 2.0.1에서는 배치가 끝난 뒤 DOS 프롬프트에서 직접 실행하세요.
- **OCM·WebMSX** — OCM은 `/N`과 관계없이 CPU 8.06MHz, 슬롯 3.58MHz로 동작합니다. 표준 또는 Turbo Pana 모드에서 시작하면 저장한 사용자 지정 속도가 7단계로 바뀔 수 있습니다. WebMSX의 내장 SD에서 SCC+를 쓸 때는 `?MACHINE=OCM&OCM_DIP_SW=136`으로 시작하세요. OCMMFR에서 쓰기 오류가 나면 내장 SD에 저장하세요. 소리가 찌그러질 때는 URL에 `&VOL=0.4`를 추가해 보세요.

날짜별 변경 내역은 문서 ZIP의 `shared/docs/RELEASE_NOTES.md`에 있습니다. 두 스코프의 키와 화면 설명은 각 ZIP의 `MUCScope_User_Guide_KO.md`와 `MUBScope_User_Guide_KO.md`에서 확인하세요.

---

[홈](Home-ko) · [작업 흐름](Workflow-ko) · [제한값과 사양](Limits-and-Specs)
