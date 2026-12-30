![Banner](./docs/readme-banner.png)

# [English](./README.md) | [한국어](./README-KO.md)

# 모나 폰트

모나 폰트는 다국어 텍스트, 특수 기호, 이모지를 함께 지원하는 픽셀 스타일 폰트입니다.

> **모나 폰트는 현재 활발히 개발 중이며, 완성도를 높이기 위해 지속적으로 업데이트되고 있습니다.**

## 특징

- 기본형인 `모나`와 한글의 획을 일자로 편 `모나S`가 있습니다.
- 지역별로 다른 한자 자형을 OpenType `locl` 기능을 통해 지원합니다.
- 라틴 문자에 대해 커닝이 적용되어 있습니다.
- 10, 12px 컬러 이모지, 12px 흑백 이모지를 지원합니다.

## 폰트 미리보기

[사용해 보기](https://monadabxy.com/fonts/mona/)

### 10px

<img src="./docs/readme-preview-10.png" width="600">

### 12px

<img src="./docs/readme-preview-12.png" width="600">

### 모나, 모나S 비교

<img src="./docs/readme-preview-s12.png" width="600">

## 다운로드

[최신 버전 다운로드](https://github.com/MonadABXY/mona-font/releases/latest)

사용 환경에 맞춰 적절한 폰트 파일을 선택하세요.

| 파일명                     | 설명                                                       |
| :------------------------- | :--------------------------------------------------------- |
| **Mona10.ttf**             | 텍스트 + 컬러 이모지 통합                                  |
| **Mona12.ttf**             | 텍스트 + 이모지 통합 폰트                                  |
| **Mona10Text.ttf**         | 10px 텍스트 전용                                           |
| **MonaS10Text.ttf**        | 10px 텍스트 전용                                           |
| **Mona12Text{Region}.ttf** | 특정 지역 자형으로 고정된 텍스트 전용 폰트 (`locl` 미사용) |
| **Mona10ColorEmoji.ttf**   | 10px 컬러 이모지                                           |
| **Mona12ColorEmoji.ttf**   | 12px 컬러 이모지 전용                                      |
| **Mona12Emoji.ttf**        | 흑백 이모지 전용                                           |

## 웹폰트 적용

HTML `<link>` 태그 또는 CSS `@import` 방식으로 폰트를 불러온 후 사용할 수 있습니다.

### `<link>`

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/MonadABXY/mona-font/web/mona.css" />
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/MonadABXY/mona-font/web/monas.css" />
```

### `@import`

```css
@import url("https://cdn.jsdelivr.net/gh/MonadABXY/mona-font/web/mona.css");
@import url("https://cdn.jsdelivr.net/gh/MonadABXY/mona-font/web/monas.css");
```

### `폰트 패밀리로 사용`

```css
font-family: "Mona12", sans-serif;
font-family: "MonaS12", sans-serif;
```

### `클래스로 사용`

```css
<div class="mona12">모나12</div>
<div class="mona12-bold">모나12 굵게</div>
<div class="monas12">모나S12</div>
<div class="monas12-bold">모나S12 굵게</div>
```

## 권장 크기

폰트가 흐릿해지는 현상을 방지하고 또렷하게 출력하기 위해 **지정된 기본 픽셀 크기 또는 그 정수 배수**로 사용하는 것을 권장합니다.
고해상도 또는 인쇄물에서는 신경쓰지 않아도 됩니다.

| 폰트 종류          | px     | pt      |
| :----------------- | :----- | :------ |
| **Mona10**         | `10px` | `7.5pt` |
| **Mona10 Bold**    | `10px` | `7.5pt` |
| **Mona8x12**       | `12px` | `9pt`   |
| **Mona10x12**      | `12px` | `9pt`   |
| **Mona10x12 Bold** | `12px` | `9pt`   |
| **Mona12**         | `12px` | `9pt`   |
| **Mona12 Bold**    | `12px` | `9pt`   |

## 지원 범위

| 항목                | Mona10 | Mona10 Bold | Mona8x12 | Mona10x12 | Mona10x12 Bold | Mona12 | Mona12 Bold |
| ------------------- | ------ | ----------- | -------- | --------- | -------------- | ------ | ----------- |
| 한글 음절           | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| 라틴 문자           | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| 한자                | ⚠️     | ⚠️          | ⚠️       | ❌        | ❌             | ✅     | ✅          |
| 히라가나 / 가타카나 | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| 그리스 문자         | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| 키릴 문자           | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| 특수 문자 / 기호    | ✅     | ✅          | ❌       | ✅        | ✅             | ✅     | ✅          |
| 흑백 이모지         | ❌     | ❌          | -        | -         | -              | ✅     | ✅          |
| 컬러 이모지         | ✅     | ✅          | -        | -         | -              | ✅     | ✅          |

정확한 문자 목록은 아래에서 확인할 수 있습니다.

[지원 범위 상세](./docs/GLYPHS.md)

## 피드백

[피드백 남기기 (Google Forms)](https://forms.gle/tVEPMUdHvE9P1Lvr6)

## 라이선스 및 크레딧

### 라이선스

**모나 폰트**는 [SIL 오픈 폰트 라이선스 1.1](https://openfontlicense.org/) 하에 배포됩니다.

개인 및 기업 사용자를 포함한 누구나 자유롭게 사용, 수정 및 재배포할 수 있습니다.

단, 폰트 파일 자체를 단독으로 유료 판매하는 것은 금지됩니다.

- [OFL 1.1 원문](./OFL.txt)
- [OFL 1.1 한국어 번역](./OFL-KO.txt)

### 크레딧 및 오픈소스 고지

#### 1. Google Noto Emoji

- **사용 범위**: 컬러 팔레트 및 국기(Flags) 이모지
- **License**: SIL Open Font License 1.1 (Fonts) / Apache License 2.0 (Tools/Images)
- **Source**: [googlefonts/noto-emoji](https://github.com/googlefonts/noto-emoji)

#### 2. Ark Pixel Font

- **사용 범위**: 한자(CJK Ideographs) 영역의 글리프
- **License**: SIL Open Font License 1.1
- **Source**: [TakWolf/ark-pixel-font](https://github.com/TakWolf/ark-pixel-font)

#### 3. PixelMplus (M+ Fonts)

- **사용 범위**: 일본어와 일부 관련 기호 참조, 일부 한자의 글리프
- **License**: M+ FONT LICENSE
- **Source**: [itouhiro/PixelMplus](https://github.com/itouhiro/PixelMplus)

#### 4. k8x12

- **사용 범위**: Mona8x12의 한자 글리프
- **License**: [LICENSE/k8x12.txt](./LICENSE/k8x12.txt) 참조
- **Copyright**: Copyright (C) 2015-2021 Num Kadoma
