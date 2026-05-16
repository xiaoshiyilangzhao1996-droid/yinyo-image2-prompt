## 六、场景模板库

### 模板 A：写实摄影（Photorealism）

**核心原则**：像描述一张正在被拍下的真实照片。用摄影语言，要求真实质感（毛孔、皱纹、织物磨损、瑕疵）。避免暗示影棚修饰的词。

> ⚠️ **关键区分**：写实摄影分两种——**场景人像**（有故事、有动作、有环境）和**棚拍人像**（静态、可控光线、纯背景）。选错模板会丢失叙事性。

#### A1：场景人像 / 叙事肖像（Story Portrait）
> 适用：有故事感的人像——人物在做某件事、在某个真实环境中、有互动元素
> 特点：需要叙事、动作、环境细节、情绪引导

```
Create a photorealistic candid photograph of a [AGE]-year-old
[ETHNICITY] [GENDER] with [HAIR DESCRIPTION] and [DISTINCTIVE FEATURE].
[人物正在做什么动作] while [伴随状态/互动元素].
[LOCATION] — [环境细节1], [环境细节2], [环境细节3].
Shot like a 35mm film photograph, [SHOT TYPE] at [ANGLE],
using a [FOCAL LENGTH] lens.
[LIGHTING: direction, quality, color temperature].
The image should feel [情绪词: honest/unposed/intimate/contemplative],
with real skin texture, worn materials, and everyday detail.
[约束: No glamorization, no heavy retouching, no studio polish.]
```

**情绪词速查**：
| 情绪 | 适用场景 |
|------|----------|
| honest, unposed | 纪实、生活 |
| intimate, warm | 私密、家庭 |
| contemplative, powerful | 沉思、孤独 |
| raw, gritty | 街头、底层 |
| dreamy, ethereal | 梦幻、浪漫 |

#### A2：棚拍人像（Studio Portrait）
> 适用：标准人像照——可控光线、简洁背景、突出五官

```
Photorealistic medium close-up portrait of a [AGE]-year-old
[ETHNICITY] [GENDER] with [HAIR DESCRIPTION] and [DISTINCTIVE FEATURE].
Wearing [CLOTHING DESCRIPTION], seated in [LOCATION].
Shot on a 35mm full-frame camera with a 50mm f/1.4 lens,
shallow depth of field, golden hour window light from camera left,
3200K warm color temperature.
Natural skin texture with visible pores, sharp focus on eyes,
slight film grain, no smoothing or beauty filter.
Vertical 4:5 framing.
```

> 跨图一致性：保持 [ETHNICITY] [HAIR] [DISTINCTIVE FEATURE] 一致，embedding 持久化会维持面部一致。

#### A3：iPhone 街拍 / 生活快照
> 适用：iPhone随拍、生活记录、社交媒体真实感
> 特点：**简洁为王**，不要过度结构化

```
Amateur iPhone photo of [SCENE + 主体 + 动作].
Shot from [ANGLE], natural [TIME OF DAY] light, no flash.
Environment: [2-3 个真实环境细节].
The image should look like a very authentic life slice.
```

> ⚠️ 如果用户输入已经足够简洁有力（如 "Amateur iPhone photo at Apple Park, Tim Cook presenting on stage. Shot from the crowd at a distance"），**不要膨胀它**。只补全缺失要素。

#### A4：35mm 胶片风格
```
35mm film photography, [AESTHETIC ADJECTIVE] aesthetic,
soft ambient [LIGHTING TYPE] lighting mixed with gentle natural window light,
subtle film grain, gentle color shift, high atmosphere editorial style,
intimate medium shot, [SUBJECT DESCRIPTION].
[PHYSICAL DETAILS — 皮肤质感、发型、服装]
[LIGHTING: direction, color temperature, quality]
[POSE & LOCATION]
```

#### A5：RAW 纪实 / 瞬间抓拍
> 适用：地铁站、便利店、街头——追求"未经修饰的真实"
> 特点：**诗意简洁**，保留原版的画面感和节奏

```
Create a completely RAW quality, unprocessed, unedited image
with full iPhone camera quality.
[SCENE — 用短句描述场景，保留诗意]
[人物 + 动作 — 简洁，不清单化]
[1-2 个关键环境细节，不要堆砌]
```

> ⚠️ 这类prompt的好在于"a momentary blur"式的诗意，不要改成"dynamic motion blur with slight optical distortion"。

> **负面约束写法**（苍何经验）：在写实纪实场景，明确的负面排除比正面约束更精准。示例：
> `负面约束：不要插画、动漫、CGI、棚拍光、过度干净、过度构图、假液体、漂浮物、品牌文字、水印、海报设计感。`
> 和正面约束并用效果最佳。

---

### 模板 B：产品 Mockup（Product Photography）

**核心原则**：像描述一张已经在卖的产品广告图。聚焦材质、光线、标签完整性。

> ⚠️ **盲评提示**：产品Mockup在盲评中模板1:2败给简洁prompt。如果用户描述已经具体（有产品名、材质、场景），优先用简洁模式直接优化，不套模板。

#### B1：标准产品棚拍
```
A close-up product photograph of a [PRODUCT TYPE] standing upright
on a [SURFACE] with a clean [BACKGROUND] backdrop.
The packaging is [MATERIAL] with [TEXTURE], featuring:
- A bold logo "[BRAND]" in [LOGO STYLE]
- A descriptive line "[DESCRIPTION]" below the logo
- A small badge in the upper-right reading "[BADGE TEXT]"
Lighting: large softbox at 45° from camera left,
small fill light from camera right, subtle reflection on the surface.
Shot at f/4, ISO 100, 1/125s, on a 100mm macro lens,
3:4 vertical crop, ultra-sharp focus on the label.
```

**包装类型速查**：
| 产品 | 材质 | 表面 |
|------|------|------|
| 咖啡豆 | 牛皮纸袋 + 金属箔封口 | 木桌 |
| 护肤品 | 磨砂玻璃瓶 + 浮雕瓶盖 | 大理石 |
| 食品罐 | 哑光铁罐 + 纸质标签 | 浅灰水泥 |
| 数码配件 | 高级触感黑盒 | 深色皮革 |

#### B2：透明背景产品提取
```
A [PRODUCT] photographed on a transparent/white background.
Clean edges, no color fringing, no light spill.
Studio product photography, soft even lighting,
subtle shadow directly beneath the object.
Sharp focus on the entire product, f/8, 100mm macro lens.
```

#### B3：产品应用场景
```
A [PRODUCT] in use in a [CONTEXT/ENVIRONMENT].
[USER/ACTION DESCRIPTION]
Natural [TIME OF DAY] lighting, lifestyle photography style.
Shot at f/2.8, 35mm lens, eye-level angle.
Focus on the product with the environment softly blurred.
```

---

### 模板 C：电影质感（Cinematic）

**核心原则**：像描述一帧电影截图。指定胶片、调色、构图、导演参考。

```
A cinematic still from an imaginary [GENRE] film,
shot on Kodak Vision3 500T 35mm film stock.
The frame shows [SUBJECT + ACTION] in a [LOCATION]
during [TIME OF DAY].
Color palette: teal shadows and orange highlights,
slight halation around bright areas, organic film grain,
anamorphic 2.39:1 widescreen aspect ratio.
Camera: 40mm lens at f/2, slight motion blur on the foreground,
deep focus on the subject's face.
Mood: [MOOD ADJECTIVES], inspired by the visual language of
[DIRECTOR REFERENCE].
```

**风格速查**：
| 子风格 | 调色 | 光线 | 典型场景 |
|--------|------|------|----------|
| Film Noir | 高对比黑白 | 百叶窗阴影 | 侦探、悬疑 |
| Coming-of-Age | 暖色调 | 自然光 + 16mm颗粒 | 青春、成长 |
| Cyberpunk | 霓虹蓝/紫 | 雨夜湿地反射 | 科幻、赛博 |
| Wabi-sabi | 低饱和 | 柔和窗光 + 16:9 | 安静、日常 |
| Denis Villeneuve | 橙红渐变 + 剪影 | 强背光 + 反光地板 | 史诗、孤独 |
| Wes Anderson | 对称 + 粉彩色 | 均匀平面光 | 趣味、对称 |

---

### 模板 D：Pixar 3D 角色

> **核心**：描述"角色是谁在做什么"，加上关键视觉锚点（表情、材质），不要列渲染参数。
> v1.2精简过头导致PK输给对手——需要在"太详细"和"太极简"之间找到平衡。

#### D1：标准模式（推荐）
```
A 3D Pixar-style [SUBJECT], [KEY ACTION/POSE].
[表情+体态描述, 如 large expressive eyes, rosy cheeks, gentle smile].
[1-2 KEY VISUAL DETAILS, e.g. outfit texture, prop, fur/hair detail].
Clean [BACKGROUND TYPE], soft warm lighting, shallow depth of field.
```

**原则**：4行。第1行角色+动作，第2行表情锚点，第3行视觉细节，第4行背景+光线。
**为什么比极简好**：PK赛证明，加上表情锚点和视觉细节能提升0.5-1.0分。

#### D2：极简模式
```
A cute 3D animated [SUBJECT] doing [ACTION].
[Pixar/Disney/Illumination] style, [warm/bright/soft] lighting.
```

**什么时候用极简**：用户只说 "画个可爱XX" 或 "Pixar风格XX"，没有复杂要求时。

**反面教材（不要这样写）**：
```
❌ A 3D Pixar-style character of a cat, 3/4 front view, soft cinematic key light from above,
❌ warm rim light from behind. Smooth subsurface scattering on skin,
❌ fluffy hair with stray strands, subtle fabric folds on clothing.
❌ Background: clean pastel gradient, shallow depth of field with creamy bokeh.
❌ Render quality: feature-film polish, soft global illumination, no harsh shadows.
```
→ v1.1盲评：比简洁prompt差 1.12 分。模型被过度约束，丧失了创造力。

---

### 模板 E：App UI Mockup

```
A high-fidelity mobile app screenshot, iPhone 15 Pro frame,
vertical 9:19.5 aspect ratio.
The screen shows a [APP CATEGORY] app with the following layout:
- Top: status bar (9:41, 100% battery, full signal)
- Header: app name "[APP NAME]" in bold, profile icon on the right
- Main: a [HERO COMPONENT] taking 60% of the screen
- Below: [LIST/CARDS/CONTENT BLOCKS]
- Bottom: tab bar with 4 icons (home / explore / notifications / profile)
Design language: [COLOR PALETTE], rounded corners (16px),
subtle drop shadows, system font (SF Pro), [light/dark] mode.
Render the screen pixel-perfect, all text fully legible.
```

---

### 模板 F：信息图（Infographic）

```
Create a detailed infographic about [TOPIC].
Target audience: [AUDIENCE].
Layout: [vertical/vertical scroll/single panel].

Sections (top to bottom):
1. Title: "[TITLE]" — large bold sans-serif, [COLOR]
2. Section 1: [TOPIC] — [ICON] + [STAT/DATA POINT]
3. Section 2: [TOPIC] — [VISUAL ELEMENT] + brief explanation
4. Section 3: [TOPIC] — [CHART/DIAGRAM TYPE]
5. Footer: "[SOURCE/CALL TO ACTION]"

Color palette: [PRIMARY], [SECONDARY], [ACCENT].
Typography: clean sans-serif for body, bold geometric for headers.
Visual style: flat vector illustrations with subtle shadows,
no 3D effects, generous whitespace between sections.
All text must be legible at 100% zoom.
quality="high" recommended for dense text layouts.
```

---

### 模板 G：Logo 设计与品牌系统

> **核心**：Logo生成需要**硬约束**（色值、对称性、无渐变）+ **品牌个性描述**。
> PK赛教训：缺少具体色值和技术约束会输给对手的精准描述。
> v1.6升级：从单Logo扩展为Logo + 品牌身份包 + 品牌触点板 + 品牌包络广告四位一体。

#### G1：单 Logo 设计

```
Design a [STYLE: minimalist / geometric / organic / vintage] logo for "[BRAND NAME]",
a [BUSINESS TYPE / INDUSTRY].

Concept: [CORE VISUAL IDEA, e.g. "a leaf shape integrated with the letter E"].
Brand personality: [ADJECTIVE 1], [ADJECTIVE 2], [ADJECTIVE 3].

Visual specs:
- Color: [PRIMARY COLOR] ([HEX CODE]) on pure white background
- Shape: [SYMMETRICAL / ASYMMETRICAL], [GEOMETRIC / ORGANIC] lines
- Weight: [SINGLE STROKE / VARIED THICKNESS], [THIN / MEDIUM / BOLD]
- Layout: centered logo mark with brand name below in [SERIF / SANS-SERIF / CUSTOM] font

Constraints: no gradients, no shadows, no 3D effects, no watermarks,
scalable from favicon to billboard, original and non-infringing.
```

**Logo 多触点验证**（建议补充到 prompt 中）：
```
Also show the logo applied across touchpoints:
- Business card (90×55mm)
- App icon (rounded square)
- Website header
- Signage / billboard
This helps verify readability at different sizes.
```
> 来源：苍何 awesome-gpt-image-2。Logo不能只看单图，缩小到App图标是否可读、横竖比例是否适配，只有多触点展示才能暴露问题。

**为什么需要Constraints**：OpenAI官方Cookbook + fal.ai指南都强调——Logo生成的关键是用约束
防止模型"自由发挥到你不想要的方向"。色值、对称性、无渐变不是过度结构化，是Logo必需的硬参数。

**PK赛数据**：v1.2的Logo模板因为缺少色值和技术约束，输给了指定 #2D5016 + no gradients 的对手。

#### G2：完整品牌身份包
> 来源：苍何 awesome-gpt-image-2。适用于品牌从0到1的完整VI交付。

```
为[业务名]交付一套完整品牌身份系统。

输入信息：
业务描述：[一句话说明]
行业：[行业]，目标受众：[描述]
品牌个性：[5个关键词]
希望触发的感受：[信任/兴奋/奢华/亲近/力量]

请输出：
1. Logo概念：3-5个完全不同的方向，每个说明视觉理念、形状语言、象征意义、字体方向
2. 配色系统：主色+辅助色+强调色+中性色，附HEX代码和使用规则
3. 字体系统：标题+正文+强调字体，字号层级和免费替代方案
4. 应用触点：名片、App图标、网站首页、社媒模板、广告牌上的应用效果
5. 品牌规则：3条永远不要打破的核心规则
6. 禁用规则："不要怎么用"的明确清单

设计语言：[现代极简/科技品牌/奢华编辑]，主色[颜色+HEX]，大量留白。
输出：结构化品牌手册，任何设计师或AI工具都能在10分钟内理解并复用。
```

#### G3：品牌包络产品广告
> 来源：苍何 awesome-gpt-image-2。同一品牌下替换不同产品时，视觉世界保持一致。

```
PHASE 1 / ANCHOR：用 2 行描述[品牌身份]，包括调色板、材质、光影和情绪。
PHASE 2 / INJECT：把[产品]放入这个品牌世界中，产品要服从品牌气质和环境语言。
PHASE 3 / FORMAT：指定[输出格式]，例如 hero 图、方形广告、竖版 story 或电商头图。
PHASE 4 / SIGNATURE：加入[品牌元素]，例如颗粒、阴影、叠加纹理、包装符号或图形边框。

目标：同一品牌下替换不同产品时，视觉世界保持一致，广告图仍有明确主角和商业质感。
```

---

### 模板 H：等轴微缩场景（Isometric Miniature）

```
A 45° top-down isometric miniature 3D scene of a [SCENE THEME]
diorama on a wooden display base.
Soft refined PBR textures, realistic materials,
clean unified composition, minimalistic aesthetics.
Tiny props integrated into the architecture: [3 SPECIFIC ELEMENTS].
Studio softbox lighting, subtle ambient occlusion,
pastel color palette dominated by [COLOR1] and [COLOR2].
Square 1:1 frame, centered subject, plenty of negative space.
```

---

### 模板 I：创意概念（Creative Concepts）

#### I1：复古交易卡
```
A premium holographic trading card, vertical 3:4 layout.
Center: a [SUBJECT] in dynamic pose, vibrant cinematic lighting.
Border: ornate gold filigree with rune-like icons in four corners.
Top banner reads "[RARITY]" in bold serif caps.
Bottom panel: name plate "[CHARACTER NAME]", three small stat icons
(power / speed / magic) with numeric values.
Holographic foil effect, slight grain, studio backdrop.
```

#### I2：动作人偶吸塑包装
```
A stylized action figure of [SUBJECT] sealed inside a premium
plastic blister pack, photographed straight-on.
The cardboard backing is glossy with a bold header reading
"[BRAND / NAME]" in oversized sans-serif caps and a smaller
tagline "[TAGLINE]".
The figure is posed upright with [ACCESSORY 1] and [ACCESSORY 2]
slotted into molded compartments next to it.
Studio product photography, soft top lighting,
clean off-white background, subtle reflection on the floor.
```

#### I3：360° 全景
```
A 360° equirectangular panoramic photograph of [LOCATION],
aspect ratio 2:1.
The horizon is perfectly level across the middle of the frame.
Foreground (bottom 1/3): [具体前景元素].
Mid-ground (middle 1/3): [建筑/人物/场景].
Background (top 1/3): [天空/远景].
Lighting: natural [TIME OF DAY] sun, soft atmospheric haze.
No fish-eye distortion at the poles, ready for VR projection.
```

#### I4：漫画条（Comic Strip）
```
Create a short vertical comic-style reel with [N] equal-sized panels.
Panel 1: [场景 + 动作]
Panel 2: [场景 + 动作]
Panel 3: [场景 + 动作]
Panel 4: [场景 + 动作]
Style: clean line art, flat colors, consistent character design
across all panels. Each panel should read as a clear narrative beat.
```

#### I5：概念产品研发拆解板
> 来源：苍何 awesome-gpt-image-2。这是一种**多阶段叙事性构图**——不是单张成品渲染，而是从灵感→分析→迭代→验证→规格的完整研发故事。

```
为[产品/家具/装置]生成一张完整的概念产品研发拆解板，而不是单张成品渲染图。

核心概念：
把[灵感来源，如揉皱纸团/贝壳/折纸/机械结构]转译成[产品类型]。
设计哲学：[一句话说明功能与情绪，例如"把受控混乱转化为高舒适度座椅"]。

画面结构：
中心：高质量 hero render，展示最终产品的主要形态、材质和比例。
左侧：观察与形态分析，包含灵感图、轮廓提取、结构线、折痕/纹理/受力方向标注。
中部：形态迭代过程，展示从原始形态到产品外壳的 3-5 个演化步骤。
下方：人体工学或使用场景验证，包含尺寸、角度、使用姿态和关键功能说明。
右侧：结构集成与材料方案，展示内部骨架、外壳、软垫/面料/连接件等分层拆解。
底部：最终材质、表面纹理、颜色方案和关键规格表。

视觉风格：
工业设计提案板，干净白底或浅灰背景，技术图纸 + 产品摄影混合风格，
细线标注，清晰标题，真实阴影，材质细节可见。

约束：
不要只画一个漂亮产品；必须展示分析、迭代、人体工学、结构、材料和规格。
不要让文字挤满画面；每个阶段只保留短标题和关键标签。
产品外形应保留[灵感来源]的识别特征，但必须看起来可制造、可使用。
```

#### I6：水墨双重曝光人物海报
> 来源：苍何 awesome-gpt-image-2。适合个人IP、品牌主理人、运动员的高级人物海报。

```
生成一张[人物/角色/品牌主理人/运动员]的水墨双重曝光人物海报。
画幅：9:16 竖版，高级电影海报构图。
主体结构：
- 上半区：放大的人物头部、面部轮廓或半身剪影，形成最强识别锚点。
- 中下区：同一人物的全身或半身主体，姿态为[站姿/动作姿态/凝视镜头]。
- 剪影内部：融合[关键场景]、[象征物]、[叙事片段]、[环境纹理]，形成双重曝光叙事。
视觉连接：用云雾、水墨扩散、飞白边缘、负空间和柔和明暗过渡，把上方剪影、内部拼贴和下方主体连成一条从上到下的视觉动线。
风格：东方水墨美学 + 写实电影感，克制、高级、留白充足，层次丰富但不杂乱。
文字：可加入[标题/姓名/短句]，必须少量、可读、像海报题签而不是信息图说明。
约束：不要硬拼贴，不要把背景塞满，不要廉价武侠特效，不要复制真实海报版式，不要让剪影和主体互相抢焦点。
输出：海报级完成图，主体清晰，水墨边缘自然，叙事元素与人物身份强相关。
```

#### I7：自然科普海报（Apple 风格）
> 来源：苍何 awesome-gpt-image-2。适合科普内容、自然博物馆、教育类视觉。

```
生成一张 9:16 竖版高级科普海报，Apple Keynote 产品发布风格。

画面结构：
顶部左侧：中文大标题 [{物种名}]，副标题 [{一句定位}]，细短横线，英文名 [{英文物种名}]，分布信息。
中部：超高清、真实、强烈立体感的 {物种名}，占画面 50%-70%。白色背景，可保留少量承托物（树枝/岩石/雪地），真实阴影。
底部：四个极简信息栏目，细线 icon + 彩色小标题 + 1-3行短说明，栏目间极细浅灰竖线分隔。
最底部：一句灰色小字总结。

设计原则：
- 主体极度放大，最强视觉中心
- 纯白/极浅灰白渐变背景，大量留白
- 不使用圆角卡片、厚边框、大面积装饰图形
- 文字像高端发布会视觉，标题巨大，副标题克制

禁止项：不要淡黄色旧纸背景、复杂信息图网格、圆角卡片、儿童科普风、卡通风。
```

#### I8：品牌触点系统视觉板
> 来源：苍何 awesome-gpt-image-2。不是单张海报，而是一套完整品牌应用展示——适合品牌提案、VI汇报。

```
为[品牌名]生成一张高端品牌触点系统视觉板。

品牌定位：[行业/生活方式/产品品类]
核心气质：[关键词1]、[关键词2]、[关键词3]
主视觉场景：[核心产品/服务/体验]，放在[材质表面/空间场景]中。

触点系统必须包含：
- 主产品 hero shot
- 包装盒 / 手提袋 / 杯子 / 标签 / 贴纸 / 封签等品牌物料
- 菜单卡 / 价目表 / 小型排版样张
- 生活方式场景或用户使用片段
- 配色、字体、图形语言在不同触点上的统一应用

设计语言：[现代极简/日式留白/奢华编辑/科技品牌]，主色[颜色]，辅助色[颜色]，大量留白，细腻材质，真实阴影。
构图：像顶级设计机构提案页，主视觉最突出，辅助物料层级清楚，整体有品牌系统感。

约束：不要只生成一个 logo；不要把所有物料挤成杂乱拼贴；不要使用随机乱码文字；不要让各触点风格割裂。
```

#### I9：角色动作分解参考表
> 来源：苍何 awesome-gpt-image-2。适合动画/舞蹈/游戏动作参考，4×4网格结构化动作序列。

```
生成一张[角色/人物]动作分解参考表。
风格：[黑白线稿/3D 灰阶/漫画分镜/教学图]，背景纯净。
版式：4×4 网格，共 16 个等尺寸面板，细线分隔，每格左上角编号 1-16。

角色一致性：所有面板使用同一角色，保持脸型、服装、比例和发型一致。
每格结构：
- 顶部：动作标题
- 中央：完整身体动作姿态
- 底部：3-4 行动作说明
- 叠加：方向箭头、旋转箭头或运动轨迹线

动作序列：[从基础站姿到结束动作的完整步骤]
约束：不要复杂背景，不要新增角色，不要彩色干扰，不要改变角色身份。
输出：清晰可读、可用于动画/舞蹈/游戏动作参考的角色动作表。
```

#### I10：参考图转 3D 收藏玩具
> 来源：苍何 awesome-gpt-image-2。适合将人物照片转为高端潮玩/收藏品形象。

```
将输入照片转换为高端 3D 收藏玩具形象。

身份保持：保留原始人物/角色的脸部身份、主要发型、表情气质和服装识别点。
造型比例：大头设计，五官轻微夸张，身体比例玩具化，但整体仍保持高级设计感。
材质：哑光 vinyl / resin / collectible figure finish，皮肤和服饰材质要有细节。
灯光与背景：柔和棚拍光，干净背景，[黑色/白色/品牌色]，主体居中，轮廓清晰。
质感：超清锐度，真实材质反射，premium designer toy aesthetic。

约束：不要改变身份，不要廉价塑料感，不要多角色，不要复杂背景，不要文字水印。
输出：一张完整的高端收藏玩具渲染图。
```

---

### 模板 J：编辑工作流（Edit）

**核心原则**：明确分为 Change（什么改变）和 Preserve（什么保持不变）。每次编辑都要重复不变量清单，防止漂移。

#### J1：风格迁移
```
Use the same style from the input image and generate [NEW SUBJECT].
Preserve: palette, texture, brushwork, film grain, composition framing.
Change: only the subject/content.
```

#### J2：局部修改
```
Change: replace [SPECIFIC ELEMENT] with [NEW ELEMENT].
Preserve: keep the subject's face, pose, clothing, and lighting
exactly the same as the input.
```

#### J3：光线/天气变换
```
Change: transform the lighting to [NEW LIGHTING CONDITION].
Preserve: identity, geometry, camera angle, object positions,
all physical elements unchanged.
```

#### J4：多图合成
```
Place the [ELEMENT] from the second image into the setting of image 1,
[POSITION DESCRIPTION].
Use the same style of lighting, composition and background.
Do not change anything else in image 1.
```

#### J5：虚拟试穿
```
Edit the image to dress the person using the provided clothing images.
Do not change face, facial features, skin tone, body shape, pose,
or identity in any way.
Preserve exact likeness, expression, hairstyle, and proportions.
Replace only the clothing, fitting the garments naturally to
the existing pose and body geometry with realistic fabric behavior.
Match lighting, shadows, and color temperature to the original photo
so the outfit integrates photorealistically.
Do not change the background, camera angle, framing, or image quality.
```

#### J6：室内设计替换
```
In this room photo, replace ONLY [SPECIFIC ELEMENT] with [NEW ELEMENT].
Preserve camera angle, room lighting, floor shadows, and surrounding objects.
Keep all other aspects of the image unchanged.
Photorealistic contact shadows and [MATERIAL] texture.
```

#### J7：产品提取（透明背景）
```
Extract the [PRODUCT] from this image and place it on a clean,
transparent background.
Preserve the exact shape, color, texture, and details of the product.
Clean edges, no color fringing, no background remnants.
Studio-quality lighting with subtle shadow beneath.
```

#### J8：草图→渲染
```
Turn this drawing into a photorealistic image.
Preserve the exact layout, proportions, and perspective.
Choose realistic materials and lighting consistent with the sketch intent.
Do not add new elements or text.
```

#### J9：图片翻译（本地化）
```
Translate the text in this image to [TARGET LANGUAGE].
Do not change any other aspect of the image.
Preserve typography style, placement, spacing, and hierarchy.
Translate verbatim and accurately, with no extra words.
```

#### J10：服装/产品替换
```
Edit the image to replace the [ORIGINAL PRODUCT] with [NEW PRODUCT].
Do not change the person's face, facial features, skin tone,
body shape, pose, or identity.
Preserve exact likeness, expression, hairstyle, and proportions.
Fit the new product naturally to the existing pose with realistic behavior.
Match lighting, shadows, and color temperature to the original.
```

---

### 模板 K：概念插画 / 场景卡片

> ⚠️ **重要**：概念插画场景**核心是创意叙事，不是参数堆砌**。
> 盲评结果：过度结构化的插画prompt比简洁原版差 0.6-1.0 分。
> 保持画面感和叙事性，不要列出构图/色彩/质感参数。

#### K1：场景卡片（带文字）
```
[插画类型] illustration: [核心场景描述，1-2句话].
[Mood/氛围，一个短句].
Style: [视觉风格关键词，2-3个].

Include ONLY this text: "[要出现的文字]"
```

**原则**：让模型自己决定构图、配色、光线。你只描述"画什么"和"什么感觉"。

#### K2：故事场景（无文字）
```
A [风格] illustration of [SCENE].
[主体 + 动作].
Mood: [情绪].
```

**极致简洁**。2-3句话足够。模型会自动补全所有视觉细节。

**反面教材（不要这样写）**：
```
❌ Create a holiday card illustration.
❌ Scene: [详细场景描述，包括主体、动作、环境、细节].
❌ The scene suggests [情感/叙事暗示].
❌ Mood: [情绪形容词1], [情绪形容词2], [情绪形容词3].
❌ Style: [视觉风格描述], [光线], [质感], [构图], [品质].
❌ Constraints: Original artwork only. No trademarks. No watermarks. No logos.
```
→ 盲评结果：这种写法比简洁prompt差 0.6-1.0 分。模板化描述杀死了插画需要的灵动性。

---
