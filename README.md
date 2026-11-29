# Diagonal Residences (Jakob)

Diagonal and narrow engineer and investor residences for Anno 1800, with roof skins and Vibrant Cities support.

![](./doc/diagonal.jpg)

- [Description and changelog](./mods/building-diagonal-residences/README.md)
- [GitHub releases](https://github.com/jakobharder/anno1800-diagonal-residences/releases)

## Build

Use Node.js 22 on Windows:

```sh
npm ci
npm run build
npm run package
```

The build uses the pinned Anno Modding Tools package. ZIP archives are written to `out/`.
You can also open the mod folder in VS Code with Modding Tools for Anno and run `Build Anno Mod`.

## Dependencies

Diagonal ornament sources are maintained in [City Variations](https://github.com/jakobharder/anno1800-city-variations/tree/main/sub/diagonal-ornaments-jakob).
This repository bundles its pinned `diagonal-ornaments-v1.0.7` release, together with shared city decals.
Players do not need to install the full City Variations mod.
To update ornaments, release them in City Variations first, then update `Development.Bundle` in the residence modinfo.

The mod ID, asset GUIDs, and Mod.io resource ID are retained from City Variations for compatibility with existing installations.

## Releases

Push a `v*` tag for a draft release or a `YYYY-MM-DD` tag for a draft prerelease.
Review the generated ZIP before publishing the draft.

## Credits and license

See the [mod README](./mods/building-diagonal-residences/README.md#credits) and [license](./LICENSE).
