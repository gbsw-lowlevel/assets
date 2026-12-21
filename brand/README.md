<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/svg/horizontal-dark.svg">
  <img alt="Low Level" src="logo/svg/horizontal-light.svg" width="360">
</picture>

# 브랜드 가이드

동아리 자료를 만들 때는 이 가이드에 맞춰 로고, 배너, 프로필 이미지, 파비콘, 색상, 글꼴을 씁니다.
제목에 (권장)이 붙은 항목은 상황에 맞게 조정해도 됩니다.
에셋을 쓰기 전에는 [사용 규칙](#사용-규칙)을 확인해 주세요.

공식 명칭은 Low Level이며 로고에는 영문만 씁니다.
탄탄한 기본기와 정밀함을 담되, 진지하면서도 딱딱하지 않은 인상을 주도록 디자인했습니다.

외부에서 에셋을 쓸 때는 [사용 규칙](#사용-규칙)과 [LICENSE](../LICENSE)에 정한 범위와 조건을 따라 주세요.

## 용도별 파일

| 용도 | 파일 |
|---|---|
| GitHub 조직 프로필 등 가로형 배너 | [밝은 배경](banner/banner-light.svg) · [어두운 배경](banner/banner-dark.svg) (1280×256) |
| 포스터, 발표 자료, 문서 | [`logo/svg/`](logo/svg/)의 `horizontal-*.svg` 또는 `vertical-*.svg` |
| 정사각형 공간, 아이콘 | [`logo/svg/`](logo/svg/)의 `symbol-*.svg` |
| 24px 이하로 표시 | [`logo/small/`](logo/small/) (16, 20, 24px용 SVG와 PNG) |
| SVG를 지원하지 않는 곳 | [`logo/png/`](logo/png/)에서 파일명이 같은 PNG |
| Low Level의 GitHub, Discord, 인스타그램 프로필 | [`logo/profile/`](logo/profile/)의 `avatar-light` 또는 `avatar-dark` (SVG, 512px PNG) |
| 웹사이트 파비콘 | [`logo/favicon/`](logo/favicon/)과 [`web/head.html`](web/head.html) |

되도록 SVG를 써 주세요.

## 로고

가로형 `horizontal`

<picture><source media="(prefers-color-scheme: dark)" srcset="logo/svg/horizontal-dark.svg"><img alt="가로형" src="logo/svg/horizontal-light.svg" width="240"></picture>

세로형 `vertical`

<picture><source media="(prefers-color-scheme: dark)" srcset="logo/svg/vertical-dark.svg"><img alt="세로형" src="logo/svg/vertical-light.svg" width="140"></picture>

심벌 `symbol`

<picture><source media="(prefers-color-scheme: dark)" srcset="logo/svg/symbol-dark.svg"><img alt="심벌" src="logo/svg/symbol-light.svg" width="72"></picture>

워드마크는 Outfit Bold 700에 자간 -0.01em을 적용한 뒤 벡터로 변환했습니다.
글자를 직접 입력해 재현하지 말고 제공된 파일을 써 주세요.

배경에 맞는 색상 버전을 골라 쓰세요.

| 버전 | 쓰는 곳 |
|---|---|
| `light` | 밝은 배경 |
| `dark` | 어두운 배경 |
| `black` | 검은색만 쓸 수 있을 때(흑백 인쇄, 밝은 사진 위) |
| `white` | 흰색만 쓸 수 있을 때(어두운 사진 위) |

### 디자인 의도

심벌은 정육면체를 30° 등각 투영으로 그린 모양입니다. 보이는 세 면은 각각 L자입니다.
따로 떨어진 세 조각이 모여 정육면체를 이루듯, 기초 지식이 하나씩 쌓여 개발 실력이 된다는 뜻을 담았습니다.

- 정밀하고 일관된 구조가 드러나도록 획 두께와 조각 사이의 간격을 일정하게 맞췄습니다.
- 각진 형태는 단단하고 진지한 인상을 줍니다.
- 딱딱해 보이지 않도록 순수한 검정과 흰색 대신 따뜻한 Ink와 Cream을 썼습니다.
- 윗면의 Orange는 심벌에 생기를 더하고 배움에 대한 호기심을 나타냅니다.

### 보호 여백

로고 사방에 최소 1X씩 여백을 둡니다. 1X는 L의 세로획 두께입니다.

- 가로형과 세로형: 워드마크의 대문자 L
- 심벌 단독: 옆면의 L

파일에 이미 들어 있는 투명 여백도 보호 여백에 포함됩니다.
학교명이나 한글 설명은 보호 여백 밖에 둡니다.

파일 전체 폭에 아래 비율을 곱하면 1X가 됩니다.

| 파일 | 전체 폭 대비 1X |
|---|---|
| 가로형 `horizontal-*` | 약 2.69% |
| 세로형 `vertical-*` | 약 3.43% |
| 심벌 `symbol-*` | 약 18.19% |
| 소형 심벌 `logo/small/` | 16px 18.75%, 20px 20%, 24px 약 20.83% |

### 최소 크기 (권장)

| 로고 | 최소 크기 |
|---|---|
| 가로형 | 너비 160px |
| 세로형 | 너비 128px |
| 심벌 단독 | 16px |

표의 크기는 화면 기준입니다.
24px 이하에서는 `logo/svg/`의 심벌을 줄이지 말고 `logo/small/`의 심벌을 써 주세요.
파일명 끝의 `-16`, `-20`, `-24`를 보고 표시 크기에 맞는 파일을 고르세요.
각 크기의 픽셀 격자에 맞춰 다듬어서 또렷하게 보입니다.
프로필에는 `logo/profile/`, 파비콘에는 `logo/favicon/`의 전용 파일을 씁니다.

인쇄용 로고의 최소 크기는 인쇄 방식과 소재에 따라 정합니다.
가로형 로고를 전체 폭 80mm로 인쇄하면 글자 사이의 가장 좁은 간격은 약 0.62mm입니다. 폭이 50mm라면 약 0.38mm로 줄어듭니다.
이 부분이 뭉개지지 않는지 인쇄 업체와 확인해 주세요.

## 글꼴

| 용도 | 글꼴 |
|---|---|
| 영문 제목 | [Outfit](https://fonts.google.com/specimen/Outfit) Bold 700 |
| 영문 본문 | Outfit Regular 400 |
| 한글 제목 | [Pretendard](https://github.com/orioncactus/pretendard) Bold 700 |
| 한글 본문 | Pretendard Regular 400 |
| 영문 코드, 터미널 | [Monaspace Neon](https://monaspace.githubnext.com/) |
| 한글 코드, 터미널 | [D2Coding](https://github.com/naver/d2codingfont) |

일반 텍스트에는 워드마크의 자간 -0.01em을 적용하지 않습니다.

## 색상

| 이름 | HEX | 쓰는 곳 |
|---|---|---|
| <img alt="" src="color/ink.svg" width="16" height="16"> Ink | `#191816` | 글자, 어두운 배경 |
| <img alt="" src="color/cream.svg" width="16" height="16"> Cream | `#FAF7EF` | 밝은 배경, 어두운 배경 위 글자 |
| <img alt="" src="color/orange.svg" width="16" height="16"> Orange | `#E95329` | 심벌 윗면, 일부 강조 요소 |

밝은 배경에서는 작은 본문 글자나 링크에 Orange를 쓰지 않습니다.

CSS 변수 `--low-level-ink`, `--low-level-cream`, `--low-level-orange`는 [`web/colors.css`](web/colors.css)에 있습니다.

## 웹사이트에 적용하기

1. [`logo/favicon/`](logo/favicon/)의 파일 세 개를 사이트 루트에 올립니다.
2. [`web/head.html`](web/head.html)의 내용을 `<head>`에 붙여 넣습니다.
   파일을 다른 곳에 올렸다면 `href`도 그 경로에 맞게 바꿉니다.

지원하는 브라우저에서는 다크 모드에 맞춰 `favicon.svg`의 색이 자동으로 바뀝니다.

## 사용 규칙

Low Level을 언급하거나 소개할 때, 참가 동아리로 표시할 때는 별도 허락 없이 에셋을 써도 됩니다.
부원 모집이나 Low Level이 주최하는 행사(공동 주최 포함)를 홍보할 때도 마찬가지입니다.
쓸 때는 다음을 지켜 주세요.

- 가로세로 비율을 유지하면서 크기만 조절합니다. 형태, 자간, 색상 조합은 그대로 두고 위의 네 가지 색상 버전 중 하나를 고르세요.
- 이미지를 돌리거나 자르지 마세요. 효과를 넣거나 다른 로고나 기호와 합쳐서도 안 됩니다.
  다른 로고와 나란히 놓아도 됩니다. 서비스가 프로필 이미지를 자동으로 잘라 원형 등으로 보여 주는 것도 괜찮습니다.
- Low Level의 보증·후원 여부나 제휴 관계에 오해가 생기지 않도록 해 주세요.
- 자신의 단체, 제품, 서비스를 홍보할 때는 Low Level의 이름이나 로고를 자신의 이름이나 로고보다 더 눈에 띄게 표시하지 마세요.

위의 용도라도 아래에 해당하면 먼저 허락을 받아야 합니다.

- 판매할 물품에 에셋을 넣을 때
- 다른 단체, 프로젝트, 제품, 서비스의 이름이나 로고, 도메인에 에셋을 쓸 때
- Low Level과 혼동될 수 있는 이름이나 로고를 만들 때

맨 위에 적은 용도가 아니라면 그때도 미리 허락을 받아 주세요.
자세한 조건과 연락처는 [LICENSE](../LICENSE)에 있습니다.
