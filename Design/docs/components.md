# 컴포넌트 목차

## 현행 버튼과 입력 규격 · 2026-12-01

| Size | 높이 | Button과 Button Group 텍스트 |
| --- | --- | --- |
| XS | 32px | Pretendard 14px / Medium |
| Small | 36px | Pretendard 14px / Medium |
| Default | 40px | Pretendard 16px / Medium |
| Large | 48px | Pretendard 16px / Bold |

- Button, Button Group과 Icon Button의 바깥 모서리는 `radius-sm` 4px입니다. Button Group 연결부는 `radius-none` 0px입니다. 버튼 계열의 `Rounded` 배리언트는 정리했습니다.
- Input과 Input Group의 `Default` 배리언트는 `radius-sm` 4px입니다. 기존 `Rounded` 입력 배리언트는 별도 상태로 남아 있습니다.
- Tabs의 선택·미선택 높이는 40px입니다. 간편비밀번호는 Input OTP 기반 [PIN Slot](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=6229-12518)으로 빈 칸, 포커스, 마스킹된 입력, 오류 상태를 표시합니다.
- 현행 가이드는 [Components](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2429-55)에서 확인합니다. 이 문서의 날짜별 기록은 당시 적용 규격입니다.


기준일: 2026-11-06. [Shadcn 컴포넌트 페이지](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2429-55)에 기존 Shadcn 구역과 추가 서비스 컴포넌트을 알파벳순으로 기록했다. 링크는 각 컴포넌트의 원본과 예시가 모여 있는 프레임으로 연결된다. 개별 Variant를 별도 행으로 나열하지 않는다.

사용 여부·수정 상태·비고는 현재 비워두고, 이후 실제 화면 작업과 메인시안에 맞춘 디자인 수정 과정에서 갱신한다. 빈칸은 미사용 또는 미수정 확정을 뜻하지 않는다. 속성·상태는 이번에 상세 검수하지 않았으므로 미확인으로 표시한다.

| 컴포넌트 이름 | 구역/원본 노드 링크 | 속성·상태 확인 | 사용 여부 | 수정 상태 | 비고 |
|---|---|---|---|---|---|
| Accordion | [Accordion](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1688-186) | 미확인 |  |  |  |
| Alert | [Alert](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1759-1726) | 미확인 |  |  |  |
| Alert Dialog | [Alert Dialog](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1827-3908) | 미확인 |  |  |  |
| Aspect Ratio | [Aspect Ratio](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1862-812) | 미확인 |  |  |  |
| Attachment | [Attachment](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2374-292) | 미확인 |  |  |  |
| Avatar | [Avatar](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1863-251) | 미확인 |  |  |  |
| Badge | [Badge](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1867-919) | 미확인 |  |  |  |
| Bottom Menu | [Bottom Menu](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5144-11675) | 메인 외형·원본 연결 확인 | 사용 | 검토 중 | Service Menu Item 기반 하단 5개 메뉴, 기존 Home Indicator 유지 |
| Breadcrumb | [Breadcrumb](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1870-186) | 미확인 |  |  |  |
| Bubble | [Bubble](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2377-442) | 미확인 |  |  |  |
| Button | [Button](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1879-1158) | 기본 4개 확인 / 나머지 미확인 |  | 수정 중 | [메인 매칭·부분 반영](main-mapping.md) |
| Button Group | [Button Group](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1881-1030) | 미확인 |  |  |  |
| Calendar | [Calendar](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1891-4154) | 미확인 |  |  |  |
| Card | [Card](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1932-1658) | Type 4개 및 메인 적용 확인 | 사용 | 검토 중 | 배너·상품·안내형 추가. [현행 매칭 기록](main-mapping.md#사용자-작성-매칭표-반영--2026-11-06-현행) |
| Carousel | [Carousel](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1932-4265) | 미확인 |  |  |  |
| Chart | [Chart](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1937-478) | 미확인 |  |  |  |
| Checkbox | [Checkbox](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1937-1963) | 미확인 |  |  |  |
| Code Block | [Code Block](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2712-4) | 미확인 |  |  |  |
| Collapsible | [Collapsible](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1947-1199) | 미확인 |  |  |  |
| Combobox | [Combobox](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1954-2619) | 미확인 |  |  |  |
| Command | [Command](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1965-2406) | 미확인 |  |  |  |
| Context Menu | [Context Menu](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2125-1383) | 미확인 |  |  |  |
| Data Table | [Data Table](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2131-401) | 미확인 |  |  |  |
| Date Picker | [Date Picker](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2132-2615) | 미확인 |  |  |  |
| Dialog | [Dialog](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2136-6712) | 미확인 |  |  |  |
| Drawer | [Drawer](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2138-1331) | 미확인 |  |  |  |
| Dropdown Menu | [Dropdown Menu](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2140-2960) | 미확인 |  |  |  |
| Empty | [Empty](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2146-952) | 미확인 |  |  |  |
| Field | [Field](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2075-1077) | 미확인 |  |  |  |
| Header | [Header](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5096-12834) | Main-Sub / All Menu 외형 확인 | 사용 | 검토 중 | 더 라운지 추가 컴포넌트. H 구역, 메인 인스턴스 적용. 하단 상세 참조 |
| Hover Card | [Hover Card](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2156-377) | 미확인 |  |  |  |
| Indicator | [Indicator](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5172-11541) | Dots·Counter 및 부모 적용 확인 | 사용 | 검토 중 | Service Menu·라운지 위치 안내에 인스턴스 적용. 숫자형 Current·Total 제공 |
| Info Menu | [Info Menu](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5144-11623) | 메인 외형·원본 연결 확인 | 사용 | 검토 중 | Service Menu Item 기반 바로가기 4개 |
| Input | [Input](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1926-2106) | Size 2개·총 32개 Variant 확인 | 사용 | 검토 중 | Default 32px / Large 40px. 기존 상태·텍스트·라운드 조합 유지 |
| Input Group | [Input Group](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1973-1392) | 미확인 |  |  |  |
| Input OTP | [Input OTP](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2160-7672) | 미확인 |  |  |  |
| Item | [Item](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2118-8952) | 미확인 |  |  |  |
| Kbd | [Kbd](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1986-1374) | 미확인 |  |  |  |
| Label | [Label](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2084-955) | 미확인 |  |  |  |
| Marker | [Marker](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2388-2621) | 미확인 |  |  |  |
| Menubar | [Menubar](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2162-770) | 미확인 |  |  |  |
| Message | [Message](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2393-703) | 미확인 |  |  |  |
| Message Scroller | [Message Scroller](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2395-2323) | 미확인 |  |  |  |
| Native Select | [Native Select](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2170-2824) | 미확인 |  |  |  |
| Navigation Menu | [Navigation Menu](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2111-6686) | LTR Default·Active 확인 / 기타 미확인 | 사용 | 수정 중 | [메인 9개 원본 연결](main-mapping.md). 기존 원본 직접 수정 |
| Pagination | [Pagination](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2073-1613) | 미확인 |  |  |  |
| Popover | [Popover](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2075-266) | 미확인 |  |  |  |
| Progress | [Progress](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2066-2335) | 미확인 |  |  |  |
| Questionnaire | [Questionnaire](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2484-78) | 미확인 |  |  |  |
| Radio Group | [Radio Group](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2063-228) | 미확인 |  |  |  |
| Scroll Area | [Scroll Area](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2067-345) | 미확인 |  |  |  |
| Select | [Select](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2058-943) | 미확인 |  |  |  |
| Separator | [Separator](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2056-1085) | 미확인 |  |  |  |
| Service Menu | [Service Menu](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5129-30069) | 메인 외형 확인 / 재생 검수 별도 | 사용 | 검토 중 | 3D 서비스 12개·두 페이지. 하위에 Info Menu·Bottom Menu 예시 |
| Sheet | [Sheet](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2052-221) | 미확인 |  |  |  |
| Sidebar | [Sidebar](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2020-376) | 미확인 |  |  |  |
| Skeleton | [Skeleton](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2015-946) | 미확인 |  |  |  |
| Slider | [Slider](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2013-313) | 미확인 |  |  |  |
| Spinner | [Spinner](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2008-146) | 미확인 |  |  |  |
| Switch | [Switch](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2004-1641) | 미확인 |  |  |  |
| Table | [Table](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1945-3787) | 미확인 |  |  |  |
| Tabs | [Tabs](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1999-1396) | 미확인 |  |  |  |
| Textarea | [Textarea](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1980-1236) | 미확인 |  |  |  |
| Toast | [Toast](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2011-2382) | 미확인 |  |  |  |
| Toggle & Toggle Group | [Toggle & Toggle Group](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1988-2134) | 미확인 |  |  |  |
| Tooltip | [Tooltip](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=1984-2852) | 미확인 |  |  |  |
| Trace | [Trace](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=2731-3262) | 미확인 |  |  |  |

## 표기와 갱신 기준

- 목차 표기 Input OTP, Kbd, Scroll Area의 Figma 프레임 이름은 각각 Input OPT, KPD, Scroll-area다. 탐색을 위해 목차 표기만 정리했으며 실제 Figma 이름은 변경하지 않았다.
- Toggle과 Toggle Group은 현재 같은 구역에 있으므로 Toggle & Toggle Group 한 행으로 기록했다.
- 실제 사용이 확인되면 사용 여부를 갱신하고, 메인시안 반영 진행에 따라 수정 상태를 기록한다. 필요한 근거와 예외는 비고에 남긴다.
- 사용 여부와 수정 상태는 별개다. 상태값은 사용 여부: 미정/사용/미사용, 수정 상태: 미수정/수정 중/검토 중/확정으로 관리한다.
- 컴포넌트가 추가·이동되면 이름과 링크를 갱신한다. 수정 상태를 확정하기 전에 속성·상태를 검수한다.
- 미사용 판정 시 중첩 컴포넌트·다른 원본 내부 사용·다른 파일의 라이브러리 사용도 확인한다. 확인 불가능한 범위는 미확인으로 남긴다.

## Header 추가 — 2026-11-05

- 원본 세트: [Header](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5096-12776), H 구역의 Hover Card 앞.
- Main-Sub 원본 5096:12748: 메인 로고 + 이용권함·검색·알림. [메인 적용 인스턴스](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5096-12777).
- All Menu 원본 5096:12775: 전체 메뉴 제목 + 설정·검색·알림. Main Page 좌측 참고 시안 5084:19237을 확인하여 구성했고 참고 원본은 수정하지 않았다.
- Navigation Menu와 OS 상태바는 Header에 포함하지 않는다. 서브페이지별 좌측 구성은 별도 기준이 제시되면 추가 검토한다.
- 검수: 두 Variant와 예시 캡처 확인. 메인 Header는 375×48, y44, 로고 x20/y9/150×30, 아이콘 그룹 x251/y8/104×32로 교체 전과 동일하다. 기존 아이콘·배지·문구 유지.
- 기존 변수 연결을 보존하고 높이 h-12, 좌우 pl-5/pr-5, 아이콘 그룹 gap-x-2를 연결했다. 전체메뉴 제목은 Pretendard Bold, size/xl·family/sans·weight/bold에 연결했다.
- 잔여 검토: 원본의 직접 지정 값(예: 메인 세로 패딩 10px), 커스텀 아이콘의 세부 경로 색상 및 기존 외부 라이브러리 참조는 전체 토큰 전환 검수를 하지 않았다. 행간 150%는 원본을 유지하며 프로젝트 전역 확정을 의미하지 않는다. Dark 재설계·검수 및 코드/시멘틱 토큰 매핑은 이번 범위에 포함하지 않았다.
- 메인 구조 적용 완료이며 사용자 디자인 검토 전이므로 목차 상태는 검토 중으로 기록한다.

## 버튼·입력 크기 변경 — 2026-11-09

- 사용자 요청으로 Button의 Small 32px·Default 40px·Large 48px와 radius-sm 6px를 적용했습니다. Primary(면)·Secondary(Primary 라인)·Third(회색 라인)로 기존 역할을 변경했습니다.
- Input·InputGroup·Select·NativeSelect도 Small 32px·Default 40px·Large 48px를 사용합니다. Input·InputGroup에는 Small을 추가하고 NativeSelect에는 Size 속성을 추가했습니다.
- 기존 xs 및 특수 버튼 종류·상태는 참조 보존을 위해 유지했습니다. 기존 변수 값과 모드는 변경하지 않았습니다.
- [변경·검수·영향 기록](../tasks/2026-11-09-components-sizing.md)과 [Figma 검토 화면](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5210-15330)을 확인합니다. Figma 요청 범위의 AI 검수는 완료했으며 사용자 검토와 모든 참조 화면 검수는 별도입니다.

## Icon Button·Button Group 확장 — 2026-11-09

- 후속 사용자 요청으로 Icon Button·ButtonGroupButton·ButtonGroupIconButton에 Small 32px·Default 40px·Large 48px 및 Primary(면)·Secondary(라인)·Third(회색 라인)를 적용했습니다. 아이콘형 너비도 32·40·48px로 맞췄습니다.
- 외곽 모서리는 radius-sm 6px, 그룹 연결부는 radius-none 0px입니다. 가로 Left·Middle·Right와 세로 Top·Bottom 구분을 유지했습니다. 그룹에는 Primary 132개 변형을 추가했습니다.
- 기존 원본 ID·상태·특수 종류·변수 값·모드를 보존했습니다. [변경과 검수 기록](../tasks/2026-11-09-icon-button-group.md), [검토 화면](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5213-11856)을 확인합니다. 사용자 검토와 모든 참조 화면 검수는 별도입니다.

## Tabs 높이 통일 — 2026-11-10

사용자 요청으로 Tab의 Default·Underline 및 선택 여부·기본·호버·포커스·비활성 전체16개 상태의 높이를 h-8 32px로 통일했습니다. 선택된 언더라인은 전체 높이를 늘리지 않도록32px 내부 하단에 배치하며, 텍스트의 세로 위치를 동일하게 유지합니다. 원본ID와 기존 상태·변수는 보존했습니다. [변경·검수 기록](../tasks/2026-11-10-tabs-height-32.md)을 확인합니다.

## Secondary·Third Hover 구분 — 2026-11-10

사용자 요청으로 Button·Icon Button·ButtonGroupButton·ButtonGroupIconButton의 Secondary Hover는 mode/primary-hover(연한 브랜드색), Third Hover는 기존 mode/accent(회색 상태 배경)에 연결했습니다. 기본 흰색 배경과 Hover를 구분하며 기존 크기·테두리·타이포·다른 상태는 유지합니다. [변경·검수 기록](../tasks/2026-11-10-button-hover.md)을 확인합니다.

## Social Login Button 추가 — 2026-11-10

사용자가 기존 Button과 별개로 생성하도록 요청한 [Social Login Button](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5261-12252)을 Components S 구역에 추가했습니다. Kakao·Naver·Google·Apple의 텍스트 포함 기본 상태4종, 높이48px이며 서비스별 공식 색상·로고·여백 규칙을 우선합니다. 별도 social-login 변수 컬렉션과 레이블 스타일을 사용합니다. [로그인-내국인 적용·검수 기록](../tasks/2026-11-10-social-login-buttons.md)을 확인합니다. 일반 버튼 원본은 변경하지 않았으며 추가 상태·아이콘 전용·Dark는 후속 범위입니다.

## SNS 버튼 공통 타이포 — 2026-11-10

후속 사용자 요청으로 Social Login Button4종을 생체인증·간편 비밀번호와 같은 Pretendard Medium14px·행간150%·자간0px로 통일했습니다. Social Login/Label 스타일과 기존 폰트 변수를 연결하고 Google로 로그인 한글 문구를 적용했습니다. 서비스별 로고·색상·48px 높이는 유지했습니다. 이는 앞선 공식 기본 타이포보다 제품 공통 타이포를 우선한 커스텀 적용이며, Google 기본 서체·Apple 기본 글자 비율과의 차이는 [작업 기록](../tasks/2026-11-10-social-login-buttons.md)에 남겼습니다.

## 후속 확정 규격 — 2026-11-12

앞선 날짜별 기록 이후 적용한 규격입니다.

- Button은 xs28px, Small32px, Default36px, Large48px입니다. 퀵메뉴 버튼은 공용 Button Default에 연결했습니다. [Default 및 퀵메뉴](../tasks/2026-11-12-button-height-36.md), [xs28px 및 비회원 Header](../tasks/2026-11-12-guest-order-header.md).
- Tabs는 Default·Underline 전체16개 상태에서 높이40px입니다. [후속 적용 기록](../tasks/2026-11-10-auth-social-button-followups.md).
- Header에는 Sub 2Depth·Login·Guest Order Lookup을 추가했습니다. Guest Order Lookup의 주문조회 버튼은 xs28px에 시안의14px 글자를 적용합니다. [Header 추가](../tasks/2026-11-10-header-variants.md), [비회원 주문조회](../tasks/2026-11-12-guest-order-header.md).
- Social Login Button은 로고 높이16px, 왼쪽 아이콘 배치, radius-sm6px를 사용합니다. Apple은 흰 배경·회색 테두리이며 Recent 옵션으로 최근 배지를 표시합니다. [소셜 버튼 후속 변경](../tasks/2026-11-10-auth-social-button-followups.md).
- Text-11 및 Text-xs~9xl의 행간은11·12·14·16px150%,18px 이상130%, 자간0px입니다. 로그인/회원가입의 표시 텍스트1072개를 이 스타일에 연결했습니다. [타이포 적용 기록](../tasks/2026-11-11-text-style-connection.md).
- Legacy GNB Text Link 및 버튼·GNB 비교용 검토 프레임3개를 삭제했습니다. [정리 기록](../tasks/2026-11-11-legacy-gnb-cleanup.md).
- 수집한 소셜 로그인 공식 아이콘과 출처·해시는 [자료 안내](../assets/social-login/README.md)에서 확인할 수 있습니다.

## Card·Banner 분리 — 2026-11-16

사용자 요청으로 Card의 배너 유형을 [Banner](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5376-26522)로 분리하고 Components B 영역의 Badge 앞에 배치했습니다. 제휴카드 안내는 Banner with Actions, 포인트·라운지 위치는 Info Banner의 내용 교체 속성을 사용합니다. [Card](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5140-641)는 Thumbnail 한 유형과 Product Content를 제공합니다. 이전 Card4유형 기록 이후의 현행 구성입니다.

메인 제휴카드5140:642·포인트5140:956·라운지 위치5140:1004 및 검토 인스턴스4개를 Banner에 연결했고 매칭표05·08·10도 갱신했습니다. 배너7개와 썸네일8개의 연결·폭/높이·문구 보존을 확인했습니다. [변경·검수 기록](../tasks/2026-11-16-card-banner-split.md).

## 프로모션 재사용 조합 — 2026-11-17

[프로모션 결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-40375)에 기존 Header·Breadcrumb·Tab·Button·Input·Badge·Card Thumbnail·Banner·DialogFooter를 사용했습니다. Components P영역의 [Promotion](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5446-12350)에 Event·Product·Customer Support·Provided Benefit 콘텐츠와 Roulette Wheel 조합을 추가했습니다. Card/Banner의 기존 내용 교체 속성과 Button 인스턴스를 유지하며, 상품 고지정보는 데이터가 없을 때 숨길 수 있습니다. 정가용 Text-sm/Regular · Strikethrough 스타일은 기존 폰트 변수와150% 행간에 취소선만 추가했습니다. [화면별 매칭·검수·예외](../tasks/2026-11-17-promotion-design.md)를 확인합니다.
