# 컬러 기준과 작업 전 변경 확인

## 현행 기준 · 2026-12-01

[Color 페이지](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5072-23208)의 견본과 `tw/colors`의 실제 값이 기준입니다. 각 열은 밝은 단계부터 어두운 단계 순서로 읽습니다.

| 단계 | Indigo | Neutral | Red · 위험 | Orange · 주의 | Green · 성공 | Blue · 안내 |
| --- | --- | --- | --- | --- | --- | --- |
| 50 | `#ECEFF8` | `#F4F5F7` | `#FDEFEC` | `#FFF3DB` | `#EAF6EC` | `#E7F4FE` |
| 100 | `#D9DEF2` | `#E7EBEE` | `#FCDFD9` | `#FFE0A3` | `#D8EEDD` | `#D3EBFD` |
| 200 | `#B4BEE4` | `#DCE0E4` | `#F7AFA1` | `#FFC95C` | `#A9DAB4` | `#9ED2FA` |
| 300 | `#697CC9` | `#C6CCD2` | `#F48771` | `#FFB114` | `#7EC88E` | `#5FB5F7` |
| 400 | `#566CC2` | `#B0B8C1` | `#F05F42` | `#C78500` | `#3FA654` | `#2098F3` |
| 500 | `#435CBC` | `#8B95A1` | `#DE3412` | `#9E6A00` | `#228738` | `#0B78CB` |
| 600 | `#364996` | `#6B7684` | `#BD2C0F` | `#8A5C00` | `#267337` | `#096AB3` |
| 700 | `#283771` | `#4E5968` | `#8A240F` | `#614100` | `#285D33` | `#085691` |
| 800 | `#1B254B` | `#333D4B` | `#5C180A` | `#422C00` | `#1F4727` | `#053961` |
| 900 | `#1E1B4B` | `#131920` | `#390D05` | `#2E1F00` | `#122B18` | `#03253F` |
| 950 | `#0D1226` | `#030712` | `#260903` | `#241800` | `#0E2012` | `#021A2C` |

- 무채색은 `neutral`을 사용합니다. `tw/colors`의 `zinc`, `gray`, `slate`, `stone` 변수는 정리되었습니다. 보관된 `TLDS/Gray` 스타일 이름이 보이면 실제 연결은 같은 단계의 `neutral`인지 확인합니다.
- Light의 `primary`는 `indigo/500`, `foreground`는 `neutral/950`입니다. `background`는 Light에서 `white`, Dark에서 `neutral/950`입니다. 모드에 관계없이 흰색을 유지하는 배너 아이콘에는 `tw/colors/white`를 사용합니다.
- 상태 팔레트와 화면 역할 변수는 별도로 확인합니다. `destructive`, `notification`, `badge-highlight`, `discount`는 `red/600`을 참조합니다.

## 작업 전후 확인

1. Figma의 변수 컬렉션과 모드, 별칭, 실제 HEX 및 견본의 연결을 대조합니다. 같은 HEX라도 역할이 다른 변수는 구분합니다.
2. 승인된 변경을 적용한 뒤 관련 의미 변수, 가이드 견본, HEX 표기와 고객용 슬라이드를 확인합니다.
3. 근거가 없는 차이는 현재 값과 출처를 작업 기록에 남깁니다.

## 이전 기준 기록 · 2026-11-05~10

아래는 당시 변경의 기록입니다. 새 작업에는 위 현행 팔레트와 역할 연결을 적용합니다.

컬러 기준 버전: v1 · 2026-11-05 · 사용자 제공 수정본 Colors(1).png 적용

[실제 Figma 컬러 가이드](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5075-39) · 위치: Color 페이지

### 기준 구조

- 기존 `tw/colors` 컬렉션(`VariableCollectionId:89:14`)의 `indigo/50~900`을 Brand Color로, `gray/50~900`을 Gray로 사용한다. 기존 Indigo 기본값을 그대로 사용하는 것이 아니라 사용자 수정 HEX로 변경한 값이다.
- 같은 컬렉션에 `system/*`, `system-bg/*` 각 4개를 추가했다.
- Primary는 기존 `mode/primary`(`VariableID:424:349`)의 Light 값 → `indigo/500` 별칭이다. 최종 표시값은 #435CBC.
- Brand Color 1과 별도 CTA 팔레트·역할은 사용 대상에서 제외했다. #131920은 Gray 900으로 남으며 CTA 역할을 뜻하지 않는다.
- White 및 기존 공유 변수, 950 단계, 다른 팔레트, rdx/colors는 의존 관계 보존을 위해 이번에 삭제하지 않았다. 새 컴포넌트의 컬러 선택은 아래 사용 팔레트를 기준으로 한다.
- 기존 Shadcn 의미 변수의 역할을 유지한다. Gray 전체를 foreground·border 등에 임의 배정하지 않는다. System도 destructive 등 모든 의미 변수에 자동 연결하지 않았다.
- Dark 모드는 원래 값을 보존한다. 현재 작업 범위는 Light 컬러 커스텀과 기존 Shadcn Dark 설정 보존이며, 지금 Light/Dark 팔레트를 새로 매칭하는 작업은 요구하지 않는다.
- 로컬 스타일: `TLDS/Brand/*`, `TLDS/Gray/*`, `TLDS/System/*`, `TLDS/System-bg/*`, `TLDS/Role/primary`. 29개 모두 변수 바인딩이다.

### 사용 팔레트 기준값

| 변수 경로(tw/colors) | HEX | 현재 변수 ID |
|---|---|---|
| `indigo/50` | `#ECEFF8` | `VariableID:90:162` |
| `indigo/100` | `#D9DEF2` | `VariableID:90:163` |
| `indigo/200` | `#B4BEE4` | `VariableID:90:164` |
| `indigo/300` | `#697CC9` | `VariableID:90:165` |
| `indigo/400` | `#566CC2` | `VariableID:90:166` |
| `indigo/500` | `#435CBC` | `VariableID:90:167` |
| `indigo/600` | `#364996` | `VariableID:90:168` |
| `indigo/700` | `#283771` | `VariableID:90:169` |
| `indigo/800` | `#1B254B` | `VariableID:90:170` |
| `indigo/900` | `#0D1226` | `VariableID:90:171` |
| `gray/50` | `#F0F2F5` | `VariableID:90:30` |
| `gray/100` | `#E7EBEE` | `VariableID:90:31` |
| `gray/200` | `#DCE0E4` | `VariableID:90:32` |
| `gray/300` | `#C6CCD2` | `VariableID:90:33` |
| `gray/400` | `#B0B8C1` | `VariableID:90:34` |
| `gray/500` | `#8B95A1` | `VariableID:90:35` |
| `gray/600` | `#6B7684` | `VariableID:90:36` |
| `gray/700` | `#4E5968` | `VariableID:90:37` |
| `gray/800` | `#333D4B` | `VariableID:90:38` |
| `gray/900` | `#131920` | `VariableID:90:39` |
| `system/info` | `#2578F8` | `VariableID:5075:2` |
| `system/error` | `#D32F2F` | `VariableID:5075:3` |
| `system/warning` | `#E65100` | `VariableID:5075:4` |
| `system/success` | `#2E7D32` | `VariableID:5075:5` |
| `system-bg/info` | `#E3F2FD` | `VariableID:5075:6` |
| `system-bg/error` | `#FDE8E8` | `VariableID:5075:7` |
| `system-bg/warning` | `#FFF3E0` | `VariableID:5075:8` |
| `system-bg/success` | `#E8F5E9` | `VariableID:5075:9` |

### 확인된 역할 연결

| 용도 | 변수 | 상태 |
|---|---|---|
| Primary | mode/primary Light → indigo/500 | #435CBC |
| GNB Active 텍스트·밑줄 | mode/primary | 연결 |
| GNB Default 텍스트 | tw/colors gray/600 | #6B7684에 연결. 메인 외부 변수 직접 참조 제거 |
| 기타 의미 컬러 | 기존 Shadcn 의미 변수 | 기존 연결 유지. 개별 역할 매칭 후 수정 |

### 완료 검수와 변경 이력

- 팔레트 HEX 28개 및 Primary 별칭 재조회 완료. 모두 기준값 일치.
- mode 컬렉션의 Dark 값은 작업 전후 동일함을 확인.
- 변수 20개 값 갱신, 시스템 변수 8개 추가, Primary Light 별칭 변경. 기존 변수 삭제 없음.
- 2026-11-05: 수정된 Colors(1).png를 기준으로 v1 설정. Brand Color 1·CTA 제외. 컬러 변수·로컬 스타일·가이드 추가.
- 새로 바뀐 컬러는 이 이력에 날짜·변수·이전/새 값·요청 근거를 추가한다.

- 2026-11-05: 기존 컬러 가이드를 사용자 생성 Color 페이지로 이동하고 제공 이미지 형태로 재배치. 가이드 노드 ID와 컬러 변수 값 유지.

### Primary Hover 역할 추가 — 2026-11-10

버튼 Hover 구분 요청에 따라 mode/primary-hover(VariableID:5247:12189)를 추가했습니다. Light는 tw/colors indigo/50(#ECEFF8), Dark는 기존 mode/accent를 참조합니다. Secondary Hover 배경용이며 Third Hover에는 기존 mode/accent를 사용합니다. 기존 팔레트28개 및 Primary·Dark의 기존 값·별칭은 변경하지 않았습니다. [적용·검수 범위](../tasks/2026-11-10-button-hover.md)를 확인합니다.
