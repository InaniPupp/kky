# KKY — standalone LangCore Live2D package

Violet-haired techwear girl, 50-part Live2D character rig produced from a single illustration with the Nano Banana 3 split workflow (4-pass batch split + extra mouth/eye/arm/coat passes).

## Version 1.1.0

- Mouth animation now uses a calibrated shared expression frame (`expressionAxes`), fixing the open-mouth anchor and the teeth position while the mouth opens.
- Finer body/outfit split: coat front panels and back lining, torso + top, shorts, both legs, both shoes.
- Finer arm split: coat sleeves (`arm_L/R` anchors) plus separate hands and cuffs per side.

## Use with LangCore Live2D Studio (zero-deploy)

1. Create a public GitHub repository and push the contents of this folder to its root
   (`langcore.json`, `characters/`).
2. Open:

   `https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=<owner>/<repo>`

   Pin an immutable release for stable caching with `@v1.0.0`, e.g. `?pkg=owner/repo@v1.0.0`.

## Layout

- `langcore.json` — package manifest (`schema: 1`), one character `kky`
- `characters/kky/pack.json` — Studio pack metadata (`assetBase: "."`, 5 locales)
- `characters/kky/rig.json` — schema 2 rig, 50 parts, part sources `parts/<id>.png`
- `characters/kky/parts/*.png` — full-canvas native RGBA part sheets, cropped by bounds
- `characters/kky/avatar.png` — transparent portrait
- `characters/kky/LICENSE.md` — artwork terms

## License

All Rights Reserved. The artwork may be used locally in Studio; publishing this package
to a public repository makes the character assets publicly downloadable. Only publish if
the artwork's rights holder permits that.

## Rebuilding

The deterministic layer sheets, pack metadata and the `kky.recipe.mjs` recipe used to build
this package are kept in the private working assets (`assets-src/kky/`), outside this folder.
