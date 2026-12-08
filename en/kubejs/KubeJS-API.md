# KubeJS API reference

Argument types follow Java; on the KubeJS side pass values of the actual type.

## 1. MaterialEvents

```ts
MaterialEvents.register(handler: (event: RegisterMaterialEventJS) => void): void
```

Startup event group, the name is fixed to `MaterialEvents`.

## 2. RegisterMaterialEventJS

| Method                                         | Description                                      |
| ---------------------------------------------- | ------------------------------------------------ |
| `setNamespace(String)`                         | Sets the default namespace                       |
| `getNamespace()`                               | Reads the default namespace                      |
| `create(String)`                               | Creates a material, returns `MaterialDefinition` |
| `create(String, IMiningLevel)`                 | Creates a material with a mining level           |
| `register(String)`                             | Alias of `create`                                |
| `register(String, IMiningLevel)`               | Alias of `create`                                |
| `setCreativeTab(String)`                       | Sets the default creative tab                    |
| `setCreativeTab(ResourceKey<CreativeModeTab>)` | Same, as a resource key                          |
| `setCreativeTab(Supplier<CreativeModeTab>)`    | Same, as an item group supplier                  |
| `getMaterials()`                               | Declared materials                               |

The name may be a full ID or just the material name. A bare name uses the default namespace.

## 3. MaterialDefinition

### 3.1 Identity

| Method              | Return             | Description                 |
| ------------------- | ------------------ | --------------------------- |
| `getNamespace()`    | `String`           | Namespace                   |
| `getPath()`         | `String`           | Path                        |
| `id(IMaterialType)` | `ResourceLocation` | Full ID of a single product |
| `toString()`        | `String`           | `Material[<ID>]`            |

### 3.2 Appearance

| Method                                              | Description                                    |
| --------------------------------------------------- | ---------------------------------------------- |
| `color(int)`                                        | Primary color, secondary follows               |
| `color(int, int)`                                   | Primary and secondary color                    |
| `textures(String)`                                  | Sets the texture namespace                     |
| `texture(IMaterialType, ResourceLocation)`          | Overrides a single texture                     |
| `textures(IMaterialType, ResourceLocation...)`      | Overrides several textures, layered in order   |
| `model(IMaterialType, ResourceLocation)`            | Overrides the model                            |
| `typeTextures(IMaterialType)`                       | Textures currently in effect for the type      |
| `fluidTextures(ResourceLocation, ResourceLocation)` | Overrides the still and flowing fluid textures |
| `textureNamespace()`                                | Current texture namespace                      |

### 3.3 Properties

| Method                                                                                                   | Description                                       |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `isMetal()`                                                                                              | Marks the material as metal, affects an extra tag |
| `isMetallic()`                                                                                           | Whether the material is marked as metal           |
| `level(IMiningLevel)`                                                                                    | Sets the mining level                             |
| `getHardness()` / `setHardness(float)`                                                                   | Hardness                                          |
| `getResistance()` / `setResistance(float)`                                                               | Resistance                                        |
| `destroy(float, float)`                                                                                  | Sets hardness and resistance together             |
| `getSound()` / `setSound(SoundType)`                                                                     | Block sound                                       |
| `getCreativeTab()` / `setCreativeTab(ResourceLocation)` / `setCreativeTab(ResourceKey<CreativeModeTab>)` | Creative tab                                      |

### 3.4 Product methods

The first column holds the method name, used without parentheses. In the variant column, `(boolean)` is the overlay argument of that method, while `WithTexture(ResourceLocation)` and `WithModel(ResourceLocation)` are separate methods sharing the prefix.

| Method        | Type                         | Variants                                |
| ------------- | ---------------------------- | --------------------------------------- |
| `ingot`       | `MaterialTypes.INGOT`        | `(boolean)`, `WithTexture`, `WithModel` |
| `plate`       | `MaterialTypes.PLATE`        | `(boolean)`, `WithTexture`, `WithModel` |
| `nugget`      | `MaterialTypes.NUGGET`       | `(boolean)`, `WithTexture`, `WithModel` |
| `dust`        | `MaterialTypes.DUST`         | `(boolean)`, `WithTexture`, `WithModel` |
| `rod`         | `MaterialTypes.ROD`          | `(boolean)`, `WithTexture`, `WithModel` |
| `gear`        | `MaterialTypes.GEAR`         | `(boolean)`, `WithTexture`, `WithModel` |
| `wire`        | `MaterialTypes.WIRE`         | `(boolean)`, `WithTexture`, `WithModel` |
| `prism`       | `MaterialTypes.PRISM`        | `(boolean)`, `WithTexture`, `WithModel` |
| `rawOre`      | `MaterialTypes.RAW_ORE`      | `WithTexture`, `WithModel`              |
| `dirty`       | `MaterialTypes.DIRTY_DUST`   | `WithTexture`, `WithModel`              |
| `clump`       | `MaterialTypes.CLUMP`        | `WithTexture`, `WithModel`              |
| `shard`       | `MaterialTypes.SHARD`        | `WithTexture`, `WithModel`              |
| `crystal`     | `MaterialTypes.CRYSTAL`      | `WithTexture`, `WithModel`              |
| `block`       | `MaterialTypes.BLOCK`        | `WithTexture`, `WithModel`              |
| `rawBlock`    | `MaterialTypes.RAW_BLOCK`    | `WithTexture`, `WithModel`              |
| `molten`      | `MaterialTypes.MOLTEN`       | None                                    |
| `slurry`      | `MaterialTypes.SLURRY`       | None                                    |
| `dirtySlurry` | `MaterialTypes.DIRTY_SLURRY` | None                                    |

### 3.5 Type methods

| Method                         | Description                                    |
| ------------------------------ | ---------------------------------------------- |
| `type(IMaterialType)`          | Enables the type, with overlay                 |
| `type(IMaterialType, boolean)` | Enables the type with an explicit overlay flag |
| `has(IMaterialType)`           | Whether the type is enabled                    |
| `overlay(IMaterialType)`       | Whether the overlay is enabled for the type    |
| `model(IMaterialType)`         | Custom model used by the type                  |
| `types()`                      | Enabled types                                  |
| `typeCount()`                  | Number of enabled types                        |

### 3.6 Tags

| Method                            | Description                       |
| --------------------------------- | --------------------------------- |
| `getCommonTag(IMaterialType)`     | Common tag of the type            |
| `getSpecificTag(IMaterialType)`   | Material-specific tag of the type |
| `getCommonTagId(IMaterialType)`   | Common tag ID                     |
| `getSpecificTagId(IMaterialType)` | Specific tag ID                   |

`%s` in a tag template is replaced by the material path. When a type declares several templates, the first common and the first specific template are used.

### 3.7 Registration results

| Method                                                                                                                                                                                              | Description            |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| `getItem(IMaterialType)` / `getBlock(IMaterialType)` / `getFluid(IMaterialType)`                                                                                                                    | Product by type        |
| `getIngot()` / `getPlate()` / `getNugget()` / `getDust()` / `getRod()` / `getGear()` / `getWire()` / `getPrism()` / `getRawOre()` / `getDirtyDust()` / `getClump()` / `getShard()` / `getCrystal()` | Common items           |
| `getFluid()` / `getMolten()` / `getBucket()`                                                                                                                                                        | Fluids and bucket      |
| `getBlock()` / `getBlockItem()` / `getRawBlock()` / `getRawBlockItem()`                                                                                                                             | Blocks and block items |

A type that is not enabled returns `null`.

## 4. MiningLevels

| Constant  | Block tag                        |
| --------- | -------------------------------- |
| `NONE`    | None                             |
| `WOODEN`  | `minecraft:needs_wood_tool`      |
| `STONE`   | `minecraft:needs_stone_tool`     |
| `GOLD`    | `minecraft:needs_gold_tool`      |
| `IRON`    | `minecraft:needs_iron_tool`      |
| `DIAMOND` | `minecraft:needs_diamond_tool`   |
| `NETHER`  | `minecraft:needs_netherite_tool` |

Aliases: `WOOD`, `GOLDEN`, `NETHERITE`.

`byName(String)` accepts `none`, `wood`, `wooden`, `stone`, `gold`, `golden`, `iron`, `diamond`, `nether` and `netherite`; an unknown name throws. `values()` returns every level. Custom levels use `IMiningLevel.of(ResourceLocation)` or `IMiningLevel.of(TagKey<Block>)`.

## 5. Kinds and types

`MaterialKinds` and `MaterialTypes` are exposed as bindings, so the constants read directly: `MaterialKinds.ITEM`, `MaterialTypes.INGOT`.

Creating an instance:

| Method                                                                              | Return                |
| ----------------------------------------------------------------------------------- | --------------------- |
| `MaterialKinds.of(String)`                                                          | `MaterialKindBuilder` |
| `MaterialTypes.of(IMaterialKind, String)`                                           | `MaterialTypeBuilder` |
| `MaterialTypes.item(String)` / `block(String)` / `fluid(String)` / `slurry(String)` | `MaterialTypeBuilder` |

Builder fields and methods are in the [kinds and types reference](../materials/Types).