# 种类与类型参考

材料由若干类型组成, 每个类型归属于一个种类. 种类决定产物进哪个注册表与标签写到哪些目录, 类型决定产物自身的 ID 格式, 贴图层与标签模板.

## 1. 内置种类

| 常量                   | ID       | 注册表            | 标签目录                    |
| ---------------------- | -------- | ----------------- | --------------------------- |
| `MaterialKinds.ITEM`   | `item`   | `minecraft:item`  | `tags/items`                |
| `MaterialKinds.BLOCK`  | `block`  | `minecraft:item`  | `tags/blocks`, `tags/items` |
| `MaterialKinds.FLUID`  | `fluid`  | `minecraft:fluid` | `tags/fluids`               |
| `MaterialKinds.SLURRY` | `slurry` | `mekanism:slurry` | `tags/mekanism/slurry`      |

`values()` 返回全部种类, `byId(String)` 按 ID 查找, `of(String)` 新建种类.

## 2. 内置类型

命名模式中的 `%s` 由材料路径替换. 贴图层为 `null` 表示该类型不使用物品贴图层.

| 常量           | ID             | 命名模式          | 贴图层                                     | overlay                 |
| -------------- | -------------- | ----------------- | ------------------------------------------ | ----------------------- |
| `INGOT`        | `ingot`        | `%s_ingot`        | `ingot/ingot`, `ingot/ingot_secondary`     | `ingot/ingot_overlay`   |
| `PLATE`        | `plate`        | `%s_plate`        | `plate/plate`, `plate/plate_secondary`     | `plate/plate_overlay`   |
| `NUGGET`       | `nugget`       | `%s_nugget`       | `nugget/nugget`, `nugget/nugget_secondary` | `nugget/nugget_overlay` |
| `DUST`         | `dust`         | `%s_dust`         | `dust/dust`, `dust/dust_secondary`         | `dust/dust_overlay`     |
| `ROD`          | `rod`          | `%s_rod`          | `rod/rod`, `rod/rod_secondary`             | `rod/rod_overlay`       |
| `GEAR`         | `gear`         | `%s_gear`         | `gear/gear`, `gear/gear_secondary`         | `gear/gear_overlay`     |
| `WIRE`         | `wire`         | `%s_wire`         | `wire/wire`, `wire/wire_secondary`         | `wire/wire_overlay`     |
| `PRISM`        | `prism`        | `%s_prism`        | `prism/prism`, `prism/prism_secondary`     | `prism/prism_overlay`   |
| `RAW_ORE`      | `raw_ore`      | `raw_%s`          | `raw_ore`                                  | 无                      |
| `DIRTY_DUST`   | `dirty`        | `dirty_%s_dust`   | `dirty/0`, `dirty/1`                       | 无                      |
| `CLUMP`        | `clump`        | `%s_clump`        | `clump`                                    | 无                      |
| `SHARD`        | `shard`        | `%s_shard`        | `shard`                                    | 无                      |
| `CRYSTAL`      | `crystal`      | `%s_crystal`      | `crystal`                                  | 无                      |
| `BLOCK`        | `block`        | `%s_block`        | 见第 3 节                                  | 无                      |
| `RAW_BLOCK`    | `raw_block`    | `raw_%s_block`    | 见第 3 节                                  | 无                      |
| `MOLTEN`       | `molten`       | `molten_%s`       | 见第 3 节                                  | 无                      |
| `SLURRY`       | `slurry`       | `%s_slurry`       | 见第 3 节                                  | 无                      |
| `DIRTY_SLURRY` | `dirty_slurry` | `dirty_%s_slurry` | 见第 3 节                                  | 无                      |

`DIRTY_DUST` 使用 `noSecondaryTint()`, 第二层不使用副色.

## 3. 标签模板

标签模板中的 `%s` 由材料路径替换. 不含 `%s` 的写入通用标签, 每个材料共用一条; 含 `%s` 的写入专属标签, 每个材料一条.

| 常量           | 通用标签                 | 专属标签                                  |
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

材料标记为金属时, 额外写入一条 `<材料命名空间>:metals` 标签, 内容是该材料全部产物的注册表 ID.

## 4. 贴图文件位置

物品:

```
assets/<贴图命名空间>/textures/item/material/color/<层名>.png
```

方块贴图取 `block/material/color/storage_blocks`, 类型未声明贴图时使用该路径. 流体贴图默认取 `fluid/molten/still` 与 `fluid/molten/flow`. 矿浆贴图由类型声明 `mekanism:slurry/clean` 或 `mekanism:slurry/dirty`.

## 5. 定义新类型

```java
public final IMaterialType FOIL = MaterialTypes.item("foil")
		.namePattern("%s_foil")
		.layers("foil/foil", "foil/foil_secondary")
		.overlay("foil/foil_overlay")
		.commonTags("forge:foils")
		.specificTags("forge:foils/%s")
		.build();
```

`MaterialTypes.item(String)` / `block(String)` / `fluid(String)` / `slurry(String)` 分别新建对应种类的类型, `of(IMaterialKind, String)` 用于任意种类.

### 5.1 MaterialTypeBuilder

| 方法                                                                                    | 说明                           |
| --------------------------------------------------------------------------------------- | ------------------------------ |
| `namePattern(String)`                                                                   | 产物 ID 模板, `%s` 为材料路径  |
| `layers(String...)`                                                                     | 物品基础贴图层, 按顺序成层     |
| `overlay(String)`                                                                       | 高光层贴图                     |
| `texture(String)`                                                                       | 方块贴图                       |
| `slurryTexture(String)`                                                                 | 矿浆贴图                       |
| `noSecondaryTint()`                                                                     | 第二层不使用副色               |
| `commonTags(String...)`                                                                 | 通用标签模板                   |
| `specificTags(String...)`                                                               | 专属标签模板                   |
| `tags(String...)`                                                                       | 按是否含 `%s` 自动分发到上两者 |
| `layers()` / `commonTags()` / `specificTags()` / `slurryTexture()` / `tintsSecondary()` | 读取当前值                     |
| `build()`                                                                               | 生成 `IMaterialType`           |

## 6. 定义新种类

```java
public final IMaterialKind GAS = MaterialKinds.of("gas")
		.tagDirectories("tags/gases")
		.tagRegistry("mymod:gas")
		.build();
```

### 6.1 MaterialKindBuilder

| 方法                        | 说明                 |
| --------------------------- | -------------------- |
| `tagDirectories(String...)` | 标签 JSON 生成的目录 |
| `tagRegistry(String)`       | 标签键指向的注册表   |
| `build()`                   | 生成 `IMaterialKind` |

新种类需要在 `MaterialRegistrar.registerType` 中补充分派分支, 或由类型的 `register` 自行处理, 否则注册时抛出异常.