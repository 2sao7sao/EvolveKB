# EvolveKB visual assets

EvolveKB uses the shared 7SAO mascot **Tongtong (童童)** as Layer 02 (Knowledge) of the 7SAO self-evolving agent stack.

| File | Role and consumer |
| --- | --- |
| `penguin.png` | Confirmed original Tongtong character export (`reading` pose) from the owner's private `7sao-design` system; scaled proportionally without redrawing or recoloring. |
| `project-mark.svg` | Small vector book mark paired with the knowledge layer accent (`#A3D5C6`). |
| `../readme-banner.svg` | Self-contained 1600 × 600 SVG hero source embedding `penguin.png` (`reading` pose) as base64. |
| `../readme-banner.png` | Original 1600 × 600 project banner. |
| `../cover-en.png` · `../cover-zh.png` | 1440 × 420 README covers. Both use the original `penguin.png` at its native aspect ratio. |
| `../../docs/assets/banner-knowledge.svg` | Copy of `readme-banner.svg` inside `docs/assets/` so GitHub Pages (`docs/`) serves the hero without external dependencies. |

## Palette and layer system

- Ink background: `#111722` → `#161D2A`
- Structural rules / borders: `#2B3443`
- Display cream: `#F7F5F0`
- Body copy: `#D0D7E4`
- Tongtong scarf mint: `#AFD6C7`
- Layer 02 (Knowledge) accent: `#A3D5C6` (stack glyph also references Layer 01 Memory `#F2A2C7` and Layer 03 Verification `#E8B78D`)

## Provenance and fidelity

The character in `penguin.png` (`reading` pose) is the confirmed Tongtong original from the owner's private `7sao-design` system. The previous AI-generated painterly laptop mascot (and its generation prompt) as well as the legacy `assets/banner.png` wallpaper were retired so every repository in the 7SAO family preserves exact character fidelity.

Never redraw, recolor, stretch, or regenerate Tongtong; scale proportionally only. Keep measured results and benchmark caveats in selectable Markdown rather than baking metrics into banner artwork.
