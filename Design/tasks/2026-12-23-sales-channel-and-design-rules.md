# 2026-12-23 · PC 콘텐츠 너비 및 판매채널 이용권 카드

## PC 디자인 기준

[PC 화면 기본 규격](../docs/design-system.md#pc-화면-기본-규격)에 따라 1920px 화면에서 콘텐츠 너비를 1440px에서 **1080px**로 변경했습니다. 가운데 정렬 시 좌우 여백은 각각 420px입니다. 다른 너비의 반응형 전환점은 이번 결정에 포함하지 않습니다.

[하네스 변경 내역](https://github.com/leemunhyoung/TLDS3.0/commit/4b6fb90d4dee3a8c4f2f42e6325c69cf4c95361b)에서 공통 규칙, 디자인 기준, 가이드와 검수표를 확인할 수 있습니다. 기존 PC 시안과 구현은 수정하지 않았습니다.

## 화면설계서 기반 디자인 원칙

1. 화면설계서에서 문구, 데이터, 기능과 노출 조건만 가져옵니다. 설계서의 시각적 배치를 따라 그리지 않습니다.
2. TLDS 컴포넌트, 타이포그래피, 색상과 아이콘을 적용합니다.
3. 같은 기기의 기존 디자인에서 유사한 화면을 찾아 레이아웃을 확인하고, 여백과 간격을 해당 변수에 연결합니다.
4. 버튼과 인풋은 `radius-sm`(4px), 카드와 콘텐츠를 감싸는 컨테이너는 `radius-md`(8px)를 적용합니다.

## 판매채널 APP 메인

[Components의 S 영역](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=8367-12697)에 [Sales Channel / Pass Card 원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=8365-4837)을 배치했습니다. 한 장 단위로 사용하며 각 유형에서 배경을 켜거나 끌 수 있습니다. [화면 적용 예시](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=8367-12978)에는 유형별로 두 장씩 배치했습니다.

| 유형 | 판매채널 메인 시안 | 교체 수 |
|---|---|---:|
| Grid | Standard 3, 6 | 10 |
| Horizontal | Standard 2, 5 | 6 |
| Vertical | Standard 1, 4, 13 | 10 |
| 합계 | 7개 시안 | 26 |

[판매채널 APP](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5725-2)에서 카드 26개의 원본 연결, 문구와 가격 위치, 사진 및 화면 높이를 대조했습니다. [Standard 13](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=8289-61114)은 타임딜, 판매 예정, 종료, 품절 표시를 유지했습니다. 대표 화면은 Figma 캡처로 확인했습니다. 실제 앱 동작과 PC·태블릿 화면은 검수 범위에서 제외했습니다.
