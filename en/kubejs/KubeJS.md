# KubeJS integration

## 1. Registration entry

`MaterialEvents` is a startup event group, so the script goes under `kubejs/startup_scripts`.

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

The event is posted during `NewRegistryEvent`, before every registry event. Materials must be declared at that stage. Once the event finishes, materials enter the registration queue and additions are no longer accepted.

## 2. Namespace

`setNamespace(String)` sets the default namespace, after which `register("chromium")` only needs the material name. A full ID works as well:

```js
event.register("material_core:chromium")
```

A name without a namespace and without a colon throws.

## 3. Creative tab

`setCreativeTab(String)` sets the default tab for the whole group, taking a tab ID. A tab set on the material itself takes precedence over the event-level value.

The method has three overloads, dispatched by argument type: string ID, `ResourceKey<CreativeModeTab>`, and a supplier returning the item group.

## 4. Products

Each product corresponds to one type, and the method name equals the type ID:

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

The full list is in the [API reference](KubeJS-API); naming patterns and texture layers are in the [kinds and types reference](../materials/Types).

A type with an overlay accepts a boolean to turn the highlight layer off:

```js
.gear(false)
```

## 5. Textures

The mod ships no images. Products read textures from the texture namespace at fixed paths; a missing file falls back to the missing texture and registration is unaffected.

Item texture path:

```
assets/<texture namespace>/textures/item/material/color/<layer name>.png
```

Layer names come from the type. `ingot`, for example, reads `ingot/ingot` and `ingot/ingot_secondary`, plus `ingot/ingot_overlay` when the overlay is enabled.

The texture namespace defaults to `material_core`, where the mod carries a set of greyscale textures tinted by the client. To use another namespace:

```js
event.register("chromium")
	.textures("mymod")
```

Override per type:

```js
event.register("chromium")
	.ingotWithTexture("mymod:item/custom_ingot")
```

`WithTexture` overrides a single texture and collapses the shape to one layer, dropping the secondary color layer and the highlight layer; use `textures(type, path...)` when several layers are needed. `WithModel` sets the model directly and skips model generation.

Block textures are read from `block/material/color/storage_blocks`, and fluid textures default to `fluid/molten/still` and `fluid/molten/flow`, overridable with `fluidTextures(still, flowing)`.

## 6. Colors

`color(int)` sets the primary color and the secondary color follows it; `color(int, int)` sets both.

The primary color is used for the base layer and for blocks, the secondary color for `*_secondary` layers and the highlight layer. A value with alpha keeps it, otherwise it is treated as opaque. Client tinting is registered by the mod.

## 7. Mining level

The default is `MiningLevels.STONE`. Set it on creation:

```js
event.register("chromium", MiningLevels.IRON)
```

Or on the material:

```js
event.register("chromium").level(MiningLevels.IRON)
```

`MiningLevels.NONE` means no tool level restriction, and the block only gets `minecraft:mineable/pickaxe`.

## 8. Block properties

```js
event.register("chromium").destroy(6.0, 8.0)
```

`destroy(hardness, resistance)` applies to the block. The sound defaults to `SoundType.METAL`, overridable with `setSound(...)`.

## 9. Common issues

**Products do not show up in the creative tab.** Check the log for `Registered N materials` first. No line means the event never fired, so check the script location; a line with an unexpected count means duplicate material IDs, where the later definition is dropped and an error is logged.

**Items show the missing texture.** The texture path and the layer names do not match; compare against the layer table in the [kinds and types reference](../materials/Types).

**A product method reports a missing function.** Product methods are defined on `MaterialDefinition` and returned by `register` or `create`; `setNamespace` and `setCreativeTab` return the event object.

**Slurries are not registered.** Mekanism is required; without it the type is skipped and a log entry is written.

**Tags do not take effect.** Tags are written into the generated resource pack, so the game must restart; reloading data packs does not regenerate them.