![Banner](./docs/readme-banner.png)

# [English](./README.md) | [한국어로 보기](./README-KO.md)

# Mona Font

Mona Font is a pixel-style font that supports multilingual text, special symbols, and emojis.

> **Mona Font is under active development and is continuously updated to improve its quality.**

## Features

- **Style Options**: Original `Mona` and `Mona S`, which features straightened Hangul strokes.
- **Localized Forms**: Supports region-specific CJK Ideographs using the OpenType `locl` feature.
- **Kerning**: Kerning is applied to Latin characters for better readability.
- **Emoji Support**: 10px supports color emoji. 12px supports both color and monochrome emoji.

## Font Preview

[Try it out](https://monadabxy.com/fonts/mona/)

### 10px

<img src="./docs/readme-preview-10.png" width="600">

### 12px

<img src="./docs/readme-preview-12.png" width="600">

### Mona vs. Mona S Comparison

<img src="./docs/readme-preview-s12.png" width="600">

## Download

[Download Latest Version](https://github.com/MonadABXY/mona-font/releases/latest)

Please choose the appropriate font file for your needs.

| File Name                  | Description                                                                         |
| :------------------------- | :---------------------------------------------------------------------------------- |
| **Mona10.ttf**             | Integrated Font (Text + Color Emoji)                                                |
| **Mona12.ttf**             | Integrated Font (Text + Emoji)                                                      |
| **Mona10Text.ttf**         | 10px text only                                                                      |
| **MonaS10Text.ttf**        | 10px text only                                                                      |
| **Mona12Text{Region}.ttf** | Text-Only Font with fixed regional glyphs (for environments without `locl` support) |
| **Mona10ColorEmoji.ttf**   | 10px Color Emoji Only                                                               |
| **Mona12ColorEmoji.ttf**   | 12px Color Emoji Only                                                               |
| **Mona12Emoji.ttf**        | Monochrome Emoji Only                                                               |

## Webfont Usage

You can load and use the font via an HTML <link> tag or the CSS @import method.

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

### `Using font-family`

```css
font-family: "Mona12", sans-serif;
font-family: "MonaS12", sans-serif;
```

### `Using classes`

```css
<div class="mona12">Mona12</div>
<div class="mona12-bold">Mona12 Bold</div>
<div class="monas12">MonaS12</div>
<div class="monas12-bold">MonaS12 Bold</div>
```

## Recommended Sizes

To prevent blurriness and ensure crisp rendering, we recommend using the **specified base pixel size or its integer multiples**.
You don't need to worry about this on high-resolution displays or for printed materials.

| Font               | px     | pt      |
| :----------------- | :----- | :------ |
| **Mona10**         | `10px` | `7.5pt` |
| **Mona10 Bold**    | `10px` | `7.5pt` |
| **Mona8x12**       | `12px` | `9pt`   |
| **Mona10x12**      | `12px` | `9pt`   |
| **Mona10x12 Bold** | `12px` | `9pt`   |
| **Mona12**         | `12px` | `9pt`   |
| **Mona12 Bold**    | `12px` | `9pt`   |

## Coverage

| Category              | Mona10 | Mona10 Bold | Mona8x12 | Mona10x12 | Mona10x12 Bold | Mona12 | Mona12 Bold |
| --------------------- | ------ | ----------- | -------- | --------- | -------------- | ------ | ----------- |
| Hangul Syllables      | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| Latin                 | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| CJK Ideographs        | ⚠️     | ⚠️          | ⚠️       | ❌        | ❌             | ✅     | ✅          |
| Hiragana / Katakana   | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| Greek                 | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| Cyrillic              | ✅     | ✅          | ✅       | ✅        | ✅             | ✅     | ✅          |
| Symbols / Punctuation | ✅     | ✅          | ❌       | ✅        | ✅             | ✅     | ✅          |
| Monochrome Emoji      | ❌     | ❌          | -        | -         | -              | ✅     | ✅          |
| Color Emoji           | ✅     | ✅          | -        | -         | -              | ✅     | ✅          |

You can check the detailed list of supported characters below.

[Detailed Glyph List](./docs/GLYPHS.md)

## Feedback

[Submit Feedback (Google Forms)](https://forms.gle/tVEPMUdHvE9P1Lvr6)

## License & Credits

### License

**Mona Font** is released under the [SIL Open Font License 1.1](https://openfontlicense.org/).

It can be freely used, modified, and redistributed by anyone, including personal and corporate users.

However, selling the font file itself is prohibited.

- [OFL 1.1 Original Text](./OFL.txt)
- [OFL 1.1 Korean Translation](./OFL-KO.txt)

### Credits & Open Source Notice

#### 1. Google Noto Emoji

- **Usage**: Color palette and Flag emojis
- **License**: SIL Open Font License 1.1 (Fonts) / Apache License 2.0 (Tools/Images)
- **Source**: [googlefonts/noto-emoji](https://github.com/googlefonts/noto-emoji)

#### 2. Ark Pixel Font

- **Usage**: Glyphs in the CJK Ideographs area
- **License**: SIL Open Font License 1.1
- **Source**: [TakWolf/ark-pixel-font](https://github.com/TakWolf/ark-pixel-font)

#### 3. PixelMplus (M+ Fonts)

- **Usage**: Reference for Japanese and certain related symbols; some CJK ideograph glyphs
- **License**: M+ FONT LICENSE
- **Source**: [itouhiro/PixelMplus](https://github.com/itouhiro/PixelMplus)

#### 4. k8x12

- **Usage**: CJK ideograph glyphs in Mona8x12
- **License**: See [LICENSE/k8x12.txt](./LICENSE/k8x12.txt)
- **Copyright**: Copyright (C) 2015-2021 Num Kadoma
