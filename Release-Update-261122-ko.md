# 2026년 11월 22일 툴체인 사용 안내

[English](Release-Update-261122) · [한국어](Release-Update-261122-ko) · [日本語](Release-Update-261122-ja)

## 설치

COM 파일 5개를 같은 폴더에 풉니다. MUC2MUB·MUCPLAY·MUBPLAY에는 같은 배포본의 동명 MXR 파일을 함께 둡니다. MUCEDIT와 MUCVIEW는 MUCPLAY를 호출합니다. ZIP의 `MUCs`에는 MUC 53곡, `MUBs`에는 컴파일된 MUB 49곡이 있습니다. 악보와 함께 제공된 음색·PCM 파일은 곡 폴더에 둡니다.

## DOS에서 연주하고 MUB 만들기

MSX-DOS 2 또는 Nextor에서 곡 폴더로 이동한 후 목적에 맞는 명령을 실행합니다. 악보는 MUCPLAY, 컴파일한 파일은 MUBPLAY로 연주합니다. MUC2MUB는 Makoto 없이 컴파일할 수 있습니다. 두 플레이어는 PSG 전용곡을 포함해 연주할 때 Makoto(YM2608)가 필요합니다.

```text
MUCPLAY SONG.MUC
MUC2MUB SONG.MUC /P
MUBPLAY SONG.MUB /L2
```

`#voice`와 `#pcm`에는 DOS 8.3 파일명을 씁니다. 긴 이름을 쓰면 오류 21이 발생합니다. 외부 PCM을 사용할 때는 뱅크 파일을 MUB와 같은 폴더에 둡니다. 한 파일로 배포하려면 컴파일할 때 `/P`를 붙여 PCM을 포함합니다.

## Multi Mente에서 악보 열기

MSX2 이상에서는 MMRET.DAT에 다음 두 줄을 넣습니다. 확장자와 명령 사이는 실제 탭 한 개입니다. RETURN을 누르면 MUC는 읽기 전용 뷰어로 열리고 MUB는 연주됩니다. MUC도 바로 연주하려면 첫 줄의 명령을 `MUCPLAY $C`로 바꿉니다.

```text
.MUC	MUCVIEW $C
.MUB	MUBPLAY $C
```

MUCVIEW에서 **F1, 2**는 컴파일, **F1, 3**은 연주, **F1, 4**는 MUB 내보내기입니다. 내보내기 전에 먼저 컴파일하고 PCM 포함 여부를 선택합니다. **F1, Q**를 누르면 MM이나 DOS로 돌아갑니다. 악보 편집은 MUCEDIT를 사용합니다. MSX1에서는 위의 세 가지 명령행 도구를 사용합니다.

## 연주 속도와 반복

MSX1에서는 50 Hz·60 Hz 기종 모두 Makoto의 YM2608 Timer B를 연주 기준으로 사용합니다. MUBPLAY는 지원하는 Panasonic MSX2+에서 5.37 MHz, turbo R에서 R800으로 실행 직후 전환해 곡 읽기와 PCM 전송부터 가속합니다. 이 기종에서 `/N`은 실행 전 CPU 설정을 유지합니다. OCM은 `/N`을 주어도 실행 중 CPU를 8.06 MHz, 카트리지 슬롯을 3.58 MHz로 설정합니다. 종료하면 원래 설정으로 복귀합니다.

`/L2`는 두 번 연주하는 옵션입니다. 반복하는 모든 파트가 각자의 반복 지점에 도달해야 한 회로 셉니다. 반복이 없는 곡은 자연 종료하며, MUBScope·MUCScope의 ONCE에도 같은 집계 규칙을 사용합니다.

FM 음색·SCC 파형·PCM 뱅크 편집과 VGM 저장은 MUCPlayground에서 할 수 있습니다. MSX 도구에서는 MUB로 내보냅니다.

[MUCVIEW](https://github.com/ToughkidDev/MUCOMSX/blob/main/MUCView/MUCView.md) · [MSX 칩 확장 명령](https://github.com/ToughkidDev/MUCOMSX/blob/main/MucoMSXExtension/readme.ko.md) · [MUCPlayground](https://toughkiddev.github.io/MUCOMSX/MUCPlayground/) · [변경 내역](https://github.com/ToughkidDev/MUCOMSX/blob/main/shared/docs/RELEASE_NOTES.md)
