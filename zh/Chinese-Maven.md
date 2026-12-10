# Maven 依赖

本库发布在 `https://maven.lirxowo.com/releases`, 坐标为 `top.matcha:material-core`.

## 1. 添加仓库

```groovy
repositories {
	maven {
		url = "https://maven.lirxowo.com/releases"
	}
}
```

## 2. 声明依赖

```groovy
dependencies {
	modImplementation fg.deobf("top.matcha:material-core:1.0.0-1.20.1-forge")
}
```

`fg.deobf` 不能省略. 仓库里是重混淆 jar, 方法名与开发环境不一致, 不转换会在编译期报找不到方法.

## 3. 确定版本

访问 `https://maven.lirxowo.com/releases/top/matcha/material-core/maven-metadata.xml`, 读取 `release` 字段.

版本号格式为 `<模组版本>-<minecraft 版本>-<loader>`, 例如 `1.0.0-1.20.1-forge`. 不同游戏版本共用同一条路径, 靠版本号区分, 所以依赖必须带完整版本号.

## 4. 传递依赖

pom 中 KubeJS, Mekanism, JEI, Architectury 均为运行时作用域, 不参与编译期传递, 所以编译只需要本库的 jar.

开发环境启动 (runClient / runServer) 时会解析这些运行时依赖, 需要它们所在的仓库. 缺少仓库时关闭传递:

```groovy
modImplementation(fg.deobf("top.matcha:material-core:1.0.0-1.20.1-forge")) {
	transitive = false
}
```

引用 `compat.kubejs` 下的脚本侧 API 时, 需要自行声明 KubeJS 依赖.

## 5. 仅作为模组运行

不声明依赖, 把 jar 放进 `mods` 目录即可. 运行期 KubeJS 与 Mekanism 都可以缺失, 缺失时对应功能降级.