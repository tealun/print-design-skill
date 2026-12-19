# Print Design Skill

平面设计、海报、画册、折页与菜单的全链路设计指导与审美评审技能，并覆盖设计交付。

按**作品应用类型**（而非千篇一律的通用流水线）组织：根据印刷物料在真实场景中的观看距离、翻阅节奏与转化目标，直接匹配对应的创意重心、风格配方、排版底线与印前标准。设计定稿后，按 SKILL.md 的「交付纪律」收口：先定交付物与规格，交付带出血的成品跨页加可继续编辑的高清独立元素，交付后逐夹回读核对。

## 核心覆盖品类

1. **海报 / 主视觉**：3 秒吸睛、视觉隐喻、非对称构图破格、3 层信息上限与特种工艺建议。
2. **画册 / 期刊 / 年报**：分页大纲（Flatplan）、疏密交替、2/3/4/6/12 栏网格与基线对齐、装帧与纸张工艺。
3. **折页 / 宣传单页**：物理折痕阅读动线、三折页折入页缩进（1–2mm）、折痕安全区与明确 CTA 转化。
4. **菜单 / 价格表 / 清单**：快速扫视体验、并列档位视觉一致性、底纹遮罩规范、禁行首悬空标点与防错核对。

同时内置 **Universal Pre-press Rules（通用印前底线）** 与 **Output Guidelines**，支持直接输出 Adobe InDesign / Illustrator 可执行参数（页边距、栏数、字号/行距、遮罩不透明度、CMYK 色值等）。印前细目数值与术语基线在 `references/print-production.md`，设计审美学习沉淀在 `references/aesthetic-notes.md`。

## 文件结构

```text
print-design-skill/
├── SKILL.md            # 技能入口（设计指导正本 + 交付纪律 + PDCA/WorkBuddy frontmatter）
├── agents/openai.yaml  # Codex 界面元数据
├── references/         # 条件引用：print-production.md（印前细目基线）、aesthetic-notes.md（审美学习沉淀）
├── assets/             # icon-512.png（市场图标，不进包）与 ICON.md（图标来源）
├── LICENSE             # MIT
├── README.md
└── CHANGELOG.md
```

`skill.yaml` 是本机 Muse 侧元数据，只留本地，不进 WorkBuddy 包。

## 使用方式

* 在支持 Agent Skills 的 AI 工具中直接导入本仓库或 `SKILL.md` 文件。
* 适用指令示例：
  * “帮我规划一份企业宣传画册的分页大纲和风格方向”
  * “点评这张海报的构图、层级和配色问题”
  * “检查这份三折页设计稿在印前和折痕安全区上有什么风险”
  * “帮我把这份菜单排版转换成 InDesign 参数方案”
  * “帮我把这份年夜饭菜单做成 A3 对折四页的成品，元素拆开给我，我自己在 PS 里排”

## 打包（WorkBuddy）

按 Tealun Dev PDCA 的 `build_suite.py` 口径打包：包内只含 `SKILL.md`、`LICENSE`、`references/**`；出文件夹版 `print-design-skill.zip` 与 flat 版 `print-design-skill-<version>-flat.zip` 两种。技能图标是独立的 512×512 PNG（`assets/icon-512.png`，来源见 `assets/ICON.md`），不进 zip，上传时在技能页面单独选。

## License

MIT
