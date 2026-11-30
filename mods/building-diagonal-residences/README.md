![](./banner.jpg)

Add diagonal residences and ornaments to break up the standard grid.

---

## DrRobert updates — changes vs Jakob's mod (1.10.3)

This edition is developed in collaboration with Jakob. Everything below is
**added or changed compared to his 1.10.3 release**; his original feature
set (diagonal/narrow engineers + investors, roof skins, Vibrant Cities,
ornaments) is retained. See `JAKOB_VS_DROBER.md` in the project docs for the
full difference audit.

### Skyscraper residences (new)
- 8 placeable skyscraper buildings: Engineer L1–L3 and Investor L1–L5.
- 23 weighted variations per building (~6 distinct tower meshes per tier).

### Vanilla house replacements (new)
- Engineer + Investor **diagonalx2** buildings now roll 6/5 rotated vanilla
  houses (−45°, shared diagonal ground decal) instead of placeholder
  duplicates. Custom narrow/wide/diagonal designs remain as own buildings.

### Vanilla cosmetic skins (new)
- Engineer diagonalx2: Brick, Casino, Colourful (CDLC06) + Festive (CDLC16).
- Investor diagonalx2: Brick, Casino, Colourful (CDLC06) + Steampunk
  (CDLC14) + Festive (CDLC16) — all rotated to match the diagonal houses.

### Expanded families
- Workers, artisans, farmers and terrace residences greatly expanded
  (many more variations, skins and decals than Jakob's stubs).


### GUID scheme note (merge-relevant)
- Jakob assigns **one GUID per residence tier**; this edition uses
  **multiple family buildings per tier** (diagonalx2 / narrow / wide /
  diagonal_diagonal / endpiece …). GUID ranges also differ — ours uses the
  registered public range `2146003000–2146012999`. A future combined
release must reconcile both schemes before merging.

### Planned
- Investor crown variation (`van_t5_07`) re-wire once skins are verified.
- Sibling families (narrow/wide/diagonal) vanilla-skin ports.

---

*Everything below this line is Jakob's original README (v1.10.3 text).*

## Recommended Mods

- `Electric Poles` changes poles and wires into more elegant versions that work well with diagonals.

## Buildings

Use Shift+V to cycle through variations before you place it.
You need to relocate if you want to change an existing building.

Buildings are fully functional, but expect some visual and user experience oddities as there is no true diagonal support.

### Residences

- Diagonal and narrow 3x1 engineers + 3 custom roof skins
- Diagonal and narrow 3x1 investors + 4 custom roof skins
- Vibrant Cities skins are supported
- Additionally, skins matching jje1000's red tile roof buildings for engineers

### Ornaments

- Diagonal enclosed greenery on plaza and stone pavement
- Skins with diagonal and other corner variations for fences and park paths

## Notes

You might be interested in the following mods from other creators:

- [`Diagonal Roads`](https://www.nexusmods.com/anno1800/mods/164) - diagonal pavement and fence ornaments
- [`Diagonal Hedges as Skins`](https://www.nexusmods.com/anno1800/mods/589) - makes above fence ornaments available as skins
- [`Plaza Streets [Spice it Up]`](https://mod.io/g/anno-1800/m/plaza-streets) - adds plaza tiles with street function

Known issues:

- People can go into a corners of the buildings in some situations.
  There is an ornament included to place on diagonal endings to prevent such glitches.
- Horses, bicycle riders will be a bit drunk on diagonal roads ;-)

## Changes

### 1.10

- 1.10.1: Don't show Investor tab before Investors are unlocked
- Allow direct construction of investors only with `Instant Residences` mod
- Updated description

### 1.9

- 1.9.1: Move unlock after first engineer/investor has been built
- 1.9.1: Updated Korean translations (thanks to modpark817)
- Added narrow 3x1 tiles investor residence
- Added `Vibrant City` skins to narrow engineer residence
- Reduce lifestyle needs of narrow residences to 1/3 population

### 1.8

- 1.8.1: fixed giant showing up in single greenery ornaments
- Added NW variants of all ornaments
- Fixed plaza greenery corner hitbox

### 1.7

- 1.7.1: Fixed missing plaza ground when on light shift+g grass
- 1.7.1: Added to ornaments tab
- Added greenery wall with diagonal skin
- Added corner variations skins to fences, park paths

## Credits

Thanks go to Aveneger432, HeroOfOlympus, darknesswei, Tonton Yip, mfuegar, DrD_AVEL, modpark817 for the translations!
