# Profile visual identity

The entire profile README is built as a continuous, painted-landscape editorial canvas inspired directly by [Mskritika20/personal-portfolio](https://github.com/Mskritika20/personal-portfolio) — with translucent frosted-glass cards floating over cropped, softly veiled bands of the original autumn valley artwork so scrolling moves seamlessly from sky to valley ridges to horizon meadow.

## Assets (day & night pairs)

| Asset pair | Role |
| --- | --- |
| `landscape-day.webp` / `landscape-night.webp` | Original hand-painted autumn valley source plates, preserved unchanged. |
| `hero-{1..4}-{day,night}.svg` | Seamless 4-column `1200×620` painted autumn valley hero with a centered frosted-glass floating capsule containing 4 clickable links (`Portfolio`, `X / Twitter`, `Resume`, `LinkedIn`) and 8 CSS-animated botanical falling leaves. Exact integer widths (`37% + 13% + 13% + 37% = 100%`) keep slices seamless with zero whitespace. |
| `about-{day,night}.svg` | Translucent frosted-glass About Me card with full bio, inline bold highlights, italic closing line, and 2 slow-drifting edge leaves. |
| `stack-{day,night}.svg` | Painted backdrop hosting the `TECHNICAL TOOLKIT` pill, 4 spacious full-width domain rows (27 vector marks), and 2-line ML concepts bar. |
| `learning-{day,night}.svg` | Full-width frosted-glass Currently Learning card in a balanced 2×2 grid with 2 drifting edge leaves. |
| `activity-header-{day,night}.svg` | Section header band for GitHub Activity. |
| `footer-{day,night}.svg` | Lower meadow horizon backdrop with frosted closing quote band, botanical ornament, and drifting leaves. |

## Typography

Inspired by [wisprflow.ai](https://wisprflow.ai/), SVGs pair **EB Garamond** (editorial serif for display titles and italic lines) with **Figtree** (clean geometric sans-serif for body copy, pills, and labels). Each SVG embeds only its exact required glyphs as inline base64 WOFF2 `@font-face` subsets so custom typography renders reliably inside GitHub's `<img>` CSP sandbox with zero external font requests.

## Design tokens

Taken directly from [`src/styles/tokens.css`](https://github.com/Mskritika20/personal-portfolio/blob/main/src/styles/tokens.css):

| Token | Day (light) | Night (dark) |
| --- | --- | --- |
| Frosted glass surface | `rgba(252, 246, 239, 0.82)` | `rgba(21, 27, 54, 0.74)` |
| Primary text | `#1F1D24` | `#F4F3F8` |
| Secondary text | `#403A4A` | `#D4D8EB` |
| Primary accent | `#C25426` / `#D96B38` (terracotta) | `#E8C58C` (moonlight gold) |
| Secondary accent | `#4459A8` / `#4C63B6` (slate-indigo) | `#9FB2F2` (periwinkle) |

## GitHub rendering constraints

- GitHub strips custom CSS from READMEs, so a README cannot paint behind GitHub's own outer website margins, navigation bar, or sidebar chrome. Everything **inside** the README column itself renders as full-canvas painted-landscape SVG panels paired with theme-matched live stats cards.
- Automatic light/dark switching uses `<picture>` with `prefers-color-scheme`.
- All artwork inside SVGs is embedded as base64 JPEG data URIs because GitHub renders README SVGs inside `<img>` tags (blocking relative/external subresources and JS).
- `prefers-reduced-motion: reduce` hides the animated leaf layers cleanly.
- Live GitHub statistics cards rely on `github-readme-stats-fast.vercel.app` and `streak-stats.demolab.com`.
