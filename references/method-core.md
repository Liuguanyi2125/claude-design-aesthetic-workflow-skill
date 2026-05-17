# Claude Design Method Core

来源：`outputs/claude-design-gallery-aesthetic-manual-2026-04-27.md`。

## 一句话方法

Claude Design Gallery 的审美能力不是“好看”，而是受控探索：

```text
用强约束把生成空间缩小，用变体和交互把探索空间打开。
```

## 七个审美模块

### 1. 约束系统

先锁边界，再求美感。

- 色彩：monochrome、black and white、one accent、blue + orange。
- 字体：Helvetica、现代系统字体、无装饰字体。
- 尺寸：200x200、300x300、canvas、two-column。
- 内容：no text、sample text、真实业务内容。
- 形态：circles、globe、card、grid、screens。
- 行为：hover、mouse position、loop、click、spin。
- 反向约束：no generic gradients、no stock imagery、no decorative clutter。

可复用句式：

```text
Use a constrained visual system: [palette], [type], [geometry], [spacing].
Keep the output focused: no extra decoration, no stock imagery, no generic gradients.
```

### 2. 变体矩阵

审美判断来自比较，不来自单个方案。

```text
Create [N] distinct variations in a responsive grid.
Each variation should explore a different motion, rhythm, layout, or material idea.
Keep all variations under the same visual constraints so they are comparable.
```

### 3. 动态体验

Prompt 的中心不是“画面是什么”，而是“用户感受到什么运动”。

常用动词：animate、spin、stream、react、preview、loop、fidget、glow、tweak。

```text
Prototype [object] that feels [experience].
Use motion to communicate [meaning], not as decoration.
Make the interaction respond to [hover / mouse position / click / scroll].
```

### 4. 材质语言

材质必须有物理来源：表面、光线、纹理、深度和输入反馈。

```text
Give it a [material] surface with [light behavior].
The material should react subtly to [input].
Keep the composition restrained so the material effect is the focus.
```

### 5. 信息节奏

信息型设计要回答：先出现什么、下一拍是什么、文本和图形如何互相解释、循环是否自然。

```text
Sequence the information in clear beats.
Each beat should reveal one idea through both text and motion.
Loop the experience without feeling abrupt.
```

### 6. 调参界面

把设计变量变成可见控件。尤其适合组件库、材质对象、主题生成器和视觉实验台。

```text
Keep the controls visible at all times.
Expose the most important design variables as sliders, toggles, and segmented controls.
Changing controls should visibly affect the design immediately.
```

### 7. 设计系统迁移

真实项目要先继承设计系统，再做局部扩展。

```text
Use the existing design system as the foundation.
Apply its colors, typography, components, spacing, and interaction patterns.
Only introduce new visual language where the current system has no answer.
```

## Prompt 框架

### 标准生成框架

```text
Prototype [object / scene / component] that [experience goal].
Use [visual system: palette, typography, geometry, material].
Constrain it to [layout, size, grid, count, platform].
Include [interaction, motion, states, controls].
Show [realistic sample content / variations / flow].
Avoid [generic decoration, irrelevant elements, weak constraints].
```

### 变体矩阵框架

```text
Create [N] distinct variations of [design moment].
Keep all variations under the same constraints: [palette], [size], [type], [layout].
Each variation should explore a different [motion / rhythm / material / hierarchy].
Arrange them in a responsive grid for comparison.
```

### 微交互框架

```text
Prototype a [micro interaction] for [product context].
It should communicate [state or meaning] without relying on text.
Use [shape metaphor] and [motion quality].
Keep it within [size] and [visual constraints].
Loop cleanly.
```

### 材质对象框架

```text
Create a focused object study of [object].
Use [material] with [lighting behavior], [texture], and [depth].
The object should react to [hover / mouse position / click].
Expose controls for [glow, noise, perspective, color, intensity].
Avoid background clutter.
```

### 产品 flow 框架

```text
Design a [platform] flow for [product and user goal].
Show [N] screens on a canvas so the sequence is visible.
Each screen should advance one step of the user story.
Use [color system, typography, component style].
Include key states: [empty / loading / success / error / permission].
```

## 审美检查清单

生成前：

- 目标是否是具体体验，而不是“做个好看的东西”？
- 是否指定色彩、字体、尺寸、布局、数量？
- 是否有反向约束？
- 是否要求真实内容或真实状态？
- 是否说明用户如何互动？
- 是否需要多个变体来比较？

生成后：

- 第一眼是否能看出主题？
- 视觉复杂度是否集中在一个主变量上？
- 动效是否表达意义，而不是装饰？
- 约束是否被遵守？
- 变体之间是否真的不同？
- 是否有 AI 味：泛紫渐变、大圆角卡片、空洞 hero、无意义光斑、假高级文案？
- 是否能用一句话解释设计决策？

迭代时不要说：

```text
Make it nicer.
Make it more premium.
Make it less AI-looking.
```

要说：

```text
Reduce the palette to black, white, and one accent.
Increase text contrast and tighten vertical spacing.
Make the motion slower, softer, and more elastic.
Replace decorative gradients with material lighting tied to mouse position.
Show 3 alternative layouts using the same content.
```

