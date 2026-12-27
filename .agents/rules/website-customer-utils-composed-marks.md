---
trigger: glob
globs: "**/website/src/app/ui/components/DrawerMenuIcon.tsx, **/website/src/app/ui/components/HomeMark.tsx, **/website/src/app/ui/components/SarMark.tsx, **/website/src/app/ui/components/SarAmount.tsx, **/website/src/app/ui/components/Breadcrumb.tsx, **/website/src/app/ui/components/customer/**/*.tsx, **/website/src/app/ui/components/LandingHeader.tsx"
description: "Shared Utils-composed brand marks (e.g. DrawerMenuIcon) live under components/ — not IconBaseProps SVG + theme hooks"
---

# Website Utils-Composed Brand Marks

Applies when authoring or replacing **custom dual-tone / brand marks** shared across shells (not Feather `IconType` glyphs).

## Rule

1. Shared marks live under `website/src/app/ui/components/` (not under `customer/`) so landing and customer can both import them.
2. Compose with `Box` / `Row` / `Col` + `semanticColor` tokens, export `React.FC` + `withMemo`.
3. Do **not** implement these marks as `forwardRef` + `IconBaseProps` SVG that calls `useThemeManager` / hardcodes `me-icon` / invents a parallel icon system.
4. RTL mirroring for start-side asymmetry: prefer flex start-side layout (first child = start) so `dir=rtl` flips naturally. Use `Icn` `flp` only for true directional Feather glyphs.
5. Customer `HeaderIconButton` accepts marks via the `icon` ReactNode branch; landing header embeds the same mark directly.
6. Shared home mark: `HomeMark` via `rootMark` / `Crumb.mark` / drawer tile `mark` (ReactNode) — not Feather `FiHome` when dual-tone brand chrome is intended. Use `tone="onPrimary"` on navy action wells. Optional `frameClr` / `accentClr` override the frame border and floor rail (same idea as `DrawerMenuIcon.accentClr`). On meeting solid wells, force both to white (`actionIconOnFill`) so the orange floor rail does not show on the fill.

## Canonical cases

- `DrawerMenuIcon` (`website/src/app/ui/components/DrawerMenuIcon.tsx`): accent rail + two ink bars, default `size={1.2}`. Used by `CustomerHeader` and `LandingHeader` (replacing `FiMenu` on landing). Optional `accentClr` — `MeetingHeader` passes `semanticColor.iconPrimary` for a monochrome mark.
- `HomeMark` (`website/src/app/ui/components/HomeMark.tsx`): portal frame + accent floor rail; `tone="ink"` (breadcrumb) / `tone="onPrimary"` (customer drawer home). Meeting drawer Home: `frameClr` + `accentClr` = org `actionIconOnFill` (white on fill).
- `SarMark` / `SarAmount` (`website/src/app/ui/components/SarMark.tsx`, `SarAmount.tsx`): official Saudi Riyal SAMA glyph (Unicode U+20C1 paths). Use for money UI — do **not** render the legacy abbreviation `ر.س` / plain `SAR` text for SAR amounts.

## Why

Forcing brand marks through `react-icons` `IconType` fought dual colors and RTL. Keeping the mark under `customer/` blocked landing reuse.
