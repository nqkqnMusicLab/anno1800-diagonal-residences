# For Jakob — what was added on top of your Diagonal Residences

> Current state: **v1.11.80 / 2026-12-19**.

## 
Every asset GUID your original mod defined is either already inside this or has been added hidden, so saves with your 
buildings placed keep working — but your residences can no longer be built > Players must replace your
mod with ours, not run both (90 shared GUIDs + a duplicated `shared-pools-and-definitions` ModID)


### Your content, absorbed
- **All 48 of your asset GUIDs  are now shipped hidden** in
  `data\jakob\legacy-residences\`: your 6 residences
  (`1500010301/02/0401/0415/1110/1350`), 28 skins, 8 FeatureUnlocks,
  2 TownhallBuffs, your `diagonal_menu` ConstructionCategory, 2 texts.
  Definitions only — no menu entries — so placed buildings still render,
  house residents and upgrade, but can't be built new.

- **Your Diagonal Ornaments 1.0.7** (fence/greenery/park/walls) merged
  verbatim, including both ornament menu categories and 60 UI icons.
  One upstream bug fixed: asset `1500010434` referenced an icon file you
  never shipped — repointed to an existing one.

- 14 missing text GUIDs × 11 languages; 54 investor skin files restored
  so the hidden skins' variation lists resolve.

### New content 
- **Skyscrapers** — placeable towers ( 6 engineer L1–3, 6 investor L1–5), diagonalx2 plus their variations each,created with "rotated-mesh pipeline" + auto LODs.

- **Vanilla house replacements** 
	-  engineer diagx2 = 6 rotated vanilla tier04houses, 
	- investor diagx2 = 5 vanilla tier05 (+1 DLC crown pending verify).
- **Vanilla skin ports** — 4 engineer + 5 investor DLC skins
  (brick/casino/colourful/festive/steampunk) on the x2 buildings.

- workers/artisans/farmers created, terraced ported rotated from "terraced Houses Mod"

- **Menu system, registered GUID range** (`2146003000–2146012999`),
  `GUID_ASSIGNMENT.md` logging, auto-LOD pipeline, SkinWorkshop tool,
  src↔live deploy verification, frozen releases.

### Changes to shared content you should know about
- **diagonal_diagonal family removed**  5 buildings (2 your, 3mine) + 18 skins archived, re-instantiable.

- **diagonal_wide/wide2 and diagonal_narrow/2 —> One "New Diagonal Corner"

- - **Ground decals finalized** — every x2 tier uses one canonical decal
  set (farmer `t1_diagonalx2` for t1/t2, shared engineer
  `diagonalx2_ground_diff` for t3–t5) with normalized material flags.

- Sibling families (narrow etc.) still use **your** custom skins — the
  vanilla skin ports only cover the x2 buildings so far.

SIZE:

| folder 					| size			| content causing size|
|---|---|---|
| `diagonal-skyscrapers` 	| **187.8 MB** 	| **149.9 MB is .dds** (189 files) — each tower ships ~4–5 texture sets (diff/norm/metal/base_diff) × LODs, ~2.2 MB per 1024–2048px DDS; ~13 MB per residence folder 
| `diagonal-artisans` 		| 88.6 MB 		| 40 MB dds + 18 MB rdm meshes + 18 MB cfg + 8 MB fc |
| `diagonal-workers` 		| 59.0 MB 		| 27 MB dds + 16 MB cfg + 11 MB fc |
| `diagonal-engineers` 		| 33.7 MB 		|  ds |
| `diagonal-farmers`		 | 14.1 MB 		| dds |
| `diagonal-investors` 		| 13.1 MB | 	

## For the  merge
- kept **our ModID** (`diagonal_residences_extended`) for now; you can switch any time
- GUID schemes differ (your `200100xxxx`/`15000xxxxx` vs our registered
  `2146xxxxx`) — coexisting is fine inside one mod, but any future
  re-release under your ID needs the mapping sorted (see → "GUID divergence").

Questions / corrections welcome 
