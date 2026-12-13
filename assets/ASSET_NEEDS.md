# 에셋 보충 목록

`title.png`와 피그마에서 추출한 개별 레이어를 인트로와 게임 UI에 적용했습니다. `intro.png`와 `guide*.png`는 비교용 화면 가이드입니다. 글자와 버튼이 함께 들어 있는 이 합성 이미지는 실제 화면 배경으로 쓰지 않습니다.

## 피그마에서 추출하여 적용한 에셋

피그마 「게시물 작성 v2」의 인트로와 게임 화면에서 다음 레이어를 `assets/ui/`로 받았습니다. 글자는 실제 HTML 버튼과 대사로 유지됩니다.

| 부분 | 적용 파일 |
| --- | --- |
| 인트로 | `intro-characters.png`, `intro-heart-*.svg`, `intro-lace-edge.svg`, `intro-lace-texture.png` |
| 인트로 버튼 | `button-primary-texture.png`, `button-secondary.svg` |
| 게임 UI | `menu-heart.svg`, `dialog-stripes2.svg`, `nameplate.svg`, `button-small.svg`, `play-button.png` |
| 선택지 | `choice-idle.png`, `choice-selected.png` (하트 배지 포함) |

`intro-background.svg`, `button-primary-border.svg`, `dialog-base.svg`, `dialog-outline.svg`, `dialog-stripes.svg`도 추출했습니다. 인트로 배경은 가이드의 그라데이션에 맞춘 CSS를 사용합니다. 대화창의 SVG 바탕은 CSS 테두리와 모서리 곡률이 달라 빈 틈이 생겨 CSS 그라데이션으로 교체했습니다.

## 추가로 있으면 좋은 화면·상태

| 우선순위 | 필요한 디자인 |
| --- | --- |
| 높음 | **옵션 창과 게임 메뉴의 완성 화면**. 현재 피그마에서 확인한 인트로·대화·선택 화면에 해당 창의 구체적인 레이어가 없어 기존 CSS로 표시합니다. 패널, 제목 바, 닫기 버튼, 슬라이더가 포함된 프레임이면 됩니다. |
| 중간 | **버튼의 눌림·호버·비활성 상태**. 기본 버튼은 추출했고, 이어하기 비활성 상태와 눌림 상태는 CSS로 처리합니다. 별도 외형이 있다면 상태별 프레임이나 컴포넌트 변형이 필요합니다. |

피그마의 무료 플랜 MCP 호출 한도에 도달해 위 화면의 추가 레이어 확인은 이번 연결에서 중단되었습니다. 이미 추출한 파일은 프로젝트 내부에 저장되어 만료되는 피그마 URL에 의존하지 않습니다.

## 아직 없는 시나리오 그림

아래 항목은 `manifest.js`의 `null`로 남아 있습니다. 배경은 대체 배경, 포즈는 기본 포즈, CG 차분은 앞 그림으로 표시되거나 CG 장면 자체가 생략됩니다.

| 종류 | 필요한 파일/장면 |
| --- | --- |
| 캐릭터 포즈 · 계산기 | 자리권유, 재킷걸침, 순정 |
| 캐릭터 포즈 · 호치키스 | 다정, 어깨톡톡, 의자빼기, 초콜릿, 순정 |
| 캐릭터 포즈 · 복사기 | 기합, 쇼핑백, 질투, 순정 |
| 캐릭터 포즈 · 용지 | 콜라주 |
| 배경 | 식당 앞(`restaurant_front`), 귀갓길(`homeway`), 영화관 로비(`cinema`) |
| CG · 첫 만남 | `STA01` 뚜껑열림, `CAL01` ERROR |
| CG · 핸드크림 | `COP02` 스캔빛, 종이 |
| CG · 고백 | `CAL03` 143 |
| CG · 복사기 루트 | `COP03` 스캔빛, `COP04` 고백종이 |

파일이 들어오면 `manifest.js`의 해당 `null`을 실제 경로로 바꾸면 됩니다.
