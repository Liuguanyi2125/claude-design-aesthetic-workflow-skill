# Claude Design 审美工作流 Skill

一个面向 Claude Code / Codex 的设计导演型 skill，用 Claude Design Gallery 的审美方法把模糊设计需求转成可判断、可执行、可迭代的设计 brief。

> 非官方项目。本仓库不隶属于 Anthropic、Claude 或 Claude Design Gallery。

## 适用场景

- 设计诊断、审美诊断、视觉改稿方向
- PPT 美化、网页 UI、产品原型、海报、封面等设计 brief
- 设计 prompt 重写和反向约束补全
- 3-5 个可比较变体方向
- 判断下一步应路由到前端、PPT、Figma、图片或图表类产物 skill

核心公式：

```text
具体体验 + 强约束 + 多变体 + 可交互 + 可调参 + 可迭代
```

## 目录

```text
.
├── SKILL.md
└── references
    ├── gallery-cases.md
    ├── media-playbooks.md
    └── method-core.md
```

## 安装

### Codex

```bash
git clone https://github.com/Liuguanyi2125/claude-design-aesthetic-workflow-skill.git \
  ~/.codex/skills/Claude\ Design审美工作流
```

### Claude Code

```bash
git clone https://github.com/Liuguanyi2125/claude-design-aesthetic-workflow-skill.git \
  ~/.claude/skills/Claude\ Design审美工作流
```

## 使用方式

在对话里提出类似需求即可触发：

```text
用 Claude Design 方法帮我诊断这个页面。
帮我把这个 PPT 页面改成更清晰的设计 brief。
把这个设计需求重写成可执行 prompt，并给 4 个变体方向。
```

这个 skill 默认不直接生成 PPTX、网页、Figma 或图片。它先产出结构化 brief，再建议交给对应产物工具继续实现。

## 许可证

MIT License。详见 `LICENSE`。
