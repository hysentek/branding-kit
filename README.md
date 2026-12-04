# HYSEN DEEPTECH - Brand Identity Kit (R4)

Official brand assets for **HYSEN DEEPTECH**: logo suite, colour system, typography,
guidelines and production-ready stationery templates.

![Logo variants](preview/logo-variants.png)

## Quick pick

| I need | Use |
| --- | --- |
| Logo on a **light** background (web, docs, email) | `logo/svg/logo-horizontal-color-light.svg` |
| Logo on a **dark** background (slides, dark UI) | `logo/svg/logo-horizontal-color-dark.svg` |
| One-colour print, engraving, embroidery | `logo/svg/logo-horizontal-mono-black.svg` |
| Symbol only - favicon, avatar, app icon | `logo/svg/symbol-color.svg` |
| Wordmark only | `logo/svg/wordmark-mono-black.svg` |
| Large-format / high-DPI output | `logo/png/print/` (8192 px and 4096 px) |
| Editable stationery | `stationery/*.docx`, letterhead / envelope / ID PDFs |

Vector (`.svg`) is the master. Never rebuild, recolour or re-space a lockup -
use the approved variants in `logo/svg/`.

## Structure

```
logo/
  svg/                  12 approved lockups (masters)
  png/                  2048 px web exports
    print/              8192 / 4096 px exports for large format
    transparent/        transparent PNG fallbacks
color/
  palette.csv           RGB / Lab D50 / CMYK (SWOP) values
  palette.png           visual reference
typography/
  Inter-*.ttf           Inter Regular / Medium / SemiBold / Bold / Italic
  OFL.txt               SIL Open Font License 1.1
guidelines/
  brand-guide.pdf       Brand guide (PA02)
  identity-standards.pdf
  colour-and-linework.pdf
stationery/             letterhead, contract templates, ID cards, envelopes, lanyard
signage/                sample office signage artwork + 56-face print sheet
apparel/                polo / tee / shirt design boards
preview/                hero image + logo variant sheet
```

## Colour

| Colour | HEX | RGB | CMYK (SWOP) |
| --- | --- | --- | --- |
| Deep Indigo | `#0C0F2D` | 12,15,45 | 91/87/49/66 |
| Quantum Purple | `#7B5CFF` | 123,92,255 | 66/68/0/0 |
| Neon Magenta | `#EB4BFF` | 235,75,255 | 31/73/0/0 |
| Electric Cyan | `#22D3EE` | 34,211,238 | 61/0/9/0 |
| Starlight | `#E8E8F5` | 232,232,245 | 7/7/0/0 |

Full precision (including Lab D50) in [`color/palette.csv`](color/palette.csv).

## Typography

**Inter** - Regular 400, Medium 500, SemiBold 600, Bold 700, Italic 400.
Licensed under the [SIL Open Font License 1.1](typography/OFL.txt).

## Print production

This repository intentionally carries only reference-resolution artwork.
Full 1:1 print-ready PDFs (881 artboards, ~1.2 GB), editable source files and
mockups stay in the delivery package - request them from Marketing.

## Repository policy

- No file exceeds 50 MB; no Git LFS required.
- SVG is text (diff-able); PDF/PNG/TTF are declared binary in `.gitattributes`.
- Everything here is export from the R4 master set - do not hand-edit binaries.

## License

Brand assets are proprietary - see [LICENSE](LICENSE). The Inter typeface is
covered separately by the SIL OFL 1.1.

---

## Tiếng Việt

Bộ nhận diện thương hiệu HYSEN DEEPTECH (R4). Dùng file **SVG** trong `logo/svg/`
làm bản gốc: bản `Color_Light` cho nền sáng, `Color_Dark` cho nền tối, `Mono_*`
cho in một màu. Không tự ý đổi màu, khoảng cách hay dựng lại logo. Bản in 1:1
khổ thật (~1.2 GB) không đưa lên GitHub - liên hệ Marketing để lấy.
