# Java 集成

## 1. 声明材料

材料必须在 `RegisterMaterialEvent` 中声明. 该事件实现 `IModBusEvent`, 在 `NewRegistryEvent` 阶段通过 `ModLoader.postEventWrapContainerInModOrder` 触发, 因此监听器必须挂在模组总线上:

```java
@Mod.EventBusSubscriber(modid = "mymod", bus = Mod.EventBusSubscriber.Bus.MOD)
public class MaterialRegistry {
	@SubscribeEvent
	public static void onRegisterMaterial(RegisterMaterialEvent event) {
		event.setNamespace("mymod");

		event.register("chromium", MiningLevels.IRON)
				.color(0xEBE3E4, 0xB2ACAD)
				.isMetal()
				.ingot()
				.dust();
	}
}
```

不要使用 `MinecraftForge.EVENT_BUS`. 该总线此时尚未启动, 提交的事件会被直接丢弃.

`setCreativeTab` 与 KubeJS 侧一致, 接受 `ResourceLocation`, `ResourceKey<CreativeModeTab>` 或 `Supplier<CreativeModeTab>`.

## 2. 事件执行后的固定顺序

1. 补充默认创造模式标签页
2. 按同 ID 去重
3. 逐个类型注册
4. 生成运行时资源

注册项进入待办队列, 在各注册表的 `RegisterEvent` 阶段分批 flush, 因此材料的命名空间不限于本模组.

## 3. 查询

```java
MaterialDefinition chromium = MaterialManager.require(ResourceLocation.fromNamespaceAndPath("mymod", "chromium"));
Item ingot = chromium.getIngot();
```

`MaterialManager` 提供 `materials()`, `get(ResourceLocation)`, `require(ResourceLocation)`, `materials(String namespace)`. `require` 在材料不存在时抛出异常. 查询只在注册完成后有效.

## 4. 自行构造材料

`MaterialDefinition` 的构造器只接受 ID:

```java
MaterialDefinition material = new MaterialDefinition(ResourceLocation.fromNamespaceAndPath("mymod", "chromium"))
		.color(0xEBE3E4)
		.level(MiningLevels.IRON)
		.ingot();
```

自行构造的对象不经过事件, 需要自行注册或交给事件处理.

## 5. 自定义类型

实现 `IMaterialType`. 只有两个方法必须实现:

```java
public class FoilType implements IMaterialType {
	@Override
	public String id() {
		return "foil";
	}

	@Override
	public IMaterialKind kind() {
		return MaterialKinds.ITEM;
	}
}
```

其余方法均有默认实现: `namePattern` 返回 `"%s_" + id()`, `createItem` 创建普通物品, `register` 转发到 `MaterialRegistrar.registerType`.

需要改变产物形态时覆写 `createItem`, `createBlock` 或 `createFluidType`; 需要改变注册行为时覆写 `register`.

## 6. 用 builder 定义类型

```java
public final IMaterialType FOIL = MaterialTypes.item("foil")
		.namePattern("%s_foil")
		.layers("foil/foil")
		.overlay("foil/foil_overlay")
		.commonTags("forge:foils")
		.specificTags("forge:foils/%s")
		.build();
```

字段与方法见 [种类与类型参考](../materials/Types). `build()` 返回 `IMaterialType` 实例, 之后可直接用于 `material.type(...)` 或作为 `MaterialTypes.byId` 的候选.

## 7. 自定义种类

```java
public final IMaterialKind GAS = MaterialKinds.of("gas")
		.tagDirectories("tags/gases")
		.tagRegistry("mymod:gas")
		.build();
```

种类的 `tagDirectories` 决定标签 JSON 生成到哪些目录, `tagRegistry` 决定标签键指向的注册表.

## 8. 注册分派

`MaterialRegistrar.registerType` 按种类分派: `ITEM` 走 `registerItem`, `BLOCK` 走 `registerBlock`, `FLUID` 走 `registerFluid`, `SLURRY` 走 `registerSlurry`. 其余种类抛出:

```
Material type %s uses custom kind %s, override IMaterialType#register(MaterialDefinition)
```

新增种类时在 `MaterialRegistrar` 补对应分支, 或在类型的 `register` 中自行处理.

## 9. 客户端着色

`MaterialClientColors` 在模组总线上注册物品与方块的 tint handler, 物品基础层使用主色, 第二层按类型的 `tintsSecondary` 决定使用副色, 方块统一使用主色. 流体桶使用 Forge 的 `DynamicFluidContainerModel.Colors`.

## 10. 流体

`MoltenType` 继承自 `BasicFluidType`, 构造时设定光照, 温度与粘度, tint 取材料主色. 贴图默认为 `fluid/molten/still` 与 `fluid/molten/flow`, 材料可通过 `fluidTextures(...)` 覆盖.

自定义流体类型时继承 `BasicFluidType`, 实现 `getStillTexture` 与 `getFlowingTexture`, 需要静态着色时覆写 `getTintColor`.