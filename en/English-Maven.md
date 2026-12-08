# Maven dependency

This library is published at `https://maven.lirxowo.com/releases` under the coordinates `top.matcha:material-core`.

## 1. Adding the repository

```groovy
repositories {
	maven {
		url = "https://maven.lirxowo.com/releases"
	}
}
```

## 2. Declaring the dependency

```groovy
dependencies {
	modImplementation fg.deobf("top.matcha:material-core:1.20.1-1.0.0")
}
```

`fg.deobf` is required. The repository holds a reobfuscated jar whose method names do not match the development environment, and using it unconverted fails at compile time with missing methods.

## 3. Determining the version

Read the `release` field of `https://maven.lirxowo.com/releases/top/matcha/material-core/maven-metadata.xml`.

Versions take the form `<minecraft version>-<mod version>`, for example `1.20.1-1.0.0`. Game versions share one path and are told apart by the version prefix, so the dependency always needs the full version.

## 4. Transitive dependencies

In the pom, KubeJS, Mekanism, JEI and Architectury all have runtime scope and are not passed at compile time, so compilation only needs this library's jar.

Starting a development environment (runClient / runServer) resolves those runtime dependencies and needs the repositories hosting them. Disable transitivity when such a repository is missing:

```groovy
modImplementation(fg.deobf("top.matcha:material-core:1.20.1-1.0.0")) {
	transitive = false
}
```

Using the script-side API under `compat.kubejs` needs a KubeJS dependency of your own.

## 5. Running as a mod only

Without declaring the dependency, drop the jar into the `mods` directory. KubeJS and Mekanism may both be absent at runtime, and the matching features degrade.