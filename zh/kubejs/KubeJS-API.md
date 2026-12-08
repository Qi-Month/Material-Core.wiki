# KubeJS API 参考

参数类型按 Java 记, KubeJS 侧按实际类型传值.

## 1. MaterialEvents

```ts
MaterialEvents.register(handler: (event: RegisterMaterialEventJS) => void): void
```

startup 事件组, 名称固定为 `MaterialEvents`.

## 2. RegisterMaterialEventJS

| 方法                                           | 说明                                |
| ---------------------------------------------- | ----------------------------------- |
| `setNamespace(String)`                         | 设置默认命名空间                    |
| `getNamespace()`                               | 读取默认命名空间                    |
| `create(String)`                               | 创建材料, 返回 `MaterialDefinition` |
| `create(String, IMiningLevel)`                 | 创建材料并指定挖掘等级              |
| `register(String)`                             | `create` 的别名                     |
| `register(String, IMiningLevel)`               | `create` 的别名                     |
| `setCreativeTab(String)`                       | 设置默认创造模式标签页              |
| `setCreativeTab(ResourceKey<CreativeModeTab>)` | 同上, 资源键形式                    |
| `setCreativeTab(Supplier<CreativeModeTab>)`    | 同上, 物品组 supplier               |
| `getMaterials()`                               | 已声明的材料列表                    |

名称可以是完整 ID, 也可以只是材料名. 只写材料名时使用默认命名空间.

## 3. MaterialDefinition

### 3.1 标识

| 方法                | 返回               | 说明              |
| ------------------- | ------------------ | ----------------- |
| `getNamespace()`    | `String`           | 命名空间          |
| `getPath()`         | `String`           | 路径              |
| `id(IMaterialType)` | `ResourceLocation` | 单个产物的完整 ID |
| `toString()`        | `String`           | `Material[<ID>]`  |

### 3.2 外观

| 方法                                                | 说明                             |
| --------------------------------------------------- | -------------------------------- |
| `color(int)`                                        | 主色, 副色跟随主色               |
| `color(int, int)`                                   | 主色与副色                       |
| `textures(String)`                                  | 设置贴图命名空间                 |
| `texture(IMaterialType, ResourceLocation)`          | 覆盖单张贴图                     |
| `textures(IMaterialType, ResourceLocation...)`      | 覆盖多张贴图, 按顺序成层         |
| `model(IMaterialType, ResourceLocation)`            | 覆盖模型                         |
| `typeTextures(IMaterialType)`                       | 该类型当前生效的贴图列表         |
| `fluidTextures(ResourceLocation, ResourceLocation)` | 覆盖流体的 still 与 flowing 贴图 |
| `textureNamespace()`                                | 当前贴图命名空间                 |

### 3.3 属性

| 方法                                                                                                     | 说明                           |
| -------------------------------------------------------------------------------------------------------- | ------------------------------ |
| `isMetal()`                                                                                              | 标记为金属, 影响额外写入的标签 |
| `isMetallic()`                                                                                           | 是否已标记为金属               |
| `level(IMiningLevel)`                                                                                    | 设置挖掘等级                   |
| `getHardness()` / `setHardness(float)`                                                                   | 硬度                           |
| `getResistance()` / `setResistance(float)`                                                               | 抗性                           |
| `destroy(float, float)`                                                                                  | 同时设置硬度与抗性             |
| `getSound()` / `setSound(SoundType)`                                                                     | 方块音效                       |
| `getCreativeTab()` / `setCreativeTab(ResourceLocation)` / `setCreativeTab(ResourceKey<CreativeModeTab>)` | 创造模式标签页                 |

### 3.4 产物方法

下表第一列是方法名, 使用时不带括号. 变体列中的 `(boolean)` 为该方法的 overlay 参数, `WithTexture(ResourceLocation)` 与 `WithModel(ResourceLocation)` 为同名前缀的独立方法.

| 方法          | 类型                         | 变体                                    |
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
| `molten`      | `MaterialTypes.MOLTEN`       | 无                                      |
| `slurry`      | `MaterialTypes.SLURRY`       | 无                                      |
| `dirtySlurry` | `MaterialTypes.DIRTY_SLURRY` | 无                                      |

### 3.5 类型通用方法

| 方法                           | 说明                           |
| ------------------------------ | ------------------------------ |
| `type(IMaterialType)`          | 启用类型, 默认叠加 overlay     |
| `type(IMaterialType, boolean)` | 启用类型并指定是否叠加 overlay |
| `has(IMaterialType)`           | 是否已启用该类型               |
| `overlay(IMaterialType)`       | 该类型是否叠加 overlay         |
| `model(IMaterialType)`         | 该类型使用的自定义模型         |
| `types()`                      | 已启用的类型集合               |
| `typeCount()`                  | 已启用的类型数量               |

### 3.6 标签

| 方法                              | 说明               |
| --------------------------------- | ------------------ |
| `getCommonTag(IMaterialType)`     | 类型的通用标签     |
| `getSpecificTag(IMaterialType)`   | 类型的材质专属标签 |
| `getCommonTagId(IMaterialType)`   | 通用标签 ID        |
| `getSpecificTagId(IMaterialType)` | 专属标签 ID        |

标签模板中的 `%s` 由材料路径替换. 类型声明多条模板时, 通用标签取第一条, 专属标签取第一条.

### 3.7 注册结果

| 方法                                                                                                                                                                                                | 说明           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| `getItem(IMaterialType)` / `getBlock(IMaterialType)` / `getFluid(IMaterialType)`                                                                                                                    | 按类型取产物   |
| `getIngot()` / `getPlate()` / `getNugget()` / `getDust()` / `getRod()` / `getGear()` / `getWire()` / `getPrism()` / `getRawOre()` / `getDirtyDust()` / `getClump()` / `getShard()` / `getCrystal()` | 常用物品       |
| `getFluid()` / `getMolten()` / `getBucket()`                                                                                                                                                        | 流体与桶       |
| `getBlock()` / `getBlockItem()` / `getRawBlock()` / `getRawBlockItem()`                                                                                                                             | 方块与方块物品 |

未启用的类型返回 `null`.

## 4. MiningLevels

| 常量      | 方块标签                         |
| --------- | -------------------------------- |
| `NONE`    | 无                               |
| `WOODEN`  | `minecraft:needs_wood_tool`      |
| `STONE`   | `minecraft:needs_stone_tool`     |
| `GOLD`    | `minecraft:needs_gold_tool`      |
| `IRON`    | `minecraft:needs_iron_tool`      |
| `DIAMOND` | `minecraft:needs_diamond_tool`   |
| `NETHER`  | `minecraft:needs_netherite_tool` |

别名: `WOOD`, `GOLDEN`, `NETHERITE`.

`byName(String)` 接受 `none`, `wood`, `wooden`, `stone`, `gold`, `golden`, `iron`, `diamond`, `nether`, `netherite`, 未知名称抛出异常. `values()` 返回全部等级. 自定义等级用 `IMiningLevel.of(ResourceLocation)` 或 `IMiningLevel.of(TagKey<Block>)`.

## 5. 种类与类型

`MaterialKinds` 与 `MaterialTypes` 作为绑定暴露, 常量直接可读: `MaterialKinds.ITEM`, `MaterialTypes.INGOT`.

新建实例:

| 方法                                                                                | 返回                  |
| ----------------------------------------------------------------------------------- | --------------------- |
| `MaterialKinds.of(String)`                                                          | `MaterialKindBuilder` |
| `MaterialTypes.of(IMaterialKind, String)`                                           | `MaterialTypeBuilder` |
| `MaterialTypes.item(String)` / `block(String)` / `fluid(String)` / `slurry(String)` | `MaterialTypeBuilder` |

builder 的字段与方法见 [种类与类型参考](../materials/Types).