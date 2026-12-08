# Material Core

[中文](../zh/Chinese-Home)

A material definition library. Declare a material, and its items, blocks, fluids, models, loot tables, tags and language entries are derived from its kinds and types.

A material only describes properties. Which registry a product goes into, which naming pattern it uses, which texture layers it takes and which tag directories it is written to are decided by kinds and types.

## Documentation

- [Maven dependency](English-Maven) -- Import this library in a build script
- [KubeJS integration](English-KubeJS) -- Script-side registration, texture paths and common issues
- [KubeJS API reference](English-KubeJS-API) -- Event object, material methods, mining levels and type mapping
- [Java integration](English-Java) -- Declaration and lookup on the Java side, custom kinds and types
- [Kinds and types reference](English-Types) -- Built-in kinds, naming patterns, texture layers and tags
- [Assets and tinting](English-Assets) -- Models, blockstates, loot tables, tags, language and client tinting

## Getting started

Under `kubejs/startup_scripts`:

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

The product is registered as `material_core:chromium_ingot`. A missing texture falls back to the missing texture model; the path rules are in [KubeJS integration](English-KubeJS).

## Dependencies

KubeJS and Mekanism are optional. Without KubeJS, materials can only be declared from Java. Without Mekanism, slurry types are skipped with a log entry while the other types of the material still register.

## Main class name

The main class is `MaterialDefinition` rather than `Material` so that the short name `Material` is not resolved to the Minecraft render material class when KubeJS generates type declarations. The KubeJS binding is still `Material`, and the event group is `MaterialEvents`.