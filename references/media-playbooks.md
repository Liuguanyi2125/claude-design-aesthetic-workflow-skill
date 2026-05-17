# Media Playbooks

本文件用于把 Claude Design 方法迁移到具体媒介，并决定是否路由到产物 skill。

## 通用媒介判断

先问：

- 媒介是什么：PPT、网页、Figma、图片、海报、封面、App flow、产品原型？
- 受众如何消费：扫一眼、演示中听讲、手机滑动、点击交互、打印观看？
- 最重要变量是什么：信息层级、视觉锤、品牌感、转化、可信度、节奏、材质？
- 最终要什么：诊断、prompt、brief、源文件、截图、PPTX、Figma、图片？

## PPT / 商业页面

审美判断：

- PPT 不是先变漂亮，而是先让一页只服务一个判断。
- 高级感来自观点清晰、信息降噪、对齐、留白、字体层级和有限强调色。

Claude Design brief：

```text
Redesign this PPT page as a decision-focused business slide.
Use one clear page thesis, restrained typography, strong alignment, limited color, and visual hierarchy.
Constrain the page to one main message, one evidence structure, and one emphasis system.
Avoid decorative gradients, vague icons, crowded blocks, and fake premium styling.
Show 3 layout variants using the same content.
```

路由：

- 原则与诊断：`自由的晶体`、`晶体-单页版式`、`晶体-文字配色`、`晶体-结构化表达`。
- 正式 PPTX：Presentations。

## 网页 UI / App UI

审美判断：

- 先确定使用场景：营销页、操作台、App flow、工具界面、沉浸式视觉页。
- 网页 UI 需要明确第一屏锚点、信息层级、交互反馈和响应式约束。

Claude Design brief：

```text
Prototype a [web/app] interface that helps [audience] do [task].
Use [visual system] with clear hierarchy, restrained accent color, realistic content, and responsive layout.
Include [hover / loading / empty / success / error] states where relevant.
Create 3 comparable variants: [layout-led], [content-led], [motion-led].
Avoid generic SaaS cards, decorative gradients, filler copy, and ungrounded icons.
```

路由：

- 视觉强网页 / App 原型：`frontend-skill`。
- 设计系统、可访问性、UI 规则库：`ui-ux-pro-max`。
- Figma 生成或实现：`figma-generate-design`、`figma-implement-design`。

## 海报 / 平面设计

审美判断：

- 平面设计先看一眼能不能知道主题和层级。
- 复杂度应集中在一个主变量：构图、字体、图像、材质或色彩，不要全部同时复杂。

Claude Design brief：

```text
Create a poster for [topic] that makes the viewer feel [experience].
Use one dominant visual anchor, strict typography hierarchy, [palette], and [composition constraint].
Generate 4 variants that explore different composition systems.
Avoid stock-photo collage, decorative glow, random gradients, and unreadable text.
```

路由：

- 图片生成 / 改图：`gpt-image`。
- 杂志封面风格：`杂志封面生图`。
- 信息图：`infographic-creator`。

## 封面 / 社媒标题图

审美判断：

- 封面要先有“停顿理由”：强观点、强人物 / 物件、强对比或强视觉锤。
- 文字必须少而有层级，不能让装饰抢标题。

Claude Design brief：

```text
Design a cover image for [platform] about [topic].
Use a single strong visual hook, readable title hierarchy, and [style constraint].
Create 5 variants with different hook strategies: object-led, typography-led, contrast-led, editorial-led, symbolic.
Avoid tiny text, busy backgrounds, template-like decoration, and generic AI gloss.
```

路由：

- 通用图像：`gpt-image`。
- 杂志封面：`杂志封面生图`。
- 小红书标题：`dbs-xhs-title` 或 `小红书标题重构`。

## 产品原型 / Flow

审美判断：

- 原型先看流程节奏，不要只看单屏。
- 每屏推进一个动作或认知变化。

Claude Design brief：

```text
Design a [platform] flow for [product] where the user wants to [goal].
Show [N] screens on a canvas.
Each screen should advance one step of the user story.
Include key states and realistic content.
Create variants for [speed], [trust], and [delight].
```

路由：

- 网页 / App 原型：`frontend-skill`。
- Figma 设计：`figma-generate-design`。
- 产品 UI 规则：`ui-ux-pro-max`。

## 视觉改稿

审美判断：

- 先诊断最大问题，不要平均用力改所有细节。
- 改稿要转成变量：颜色数量、字体层级、留白、对齐、图像锚点、动效速度、信息顺序。

输出模板：

```text
当前最大问题：[one sentence]
保留：[what works]
删除：[noise]
收紧：[constraints]
重做：[layout / hierarchy / material / rhythm]
变体：[3 directions under same constraints]
下一步 skill：[production route]
```

路由按媒介决定：PPT 走 `自由的晶体` / Presentations，网页走 `frontend-skill`，图片走 `gpt-image`，Figma 走 `figma-*`。

