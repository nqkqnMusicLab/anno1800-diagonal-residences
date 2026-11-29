# Diagonal Residences (Jakob)

Diagonal and narrow engineer and investor residences for Anno 1800, with roof skins and Vibrant Cities support.

![](./doc/diagonal.jpg)

- [Description and changelog](./mods/building-diagonal-residences/README.md)
- [GitHub releases](https://github.com/jakobharder/anno1800-diagonal-residences/releases)

## Build

Download the `v3.0.0-alpha.1` tools bundle from
[annomod releases](https://github.com/jakobharder/anno-mod-loader/releases/tag/v3.0.0-alpha.1)
and extract it into `.tools/`. On Windows:

```powershell
.\.tools\annomod.exe build "mods/**/modinfo.json" --output out
```

Add `--package "{name}-{version}.zip"` to create release ZIPs. Packaging requires
README notes matching the mod version. No Node.js or npm is needed.

## Dependencies

Diagonal ornament sources are maintained in [City Variations](https://github.com/jakobharder/anno1800-city-variations/tree/main/shared/diagonal-ornaments-jakob).
This repository bundles its pinned `diagonal-ornaments-v1.0.7` release, together with shared city decals.
Players do not need to install the full City Variations mod.
To update ornaments, release them in City Variations first, then update `Development.Bundle` in the residence modinfo.

The mod ID, asset GUIDs, and Mod.io resource ID are retained from City Variations for compatibility with existing installations.

## Releases

The [workflow](./.github/workflows/main.yml) builds on Windows for PRs and main
pushes. A `v*` tag packages normal mods as `{name}-{version}.zip`, shared mods as
`{id}.zip`, and creates a draft release. Empty groups are skipped.

Review the ZIP before publishing. Stable publication uploads the existing release
ZIPs to mod.io using the `MODIO_TOKEN` repository secret. Drafts do not upload.
The workflow uses `anno-mod-build@v1` and `anno-modio-upload@v1`.

## Credits and license

See the [mod README](./mods/building-diagonal-residences/README.md#credits) and [license](./LICENSE).
