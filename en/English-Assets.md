# Assets and tinting

## 1. Generation timing

After type registration completes, `MaterialManager` calls `MaterialAssets.bake()` to generate the assets. The content stays in memory and is packed by `MaterialPack` into a built-in resource pack injected during `AddPackFindersEvent`. It does not go through datagen and is not written to disk.

A game restart is required to regenerate. Reloading data packs or resource packs does not trigger regeneration.

## 2. Generated assets

| Asset            | Path                                                                    |
| ---------------- | ----------------------------------------------------------------------- |
| Item model       | `assets/<material namespace>/models/item/<product ID>.json`             |
| Blockstate       | `assets/<material namespace>/blockstates/<product ID>.json`             |
| Block model      | `assets/<material namespace>/models/block/<product ID>.json`            |
| Block item model | `assets/<material namespace>/models/item/<block ID>.json`               |
| Loot table       | `data/<material namespace>/loot_tables/blocks/<block ID>.json`          |
| Tags             | `data/<tag namespace>/<directory declared by the kind>/<tag path>.json` |
| Language         | `assets/<material namespace>/lang/en_us.json`                           |

## 3. Item models

The default parent model is `minecraft:item/generated`, writing `layer0`, `layer1`, ... in the order of the type's `layers()`, with `texture` pointing at `item/material/color/<layer name>` under the texture namespace.

When the type declares an overlay and the material did not turn that layer off, one overlay texture is appended.

When the material overrides textures with `textures(type, path...)`, the layer count follows the number of overrides and neither a secondary color layer nor a highlight layer is appended. Overriding the model with `model(type, path)` writes only the `parent`.

## 4. Blocks

The blockstate holds a single variant pointing at the generated block model.

The block model's parent is `minecraft:block/block`, using a single cube element with `#all` shared by all six faces and `tintindex` set to 0. `#all` points at the texture declared by the type, or `block/material/color/storage_blocks` when none is declared.

The block item model's parent points at the matching block model.

When the material overrides the model with `model(type, path)`, no block model is generated and only the blockstate and the block item model are written.

## 5. Loot tables

A single pool with `rolls` of 1 and the `minecraft:survives_explosion` condition, dropping the block itself.

## 6. Tags

Each type is written entry by entry according to its kind's `tagDirectories()`. `%s` in a tag template is replaced by the material path, `replace` is false, and `values` holds the material ID in that registry.

A material marked as metal additionally gets `<material namespace>:metals`, holding the registry IDs of all its products.

## 7. Language

Only `en_us` is generated. Keys are `item.<namespace>.<path>` and `block.<namespace>.<path>`, and the value is the path split on underscores with each word capitalized.

Other languages must be provided separately, overriding the same file in that resource pack.

## 8. Resource pack

The injected pack IDs are `material_core_materials_assets` and `material_core_materials_data`, marked as built-in and placed at the bottom of the resource pack list, so player-installed packs can override them.

The name uses the language key `resourcePack.material_core.material`.

## 9. Tinting

`MaterialClientColors` registers tint handlers on the mod bus.

| Target        | tint index 0                                   | tint index 1                                                                 |
| ------------- | ---------------------------------------------- | ---------------------------------------------------------------------------- |
| Items         | Primary color                                  | Secondary color when the type's `tintsSecondary` is true, otherwise no color |
| Blocks        | Primary color                                  | None                                                                         |
| Fluid buckets | Handled by `DynamicFluidContainerModel.Colors` | Same                                                                         |

The textures themselves are greyscale. Materials that do not override textures use the mod's greyscale textures and take all color from tinting.

## 10. Textures

Textures are not part of the generated resource pack and must be provided by the namespace the material names. See section 4 of the [kinds and types reference](English-Types) for the path rules.

When a material never calls `textures(String)`, the texture namespace is this mod, `material_core`.