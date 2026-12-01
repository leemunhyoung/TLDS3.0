# 로그인/회원가입 Default 40px 적용 — 2026-11-20

- 요청: 로그인/회원가입 페이지의 Input과 Button을 Default(40px)로 통일. Dialog와 Bottom Sheet 내부 버튼은 기존 크기 유지. 일시 중지 후 사용자 요청으로 재개.
- 결과 페이지: https://www.figma.com/design/1Qe6U3JD2oHDmofvcKr4ho?node-id=5029-45347
- 적용 범위: Input 115개, Button 210개, Social Login Button 28개. 숨김 인스턴스 포함.
- 제외/보호: Dialog 7개 및 Bottom Sheet 2개 버튼, 합계 9개. 모두 Large 48px 유지. 원본·속성·문구·너비·높이 보호 대조 통과.
- 일부 버튼의 개별 h-12(48px) 바인딩과 숫자 키패드의 세로 FILL(74px)을 요청한 40px로 변경. 버튼 너비와 가로 크기 정책 유지.
- Social Login Button 원본 5261:12252에 Default 40px 4종 추가. 기존 Large 48px 4종 유지. Default 원본: 5702:12686 / 5702:12691 / 5702:12697 / 5702:12719.
- 소셜 Default의 Recent 배지 가시성 속성 Recent#5288:0 연결을 보완하여 최근 로그인 표시 유지.
- 최종 검사: 일반 대상 353개 모두 Size=Default 및 실제 높이 40px. 불일치 0개. 팝업 보호 버튼 9개 모두 48px. 기본 크기 전환 후 문구 비교의 최근 배지 차이는 연결 보완 후 복원 확인.
- 대표 시각 검수: 일반로그인 5032:3, 일반로그인-알림 5032:59, 로그인-내국인-최근표시 5032:286, 간편비밀번호 입력 5032:125. 대표 캡처 확인, 전체 화면 개별 시각 검수와 실제 앱 동작 검수는 수행하지 않음.
- 공통 Button/Input 원본과 다른 페이지는 변경하지 않음. 소셜 Default 추가 및 기존 배지 속성 연결만 공통 원본 확장.
- GitHub 업로드는 이번 요청 범위에서 수행하지 않음.


## 후속 합의 적용 — 배치별 버튼 크기

- 콘텐츠 흐름에 속한 버튼은 Default 40px, 별도 Container 하단 영역에 배치한 버튼은 Large 48px를 사용합니다. 상위 Container 크기와 본문의 Fill, 하단 버튼 행의 위치를 확인해 구분했습니다. 본문과 함께 늘어나는 추가정보입력의 마지막 버튼은 콘텐츠 흐름에 해당합니다.
- 하단 버튼 47개의 Button Size를 Large로 변경했습니다. 변경 전후 버튼 문구, Variant, State, 너비, 아이콘 속성을 대조했습니다.
- 별도 프레임으로 만들어진 Bottom Sheet 확인 버튼 2개를 공통 Button의 Primary/Large 인스턴스로 교체했습니다. 5403:28091 → 5765:3302, 5403:28678 → 5765:3308.
- 페이지 내 일반 및 소셜 Button 직접 배치 기준 Default 40px 192개, Large 48px 52개를 확인했습니다. 일반로그인·아이디 찾기·약관동의·추가정보입력의 대표 캡처와 교체 버튼을 검수했습니다.
- 합의 기준은 팀 공용 tlds-screen-spacing Skill에 있습니다.

- 후속 요청으로 로그인/회원가입 Dialog 푸터 버튼 5개를 Default 40px로 바꿨습니다. Dialog 4개의 푸터에서 숨김 슬롯을 포함한 버튼 8개가 모두 Default 40px임을 확인했고, 문구·Variant·표시 상태를 대조했습니다. 팀 공용 Skill에 Dialog 기준을 추가했습니다.

- 어린이 가입 보호자 결제 동의(5392:24565)의 단계 표시 1~6을 Components의 Pagination(2073:1613) 예시가 사용하는 ButtonGroupButton 원본에 연결했습니다. 현재 1단계는 Secondary, 2~6은 Ghost를 사용하고 여섯 항목은 xs 32px와 gap-1 4px를 적용했습니다. 단계 순서와 적용 행을 캡처로 확인했습니다.
