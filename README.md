# 한글편집기

맥에서 HWP와 HWPX 문서를 열고, 고치고, 같은 형식으로 저장하는 앱입니다.

- 소개: <https://ssizz.com/hangul-editor/>
- 사용 설명서: <https://ssizz.com/hangul-editor/manual.html>

## 내려받기

**[HangulEditor-1.1.1.dmg](https://github.com/ssizzkim/hangul-editor/releases/download/v1.1.1/HangulEditor-1.1.1.dmg)** (47.9 MB)

| 항목 | 내용 |
| --- | --- |
| 운영체제 | macOS 14 이상 |
| Mac | Apple 실리콘과 인텔 모두 |
| SHA-256 | `3c1de4f021a9708e563a18b4a9f2ef31cbf25c74122784e6464ad343939076d0` |

판마다 바뀐 점은 [릴리스](https://github.com/ssizzkim/hangul-editor/releases)에 적습니다. 1.1 설치 파일은 남이 만든 예제 문서가 함께 들어 있어서 내렸습니다. 기능은 1.1.1과 같습니다.

## 설치

1. 내려받은 `HangulEditor-1.1.1.dmg`를 두 번 눌러 엽니다.
2. 열린 창에서 한글편집기를 Applications 폴더 위로 끌어 놓습니다.
3. 응용 프로그램 폴더에서 한글편집기를 엽니다.
4. macOS가 열기를 막으면 [시스템 설정 > 개인정보 보호 및 보안]을 열고 아래쪽의 ‘그래도 열기’를 누릅니다. Apple 공증을 받지 않은 개인 제작 앱이라 뜨는 안내이며, 처음 한 번만 하면 됩니다.

## 하는 일

- HWP와 HWPX 문서를 열고 고쳐서 같은 형식으로 저장합니다. HWP를 HWPX로, HWPX를 HWP로 바꿔 저장할 수도 있습니다.
- 그림을 글 앞이나 글 뒤에 놓습니다. 직인처럼 글자와 겹쳐야 하는 그림에 씁니다.
- 미리보기를 거쳐 인쇄하고, 글자를 찾을 수 있는 PDF로 내보냅니다.
- 원래 있던 파일을 처음 덮어쓸 때 원본을 한 벌 따로 둡니다.
- 저장하지 못하고 꺼지면 다음에 켤 때 되살릴지 묻습니다.
- 문서는 이 Mac 안에서만 처리하고 밖으로 보내지 않습니다.

쓰는 방법과 단축키는 [사용 설명서](https://ssizz.com/hangul-editor/manual.html)에 적었습니다. 앱의 [도움말] 메뉴에서도 열립니다.

## 오픈소스와 저작권

한글편집기는 남이 공개한 소스를 가져다 만들었습니다.

| 가져온 것 | 저작권 표시 | 라이선스 |
| --- | --- | --- |
| [rhwp](https://github.com/edwardkim/rhwp) 0.9.3: 문서 엔진과 편집 화면 | Copyright (c) 2025-2026 Edward Kim | MIT |
| CanvasKit (Skia): 쪽을 화면에 그리는 데 씀 | Copyright (c) 2011 Google Inc. All rights reserved. | BSD 3-Clause |
| Rust 라이브러리 여러 개 | 각 라이브러리의 만든이 | MIT, Apache 2.0, BSD 등 |
| 공개 글꼴 18가지(파일 40개) | 글꼴마다 다름 | 거의 모두 SIL Open Font License 1.1 |

- rhwp의 편집 화면 소스 파일 10개를 고쳐 썼습니다. 그림 넣기와 크기 조절, 그림을 글 앞뒤로 보내는 명령, 단축키, 오른쪽 단추 메뉴, 한국어 문구가 그 부분입니다. 문서 엔진은 고치지 않았습니다.
- 저작권 표시와 라이선스 전문은 [LICENSES](LICENSES) 폴더와 [오픈소스와 저작권](https://ssizz.com/hangul-editor/licenses.html) 쪽에 있습니다. 앱의 [도움말 > 오픈소스 라이선스 보기]에서도 볼 수 있습니다.
- 본 제품은 한글과컴퓨터의 한글 문서 파일(.hwp) 공개 문서를 참고하여 개발하였습니다.
- 한글, 한컴, HWP, HWPX는 주식회사 한글과컴퓨터의 등록 상표입니다. Mac과 macOS는 Apple Inc.의 상표입니다.
- 이 앱은 한글과컴퓨터의 제품이 아니며, 한글과컴퓨터와 제휴, 후원, 승인 관계가 없습니다.

## 알아 둘 점

- 한컴오피스 한글과 줄 나눔이나 배치가 다르게 보일 수 있습니다.
- 이 저장소는 설치 파일을 나누는 곳입니다. 앱의 소스 코드는 들어 있지 않습니다.
