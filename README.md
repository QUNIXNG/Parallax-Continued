# Parallax Continued 简体中文界面

给 Kerbal Space Program 的 Parallax Continued 换上一套简体中文界面：设置窗口、参数提示、散布物与地形编辑器、贴图导出器全部翻译，**渲染逻辑一行未改**。

```text
上游：  Gameslinx/Parallax-Continued
本仓库：QUNIXNG/Parallax-Continued（仅界面汉化）
生效：  游戏语言设为「简体中文」时自动启用
```

Parallax Continued 是 KSP 的地形与地表散布物重制：行星表面换成高精度曲面细分，地表长草、石头、树，配合云层与光照做出近地大气效果。它是 KSP 里最吃显存和 CPU 的视觉模组之一，设置项也因此非常多——这正是需要汉化的原因。

## 本仓库做了什么

只加了一份语言文件，以及让界面去读它的那几行代码：

| 内容 | 路径 |
|---|---|
| 中文词条 | `Mod Source/GameData/ParallaxContinued/Localization/zh-cn.cfg`（6,519 B） |
| 英文词条（对照） | `Mod Source/GameData/ParallaxContinued/Localization/en-us.cfg`（7,462 B） |
| 界面接入 | `Mod Source/Parallax/GUI/` 下 6 个文件 |

汉化范围：

- **主设置窗口**：地形着色器、散布系统、光照、缩放空间、可视化五个分组的名称与全部参数名
- 每个参数的 **tooltip** 说明
- **散布物编辑器**（Scatter）、**地形编辑器**（Terrain）、**贴图导出器**（Exporter）的按钮与标签

**有意保留英文的部分**（翻译了会直接坏掉）：

- 着色器关键字与属性名，如 `AMBIENT_OCCLUSION`、`ADVANCED_BLENDING`、`_MaxTessellation`、`_Color`——它们是 `EnableKeyword`、`SetFloat`、`SetColor` 的入参，改了就对不上
- 配置节点名与文件名：`Scatter-Backup`、`-EXPORTED`、`-Exported.cfg`、`ParallaxGUIScroll`
- 贴图与预制体路径：`ParallaxContinued/Textures/*`

## 安装

Parallax Continued 不能单独装，依赖两样东西：

1. **Kopernicus**（行星系统框架）
2. **KSP Burst**（Burst 编译器的 KSP 运行库）

然后把发布包里的内容放进 `GameData/`：

```
ParallaxContinued.zip       → 解压到 GameData/
StockTerrainTextures/       → 原版行星贴图
StockPlanetTextures/        → 原版行星贴图（高配）
StockScatterTextures/       → 散布物贴图
LifelessEvePatch/           → 可选，把 Eve 改成无生命星球
```

首次运行前建议先在设置里把「缩放空间（Scaled Space）」的贴图分辨率降一档——6.2 GB 的仓库大半是这些贴图，装之前确认显存够用。

## 从源码构建

与上游完全相同：

- .NET SDK + `KSPBuildTools`（`1.1.1`）+ `Krafs.Publicizer`（`2.2.1`）
- 工程文件：`Mod Source/Parallax/Parallax.csproj`
- Publicizer 配置里点名了 `PQ.PrecisePosition`、`PQS.cache`、`PQS.Mod_OnVertexBuildHeight` 等一批原版私有成员，缺一个就编译失败

汉化部分只多了一句 `using KSP.Localization;` 和若干处 `Localizer.Format("#PARALLAX_n")`，只依赖 KSP 自带的 `Assembly-CSharp.dll`，不引入新依赖。

## 跟进上游

改动集中在 `Mod Source/Parallax/GUI/` 下的 6 个文件，其余路径与上游一致，所以：

```bash
git remote add upstream https://github.com/Gameslinx/Parallax-Continued.git
git fetch upstream
git merge upstream/master     # 冲突通常只出现在这 6 个 GUI 文件
```

上游更新后合并一次即可，不必重新翻译——词条键名（`#PARALLAX_*`）在上游是稳定的。

## 已知限制

- 只翻了界面，日志、报错、`ParallaxConfig.cfg` 的注释仍是英文。
- 上游新增参数时，中文文件里对应词条会缺失，界面回退显示英文键名（不会崩）。
- 上游若重命名 `#PARALLAX_*` 键名，需要跟着改中文文件里的同名条目。

## 版本

`zh-2026.11.29`：README 重写与发布（界面汉化随本仓库首个提交提供）。仓库内没有 `.version` 文件（上游用 `KSPBT_GenerateVersionFile=false`，版本号直接写在 `ConfigLoader.cs` 里），因此本 fork 的发布以日期标记，不与上游版本号混淆。

## 许可

代码与素材版权归 Parallax Continued 作者 [Gameslinx](https://github.com/Gameslinx) 及其贡献者；本仓库只新增语言文件与界面接入代码，未附独立 LICENSE，沿用上游约定。

上游：https://github.com/Gameslinx/Parallax-Continued
