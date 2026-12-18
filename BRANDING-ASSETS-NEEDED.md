# Branding assets still needed for SnipeGrid

Generated during the GridCraft -> SnipeGrid rebrand. `SNIPEGRID-icon.png` / `SNIPEGRID-WORD.png`
masters landed; the icon set, traced SVGs and `docs/brand/snipegrid-{icon,wordmark}.{png,svg}`
are generated from them.

Remaining:

- `packaging/macos/dmg/background.svg` + `background.tiff` - still embeds the upstream placeholder
  icon; re-render via `packaging/macos/dmg/generate.py`.
- `docs/images/`, `docs/guide/images/` - screenshots still show GridCraft UI; retake from a
  SnipeGrid build.
- `assets/icons/snipegrid-*.svg` - UI tool icons renamed from `gridcraft-*`; original upstream
  work, may want a Snipe restyle pass.
- `docs/brand/snipe-*` - generic Snipe suite marks (shared files, vector-traced).
- The 8 upstream `artcraft-*` files were removed from `docs/brand/`.
