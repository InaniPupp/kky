# KKY — standalone LangCore Live2D package

Violet-haired techwear girl, 55-part Live2D character rig produced from a single illustration with the Nano Banana 3 split workflow (4-pass batch split + extra mouth/eye/arm/coat/hand passes).

## Version 1.2.1

- Fixed the wrist layering: the cuff is now split into an inner/back layer (`sleeve_cuff_back_L/R`) and an outer/front layer (`sleeve_cuff_L/R`); the palm sits between them so the hand emerges from inside the sleeve opening instead of looking like it is behind the whole cuff.

## Version 1.2.0

- Removed the separate shorts part; the shorts are now fused into the left/right leg parts (`leg_L/R`), so the shorts/thigh seam is gone.
- Both hands now have independent finger and thumb joints: palm (`hand_L/R`) + fingers (`ribbon_fingers_L/R`) + thumb (`ribbon_thumb_L/R`), driven by the Studio's grip follow-through for livelier hand motion.

## Version 1.1.0

- Mouth animation now uses a calibrated shared expression frame (`expressionAxes`), fixing the open-mouth anchor and the teeth position while the mouth opens.
- Finer body/outfit split: coat front panels and back lining, torso + top, both legs, both shoes (the separate shorts part from that release was removed in 1.2.0).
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
- `characters/kky/rig.json` — schema 2 rig, 55 parts, part sources `parts/<id>.png`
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
