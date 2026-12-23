# 프로모션 PC·모바일 디자인 — 2026-11-17

> 2026-12-23 기준 변경 · 아래 목록 너비는 당시 시안 기록입니다. 이후 PC 작업에는 [화면 1920px·콘텐츠 1080px](../docs/design-system.md#pc-화면-기본-규격)를 적용합니다.

> 현행 상태 — 2026-11-17 후속 요청: PC 결과48개를 삭제하고 모바일48개만 유지했습니다. 섹션48개의 흰 배경도 제거했습니다. 아래 최초 구성·PC 대응표는 당시 이력이며 삭제된 PC 링크는 현행 결과가 아닙니다. 현재 노드 목록은 작업 노드 기록을 따릅니다.

상태: 화면 구성·컴포넌트 적용 및 아래 명시한 검수 완료 / 사용자 디자인 검토 전 / 운영 이미지·BO 콘텐츠는 설계서 표기 영역 유지.

## 요청과 기준

- 디자인 하네스 준수, 로그인/회원가입 참조, 기존 Shadcn UI Components 매칭·사용, 프로모션 화면설계서 기반 제작, 결과 페이지 프로모션.
- 사용자 확인: PC와 모바일 모두 진행. PC1920px, 모바일375px입니다. 룰렛 꽝 문구는 그림의 ‘꽝! 다음 기회에 참여해주세요!’를 사용합니다. 선택 번호가 오간 후 이 해석을 설명했고 사용자가 ‘응’으로 확인했습니다.
- 원본: [프로모션 화면설계서](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5334-41798)(읽기 전용). 참고: [로그인/회원가입](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5029-45347)(읽기 전용). 결과: [프로모션](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-40375).
- 로컬 하네스·서브페이지 절차·컬러·간격·검수 기준을 확인했습니다. 외부 공통 지침 URL은 도구에서 접근할 수 없어 미확인으로 기록합니다. 이 문서는 사용자 승인이나 실제 앱 구현 완료를 뜻하지 않습니다.

## 반영 범위

- 기본22종을 PC·모바일로44개 구성했습니다. 목록 진행중·종료·빈화면, 인증 완료·등급·코드·이메일·BIN, 당첨·꽝·혜택 지급, 판매·제공·기타·결합, 쿠폰 지급, 공통 고객센터 푸터, 당첨자 결과·발표, 룰렛·친구초대·출석체크를 포함합니다.
- 정책 상태·혜택 유형32개, 오류 알럿18개, 링크 복사 토스트2개를 추가했습니다. 총96개 프레임,48개 섹션에서 PC와 모바일을 나란히 비교할 수 있습니다.
- PC 목록은1440px 콘텐츠에서3열, PC 상세는960px 콘텐츠를 중앙에 배치했습니다. 모바일은375px·좌우20px·콘텐츠335px입니다. 이 값은 이번 프로모션 시안의 배치이며 새 전역 반응형 정책을 확정하지 않습니다.
- 라벨·입력 묶음 내부8px, 주요 영역28px, 보조 묶음8·12·16px, 카드·안내 영역 padding20px 등 대응하는 기존 변수를 사용했습니다. 기본 버튼은 용도별 기존 Default36px·Large48px, 입력48px, 탭40px를 사용합니다. 버튼 원본의 크기·컬러 값을 바꾸지 않았습니다.
- Placeholder는 muted-foreground, 실제 값·고정 마스킹은 foreground입니다. BIN 뒤 두 칸은 Disabled로 표현했습니다.
- 모든 이벤트 상세에 공통 고객센터 Banner를 적용하고, 당첨자 발표 상세에는 적용하지 않았습니다. 인증 전에는 구매·받기 혜택 영역을 표시하지 않았습니다.
- 출석 기본 예시는 원본대로1·2·3일 출석과4일 강조를 유지했습니다. 오늘 완료는4일, 목표 달성은 설계서 목표값10일에 맞춘 누적10일 상태 예시입니다. 실제 회원·운영 날짜 데이터가 아닙니다. 기본 PC 날짜 오기는 원문을 유지했습니다.
- 룰렛은 원본 이미지의6칸 예시를 수정 가능한 벡터·텍스트로 만들고 기존 indigo 팔레트에 연결했습니다. 실제 확률·칸 수 데이터나 개발 가능 여부가 확정된 것은 아닙니다.

## 컴포넌트 매칭

| 역할 | 기존 원본 |
| --- | --- |
| 헤더 | Header5096:12776의 Main·Sub 2Depth |
| PC 경로 | BreadcrumbItem1871:361, Breadcrumb separator2198:2610 |
| 탭 | Tab2003:2319의 Underline·Selected On/Off |
| 버튼 | Button1872:3230의 Primary·Secondary·Third·Ghost·Link 및 Disabled |
| 입력 | Input1928:3990의 Placeholder·Active·Disabled |
| 배지 | Badge1868:495 |
| 이벤트·판매 카드 | 현행 Card5140:641의 Thumbnail5140:606 + Product Content 교체 |
| 고객센터 배너 | Banner5376:26522의 Info Banner5140:631 + Info Content 교체 |
| 알럿 확인 영역 | DialogFooter2136:7033의 기존 Primary 버튼, Secondary 숨김 |

기존 Card Base · Source는 초기 조합 확인에만 사용했고 최종 카드는 모두 현행 Card Thumbnail로 연결했습니다. 원본 컴포넌트·변수·모드·팔레트를 변경하지 않았습니다. 기존 Button의 일부 Label 속성이 실제 텍스트에 연결되지 않은 것을 확인해, 새 프로모션 인스턴스에는 속성과 실제 텍스트를 함께 설정했습니다. 공유 Button 원본의 속성 구조는 이번 범위에서 변경하지 않았습니다.

## 추가한 재사용 조합과 스타일

Components P영역에 [Promotion](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5446-12350) 패널을 정리했습니다. 기존 P영역 자산을 보존하고 아래 여유 공간에 배치했으며 P영역 높이만2222px→2888px로 확장했습니다.

- [Promotion Content / Event](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5446-12351): Card의 제목·기간·당첨자 표시 콘텐츠. 제목·기간 Text, 배지 Boolean 속성을 제공합니다.
- [Promotion Content / Customer Support](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5446-12359): 기존 Button을 포함한 공통 Banner 콘텐츠.
- [Promotion Content / Product](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5446-12401): 상품·정가·할인가·혜택·구매 버튼 콘텐츠.
- [Promotion / Roulette Wheel](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5455-16154):6칸 벡터·텍스트 표현 예시.
- [Promotion Content / Provided Benefit](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5469-21287): 제공형·결합형 혜택의 메인·서브문구, 운영 이미지, 기존 받기 버튼, 안내문구 조합입니다.8개 화면을 이 조합의 인스턴스로 연결했습니다.
- [Usage Examples](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5470-21434): 현행 Card·Banner·제공형·룰렛 인스턴스를 비교합니다. Product 콘텐츠에는 설계서의 `{상품 고지정보}`를 위한 Notice Boolean 속성을 추가했으며, 데이터가 없는 기본 화면에서는 숨겼습니다.
- `Text-sm/Regular · Strikethrough` (`S:07718486d2b4e52e52a0e3249966d51c586df812,`): 정가용 취소선 스타일1개. 기존 Text-sm/Regular와 동일한 Family·Size·Weight·자간 변수와 행간150%를 사용하며 취소선만 추가합니다. 기존 스타일 정의를 변경하지 않았습니다.

## 기본 화면 대응표

| 화면 | PC 설계서 | PC 결과 | 모바일 설계서 | 모바일 결과 |
| --- | --- | --- | --- | --- |
| 이벤트목록-진행중 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-33619) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5449-12577) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-33682) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5449-13044) |
| 이벤트목록-종료 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-33807) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-274) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-33876) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-743) |
| 이벤트목록-빈화면 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-33952) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-916) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-33968) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-1048) |
| 이벤트인증-완료 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34019) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-1092) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34040) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-1275) |
| 이벤트인증-고객등급 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34108) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-1337) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34129) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-1490) |
| 이벤트인증-인증코드 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34199) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-1604) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34220) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-1774) |
| 이벤트인증-이메일 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34282) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-1849) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34307) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2039) |
| 이벤트인증-BIN | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34385) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2134) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34413) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2328) |
| 룰렛-당첨알럿 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34504) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2431) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34525) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2582) |
| 룰렛-꽝알럿 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34574) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2628) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34594) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2761) |
| 혜택지급-알럿 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34642) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2807) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34661) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5450-2940) |
| 이벤트상세-판매형 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34724) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-1886) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34780) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-2179) |
| 이벤트상세-제공형 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34884) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-2316) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34912) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-2481) |
| 이벤트상세-기타형 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-34993) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-2554) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35005) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-2697) |
| 이벤트상세-결합형 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35051) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-2752) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35119) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-2973) |
| 할인쿠폰지급-알럿 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35240) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3102) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35258) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3239) |
| 이벤트상세-공통푸터 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35317) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3285) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35337) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3428) |
| 이벤트상세-당첨자결과 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35645) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3483) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35658) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3636) |
| 당첨자발표-상세 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35704) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3701) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-35715) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3817) |
| 이벤트상세-룰렛 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-36043) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-3949) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-36061) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-4119) |
| 이벤트상세-친구초대 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-36161) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-4197) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-36194) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-4395) |
| 이벤트상세-출석체크 | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-36312) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-4497) | [원본](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5432-36405) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5451-4976) |

## 정책 상태·알럿 대응표

| 상태 | PC 결과 | 모바일 결과 |
| --- | --- | --- |
| 이벤트목록-탭미노출 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-4034) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-4139) |
| 이벤트인증-인증코드-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-4184) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-4408) |
| 이벤트인증-이메일-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-4499) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-4741) |
| 이벤트인증-BIN-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-4862) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-5097) |
| 이벤트상세-판매형-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-5219) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-5381) |
| 이벤트상세-제공형-받기완료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-5478) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-5627) |
| 이벤트상세-결합형-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-5711) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-5898) |
| 이벤트상세-룰렛-참여완료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-6020) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-6170) |
| 이벤트상세-룰렛-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-6246) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-6388) |
| 이벤트상세-친구초대-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-6464) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-6705) |
| 이벤트상세-출석체크-오늘완료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-6828) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-7155) |
| 이벤트상세-출석체크-목표달성 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-7416) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-7743) |
| 이벤트상세-출석체크-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-8004) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-8331) |
| 룰렛당첨-포인트 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-8592) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-8702) |
| 룰렛당첨-쿠폰 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-8753) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-8863) |
| 룰렛당첨-상품 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-8914) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5457-9024) |
| 이벤트알럿-인증실패 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-7630) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-7732) |
| 이벤트알럿-이메일도메인 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-7775) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-7877) |
| 이벤트알럿-참여불가 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-7920) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8022) |
| 이벤트알럿-일시중단 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8065) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8167) |
| 이벤트알럿-종료 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8210) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8312) |
| 친구초대알럿-참여기한 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8355) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8457) |
| 친구초대알럿-이미참여 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8500) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8602) |
| 친구초대알럿-코드오류 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8645) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8747) |
| 친구초대알럿-초대인원초과 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8790) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8892) |
| 친구초대-링크복사토스트 | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8935) | [결과](https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho/TLDS3.0?node-id=5458-8972) |

## 검수 결과

- 기준 컬러28개를 현재 Figma와 대조해 문서 값과 일치했고 Primary는 indigo/500(#435CBC)입니다. 신규 색상 변수나 모드를 만들지 않았습니다.
- Pretendard Regular·Medium·SemiBold·Bold를 로드했습니다. 전체96개 화면의 표시 텍스트1688개에서 다른 글꼴0건, 일반 텍스트 스타일 미연결0건(기기9:41 제외), 임시 Button/Tab/Default 문구0건, Input 색상 연결 불일치0건을 확인했습니다. 총1378개 컴포넌트 인스턴스를 집계했습니다.
- 기본44개 화면의 원문을 공백·줄바꿈 차이를 제외하고 대조해 누락0건입니다. PC 경로 구분자와 설계 주석 번호3-2는 사용자 콘텐츠 대조에서 제외했습니다. 공통 고객센터·공유 버튼·START 등 정책에 명시된 문구는 설명 원문을 근거로 추가했습니다.
- 원본44개 화면의 텍스트 목록과 폭을 작업 전후 대조해 차이0건입니다. 원본 설계서·로그인 참고 페이지를 직접 수정하지 않았습니다.
- 일반 레이아웃의 가로 넘침0건, 새 일반 Auto Layout에서 값이 있는 gap/padding의 변수 미연결0건을 확인했습니다. 기기 상태바·Home Indicator는 앱 간격 기준에서 제외했습니다.
- 목록 PC·모바일, 이메일/BIN 입력, 판매·결합 상세, 꽝·인증 실패 알럿, 룰렛, 친구초대, 출석 기본·완료·목표 달성 및 PC Header를 캡처해 확인했습니다. 공유 템플릿 오류를 수정한 뒤 영향을 받는 화면을 다시 확인했습니다.96개 모든 화면을 개별 캡처한 것은 아닙니다.
- PC Header의 QR 숫자 배지는 원본14px 프레임에서11px·150% 행간의17px 텍스트 박스가 중앙에 배치되며 clipsContent=false입니다. 내부 크기 변경은 도구에서 유지되지 않아 원본 크기를 유지했고, Header 캡처에서 숫자가 보이는 것을 확인했습니다. 숫자 프레임 범위 검사48건을 숨기거나 전체 범위초과0건으로 보고하지 않습니다.
- 정가12곳의 취소선과 해당 공용 스타일 연결을 확인했습니다.
- 편집 가능한 프레임·텍스트·벡터·컴포넌트로 구성했고 전체 UI를 이미지로 평탄화하지 않았습니다. 운영 이미지 미제공 영역은 중립색 자리로 유지했습니다. 제공형3개·결합형6개 운영 이미지 영역을 PC·모바일 각각 확인했고 원본 개수와 일치합니다.

## 원문 차이·미확정·다음 확인

| 항목 | 확인한 내용 | 처리 |
| --- | --- | --- |
| 룰렛 꽝 문구 | 그림은 꽝 안내, 설명은 혜택 지급 안내 | 사용자 선택으로 그림의 꽝 문구 적용 |
| 판매형 마티나 가격 | PC 정가68,000원·할인가42,000원, 모바일77,000원·39,000원 | 각 원문 유지, 임의 통일하지 않음 |
| 종료 목록 첫 이벤트 기간 | PC2026.04.06~2026.12.31, 모바일2026.08.14~2026.08.31 | 각 원문 유지 |
| PC 출석 문구·날짜 | 기본 문구에 ‘3일 일’,25일 위치에23일 중복 | 기본 PC 원문 유지, 검토 필요 |
| 날짜 자리수 | 모바일 참여형 예시의 종료년도가YYY | 원문 유지 |
| 운영 이미지·에디터 내용·BO 문구 | 설계서에 Placeholder 또는 중괄호 텍스트로만 제공 | 임의 캠페인 이미지·문구를 생성하지 않음. 실제 제공 후 교체 필요 |
| 친구초대 카카오톡 공유 | 개발 확인 후 가능 여부 결정, 불가 시 공유하기1개로 대체 | 설계서의2개 공유 수단 예시 유지, 확정 기능으로 보고하지 않음 |
| 룰렛 확률별 면적 | BO 데이터 미제공, 개발 확인 필요로 표기 |6칸 기본 예시이며 실제 확률 분할을 확정하지 않음 |
| 필수값 공통 Alert | 구체적인 공통 문구가 이번 설계서에 없음 | 임의 메시지를 추가하지 않음 |
| 실제 동작 | 인증·결제·혜택지급·회전·링크 복사·외부 공유·날짜 초기화 | 상태 디자인만 반영, 백엔드·실제 앱·동작형 프로토타입은 구현/검증하지 않음 |

사용자 검토와 BO 콘텐츠·위 원문 차이 확인이 남아 있습니다. 공통 원본 변경 없이 해결한 화면별 텍스트/숫자 배지 예외는 개발 전달 시 함께 확인합니다. 노드 목록은 [작업 노드 기록](2026-11-17-promotion-design.nodes.json)을 참고합니다.

## 후속: PC 결과 삭제·섹션 흰 배경 제거 — 2026-11-17

- 사용자 요청에 따라 프로모션 결과 페이지5432:40375의 PC 프레임48개만 삭제했습니다. 화면설계서의 PC 원본과 Components의 재사용 조합·스타일은 유지했습니다.
- 결과 섹션48개의 fills를 비웠습니다. 모바일 화면 자체의 배경은 변경하지 않았습니다.
- 모바일 프레임을 각 섹션 왼쪽으로 옮기고 섹션 폭455px·6열 배치로 빈 공간을 정리했습니다.
- 남은 모바일48개의 폭·높이·배경 fills·텍스트 ID와 문구를 변경 전후 대조해 차이0건입니다. PC 결과 잔여0개, 모바일48개, 배경 제거 섹션48개를 확인했습니다. 대표 섹션 캡처로 모바일 화면 보존과 배경 제거를 확인했습니다.
- 삭제 ID는 작업 노드 기록의 deletedScreens에 보존했습니다. 이전96개 검수는 previousValidation으로 분리하고 현행 검수와 구분했습니다.
