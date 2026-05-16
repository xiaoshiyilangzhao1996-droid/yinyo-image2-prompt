## 七、4 大进阶技巧

### 技巧 1：用约束控制元素数量
多元素场景可能过度渲染，末尾加：
```
Constraints: exactly [N] elements, no extra props,
no additional text beyond what's specified above.
```
→ 正面约束比负面提示词在 gpt-image-2 上稳定得多。

### 技巧 2：用 Seed 复现构图
```python
img = client.images.generate(
    model="gpt-image-2",
    prompt=PROMPT,
    size="1024x1536",
    quality="high",
    extra_body={"seed": 20260421},
)
```
→ 固定 seed + 固定 prompt = 跨次生成保持构图、光线、角色特征一致。

### 技巧 3：生产级分辨率工作流
| 阶段 | 目标 | 分辨率 | n | 预算 |
|------|------|--------|---|------|
| 概念探索 | 找方向 | 1024×1024 | 4 | 10% |
| 构图迭代 | 锁定主体布局 | 1024×1536 | 2 | 25% |
| 风格收敛 | 确定光线色彩 | 1024×1536 | 1 | 20% |
| 文字精修 | edit 微调 | 1024×1536 | 1 | 15% |
| 最终输出 | 4K 放大 | 2048×3072 | 1 | 30% |

→ 成本降 60%，质量通过率从 40% → 85%+。

### 技巧 4：迭代而非过载
从干净基础 prompt 开始，用小的单次修改跟进：
- `"make lighting warmer"`
- `"remove the extra tree"`
- `"shift the subject to the left third"`
- `"same style as before, but change the background to..."`

---

## 八、6 大常见陷阱（每次生成前扫一遍）

| 陷阱 | 错误做法 | 正确做法 |
|------|----------|----------|
| 1. 塞进一个长句 | 一段话糊成一团 | 分段：场景→主体→细节→光线→约束 |
| 2. 冲突风格 | "photorealistic" + "cartoon" | 只选一个主风格 |
| 3. 负面提示词 | "no watermark, no text" | 改用正面约束 |
| 4. 忽略镜头参数 | 不写焦距和光圈 | 明确指定，有物理效果 |
| 5. 文字不用引号 | 直接写文字 | `"..."` 包裹 |
| 6. 编辑不说清变与不变 | 只说"改背景" | `Change: ...` / `Preserve: ...` |

---
