# yinyo-image2-prompt v1.0.0 回归测试报告

> 测试时间：2026-05-06 13:05
> 测试方法：从调研源中选取已验证能生成高质量图片的实际prompt，用skill模板重写，逐条对比

---

## 测试用例

### TC-1: iPhone街拍（awesome-gpt-image 仓库，社区验证✅）

**原版prompt**（简洁，已被验证生成高质量图片）：
```
Amateur iPhone photo at Apple Park during the iPhone 20 keynote,
Tim Cook presenting on stage. Shot from the crowd at a distance
```

**Skill模板A2输出**：
```
Amateur iPhone photo of Tim Cook presenting on stage at Apple Park
during the iPhone 20 keynote.
Shot from the crowd at a distance, natural indoor lighting, no flash.
The image should look like a very authentic life slice captured
by someone in the audience.
```

**对比分析**：
| 维度 | 原版 | Skill版 |
|------|------|---------|
| 简洁度 | ✅ 2句话，精炼 | ❌ 膨胀到5句话 |
| 核心信息密度 | ✅ 高（场景+人物+镜头全在一句里） | ⚠️ 被模板结构稀释 |
| 可用性 | ✅ 直接可用 | ✅ 可用但冗余 |

**结论**：⚠️ **Skill过度结构化简单场景**。原版之所以好，恰恰因为简洁。模板把2句话膨胀成5句，没有增加质量。

**修复方向**：增加"简洁模式"——当用户描述已经足够具体时，不要强行套模板。

---

### TC-2: 写实人像（OpenAI官方Cookbook，权威✅）

**原版prompt**（OpenAI Cookbook验证）：
```
Create a photorealistic candid photograph of an elderly sailor
standing on a small fishing boat. He has weathered skin with
visible wrinkles, pores, and sun texture, and a few faded
traditional sailor tattoos on his arms. He is calmly adjusting
a net while his dog sits nearby on the deck. Shot like a 35mm
film photograph, medium close-up at eye level, using a 50mm lens.
Soft coastal daylight, shallow depth of field, subtle film grain,
natural color balance. The image should feel honest and unposed,
with real skin texture, worn materials, and everyday detail.
No glamorization, no heavy retouching.
```

**Skill模板A1输出**：
```
Photorealistic medium close-up portrait of an elderly man with
weathered skin, visible wrinkles, and faded sailor tattoos.
Wearing work clothes, standing on a small fishing boat.
Shot on a 35mm full-frame camera with a 50mm f/1.4 lens,
shallow depth of field, soft coastal daylight from camera left,
3200K warm color temperature.
Natural skin texture with visible pores, sharp focus on eyes,
slight film grain, no smoothing or beauty filter.
Vertical 4:5 framing.
```

**对比分析**：
| 维度 | 原版 | Skill版 |
|------|------|---------|
| 叙事性 | ✅ 有故事（adjusting a net, dog nearby） | ❌ 只有静态描述 |
| 情绪引导 | ✅ "honest and unposed" | ❌ 缺失 |
| 场景丰富度 | ✅ 船+网+狗+海光 | ⚠️ 只有船 |
| 材质细节 | ✅ "worn materials, everyday detail" | ⚠️ 只有皮肤 |
| 镜头参数 | ⚠️ 有但缺光圈 | ✅ 更精确(f/1.4) |
| 约束 | ✅ "No glamorization, no heavy retouching" | ⚠️ "no smoothing or beauty filter" |

**结论**：⚠️ **Skill模板丢失了叙事性和情绪引导**。原版像在讲一个故事（老水手在船上理网，狗趴在旁边），skill版变成了标准棚拍参数。原版的"像描述一张正在被拍下的真实照片"精神，skill模板反而没体现出来。

**修复方向**：模板A需要区分"场景人像"和"棚拍人像"。场景人像需要叙事、动作、环境细节。

---

### TC-3: 电影质感（PixVerse指南，社区验证✅）

**原版prompt**：
```
Generate a cinematic portrait of a solitary figure standing
in an intense orange-to-red gradient environment. Strong silhouette
lighting from behind, deep shadow contrast, reflective glossy floor
mirroring the figure. Symmetrical composition, minimal set design,
no background clutter. The mood is contemplative and powerful,
like a still from a Denis Villeneuve film. Aspect ratio 16:9.
```

**Skill模板C输出**：
```
A cinematic still from an imaginary drama film,
shot on Kodak Vision3 500T 35mm film stock.
The frame shows a solitary figure standing in an intense
orange-to-red gradient environment.
Color palette: orange-to-red gradient with strong silhouette
lighting from behind, deep shadow contrast,
reflective glossy floor mirroring the figure,
organic film grain, anamorphic 2.39:1 widescreen aspect ratio.
Camera: 40mm lens at f/2, deep focus on the subject's face.
Mood: contemplative and powerful, inspired by the visual language of
Denis Villeneuve.
Symmetrical composition, minimal set design, no background clutter.
```

**对比分析**：
| 维度 | 原版 | Skill版 |
|------|------|---------|
| 结构 | ✅ 简洁有效 | ✅ 更详细 |
| 镜头参数 | ❌ 无 | ✅ 40mm f/2 |
| 胶片规格 | ❌ 无 | ✅ Kodak Vision3 500T |
| 色调描述 | ✅ "orange-to-red gradient" | ✅ 保留 |
| 特定视觉元素 | ✅ "reflective glossy floor" | ✅ 保留 |
| 对称构图 | ✅ "symmetrical composition" | ✅ 保留 |
| 简洁度 | ✅ 精炼 | ⚠️ 略膨胀 |

**结论**：✅ **Skill版增加了有价值的镜头和胶片参数**。但稍有膨胀。Skill版在技术层面优于原版，艺术层面持平。

---

### TC-4: Logo设计（OpenAI官方Cookbook，权威✅）

**原版prompt**：
```
Create an original, non-infringing logo for a company called
Field & Flour, a local bakery. The logo should feel warm, simple,
and timeless. Use clean, vector-like shapes, a strong silhouette,
and balanced negative space. Favor simplicity over detail so it
reads clearly at small and large sizes. Flat design, minimal strokes,
no gradients unless essential. Plain background. Deliver a single
centered logo with generous padding. No watermark.
```

**Skill模板G输出**：
```
Create an original, non-infringing logo for a company called
"Field & Flour", a local bakery.
The logo should feel warm, simple, and timeless.
Use clean, vector-like shapes, a strong silhouette,
and balanced negative space.
Favor simplicity over detail so it reads clearly at small and large sizes.
Flat design, minimal strokes, no gradients unless essential.
Plain background. Deliver a single centered logo with generous padding.
No watermark.
```

**对比分析**：✅ **完全一致**。Skill模板G完美覆盖了OpenAI官方推荐。

---

### TC-5: 动作人偶吸塑包装（apiyi.com社区，社区验证✅）

**原版prompt**：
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

**Skill模板I2输出**：与原版完全一致。

**结论**：✅ **完美覆盖**

---

### TC-6: 3D Holiday Card（OpenAI官方Cookbook，权威✅）

**原版prompt**：
```
Create a Christmas holiday card illustration.
Scene: a cozy Christmas scene with an old teddy bear sitting inside
a keepsake box, slightly worn fur, soft stitching repairs, placed
near a window with falling snow outside. The scene suggests the
child has grown up, but the memories remain.
Mood: Warm, nostalgic, gentle, emotional.
Style: Premium holiday card photography, soft cinematic lighting,
realistic textures, shallow depth of field, tasteful bokeh lights,
high print-quality composition.
Constraints: Original artwork only, No trademarks, No watermarks, No logos.
Include ONLY this card text (verbatim): "Merry Christmas — some memories never fade."
```

**Skill版输出**：❓ **没有对应模板**。最接近的是模板D（Pixar 3D）和模板I（创意概念），都不完全匹配。

**结论**：❌ **缺少"概念插画/场景卡片"模板**。这类需求（节日卡片、故事场景、情感插画）在公众号配图中很常见。

---

### TC-7: RAW质量地铁站（awesome-gpt-image仓库，社区验证✅）

**原版prompt**：
```
Create a completely RAW quality, unprocessed, unedited image
with full iPhone camera quality. A subway station in USA,
a momentary blur. The subway is in motion. In front of the subway,
there is an elderly woman and man.
```

**Skill模板A4输出**：
```
Create a completely RAW quality, unprocessed, unedited image
with full iPhone camera quality.
A subway station in USA, the subway in motion.
In front of the subway, an elderly woman and man.
Characters wearing everyday clothes: [具体服装].
No internet celebrity styling. Faces and postures must look like
real pedestrians, not overly polished.
Environment must include real subway elements: [3-5个真实细节].
```

**对比分析**：
| 维度 | 原版 | Skill版 |
|------|------|---------|
| 诗意感 | ✅ "a momentary blur" | ❌ 丢失 |
| 简洁度 | ✅ 4句话 | ❌ 膨胀到8句 |
| 氛围 | ✅ 有电影般的瞬间感 | ⚠️ 变成了清单 |

**结论**：⚠️ **Skill模板丢失了原版的诗意简洁**。"a momentary blur" 这种有画面感的描述被模板结构压平了。

---

### TC-8: 信息图 — 咖啡机（OpenAI官方Cookbook，权威✅）

**原版prompt**：
```
Create a detailed Infographic of the functioning and flow of
an automatic coffee machine like a Jura. From bean basket, to
grinding, to scale, water tank, boiler, etc. I'd like to understand
technically and visually the flow.
```

**Skill模板F输出**：过于复杂，增加了sections、color palette、typography等要求，但原版只需要简洁的图解请求。

**结论**：⚠️ **Skill模板过度工程化简单信息图需求**。原版的简洁直接反而更好。

---

## 总结：通过率统计

| 测试结果 | 数量 | 用例 |
|----------|------|------|
| ✅ 完全覆盖 | 3/8 | TC-4 Logo, TC-5 人偶, TC-3 电影 |
| ⚠️ 部分覆盖（有差距） | 4/8 | TC-1 街拍, TC-2 人像, TC-7 RAW, TC-8 信息图 |
| ❌ 缺失覆盖 | 1/8 | TC-6 节日卡片 |

**总通过率：37.5%（3/8）**

---

## 核心问题诊断

### 问题1：过度结构化（影响4个用例）
- Skill模板把所有场景都往"结构化分段"里塞
- 但很多高质量prompt之所以好，恰恰因为简洁
- **修复**：增加"简洁模式"判断逻辑

### 问题2：丢失叙事性（影响2个用例）
- 模板A1只有"静态参数"，没有"故事和动作"
- 原版的"adjusting a net, dog nearby, honest and unposed"被模板压平
- **修复**：场景人像模板需要叙事引导

### 问题3：缺少场景卡片模板（影响1个用例）
- 节日卡片、故事场景、情感插画没有对应模板
- **修复**：增加"概念插画/场景卡片"模板

### 问题4：缺少编辑工作流细节（从调研中发现）
- 虚拟试穿、室内设计替换、产品提取等高级编辑模式没有详细模板
- **修复**：扩展模板J

---

## 修复计划

1. **增加场景判断前置逻辑**：先判断用户输入的复杂度，决定用"简洁模式"还是"完整模板"
2. **重写模板A**：拆分为A1棚拍人像 + A2场景人像（含叙事）+ A3 iPhone快照 + A4胶片 + A5 RAW纪实
3. **增加模板K**：概念插画/场景卡片（节日卡、故事场景、情感插画）
4. **扩展模板J**：增加虚拟试穿、室内替换、产品提取、多图合成的详细prompt
5. **增加"简洁模式"**：当用户描述已经足够具体时，不要强行套模板，只做优化和补全
