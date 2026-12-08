# Kinds and types reference

A material is composed of types, and each type belongs to a kind. The kind decides which registry a product goes into and which directories the tags are written to; the type decides the ID pattern, the texture layers and the tag templates of the product.

## 1. Built-in kinds

| Constant               | ID       | Registry          | Tag directories             |
| ---------------------- | -------- | ----------------- | --------------------------- |
| `MaterialKinds.ITEM`   | `item`   | `minecraft:item`  | `tags/items`                |
| `MaterialKinds.BLOCK`  | `block`  | `minecraft:item`  | `tags/blocks`, `tags/items` |
| `MaterialKinds.FLUID`  | `fluid`  | `minecraft:fluid` | `tags/fluids`               |
| `MaterialKinds.SLURRY` | `slurry` | `mekanism:slurry` | `tags/mekanism/slurry`      |

`values()` returns every kind, `byId(String)` looks a kind up by ID and `of(String)` creates a new kind.

## 2. Built-in types

`%s` in a naming pattern is replaced by the material path. A layer of `null` means the type uses no item texture layers.

| Constant       | ID             | Naming pattern    | Texture layers                             | Overlay                 |
| -------------- | -------------- | ----------------- | ------------------------------------------ | ----------------------- |
| `INGOT`        | `ingot`        | `%s_ingot`        | `ingot/ingot`, `ingot/ingot_secondary`     | `ingot/ingot_overlay`   |
| `PLATE`        | `plate`        | `%s_plate`        | `plate/plate`, `plate/plate_secondary`     | `plate/plate_overlay`   |
| `NUGGET`       | `nugget`       | `%s_nugget`       | `nugget/nugget`, `nugget/nugget_secondary` | `nugget/nugget_overlay` |
| `DUST`         | `dust`         | `%s_dust`         | `dust/dust`, `dust/dust_secondary`         | `dust/dust_overlay`     |
| `ROD`          | `rod`          | `%s_rod`          | `rod/rod`, `rod/rod_secondary`             | `rod/rod_overlay`       |
| `GEAR`         | `gear`         | `%s_gear`         | `gear/gear`, `gear/gear_secondary`         | `gear/gear_overlay`     |
| `WIRE`         | `wire`         | `%s_wire`         | `wire/wire`, `wire/wire_secondary`         | `wire/wire_overlay`     |
| `PRISM`        | `prism`        | `%s_prism`        | `prism/prism`, `prism/prism_secondary`     | `prism/prism_overlay`   |
| `RAW_ORE`      | `raw_ore`      | `raw_%s`          | `raw_ore`                                  | None                    |
| `DIRTY_DUST`   | `dirty`        | `dirty_%s_dust`   | `dirty/0`, `dirty/1`                       | None                    |
| `CLUMP`        | `clump`        | `%s_clump`        | `clump`                                    | None                    |
| `SHARD`        | `shard`        | `%s_shard`        | `shard`                                    | None                    |
| `CRYSTAL`      | `crystal`      | `%s_crystal`      | `crystal`                                  | None                    |
| `BLOCK`        | `block`        | `%s_block`        | See section 3                              | None                    |
| `RAW_BLOCK`    | `raw_block`    | `raw_%s_block`    | See section 3                              | None                    |
| `MOLTEN`       | `molten`       | `molten_%s`       | See section 3                              | None                    |
| `SLURRY`       | `slurry`       | `%s_slurry`       | See section 3                              | None                    |
| `DIRTY_SLURRY` | `dirty_slurry` | `dirty_%s_slurry` | See section 3                              | None                    |

`DIRTY_DUST` calls `noSecondaryTint()`, so its second layer does not use the secondary color.

## 3. Tag templates

`%s` in a tag template is replaced by the material path. A template without `%s` writes a common tag shared by every material; a template with `%s` writes a specific tag, one per material.

| Constant       | Common tag               | Specific tag                              |
| -------------- | ------------------------ | ----------------------------------------- |
| `INGOT`        | `forge:ingots`           | `forge:ingots/%s`                         |
| `PLATE`        | `forge:plates`           | `forge:plates/%s`                         |
| `NUGGET`       | `forge:nuggets`          | `forge:nuggets/%s`                        |
| `DUST`         | `forge:dusts`            | `forge:dusts/%s`                          |
| `ROD`          | `forge:rods`             | `forge:rods/%s`                           |
| `GEAR`         | `forge:gears`            | `forge:gears/%s`                          |
| `WIRE`         | `forge:wires`            | `forge:wires/%s`                          |
| `PRISM`        | `forge:prisms`           | `forge:prisms/%s`                         |
| `RAW_ORE`      | `forge:raw_materials`    | `forge:raw_materials/%s`                  |
| `DIRTY_DUST`   | `mekanism:dirty_dusts`   | `mekanism:dirty_dusts/%s`                 |
| `CLUMP`        | `mekanism:clumps`        | `mekanism:clumps/%s`                      |
| `SHARD`        | `mekanism:shards`        | `mekanism:shards/%s`                      |
| `CRYSTAL`      | `mekanism:crystals`      | `mekanism:crystals/%s`                    |
| `BLOCK`        | `forge:storage_blocks`   | `forge:storage_blocks/%s`                 |
| `RAW_BLOCK`    | `forge:storage_blocks`   | `forge:storage_blocks/raw_%s`             |
| `MOLTEN`       | `forge:molten_materials` | `forge:molten_%s`, `tconstruct:molten_%s` |
| `SLURRY`       | `mekanism:clean`         | `mekanism:clean/%s`                       |
| `DIRTY_SLURRY` | `mekanism:dirty`         | `mekanism:dirty/%s`                       |

A material marked as metal additionally gets a `<material namespace>:metals` tag holding the registry IDs of all its products.

## 4. Texture file locations

Items:

```
assets/<texture namespace>/textures/item/material/color/<layer name>.png
```

Block textures are read from `block/material/color/storage_blocks`, used when the type declares no texture of its own. Fluid textures default to `fluid/molten/still` and `fluid/molten/flow`. Slurry textures are declared by the type as `mekanism:slurry/clean` or `mekanism:slurry/dirty`.

## 5. Defining a new type

```java
public final IMaterialType FOIL = MaterialTypes.item("foil")
		.namePattern("%s_foil")
		.layers("foil/foil", "foil/foil_secondary")
		.overlay("foil/foil_overlay")
		.commonTags("forge:foils")
		.specificTags("forge:foils/%s")
		.build();
```

`MaterialTypes.item(String)` / `block(String)` / `fluid(String)` / `slurry(String)` create a type of the matching kind, and `of(IMaterialKind, String)` works for any kind.

### 5.1 MaterialTypeBuilder

| Method                                                                                  | Description                                          |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `namePattern(String)`                                                                   | Product ID template, `%s` is the material path       |
| `layers(String...)`                                                                     | Item base texture layers, layered in order           |
| `overlay(String)`                                                                       | Highlight layer texture                              |
| `texture(String)`                                                                       | Block texture                                        |
| `slurryTexture(String)`                                                                 | Slurry texture                                       |
| `noSecondaryTint()`                                                                     | Second layer does not use the secondary color        |
| `commonTags(String...)`                                                                 | Common tag templates                                 |
| `specificTags(String...)`                                                               | Specific tag templates                               |
| `tags(String...)`                                                                       | Distributes to the two above by the presence of `%s` |
| `layers()` / `commonTags()` / `specificTags()` / `slurryTexture()` / `tintsSecondary()` | Reads the current value                              |
| `build()`                                                                               | Builds the `IMaterialType`                           |

## 6. Defining a new kind

```java
public final IMaterialKind GAS = MaterialKinds.of("gas")
		.tagDirectories("tags/gases")
		.tagRegistry("mymod:gas")
		.build();
```

### 6.1 MaterialKindBuilder

| Method                      | Description                            |
| --------------------------- | -------------------------------------- |
| `tagDirectories(String...)` | Directories the tag JSON is written to |
| `tagRegistry(String)`       | Registry the tag keys point into       |
| `build()`                   | Builds the `IMaterialKind`             |

A new kind needs a dispatch branch in `MaterialRegistrar.registerType`, or handling inside the type's `register`; otherwise registration throws.