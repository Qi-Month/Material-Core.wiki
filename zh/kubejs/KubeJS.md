# KubeJS 集成

## 1. 注册入口

`MaterialEvents` 是 startup 事件组, 脚本放在 `kubejs/startup_scripts` 下.

```js
MaterialEvents.register((event) => {
	event.setNamespace("material_core")

	event.register("chromium")
		.color(0xEBE3E4, 0xB2ACAD)
		.isMetal()
		.ingot()
		.dust()
})
```

事件在 `NewRegistryEvent` 阶段发布, 早于所有注册表事件. 材料必须在该阶段声明. 事件执行完毕后材料进入注册队列, 不再接受追加.

## 2. 命名空间

`setNamespace(String)` 设置默认命名空间, 之后 `register("chromium")` 只需材料名. 也可以直接写完整 ID:

```js
event.register("material_core:chromium")
```

未设置命名空间且名称不含冒号时抛出异常.

## 3. 创造模式标签页

`setCreativeTab(String)` 设置整组材料的默认标签页, 参数为标签页 ID. 材料自身设置过的标签页优先于事件层级的值.

该方法有三个重载, 按参数类型分派: 字符串 ID, `ResourceKey<CreativeModeTab>`, 返回物品组的 supplier.

## 4. 产物

每个产物对应一个类型, 方法名与类型 ID 相同:

```js
event.register("bronze")
	.color(0xFFC370, 0x806752)
	.isMetal()
	.ingot()
	.plate()
	.nugget()
	.dust()
	.rod()
	.block()
	.molten()
```

完整列表见 [API 参考](KubeJS-API), 命名模式与贴图层见 [种类与类型参考](../materials/Types).

带 overlay 的类型可传布尔参数关闭高光层:

```js
.gear(false)
```

## 5. 贴图

模组不提供图片. 产物按固定路径从贴图命名空间读取, 缺失时使用原版缺失贴图, 注册不受影响.

物品贴图路径:

```
assets/<贴图命名空间>/textures/item/material/color/<层名>.png
```

层名由类型决定, 例如 `ingot` 取 `ingot/ingot` 与 `ingot/ingot_secondary`, 启用 overlay 时再取 `ingot/ingot_overlay`.

贴图命名空间默认为 `material_core`, 模组自带一组灰度贴图, 由客户端 tint 着色. 改用其它命名空间:

```js
event.register("chromium")
	.textures("mymod")
```

按类型覆盖:

```js
event.register("chromium")
	.ingotWithTexture("mymod:item/custom_ingot")
```

`WithTexture` 覆盖单张贴图, 形态退化为单层, 不叠加副色层与高光层; 需要多层时使用 `textures(type, 路径...)`. `WithModel` 直接指定模型, 跳过模型生成.

方块贴图取 `block/material/color/storage_blocks`, 流体贴图默认取 `fluid/molten/still` 与 `fluid/molten/flow`, 可用 `fluidTextures(still, flowing)` 覆盖.

## 6. 颜色

`color(int)` 设置主色, 副色跟随主色; `color(int, int)` 分别设置主色与副色.

主色用于基础色层与方块, 副色用于 `*_secondary` 层与高光层. 带 alpha 的值保留 alpha, 不带时按不透明处理. 客户端 tint 由模组注册.

## 7. 挖掘等级

默认 `MiningLevels.STONE`. 创建时指定:

```js
event.register("chromium", MiningLevels.IRON)
```

或在材料上设置:

```js
event.register("chromium").level(MiningLevels.IRON)
```

`MiningLevels.NONE` 表示不限制工具等级, 方块只写 `minecraft:mineable/pickaxe`.

## 8. 方块属性

```js
event.register("chromium").destroy(6.0, 8.0)
```

`destroy(hardness, resistance)` 作用于方块. 声音默认 `SoundType.METAL`, 可用 `setSound(...)` 覆盖.

## 9. 常见问题

**产物没有出现在创造模式.** 先确认启动日志有 `Registered N materials`. 没有记录说明事件未触发, 检查脚本位置; 有记录但数量不符, 检查材料 ID 是否重复, 同 ID 时后定义者被丢弃并记录 error.

**物品显示缺失贴图.** 贴图路径与层名不匹配, 对照 [种类与类型参考](../materials/Types) 的贴图层表.

**产物方法报找不到函数.** 产物方法定义在 `MaterialDefinition` 上, 由 `register` 或 `create` 返回; `setNamespace` 与 `setCreativeTab` 返回事件对象.

**矿浆没有注册.** 需要 Mekanism, 未安装时该类型跳过并记录日志.

**标签没有生效.** 标签写入自动生成的资源包, 需要重启游戏, 重载数据包不重新生成.