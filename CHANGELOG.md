# Changelog

## 仓库基建 — 2026-12-28（不升版本）

- 新增 `scripts/build_package.py`：单技能 WorkBuddy 包构建脚本（校验 SKILL.md 的 WorkBuddy 字段与包规范，构建扁平包 dist/print-design-skill-<版本>.zip）。
- 新增 `docs/workbuddy-rules.md`：WorkBuddy 上架规则对照表单技能版，改写自 Tealun-Dev-PDCA 的同名文档。
- 新增 `.github/workflows/release.yml`：推送 `v*` tag 时自动校验、构建，并把 zip 附到 GitHub Release。
- WorkBuddy 包改由仓库构建：今后发版推 tag 出 Release 附包，不再手工打包上传。

## print-design-skill 1.7.0 — 2026-12-28

- SKILL.md「交付纪律」新增正式规则「自出图先找参照、风格给选项点」（2026-12-27 Tealun 将平面工坊工作交由 Muse 担起时定）：Muse 自出图先找实物参照对照风格，可选风格摆给用户点，不许自己按「对口」拍板；生图只出场景不带字，文字走程序化排版压上去；样张先行、交互迭代，验过再批量；用户已分工给其他工具的封面与视觉元素不混入，那边只列需求清单。
- SKILL.md 文末新增 References 索引节，列明 references/print-production.md 与 references/aesthetic-notes.md 的用途与打开时机。
- 本版按 Tealun 2026-12-21「自动定版」规矩由 Muse 在周一自动定版窗口定版：含新增正式规则，升次版本位 1.6.0 → 1.7.0。

## print-design-skill 1.6.0 — 2026-12-27

- SKILL.md 第 1 节（海报 / 主视觉）新增正式规则「系列构造器」（设计审美学习跨 3 天、5 条证据提炼）：多主体/多届次的系列海报与年度视觉，开工先写不变件（骨架构造或标志加母题）与可变件（主体图、主题角色、年度色、标题文字）两张清单，换主体、换届次只动可变件；字号只许用少数固定档，类别分色嵌进骨架结构使用；验收问句为把主体图抽掉后骨架还能不能一眼认出是同一系列。
- 证据留痕见 references/aesthetic-notes.md 手法 27（系列海报构造器提炼完成，手法 23/26 达门槛）。
- 本版按 Tealun 2026-12-21「自动定版」规矩由 Muse 自动定版：含新增正式规则，升次版本位 1.5.0 → 1.6.0。

## print-design-skill 1.5.0 — 2026-12-25

- SKILL.md 第 5 节（书封与包装）新增正式规则「系列区隔双通道」（设计审美学习跨 3 天、11 条证据提炼）：多 SKU / 多口味 / 多卷册的系列，区隔至少走颜色 + 插画/摄影/符号/角色两路，只换颜色不算区隔；开工先写许变与不许变两张变量清单，品牌色管「是哪家」、口味色管「是哪味」；标记放主位 + 副位两处同色同 SKU；系列色落 Pantone + HEX/CMYK 双标色值；产品线分档可用工艺有无当档位信号。
- 证据留痕见 references/aesthetic-notes.md 手法 22。
- 本版按 Tealun 2026-12-21「自动定版」规矩由 Muse 自动定版：含新增正式规则，升次版本位 1.4.0 → 1.5.0。

## print-design-skill 1.4.0 — 2026-12-23

- SKILL.md 第 5 节（书封与包装）新增正式规则「全封面系统观」（设计审美学习跨 3 天、10 条证据提炼）：书封不按正封一张图验收，正封、书脊、封底同框看，只许一个连接件在三处复现，字体分工到封底不换，封底让文字当焦点；改稿逐项过主图出血满延、全幅底色同改、封底有正封图元呼应三项清单。
- 同节新增正式规则「包装刀版先行」（设计审美学习跨 3 天、8 条证据提炼）：包装工单顺序固定为刀版与材质清单先行、效果图在后，先定共用刀模与每个 SKU 只许改的尺寸维，面板分工表随刀版一并定死；改刀版必须有可说清的功能理由并写进工单；多部件包装按部件逐件列刀版清单；包装提案默认带品牌识别来源说明。
- 证据留痕见 references/aesthetic-notes.md 手法 16、17。
- 本版按 Tealun 2026-12-21「自动定版」规矩由 Muse 自动定版：含新增正式规则，升次版本位 1.3.0 → 1.4.0。

## print-design-skill 1.3.0 — 2026-12-22

- SKILL.md 海报一节新增正式规则「字版先行」（设计审美学习跨 3 天、12 条证据提炼）：纯字版独立成立才许加图；层级只许在字号差、字重差、字距/行距、栏宽、对齐、首字变量表内解决；高密度信息靠主字图形化与辅字降号升距消化；多语种版面先写死每种语言的字体角色再排版。
- references/print-production.md 增补 2026-12-22 一节：纸张按用途分纸类与克重区间（含平装封面档位、lb 口径纠偏）、涂布/无涂布双口径（网点扩大、TIC 上限、丰富黑配方、ICC 选型），均注明来源。
- references/aesthetic-notes.md 新增手法 14（字版骨架先行，证据留痕）与手法 15（全封面流线与配比公式，观察区）。
- 本版按 Tealun 2026-12-21「自动定版」规矩由 Muse 自动定版：含新增正式规则，升次版本位 1.2.0 → 1.3.0。

## print-design-skill 1.2.0 — 2026-12-21

- SKILL.md「交付纪律」新增 4 条规则：先认准正本技能再动手（查落盘与仓库确认、不另起平行技能）、技能图标先保小尺寸识别度（换版图用新文件名防缓存）、按用户实际查看方式验清晰度、层级差异要能说清理由。
- references/print-production.md 新增「八、每日学习增补」一节：骑马钉安全区与页数/creep 口径、丰富黑不写死、烫金/UV/击凸最小线宽与字号矩阵及保守执行值、整饰文件层规范，均注明来源与核实日期。
- references/aesthetic-notes.md 新增手法 5–10（封面全展开验收、品牌手册防漂移清单、系列双通道区隔、字版骨架先行、菜单/品牌原点、长文档节奏件），均带证据条数，仍在观察区未升格正文规则。
- 本版按 Tealun 2026-12-21「自动定版」规矩由 Muse 自动定版：含新增规则与新增章节，升次版本位 1.1.0 → 1.2.0。

## print-design-skill 1.1.0 — 2026-12-19

- 合并升级：以 Tealun 的设计指导正本（海报 / 画册 / 折页 / 菜单四类物料章节、Universal Pre-press Rules、Output Guidelines）为骨架，正文增补三处——顶部 Conditional References 小节、新增「交付纪律」一节（并入原 print-design-delivery 的核心规则：先定交付物与规格、成品 + 独立元素双份交付、从底图向外构图、计入份数的条目同等地位、生成文字逐字核查、内部数据不上版面、回读核对）、印前一节末尾加细目基线指针。原 print-design-delivery 技能退役，并入本技能。
- 新增 references/print-production.md（印刷生产规范基线：印前参数、纸张开数、装订、表面整饰、交付规范、中英术语）与 references/aesthetic-notes.md（每日设计审美学习沉淀）。
- frontmatter 补齐 PDCA 并集字段：仓库六字段（name、description、argument-hint、user-invocable、disable-model-invocation、version）+ WorkBuddy 上架字段（display_name、display_name_en、description_zh、description_en、examples_zh、examples_en、category=design）。
- 新增 agents/openai.yaml、LICENSE（MIT，© Tealun）、skill.yaml（本机元数据）、.gitignore 与 assets/icon-512.png（定版图标：CMYK 色片扇生图稿，Tealun 2026-12-19 选定，来源见 assets/ICON.md；图标不进 WorkBuddy 包）。

## print-design-skill 1.0.0 — 2026-12-18

- Tealun 建仓初版（未标版本号，本次追记为 1.0.0）：按作品应用类型组织的平面设计指导与审美评审，仓内 SKILL.md + README.md。
