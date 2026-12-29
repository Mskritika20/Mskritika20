# Profile visual identity

The day and night landscape WebP files are the original portfolio artwork, kept unchanged.

The visual tokens come directly from [the personal portfolio's tokens.css](https://github.com/Mskritika20/personal-portfolio/blob/main/src/styles/tokens.css).

| Token | Day | Night |
| --- | --- | --- |
| Panel background | `#F5E5D8` | `#1B213D` |
| Primary text | `#1F1D24` | `#F4F3F8` |
| Secondary text | `#4D4756` | `#C2C7DE` |
| Primary accent | `#D96B38` | `#E8C58C` |
| Secondary accent | `#4C63B6` | `#9FB2F2` |

The identity and footer use the portfolio's system sans-serif stack, as defined in [base.css](https://github.com/Mskritika20/personal-portfolio/blob/main/src/styles/base.css).

The animated nameplates adapt the original [leaf shapes](https://github.com/Mskritika20/personal-portfolio/blob/main/src/modules/leafShapes.ts), [seed timing](https://github.com/Mskritika20/personal-portfolio/blob/main/src/config/leaves.ts) and theme-specific leaf colors to a self-contained SVG, with reduced-motion support and a narrow-viewport rule. Leaves drift near the panel edges; the original WebP landscape does not change. No script or external asset is needed inside the SVGs.

The main README uses the GitHub-supported `picture` element with `prefers-color-scheme` to switch illustrations and visual assets. GitHub does not run the website's local-time theme toggle, custom JavaScript, cursor parallax or 2.8-second sun/moon transition. Statistics widgets depend on the external provider.
