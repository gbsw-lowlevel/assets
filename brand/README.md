<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/svg/horizontal-dark.svg">
  <img alt="Low Level" src="logo/svg/horizontal-light.svg" width="360">
</picture>

# Low Level 브랜드 가이드

Low Level의 로고, 프로필 이미지, 파비콘, 색상, 글꼴 기준입니다.
사용하기 전에 [사용 규칙](#사용-규칙)을 확인해 주세요.

Low Level 브랜드는 탄탄한 기본기와 정밀함, 진지하지만 딱딱하지 않은 인상을 지향합니다.
공식 명칭은 Low Level이며, 로고는 영문으로만 표기합니다.

이 문서는 Low Level의 자료를 만들 때 따르는 기준입니다. 제목에 (권장)이 붙은 부분은 상황에 맞춰 조정할 수 있습니다.
외부에서 에셋을 쓸 때의 허락 범위와 조건은 [사용 규칙](#사용-규칙)과 [LICENSE](../LICENSE)를 따릅니다.

## 용도별 파일

| 용도 | 파일 |
|---|---|
| 포스터, 발표 자료, 문서 | [`logo/svg/`](logo/svg/)의 `horizontal-*.svg` 또는 `vertical-*.svg` |
| 정사각형 공간, 아이콘 | [`logo/svg/`](logo/svg/)의 `symbol-*.svg` |
| 24px 이하로 작게 표시 | [`logo/small/`](logo/small/) |
| SVG를 지원하지 않는 곳 | [`logo/png/`](logo/png/)에서 이름이 같은 PNG |
| Low Level 계정의 프로필 (GitHub, Discord, 인스타그램) | [`logo/profile/`](logo/profile/)의 `avatar-light` 또는 `avatar-dark` (SVG, 512px PNG) |
| 웹사이트 파비콘 | [`logo/favicon/`](logo/favicon/)과 [`web/head.html`](web/head.html) |

되도록 SVG를 써 주세요.

## 로고

| 가로형 `horizontal` | 세로형 `vertical` | 심벌 `symbol` |
|---|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="logo/svg/horizontal-dark.svg"><img alt="가로형" src="logo/svg/horizontal-light.svg" width="240"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="logo/svg/vertical-dark.svg"><img alt="세로형" src="logo/svg/vertical-light.svg" width="140"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="logo/svg/symbol-dark.svg"><img alt="심벌" src="logo/svg/symbol-light.svg" width="72"></picture> |

워드마크는 Outfit Bold 700, 자간 -0.01em으로 만든 뒤 벡터로 변환했습니다.
워드마크를 글꼴로 다시 입력해 만들지 말고 제공된 파일을 써 주세요.

색상 버전은 배경에 맞춰 고릅니다.

| 버전 | 쓰는 곳 |
|---|---|
| `light` | 밝은 배경 |
| `dark` | 어두운 배경 |
| `black` | 검은색 한 가지만 쓸 수 있을 때. 흑백 인쇄, 밝은 사진 위 |
| `white` | 흰색 한 가지만 쓸 수 있을 때. 어두운 사진 위 |

### 디자인 의도

심벌은 L 세 개가 정육면체의 세 면을 하나씩 이루는 등각 투영 큐브입니다.
보이는 어느 면에서도 L을 찾을 수 있습니다.
따로 떨어진 세 조각이 하나의 정육면체를 이루듯, 기초 지식이 하나씩 모여 개발 역량이 된다는 생각을 담았습니다.

- 30° 등각 투영으로 그리고 획 두께와 조각 사이 간격을 일정하게 맞춰, 정밀하고 일관된 구조를 드러냅니다.
- 각진 기하학적 형태는 단단하고 진지한 인상을 줍니다.
- 순수한 검정과 흰색 대신 따뜻한 Ink와 Cream을 써서 각진 형태가 딱딱해 보이지 않게 했습니다.
- 윗면의 Orange는 시각적 활력을 더하고, 배움에 대한 호기심을 나타냅니다.

### 보호 여백

로고 둘레에는 사방으로 최소 1X의 빈 공간을 둡니다.
1X는 다음 획의 두께입니다.

- 가로형과 세로형: 워드마크 대문자 L의 세로획 두께
- 심벌 단독: 옆면 L의 세로획 두께

파일 안의 투명한 여백도 보호 여백에 포함됩니다.
학교명이나 한글 설명도 보호 여백 밖에 둡니다.
파일 전체 폭에 다음 비율을 곱하면 1X를 구할 수 있습니다.

| 파일 | 전체 폭 대비 1X |
|---|---|
| 가로형 `horizontal-*` | 약 2.69% |
| 세로형 `vertical-*` | 약 3.43% |
| 심벌 `symbol-*` | 약 18.19% |
| 소형 심벌 `logo/small/` | 18.75% |

### 최소 크기 (권장)

| 로고 | 최소 크기 |
|---|---|
| 가로형 | 너비 160px |
| 세로형 | 너비 128px |
| 심벌 단독 | 16px |

위 크기는 화면에 표시할 때의 기준입니다.
24px 이하에서는 `logo/svg/`의 심벌을 줄여 쓰지 말고 `logo/small/`의 심벌을 써 주세요.
16, 20, 24px에서 또렷하게 보이도록 따로 다듬은 파일입니다.
프로필과 파비콘에는 `logo/profile/`과 `logo/favicon/`의 전용 파일을 씁니다.

인쇄할 때의 최소 크기는 인쇄 방식과 소재에 따라 정합니다.
가로형을 전체 폭 80mm로 인쇄하면 가장 좁은 글자 사이 간격이 약 0.62mm, 50mm로 인쇄하면 약 0.38mm입니다.
이 간격이 뭉개지지 않는지 인쇄 업체와 확인해 주세요.

## 글꼴

| 용도 | 글꼴 |
|---|---|
| 영문 제목 | [Outfit](https://fonts.google.com/specimen/Outfit) Bold 700 |
| 영문 본문 | Outfit Regular 400 |
| 한글 제목 | [Pretendard](https://github.com/orioncactus/pretendard) Bold 700 |
| 한글 본문 | Pretendard Regular 400 |
| 영문 코드, 터미널 | [Monaspace Neon](https://monaspace.githubnext.com/) |
| 한글 코드, 터미널 | [D2Coding](https://github.com/naver/d2codingfont) |

워드마크의 자간 -0.01em은 워드마크에만 적용한 값입니다. 일반 텍스트에는 적용하지 않습니다.

## 색상

| 이름 | HEX | 쓰는 곳 |
|---|---|---|
| Ink | `#191816` | 글자, 어두운 배경 |
| Cream | `#FAF7EF` | 밝은 배경, 어두운 배경 위 글자 |
| Orange | `#E95329` | 심벌 윗면, 일부 강조 요소 |

Orange는 밝은 배경 위의 작은 본문이나 링크에 쓰지 않습니다.

CSS 변수(`--low-level-ink`, `--low-level-cream`, `--low-level-orange`)는 [`web/colors.css`](web/colors.css)에 있습니다.

## 웹사이트에 적용하기

1. [`logo/favicon/`](logo/favicon/)의 파일 세 개를 사이트의 루트 경로에 올립니다.
2. [`web/head.html`](web/head.html)의 내용을 `<head>`에 붙여 넣습니다.
   파일을 다른 경로에 올렸다면 `href`를 그 경로로 바꿉니다.

`favicon.svg`는 이를 지원하는 브라우저에서 다크 모드일 때 색이 자동으로 바뀝니다.

## 사용 규칙

Low Level을 언급하거나 소개할 때, 부원 모집이나 Low Level이 주최하는 행사(공동 주최 포함)를 홍보할 때, 참가 동아리로 표시할 때는 허락 없이 써도 됩니다.
쓸 때는 다음을 지켜 주세요.

- 가로세로 비율을 유지한 채 크기만 바꿉니다. 형태, 자간, 색상 조합은 바꾸지 않고, 색상 버전은 위의 네 가지 중에서 고릅니다.
- 돌리거나 자르지 않습니다. 효과를 넣거나 다른 로고나 기호와 합치지도 않습니다.
  다른 로고와 나란히 두는 것과 서비스가 프로필 이미지를 원형 등으로 자동으로 잘라 보여 주는 것은 괜찮습니다.
- Low Level의 보증, 후원, 제휴 여부를 오해하게 하지 않습니다.
- 자신의 단체, 제품, 서비스를 홍보할 때는 Low Level의 이름이나 로고를 자신의 것보다 눈에 띄게 두지 않습니다.

위의 경우라도 판매할 물품에 넣거나, 다른 단체, 프로젝트, 제품, 서비스의 이름, 로고, 도메인에 쓰거나, Low Level과 혼동될 수 있는 이름이나 로고를 만들 때는 먼저 허락을 받아 주세요.
위에 없는 목적으로 쓸 때도 같습니다.
전체 내용과 연락처는 [LICENSE](../LICENSE)에 있습니다.
