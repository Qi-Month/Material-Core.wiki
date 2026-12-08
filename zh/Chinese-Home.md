# Material Core

[English](../en/English-Home)

材料定义库. 声明一种材料, 由种类与类型推导出它的物品, 方块, 流体, 模型, 掉落表, 标签与语言条目.

材料本身只描述属性. 产物进哪个注册表, 使用什么命名模式, 取哪几层贴图, 写入哪些标签目录, 全部由种类与类型决定.

## 文档

- [Maven 依赖](Chinese-Maven) -- 在构建脚本中引入本库
- [KubeJS 集成](Chinese-KubeJS) -- 脚本侧的注册流程, 贴图路径与常见问题
- [KubeJS API 参考](Chinese-KubeJS-API) -- 事件对象, 材料方法, 挖掘等级与类型对应关系
- [Java 集成](Chinese-Java) -- Java 侧的声明与查询, 自定义种类与类型
- [种类与类型参考](Chinese-Types) -- 内置种类, 内置类型的命名模式, 贴图层与标签
- [资源与着色](Chinese-Assets) -- 模型, blockstate, 掉落表, 标签, 语言与客户端着色

## 入门

在 `kubejs/startup_scripts` 下:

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

产物注册为 `material_core:chromium_ingot`. 贴图缺失时物品显示缺失贴图, 路径规则见 [KubeJS 集成](Chinese-KubeJS).

## 依赖

KubeJS 与 Mekanism 均为可选依赖. 未安装 KubeJS 时材料只能由 Java 声明; 未安装 Mekanism 时矿浆类型跳过并记录日志, 材料的其余类型正常注册.

## 主类命名

主类为 `MaterialDefinition` 而非 `Material`, 是为了避免 KubeJS 生成类型声明时短名 `Material` 被解析为 Minecraft 原版的渲染材质类. KubeJS 绑定名仍为 `Material`, 事件组为 `MaterialEvents`.