# 도구와 링크

🇺🇸 [English](Tools-and-Links) · 🇯🇵 [日本語](Tools-and-Links-ja) · ⬅ [홈](Home-ko)

---

## MUCOMSX

| | |
|---|---|
| [저장소](https://github.com/ToughkidDev/MUCOMSX) | MSX 툴의 원본 |
| [설명서](https://github.com/ToughkidDev/MUCOMSX#-documentation--%EB%AC%B8%EC%84%9C--%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88) | MUCEdit, MUCPlay, MUC2MUB, MUBPlay — 각각 한국어·일본어·영어 |
| [릴리스](https://github.com/ToughkidDev/MUCOMSX/releases) | 네 개 `.COM` 파일의 빌드 |
| [이슈](https://github.com/ToughkidDev/MUCOMSX/issues) | 질문, 버그 제보, 아이디어 |
| [프로젝트 사이트](https://toughkiddev.github.io/MUCOMSX/) | 개요 페이지 |

---

## PC 쪽

### MUCOM88 Windows

**[onitama.tv/mucom88](https://onitama.tv/mucom88/)** — ONION software

실제로 필요한 것은 이것입니다. 다른 것을 설치하지 않고 단독으로 동작하며, **FM 음색 에디터**와 **PCM 뱅크 제작** 기능이 여기 들어 있습니다. MUCOMSX 사용자에게는 무엇보다 에셋 작업장입니다. 음색을 설계하고, 뱅크를 만들고, 컴파일과 전송을 기다리는 대신 몇 초 만에 아이디어를 들어 볼 수 있습니다.

### OpenMucom88 — 소스와 문서

**[github.com/onitama/mucom88](https://github.com/onitama/mucom88)**

상류 프로젝트입니다. [위키](https://github.com/onitama/mucom88/wiki)가 MUCOM88 자체의 정본 레퍼런스이고, [음색 데이터와 음색 에디터](https://github.com/onitama/mucom88/wiki/About-voice-data-files-and-voice-editor), [ADPCM 데이터](https://github.com/onitama/mucom88/wiki/About-ADPCM-data), [MML 레퍼런스](https://github.com/onitama/mucom88/wiki/MMLReference) 페이지가 있습니다.

이 위키와 상류 위키의 제한값이 다르다면, 상류는 MUCOM88을, 이쪽은 MUCOMSX를 서술한다고 보시고, MUCOMSX 설명서로 확인하십시오.

### 원조 프로젝트

**[ancient.co.jp/~mucom88](https://www.ancient.co.jp/~mucom88/)** — Copyright Yuzo Koshiro 2018

MUCOM88의 본거지입니다. PC-8801 디스크 이미지, ALPHA-DOS, VoiceEditor, SDK가 있습니다.

---

## 변환 도구와 주변 도구

### FM-SoundConvertor

**[github.com/DM-88/FM-SoundConvertor](https://github.com/DM-88/FM-SoundConvertor)**

MUCOM88, FMP, PMD, VOPM 사이에서 FM 음색을 상호 변환합니다. 일찍 알아 둘 가치가 있습니다. 수십 년치 PC-88·PC-98 음색 라이브러리가 저 다른 형식들로 존재하고, 이 도구가 그 문입니다. PMD 곡에서 마음에 든 음색을 MUCOM88 음색으로, 다시 `.MUC` 안의 인라인 `@n:{...}` 블록으로 옮길 수 있습니다.

재배포하기 전에는 라이선스와 원래 음색을 만든 사람의 뜻을 확인하십시오.

### MDPlayer / mucomMD2vgm

**[MDPlayer](https://github.com/kuma4649/MDPlayer)** · **[mucomMD2vgm](https://github.com/kuma4649/mucomMD2vgm/releases)** — kumatan

MUCOM88의 `.muc` 파일을 이해하는 플레이어와, VGM 변환기입니다. MSX를 거치지 않고 PC에서 곡을 확인할 때 유용합니다.

### MucomWeb.Play

**[aosoft.github.io/MucomWeb.Play](https://aosoft.github.io/MucomWeb.Play/)** — aosoft

브라우저에서 도는 MUCOM88입니다. 설치할 것 없이 MML 아이디어를 시험해 보는 가장 빠른 방법입니다.

### 리듬 입력 보조 도구

Yukinyan이 만든 OPNA 리듬 파트 입력용 소품으로, 상류의 [관련 도구](https://github.com/onitama/mucom88/wiki/MUCOM88-related-tool) 페이지에 실려 있습니다.

---

## 다른 MUCOM88 이식

이 드라이버가 얼마나 멀리까지 갔는지 궁금하시다면:

- **[MUCOM88mdz](https://github.com/KuSunda/MUCOM88mdz)** — SGDK를 통한 메가드라이브/제네시스
- **[MUCOM88 Extended Memory](https://github.com/MUCOM88/mucom88)** — 메모리를 확장한 파생본
- **[히데마루 에디터 매크로](https://github.com/overgo256/MUCOM88)** — 히데마루에서의 MML 편집 지원

MUCOMSX는 같은 가족의 MSX 갈래이며, MAKOTO 카트리지의 YM2608을 대상으로 합니다.

---

## 하드웨어

| | |
|---|---|
| **MAKOTO** | MUCOMSX가 대상으로 하는 YM2608 카트리지. 연주에 필요하고, 컴파일에는 필요 없음 |
| **Neotron-B** | YM2610B 카트리지. 별도의 MUCOMSX 빌드가 준비 중 — MAKOTO용과 섞지 말 것 |
| **MegaFlashROM SCC+ SD**, **Carnivore2** | 저장장치와 512 KB급 매퍼. MUCOMSX가 검증에 사용한 구성 |
| **openMSX** | 프로젝트 자체의 회귀 검사에 사용하는 에뮬레이터 |

---

## 음악을 공유할 때 한마디

이 툴로 만든 곡을 공개하신다면, `.MUB` 안에 다른 사람의 음색 라이브러리와 다른 사람의 샘플이 들어가 있을 수 있다는 점을 기억해 주십시오. 특히 상용 게임에서 가져온 음색과 샘플 오디오에 대해, 무엇을 재배포해도 되는지 확인하시는 게 좋습니다.
