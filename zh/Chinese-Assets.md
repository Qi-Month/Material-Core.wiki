# 资源与着色

## 1. 生成时机

类型注册完成后, `MaterialManager` 调用 `MaterialAssets.bake()` 生成资源, 内容留在内存中, 由 `MaterialPack` 打包为内置资源包, 在 `AddPackFindersEvent` 注入. 不经过 datagen, 不写入磁盘.

需要重启游戏才会重新生成. 重载数据包与重载资源包都不触发重新生成.

## 2. 生成的资源

| 资源         | 路径                                                    |
| ------------ | ------------------------------------------------------- |
| 物品模型     | `assets/<材料命名空间>/models/item/<产物 ID>.json`      |
| 方块状态     | `assets/<材料命名空间>/blockstates/<产物 ID>.json`      |
| 方块模型     | `assets/<材料命名空间>/models/block/<产物 ID>.json`     |
| 方块物品模型 | `assets/<材料命名空间>/models/item/<方块 ID>.json`      |
| 掉落表       | `data/<材料命名空间>/loot_tables/blocks/<方块 ID>.json` |
| 标签         | `data/<标签命名空间>/<种类声明的目录>/<标签路径>.json`  |
| 语言         | `assets/<材料命名空间>/lang/en_us.json`                 |

## 3. 物品模型

默认父模型为 `minecraft:item/generated`, 按类型的 `layers()` 依次写入 `layer0`, `layer1`, ... , `texture` 指向贴图命名空间下的 `item/material/color/<层名>`.

类型声明了 overlay 且材料未关闭该层时, 追加一层 overlay 贴图.

材料用 `textures(type, 路径...)` 覆盖贴图时, 层数按覆盖的张数, 不再追加副色层与高光层. 用 `model(type, 路径)` 覆盖模型时, 只写 `parent`.

## 4. 方块

blockstate 为单一 variant, 指向生成的方块模型.

方块模型父模型为 `minecraft:block/block`, 使用单个 cube 元素, 六个面共用 `#all`, `tintindex` 为 0. `#all` 指向类型声明的贴图, 未声明时使用 `block/material/color/storage_blocks`.

方块物品模型父模型指向对应方块模型.

材料用 `model(type, 路径)` 覆盖模型时, 不生成方块模型, 只写 blockstate 与方块物品模型.

## 5. 掉落表

单个 pool, `rolls` 为 1, 条件为 `minecraft:survives_explosion`, 掉落方块自身.

## 6. 标签

每个类型按其种类的 `tagDirectories()` 逐条写入. 每条标签模板的 `%s` 由材料路径替换, `replace` 为 false, `values` 为该材料在该注册表下的 ID.

材料标记为金属时, 额外写入 `<材料命名空间>:metals`, 内容为材料全部产物的注册表 ID.

## 7. 语言

只生成 `en_us`. 键为 `item.<命名空间>.<路径>` 与 `block.<命名空间>.<路径>`, 值由路径按下划线分词后首字母大写得到.

其它语言需自行提供, 覆盖该资源包的同名文件.

## 8. 资源包

注入的包 ID 为 `material_core_materials_assets` 与 `material_core_materials_data`, 来源标记为内置, 位置在资源包列表底部, 因此可被玩家安装的资源包覆盖.

名称使用语言键 `resourcePack.material_core.material`.

## 9. 着色

`MaterialClientColors` 在模组总线上注册 tint handler.

| 目标   | tint index 0                                | tint index 1                                           |
| ------ | ------------------------------------------- | ------------------------------------------------------ |
| 物品   | 主色                                        | 类型的 `tintsSecondary` 为真时使用副色, 否则不使用颜色 |
| 方块   | 主色                                        | 无                                                     |
| 流体桶 | 由 `DynamicFluidContainerModel.Colors` 处理 | 同左                                                   |

贴图本身为灰度. 未覆盖贴图的材料使用模组自带的灰度贴图, 颜色全部由 tint 提供.

## 10. 贴图

贴图不包含在生成的资源包内, 需由材料指定的命名空间提供. 路径规则见 [种类与类型参考](Chinese-Types) 的第 4 节.

材料未调用 `textures(String)` 时, 贴图命名空间为本模组 `material_core`.