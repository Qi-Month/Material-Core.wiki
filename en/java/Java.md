# Java integration

## 1. Declaring a material

Materials must be declared in `RegisterMaterialEvent`. The event implements `IModBusEvent` and is fired during `NewRegistryEvent` through `ModLoader.postEventWrapContainerInModOrder`, so the listener must sit on the mod bus:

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

Do not use `MinecraftForge.EVENT_BUS`. That bus has not started at this point and posted events are dropped.

`setCreativeTab` matches the KubeJS side and accepts `ResourceLocation`, `ResourceKey<CreativeModeTab>` or `Supplier<CreativeModeTab>`.

## 2. Fixed order after the event

1. Fill in the default creative tab
2. Deduplicate by ID
3. Register type by type
4. Generate runtime assets

Registration entries enter a pending queue and are flushed per registry during `RegisterEvent`, so a material namespace is not limited to this mod.

## 3. Lookup

```java
MaterialDefinition chromium = MaterialManager.require(ResourceLocation.fromNamespaceAndPath("mymod", "chromium"));
Item ingot = chromium.getIngot();
```

`MaterialManager` provides `materials()`, `get(ResourceLocation)`, `require(ResourceLocation)` and `materials(String namespace)`. `require` throws when the material does not exist. Lookup is only valid after registration completes.

## 4. Building a material manually

The `MaterialDefinition` constructor takes only the ID:

```java
MaterialDefinition material = new MaterialDefinition(ResourceLocation.fromNamespaceAndPath("mymod", "chromium"))
		.color(0xEBE3E4)
		.level(MiningLevels.IRON)
		.ingot();
```

An object built this way bypasses the event and must be registered by hand or handed to the event.

## 5. Custom type

Implement `IMaterialType`. Only two methods are required:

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

Everything else has a default: `namePattern` returns `"%s_" + id()`, `createItem` creates a plain item, and `register` delegates to `MaterialRegistrar.registerType`.

Override `createItem`, `createBlock` or `createFluidType` to change the product shape, and `register` to change registration behavior.

## 6. Defining a type with the builder

```java
public final IMaterialType FOIL = MaterialTypes.item("foil")
		.namePattern("%s_foil")
		.layers("foil/foil")
		.overlay("foil/foil_overlay")
		.commonTags("forge:foils")
		.specificTags("forge:foils/%s")
		.build();
```

Fields and methods are in the [kinds and types reference](../materials/Types). `build()` returns an `IMaterialType` instance that can be passed to `material.type(...)` or used as a candidate for `MaterialTypes.byId`.

## 7. Custom kind

```java
public final IMaterialKind GAS = MaterialKinds.of("gas")
		.tagDirectories("tags/gases")
		.tagRegistry("mymod:gas")
		.build();
```

A kind's `tagDirectories` decides which directories the tag JSON is written to, and `tagRegistry` decides which registry the tag keys point into.

## 8. Registration dispatch

`MaterialRegistrar.registerType` dispatches by kind: `ITEM` goes to `registerItem`, `BLOCK` to `registerBlock`, `FLUID` to `registerFluid` and `SLURRY` to `registerSlurry`. Any other kind throws:

```
Material type %s uses custom kind %s, override IMaterialType#register(MaterialDefinition)
```

Add a branch in `MaterialRegistrar` for a new kind, or handle it in the type's `register`.

## 9. Client tinting

`MaterialClientColors` registers item and block tint handlers on the mod bus. The item base layer uses the primary color, the second layer uses the secondary color depending on the type's `tintsSecondary`, and blocks use the primary color. Fluid buckets use Forge's `DynamicFluidContainerModel.Colors`.

## 10. Fluids

`MoltenType` extends `BasicFluidType`, setting light level, temperature and viscosity on construction and tinting with the material's primary color. Textures default to `fluid/molten/still` and `fluid/molten/flow`, overridable per material with `fluidTextures(...)`.

For a custom fluid type, extend `BasicFluidType`, implement `getStillTexture` and `getFlowingTexture`, and override `getTintColor` when a static tint is needed.