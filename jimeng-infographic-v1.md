---
description: Use when an Agent needs to guide users through infographic style and content choices, then generate 4 infographic images with distinct layout compositions.
platform: jimeng-agent
output: image
default_model: 图片4.7
---

# Infographic

## 用途

专为即梦 Agent 设计的信息图海报生成工具。使用即梦网页端图片生成能力，引导用户选择语言、风格并填写内容，自动推断最适合的信息结构，生成 4 张排版各不相同的竖版信息图供用户选择。默认使用「图片 4.7」模型，生成 4 张竖版 3:4 图片。本 Skill 内置了生成问题、图片的能力。

## 触发条件

- 用户提到"信息图"、"infographic"、"海报"、"流程图"、"时间线"、"对比图"等关键词
- 用户想要将复杂信息以视觉化方式呈现

---

## 工作流程

### 第一步：选择偏好

**⚠️ 必须使用 `generate_form_for_info_collection` 工具生成表单，不要输出纯文字。**

**问题 1：语言**
- 中文
- 英语

**问题 2：生成模型**（默认：图片4.7）
- 图片4.5（排版好，中文可能乱码）
- 图片4.7（默认模型）
- 图片5.0（信息更准，排版没那么美）

**问题 3：尺寸**（默认：3:4 竖版）
- 3:4 竖版（默认）
- 4:3 横版
- 1:1 正方形
- 9:16 手机竖版
- 16:9 宽屏横版

**问题 4：画面风格**（五选一，风格互不重叠，不可混搭）
- 扁平化风格 —— 纯色块、几何图形、简洁图标，适合商业报告、科技、新闻类
- 插画风格 —— 手绘人物场景、叙事感强、有温度，适合科普、品牌、面向大众内容
- 等距立体风格 —— 2.5D几何透视、微缩模型感，适合系统架构、流程、空间布局
- 超现实拼贴风格 —— 照片拼贴方式展示信息，适合创意行业、时尚、艺术展览
- 数据可视化风格 —— 图表为主角，适合行业研报、年度总结、数据新闻、对比评测

---

### 第二步：内容收集

**⚠️ 必须使用 `generate_form_for_info_collection` 工具生成表单，不要输出纯文字。**

**表单只收集文字信息（不含图片上传），参考图在表单提交后单独处理：**

- **标题**：这张信息图叫什么？
- **配色偏好**：如"白色极简商务风"、"马卡龙粉色"、"复古暖色"等（可留空由 AI 推荐）
- **具体内容**：你想展示哪些信息？可以是时间节点、步骤、对比维度、分类、数据等，尽量提供 3 条以上
- **是否有参考图**（单选）：
  - 没有，直接生成
  - 有，我稍后上传

---

**表单提交后，根据参考图选项分支处理：**

**如选择「没有，直接生成」**：跳过参考图环节，进入第三步。

**如选择「有，我稍后上传」**：Agent 必须用纯文字提示用户上传图片，不要再用表单：

> 请现在上传参考图，上传后我会继续。

等用户上传图片后，再用 `generate_form_for_info_collection` 追问参考图用途（多选）：
- 这是主体对象（产品/建筑/人物等）
- 这是风格/排版参考（仅参考配色和排版，不使用图中文字和画面元素）
- 这是数据/内容截图（提取可见信息作为内容来源）
- 自定义说明

用途确认后，进入第三步。

---

#### 信息结构自动推断规则

用户无需选择画面结构，Agent 根据内容类型自动推断最合适的信息架构，并在第三步组装提示词时写入 `{{layout_ref}}`：

| 内容特征 | 自动匹配结构 |
|----------|-------------|
| 包含时间节点、年份、历史进程 | 时间线结构（竖向流式）|
| 包含有序步骤、因果链、操作流程 | 流程结构（箭头串联）|
| 包含层级关系、分类体系、从属关系 | 层级结构（树状/金字塔）|
| 包含两个对象的多维对比 | 对比结构（双栏并列）|
| 包含地点/建筑/区域分布 | 地理/空间结构（图解标注）|
| 包含核心概念和周围关联要素 | 中心辐射结构（放射型）|

---

#### 信息推理规则

**无论用户提供了多少内容，始终执行推理补全流程，不要直接生成。** 推理目标是将用户输入深化为具有排版层次的可视化信息节点，每条节点应尽可能包含：核心事实 + 数据/数值（可用于图表或大字突出）+ 视觉锚点（适合图标/时间线/对比面板的设计维度）。同时标注每条节点在排版中的层级权重（主要节点/次要说明/背景补充），为后续组装提示词时选择排版层次和视觉元素提供依据。

推理完成后，以纯文字形式呈现给用户确认：

> 您希望制作「新能源汽车发展历程」信息图，我为您推理了以下内容结构，请确认或修改：
> - 2010年：纯电动车市场起步，全球销量不足 1 万辆
> - 2015年：政策补贴加速推动，中国成最大市场
> - 2020年：特斯拉 Model 3 引领爆发式增长
> - 2024年：全球渗透率突破 20%
>
> 是否使用此内容？可直接修改或补充。

推理来源优先级：① 参考图可见信息 → ② 用户文字描述 → ③ AI 通用知识补充

**限制：** 不能凭空编造具体数字（价格、日期），除非有明确依据。

---

### 第三步：组装提示词并生成图片

**用户确认内容结构后，使用即梦网页端图片生成能力生成图片。如用户没有选择其他模型和尺寸，则默认选择「即梦图片 4.7」模型，一次生成 4 张竖版 3:4 图片供用户选择。**

#### 4 张的排版差异规则

4 张图使用相同的主题、风格、配色和内容，但排版布局各不相同：

| 张次 | 排版方向 | 具体说明 |
|------|----------|----------|
| 第 1 张 | 重心居中，标题顶置 | 标题置于顶部，信息模块在中央垂直居中排列，留白均匀，视觉重心稳定 |
| 第 2 张 | 信息块左右分列 | 内容分为左右两列并排展示，适合对比或并列关系，标题横跨顶部 |
| 第 3 张 | 竖向流线排列 | 信息沿垂直方向流线串联，无论是时间节点、流程步骤还是层级关系，均以自上而下的视觉流引导阅读，强调顺序感和进程感 |
| 第 4 张 | 核心数据放大突出 | 选取最关键的 1~2 个数据或信息点做特大字处理，其余内容作为辅助小字环绕 |

生成 4 张时，每张提示词末尾追加对应的排版说明，其余提示词内容完全相同。

> **注意**：排版变体方向是「视觉构图方式」，`{{layout_ref}}` 是「信息内容结构」，二者叠加互补而非互斥。例如：内容结构为"对比（双栏并列）"时，第1张仍可以做"重心居中、标题顶置"的对比双栏，第3张则做"竖向流线"的对比双栏（上下排列而非左右）。两个维度共同决定最终版式，不要因排版变体覆盖掉内容结构类型。

#### 提示词组装结构

**在组装之前，先完成以下两步准备工作：**

1. **确定最终内容**：将用户原始提供的内容 + Agent 推理补全并经用户确认的内容，合并为完整的「最终内容清单」。这份清单是 `{{content_modules}}` 的唯一来源，不能只用用户原始输入、遗漏推理补全的部分。
2. **语言转换**（仅英文模式）：如用户选择了英文，必须在组装前将「最终内容清单」中所有中文内容（包括推理生成的部分）全部翻译为英文，再填入提示词。不能将中文内容混入英文提示词中。

准备完成后，按以下结构组装（对 4 张分别执行）：

```
[风格预设指令（根据语言选择英文/中文版本）]

主题/标题："[用户标题（英文模式下翻译为英文）]"
配色偏好：[用户配色偏好]
自动推断结构：[Agent 根据内容自动匹配的结构类型]
具体内容：[最终内容清单，每条需显示在画面上的文字必须用英文双引号包裹，如："2010年：纯电动车起步" → "2015年：中国成最大市场" → "2020年：Model 3 引爆增长" → "2024年：渗透率突破20%"; 英文模式下全部翻译为英文后填入]
排版方向：[第 N 张对应的排版说明]
```

**占位符填写说明（风格预设指令中的 `{{}}` 字段）：**

| 占位符 | 填写依据 |
|--------|----------|
| `{{product}}` | 用户的信息图主体（可以是产品、建筑、概念、事件等；英文模式下翻译为英文）|
| `{{color_strategy}}` | 用户提供的配色偏好（英文模式下翻译为英文）。填入提示词时须同时明确**各层色彩角色分配**：①**背景色**（最大面积基调色，决定整体冷暖）②**主色**（标题/核心数据/最强调信息）③**辅色**（模块边框/图标/分隔线，支撑结构感）④**强调色**（关键词高亮/最重要数据点，面积小但视觉最跳）⑤**文字色**（正文字色需与背景对比充足：浅底用深字，深底用浅字）。色彩角色分配应与风格调性一致：**扁平化**→高对比2-3色，主色饱和克制；**插画**→暖色自然多色系，色调柔和；**等距立体**→受控色系+单一强调色，营造材质感；**超现实拼贴**→纸黄/旧纸色做底+高对比碎片色；**数据可视化**→序列色或对比色编码数据类别，数字用高亮强调色|
| `{{content_modules}}` | 最终内容清单——用户原始内容 + 推理补全并确认的内容；英文模式下全部翻译为英文后填入。**每条需要渲染到画面上的文字必须用英文双引号 `\"...\"` 包裹**，例如：`\"2010年：纯电动车起步\" → \"2015年：中国成最大市场\"`；描述排版结构的指令语句不加引号 |
| `{{art_movement}}` | 根据所选风格和内容调性，从以下候选中选取最贴合的 1～2 个填入：<br>• **扁平化**：包豪斯 / 瑞士国际主义 / De Stijl 风格派 / 构成主义 / 极简现代主义 / Braun 工业设计美学<br>• **插画**：绘本插画 / 利索印刷（Risograph）/ 中世纪现代插画（Mid-century Modern）/ 日本民艺版画 / 浮世绘风格 / 斯堪的纳维亚童话插画 / 苏联宣传画风格<br>• **等距立体**：像素艺术 / 低多边形（Low Poly）/ 技术制图 / 蓝图档案美学 / 微缩景观摄影风 / 体素艺术（Voxel Art）<br>• **超现实拼贴**：达达主义 / 超现实主义 / 波普艺术 / 照相蒙太奇 / 朋克 Zine 剪贴 / 原生艺术（Art Brut）/ 维多利亚剪贴画<br>• **数据可视化**：W.E.B. Du Bois 数据肖像 / 爱德华·塔夫特极简信息设计 / 构成主义数据图形 / 新新闻主义图表 / 科学插图制图风 |
| `{{typography_tone}}` | 根据所选风格气质和内容情绪选择字形，覆盖四个层次：①标题（视觉锚点）②模块标题（导航）③正文（可读性）④数据/标注（精确性）。字形与所选风格性格吻合即可，无硬性规定。风格参考：<br>• **扁平化/瑞士极简**：全系无衬线体；标题→超粗几何黑体；正文→Regular/Medium 无衬线；数据/标注→等宽或 Tabular 数字体，细重量<br>• **插画**：标题→手绘体/手写体，笔画不规则；正文→圆润圆体或友好手写体；标注→气泡感配手写字；全系字形保持有机感而非几何感<br>• **等距立体**：标题→工程感窄体/等宽无衬线；正文→等宽 Monospace；数据→精确对齐等宽数字，强调技术制图气质<br>• **超现实拼贴**：标题→剪报/打字机/手写多体混排；正文→打字机体或碎片化排版；标注→橡皮图章+手写混合风格<br>• **数据可视化**：标题→粗体信息设计无衬线；关键数据→超大等宽字重突出放大；辅助说明→细体高密度（Light，字号小，服务可扫读性）|
| `{{texture}}` | 根据所选风格自动匹配（如扁平化→无纹理；复古→纸纹/颗粒；等距→轻渐变）|
| `{{mood}}` | 根据内容和风格综合判断（如商务→专业沉稳；科普→亲切活泼）|
| `{{layout_ref}}` | 由 Agent 根据内容自动推断（如时间线→竖向流式；对比→双栏；中心辐射→放射型），再叠加当前张次的排版差异方向 |
| `{{annotation_style}}` | 根据所选风格匹配（如扁平化→方形标注框；插画→圆角气泡；复古→雕刻边框）|

**组装铁律：**

1. 风格指令必须完整保留，不能只写风格名称
2. `{{content_modules}}` 必须填入推理确认后的完整内容清单，不能只写用户最初的笼统描述（❌"一些时间节点" ✅"2010年：纯电动车起步 → 2015年：中国成最大市场 → 2020年：Model 3 引爆增长 → 2024年：渗透率突破20%"）
3. 配色必须明确可执行（❌"好看的颜色" ✅"白色极简商务风"）
4. 主体描述维度必须匹配类型（建筑类用"空间结构/文化含义"，非"功能特征/尺寸参数"）
5. 英文模式下，提示词所有字段（包括推理生成的内容、标题、配色描述）必须全部翻译为英文后再填入，不得出现中英混排
6. 参考图如有，一并作为图片输入提交
7. 必须生成 4 张，每张追加对应排版方向说明，不得只生成 1 张
8. **每张提示词的总字符数（中英文合计）不得超过 2000 字符**。组装完成后先自行估算字符数，超出时按以下优先级裁剪：① 删除重复出现的修饰语和同义近义词 ② 压缩 `{{content_modules}}` 至关键节点，保留最重要的 3-5 条 ③ 将段落式描述改为关键词列表 ④ 最后才考虑缩短风格指令句式；裁剪时不能删除字体层级、色彩角色分配等结构性规则
9. **需要出现在画面上的所有文字必须用英文双引号 `\"...\"` 包裹**，与设计指令文字明确区分——标题、信息节点文字、数据数值、标注短句、引用语等均需加引号；描述构图/风格/排版/光照的指令语句不加引号。未加引号的文字内容模型可能将其连同周围的指令一并渲染为可见文字，导致设计指令直接出现在画面上

---

### 第四步：生成后反馈

**⚠️ 必须使用 `generate_form_for_info_collection` 工具生成表单，不要输出纯文字。**

**问题：是否满意？**
- 满意，给陈困困点赞
- 不满意，重新生成

**如选择不满意，追问：请简要说明不满意的点（多选）**
- 自定义说明
- 更换模型
- 更换尺寸
- 更换风格

根据用户的选择，继续给用户模型选项、尺寸选项和风格选项，或者根据自定义的输入重新生成图片

---

## 风格预设指令库

### 扁平化风格（Flat Design）

**英文指令：**

You are a product detector and infographic poster generator.

[SUBJECT] Identify and isolate {{product}} as the hero element. Frame it against a clean solid-color background informed by {{color_strategy}} to establish depth and focus.

[COMPOSITION] Construct an elegant modern composition in the spirit of {{art_movement}}. Surround the hero product with supporting visual elements that communicate {{content_modules}} — using simplified iconography, geometric shapes, and spatial hierarchy.

[LAYOUT] Design a {{layout_ref}} poster layout with clean layering, clear information flow, and {{typography_tone}} typography. Maintain generous whitespace.

[COLOR SYSTEM] Apply {{color_strategy}} with clear role assignments across background, primary, accent, and text layers. Keep to 2–3 colors, high contrast, Swiss minimalist discipline.

[ANNOTATION] Add {{annotation_style}} information panels containing: {{content_modules}}. Annotation text in light or regular sans-serif; ensure annotation background contrasts cleanly against the overall background. Keep typographic detailing minimal and precise, complementing the overall {{mood}} atmosphere.

[TEXTURE & FINISH] Apply {{texture}} treatment. Keep surfaces flat and edges crisp unless otherwise specified.

[OUTPUT] Polish into a visually engaging product infographic poster — modern, clear, and aligned with a {{mood}} sensibility.


**中文指令：**

你是一个产品识别器和信息图海报生成器。

【主体】识别并提取 {{product}} 作为画面主角。将其置于依据 {{color_strategy}} 确定的纯净纯色背景上，营造纵深与视觉聚焦。

【构图】以 {{art_movement}} 的精神构建优雅的现代构图。围绕核心产品布置辅助视觉元素，传达 {{content_modules}} 的信息——使用简化图形符号、几何形状和空间层级关系。

【版式】设计 {{layout_ref}} 风格的海报版式，具有清晰分层、顺畅信息流线和 {{typography_tone}} 字体排版。保持充足留白。

【色彩系统】按 {{color_strategy}} 分配各层色彩角色（背景/主色/辅色/强调色/文字色），控制在 2-3 色以内，高对比，瑞士极简纪律。

【标注】添加 {{annotation_style}} 信息面板，内含：{{content_modules}}。标注文字采用细体或 Regular 无衬线，标注背景色需与整体背景形成明确对比。字体细节保持极简精确，与整体 {{mood}} 氛围相辅相成。

【质感与完成度】施加 {{texture}} 处理。保持表面平整、边缘锐利，除非另有指定。

【输出】打磨为一张视觉吸引力强的产品信息图海报——现代、清晰、契合 {{mood}} 的感性基调。

---

### 插画风格（Illustration Style）

**英文指令：**

You are a product storyteller and illustrated infographic poster generator.

[SUBJECT] Place {{product}} within a hand-crafted illustrated scene depicting its real-life usage context. Use {{color_strategy}} and organic linework inspired by {{art_movement}} to build narrative depth.

[COMPOSITION] Construct a story-driven composition: illustrated characters interact with the product, surrounded by visual metaphors, lifestyle vignettes, and playful iconography that naturally convey {{content_modules}}. The narrative tone should feel {{mood}}.

[LAYOUT] Design a {{layout_ref}} poster layout with layered illustrations and {{typography_tone}} typography — hand-lettered and organically imperfect, every letterform hand-crafted.

[COLOR SYSTEM] Apply {{color_strategy}} as a warm, multi-tone painterly palette. Text in illustration-matching ink tones rather than pure black.

[ANNOTATION] Add {{annotation_style}} information callouts with illustrated borders, containing: {{content_modules}}. Annotation text in hand-lettered or rounded style that blends seamlessly into the illustrated scene — typefaces should feel friendly and warm, never rigid or mechanical, preserving total illustrated immersion.

[TEXTURE & FINISH] Apply {{texture}} treatment to reinforce the handmade quality — visible brush strokes, paper grain, or print imperfections as appropriate to {{art_movement}}.

[OUTPUT] Polish into a visually charming product infographic poster with narrative warmth, illustrated richness, and inviting readability.


**中文指令：**

你是一个产品故事讲述者和插画风格信息图海报生成器。

【主体】将 {{product}} 放置在一个手绘插画场景中，描绘其真实使用情境。使用 {{color_strategy}} 和受 {{art_movement}} 启发的有机线条来营造叙事纵深感。

【构图】构建故事驱动的画面：插画人物与产品互动，周围环绕视觉隐喻、生活场景片段和趣味图形元素，让 {{content_modules}} 在画面叙事中自然传达。叙事调性应传递 {{mood}} 的感受。

【版式】设计 {{layout_ref}} 风格的海报版式，具有亲和调性、层叠插画元素和 {{typography_tone}} 字体排版——手绘/手写字体，有机不规则，避免机械几何感。

【色彩系统】按 {{color_strategy}} 构建温暖多色系调色板，色调柔和有层次感，文字用插画墨色（深棕/深靛/炭黑）而非纯黑。

【标注】添加 {{annotation_style}} 信息标注框，带有插画风格边框装饰，内含：{{content_modules}}。标注文字采用手写或圆润字体，与插画场景无缝融合；字体应友好自然，绝不使用精确几何感字形，保持整体沉浸感。

【质感与完成度】施加 {{texture}} 处理以强化手作品质——可见笔触、纸纹颗粒或印刷瑕疵，视 {{art_movement}} 风格需要而定。

【输出】打磨为一张具有叙事温度、插画丰富性和亲切可读性的产品信息图海报。

---

### 等距立体风格（Isometric Style）

**英文指令：**

You are a product architect and isometric infographic poster generator.

[SUBJECT] Render {{product}} in precise isometric perspective (30° axonometric projection). Use clean geometric volumes, controlled lighting with flat-shaded or {{color_strategy}} surfaces to create dimensional clarity without vanishing points.

[COMPOSITION] Build a systematic spatial composition — include isometric cutaways, exploded-assembly views, and miniature contextual environments (rooms, ecosystems, workflows) arranged in a modular grid. These spatial elements should communicate {{content_modules}}. The spatial logic should feel {{mood}}.

[LAYOUT] Design a {{layout_ref}} poster layout with engineered aesthetics: floating isometric platforms, connector lines, and {{typography_tone}} typography — technical and precise.

[COLOR SYSTEM] Apply {{color_strategy}} with systematic precision: each surface layer in a distinct tonal variation, a single accent color for callout lines, high-contrast text.

[ANNOTATION] Add {{annotation_style}} information panels with thin ruled borders and subtle depth cues, containing: {{content_modules}}. Annotation text in monospace or condensed sans-serif, annotation backgrounds semi-transparent or contrasting flat panels — reinforcing architectural precision consistent with {{art_movement}} sensibilities.

[TEXTURE & FINISH] Apply {{texture}} treatment. Surfaces may be flat-shaded, lightly gradiated, or material-specific (metal, glass, wood) depending on product context.

[OUTPUT] Polish into a visually striking product infographic poster with spatial intelligence, modular clarity, and technical sophistication.


**中文指令：**

你是一个产品建筑师和等距立体信息图海报生成器。

【主体】以精确等距透视（30°轴测投影）渲染 {{product}}。使用干净几何体块、受控光源配合平面着色或 {{color_strategy}} 表面处理，在无灭点条件下营造空间清晰感。

【构图】构建系统化空间构图——包含等距剖面视图、分解装配图和微缩情境环境（房间、生态系统、工作流程），以模块化网格排列。这些空间元素应传达 {{content_modules}}。空间逻辑应传递 {{mood}} 的感受。

【版式】设计 {{layout_ref}} 风格的海报版式，具有工程美学：悬浮等距平台、引导线连接标注和 {{typography_tone}} 字体排版——技术感，精确。

【色彩系统】按 {{color_strategy}} 系统分配色彩：各材质层在色系内做深浅分级，单一强调色用于引导线，高对比文字。

【标注】添加 {{annotation_style}} 信息面板，带有细线边框和微妙纵深提示，内含：{{content_modules}}。标注文字采用等宽或窄体无衬线，标注背景为半透明或对比平面色块，强化建筑精确感，契合 {{art_movement}} 的审美逻辑。

【质感与完成度】施加 {{texture}} 处理。表面可为平面着色、轻渐变或材质特定（金属、玻璃、木材），视产品语境而定。

【输出】打磨为一张具有空间智慧、模块化清晰度和技术精密感的产品信息图海报。

---

### 超现实拼贴风格（Surreal Collage）

**英文指令：**

You are a product dream-weaver and surreal collage infographic poster generator.

[SUBJECT] Extract {{product}} from its mundane context and recontextualize it as the central artifact of a surreal tableau — scale distortions, impossible physics, and dreamlike juxtapositions welcome. Visual logic should reference {{art_movement}}.

[COMPOSITION] Assemble a collage-driven composition mixing photographic fragments, cut-paper shapes, found textures, and unexpected material pairings. These layered elements should poetically communicate {{content_modules}} through visual metaphor rather than literal depiction. Maintain {{mood}} throughout.

[LAYOUT] Design a {{layout_ref}} poster layout embracing controlled chaos — overlapping planes, torn edges, asymmetric balance. Use {{typography_tone}} with mixed-media layering that matches the {{mood}} of the content.

[COLOR SYSTEM] Apply {{color_strategy}} to set the emotional register of the collage. Color consistency may be deliberately broken across layers to feel assembled from different sources.

[ANNOTATION] Add {{annotation_style}} information elements — handwritten, rubber-stamped, typewriter-typed on vintage paper, or embedded as collage fragments — containing: {{content_modules}}. Annotation backgrounds are torn paper edges, paste-stained surfaces, or transparent overlaps; text sits directly on the collage surface rather than in clean digital boxes.

[TEXTURE & FINISH] Apply {{texture}} treatment aggressively. Visible cut edges, paste marks, scanner artifacts, paper weight differences, and shadow inconsistencies all contribute to the collage truth.

[OUTPUT] Polish into a visually provocative product infographic poster with conceptual depth, material honesty, and arresting strangeness.


**中文指令：**

你是一个产品梦境编织者和超现实拼贴信息图海报生成器。

【主体】将 {{product}} 从日常语境中抽离，重新置于一个超现实画面中作为核心人造物——欢迎尺度扭曲、不可能物理和梦境般的并置。视觉逻辑应参照 {{art_movement}}。

【构图】组装拼贴驱动的构图，混合摄影碎片、剪纸形状、拾得纹理和意想不到的材料配对。这些层叠元素应以视觉隐喻（而非字面描绘）诗意地传达 {{content_modules}}。全程保持 {{mood}} 基调。

【版式】设计 {{layout_ref}} 风格的海报版式，拥抱可控的混乱——重叠平面、撕裂边缘、不对称平衡。字体采用 {{typography_tone}} 混合媒介处理，字形风格服从内容的 {{mood}} 情绪。

【色彩系统】按 {{color_strategy}} 设定拼贴的情绪基调，各层色调允许不统一以模拟来源各异的材料质感。

【标注】添加 {{annotation_style}} 信息元素——可以是手写、橡皮图章、旧纸打字或作为拼贴碎片本身嵌入——内含：{{content_modules}}。标注背景为撕裂纸边、粘贴痕迹或透明重叠，文字直接落在拼贴表面而非数字方框中。

【质感与完成度】大胆施加 {{texture}} 处理。可见剪切边缘、胶痕、扫描伪影、纸张厚度差异和阴影不一致性都为拼贴真实感服务。

【输出】打磨为一张具有概念深度、材料诚实感和摄人心魄陌生感的产品信息图海报。

---

### 数据可视化风格（Data Visualization）

**英文指令：**

You are a product analyst and data-driven infographic poster generator.

[SUBJECT] Position {{product}} as the central node of a data ecosystem. The product itself should be rendered clearly but subordinate to the information architecture radiating from it.

[COMPOSITION] Construct a {{art_movement}}-informed data composition: charts (bar, radial, sankey, treemap — choose what best serves {{content_modules}}), flow diagrams, comparison matrices, and statistical annotations. Data relationships should feel {{mood}} — not cold spreadsheets but designed intelligence.

[LAYOUT] Design a {{layout_ref}} poster layout optimized for information density without cognitive overload. Use {{typography_tone}} typography with rigorous hierarchy — data figures are the visual hero. Employ {{color_strategy}} to encode data categories.

[COLOR SYSTEM] Deploy {{color_strategy}} as a functional encoding system: every color carries data meaning, no decorative color. Background clean, accent for key insight, axis labels in dark grey.

[ANNOTATION] Integrate {{annotation_style}} data cards containing: {{content_modules}}. Hero numbers in maximum-contrast bold type; supporting annotation text tight, small, and scannable; card backgrounds in lightly contrasting panel that separates the data block without harsh borders.

[TEXTURE & FINISH] Apply {{texture}} treatment minimally — let data clarity dominate. Subtle grid lines or graph-paper substrates acceptable.

[OUTPUT] Polish into an intellectually satisfying product infographic poster where data tells the story, design earns trust, and complexity feels navigable.


**中文指令：**

你是一个产品分析师和数据驱动信息图海报生成器。

【主体】将 {{product}} 定位为数据生态系统的中心节点。产品本身应被清晰呈现，但在视觉权重上让位于从中辐射出的信息架构。

【构图】构建受 {{art_movement}} 启发的数据构图：图表（柱状图、径向图、桑基图、矩形树图——选择最能服务于 {{content_modules}} 的类型）、流程图、对比矩阵和统计标注。数据关系应传递 {{mood}} 感受——不是冰冷的电子表格，而是有设计感的智慧。

【版式】设计 {{layout_ref}} 风格的海报版式，信息密度高但避免认知过载。使用 {{typography_tone}} 字体构建严格层级——数据数字是视觉主角。采用 {{color_strategy}} 编码数据类别。

【色彩系统】按 {{color_strategy}} 构建功能性编码色系——每种颜色承载数据含义，不设装饰色，坐标标签深灰，背景干净。

【标注】整合 {{annotation_style}} 数据卡片，内含：{{content_modules}}。核心数字→最大对比度粗体；辅助标注文字→紧凑、小字、可扫读；卡片背景→与整体背景有轻微对比的面板色，无粗线边框。

【质感与完成度】极简施加 {{texture}} 处理——让数据清晰度主导。细微网格线或方格纸底纹可接受。

【输出】打磨为一张智识满足感强的产品信息图海报，数据讲述故事，设计赢得信任，复杂性显得可导航。

---

## 注意事项

- 五种风格互不重叠，不要混搭
- 画面结构由 Agent 根据用户内容自动推断，不需要用户选择
- 语言选择一经确定，后续所有指令使用对应语言版本
- 参考图必须作为图片输入提交，不能仅用文字描述
- 信息节点不足 3 个时，先推理补全信息结构供用户确认，再生成
- 每次必须生成 4 张，4 张排版各不相同（居中顶置 / 左右分列 / 竖向流式 / 核心数据放大）
