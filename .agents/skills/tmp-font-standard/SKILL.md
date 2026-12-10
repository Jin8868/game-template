---
name: tmp-font-standard
description: >-
  Template standard and workflow for TextMeshPro (TMP) fonts, unified single-material vertex outlines
  (TMP_SDF_VertexOutline + TMPVertexOutlineUGUI), world-space TMP text, and static common-character
  SDF ASTC 5x5 atlas authoring in game-template projects. Use this skill whenever adding or styling
  UI text, world-space floating text, outlines/shadows, rebuilding or updating TMP font assets, or
  adjusting TMP materials and texture compression settings.
---

# AlloyFramework 模板 TMP 字体、统一材质与静态 SDF 图集规范

本技能定义基于 `game-template` 的所有项目在文本组件选型、全项目单材质合批、世界空间文本描边以及静态 SDF 图集压缩上的统一规范。

---

## 一、核心红线（全项目必须遵守）

1. **全项目只使用 TextMeshPro**
   - 所有 UI 文本统一使用 `TMPro.TextMeshProUGUI`（在 `UIView` 节点绑定前缀规范中对应 `tmp_`）。
   - 所有世界空间文本（如伤害飘字、世界浮标）统一使用 `TMPro.TextMeshPro`。
   - **禁止**在新建 UI 预制体或场景表现中使用 Unity 遗留组件 `UnityEngine.UI.Text`（Legacy Text）。

2. **每个字体资产全项目统一使用 1 个共享材质**
   - 配合 `com.jin.optimize-tmp` 的 `TextMeshPro/Distance Field Vertex Outline`（`TMP_SDF_VertexOutline.shader`），全项目同字体的所有无描边、不同配色/粗细描边、阴影与弯曲文本必须共用**同一个共享材质球**（例如放在 `UnityProj/Assets/Res/Materials/TMP/` 下的项目主字体材质）。
   - **禁止**为不同描边颜色、描边宽度或阴影效果复制新的 `.mat` 材质预设。
   - **禁止在运行时访问 `text.fontMaterial`**：读取或修改 `fontMaterial` 会隐式克隆材质实例、打断合批；动态改样式请修改 `TMPVertexOutlineUGUI` 公开属性或继续使用 `fontSharedMaterial`。

---

## 二、UI 文本样式规范（`TMPVertexOutlineUGUI`）

1. **无描边普通文本**
   - 组件：`TextMeshProUGUI`
   - `Font Asset`：项目主静态 TMP 字体资产
   - `Material Preset`：项目唯一共享 TMP 材质（材质默认 `_OutlineWidth = 0`）
   - 不挂载 `TMPVertexOutlineUGUI`，直接与描边文本同材质合批。

2. **带描边 / 阴影 / 弯曲的 UI 文本**
   - 保持 `Font Asset` 与 `Material Preset` 指向唯一共享材质不变。
   - 在同节点挂载 `OptimizeUnityTMP.TMPVertexOutlineUGUI`，通过组件属性配置 `EffectMode`（`Outline` / `Shadow`）、`OutlineColor`、`OutlineWidth`、`OutlineDirection`（`Outer` / `Inner`）、阴影参数或弯曲曲线。
   - `TMPVertexOutlineUGUI` 在启用时会自动为所在 Canvas 与 Root Canvas 开启 `AdditionalCanvasShaderChannels.TexCoord2`，无需手工设置。

---

## 三、世界空间 TMP 文本规范

- 世界空间 `TextMeshPro` 同样通过资源系统加载主字体与唯一共享 TMP 材质（设置 `label.fontSharedMaterial = unifiedMaterial`），禁止私建独立描边材质。
- 如需描边，按 `TMP_SDF_VertexOutline.shader` 的 `UV3` 通道协议通过具名回调写入顶点数据（遵守运行时零闭包规范）：
  - 监听 `TMPro_EventManager.TEXT_CHANGED_EVENT`（销毁时成对注销）；
  - 复用预分配 `List<Vector4>` 缓冲写入 `mesh.SetUVs(2, buffer)` 并调用 `label.UpdateGeometry(mesh, materialIndex)`；
  - 外描边 `Vector4` 编码：`x = color.r`，`y = color.g`，`z = ((round(color.b * 255) << 8) | round(width * 255)) / 65535f`，`w = 1.1f`（`1.0` 为 `Outline` 模式，`+0.1` 为 `Outer` 外描边；内描边为 `1.0f`）。

---

## 四、静态常用字 SDF 图集与 ASTC 压缩规范

面向移动端与小游戏项目，主字体推荐采用**静态常用字单页 SDFAA 图集 + 外部独立 PNG 压缩纹理**：

1. **烘焙参数建议**
   - 字符集：按语种准备常用字集（中文项目通常为 3500 常用字 + ASCII + 常用标点与项目特殊符号）。
   - 图集规格：中文 3500 字推荐 `4096 × 4096` 单页 `SDFAA`、`Padding = 6`（为粗描边保留距离场渐变宽度）；采样字号优先取能单页装下全部字符的最大字号（常见 `46 ~ 54 pt`）。
   - 资产模式：`Atlas Population Mode = Static`，`Multi Atlas Textures = false`。

2. **导出外部 PNG 与纹理导入设置**
   - 使用 `com.jin.optimize-tmp` 菜单 `Tools/TMP/SDF字体纹理替换器`（或同类自动化流程）导出外部 PNG 并移除 `.asset` 内嵌子图集：
     - `Texture Type = Default`，`Alpha Source = Input Texture Alpha`，`Alpha Is Transparency = false`
     - `sRGB (Color Texture) = false`（必须线性空间保留距离值）
     - `Generate Mip Maps = false`，`Read/Write = false`，`Wrap Mode = Clamp`，`Filter Mode = Bilinear`，`Non-Power of 2 = None`
     - `Max Size` 至少等于图集边长（如 `4096`）
   - **各平台压缩格式（`Compression Quality = 100` / Best，抑制 SDF 粗描边锯齿）**：
     - `Standalone`：`Alpha8`
     - `iPhone` / `Android` / `WebGL`：`ASTC 5×5`

3. **资产解耦与防变脏规范**
   - 切换为 `Static` 后清空字体资产的 `Source Font File` 引用，并移除 `UnityProj/Assets/Res/Fonts/` 下不再需要的源 `.ttf` / `.otf`，避免源字体被打进运行时资源包，也杜绝 Play Mode 写脏 `.asset`。
   - 图集尺寸或 `Padding` 变化后，必须同步刷新共享材质的 `_MainTex`、`_TextureWidth`、`_TextureHeight`、`_GradientScale`（`Padding + 1`），并执行 `ShaderUtilities.UpdateShaderRatios(material)` 锁定 `_ScaleRatioA / B / C`。
   - 如存在玩家昵称等不可控动态文本，可挂载轻量 OS 系统字体动态 Fallback 兜底生僻字（不携带 `.ttf` 出包）。

---

## 五、交付检查清单

- [ ] 全界面与表现均使用 `TextMeshProUGUI` / `TextMeshPro`，无新增 Legacy `UnityEngine.UI.Text`。
- [ ] 同字体下全项目共享唯一 TMP 材质，无复制新描边材质，运行时无访问 `fontMaterial`。
- [ ] 需要描边/阴影的 UI 文本已挂载 `TMPVertexOutlineUGUI`，世界空间文本按 `UV3` 协议复用同一材质。
- [ ] `UnityProj/Assets/Res/Fonts/` 仅保留静态 `.asset` 与外部线性 `_Atlas.png`（移动/WebGL 为 `ASTC 5×5`、`Quality = 100`），无冗余 `.ttf/.otf`。
- [ ] 共享材质参数与当前图集一致，进出 Play Mode 后字体与材质在 Git 中保持干净。
