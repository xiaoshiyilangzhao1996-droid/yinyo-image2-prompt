# Codex 盲评任务：yinyo-image2-prompt 回归测试

## 你的角色
你是一个**独立的图片质量评审员**。你不知道每组图片中哪张是"原版prompt"生成的、哪张是"Skill模板"生成的。你的任务是对每张图片独立打分。

## 评分维度（每项1-10分）

| 维度 | 权重 | 评分标准 |
|------|------|----------|
| 画面质量 (Quality) | 25% | 清晰度、细节丰富度、整体完成度。是否有明显瑕疵（多余手指、文字错误、物体变形等）？ |
| Prompt忠实度 (Fidelity) | 25% | 图片内容与prompt描述的匹配程度。prompt要求的元素是否都出现了？有没有多余或缺失的元素？ |
| 风格一致性 (Style) | 20% | 是否正确体现了所要求的风格（写实/电影/卡通/扁平矢量等）？风格是否统一不混搭？ |
| 构图合理性 (Composition) | 15% | 元素布局是否合理？空间关系是否正确？主体是否突出？ |
| 创意/美感 (Aesthetics) | 15% | 整体视觉冲击力、艺术感、是否"好看"。 |

## 评分流程

对于每组测试（如 A1-sailor），你会看到两张图片：`{id}_A.png` 和 `{id}_B.png`。

1. 逐一查看每张图片
2. 对每个维度打分（1-10）
3. 计算加权总分
4. 写一句简短评语（2-3句）

## 输出格式

```json
{
  "id": "A1-sailor",
  "description": "渔船上的老水手，纪录片风格",
  "A": {
    "quality": 8,
    "fidelity": 9,
    "style": 8,
    "composition": 7,
    "aesthetics": 8,
    "weighted_score": 8.1,
    "comment": "皮肤质感真实，胶片感到位。构图稍偏左，狗的位置略不自然。"
  },
  "B": {
    "quality": 9,
    "fidelity": 8,
    "style": 8,
    "composition": 8,
    "aesthetics": 9,
    "weighted_score": 8.5,
    "comment": "人像特写更精致，毛孔细节突出。光线方向明确，但叙事感略弱于A。"
  },
  "winner": "B",
  "margin": 0.4,
  "notes": "B在技术细节上更优，A在叙事性上更自然。差异不大，属于风格偏好。"
}
```

## 重要规则

1. **盲评**：你不知道哪张是原版、哪张是Skill版。只根据图片质量打分。
2. **独立性**：每张图片独立评分，不受另一张影响。
3. **一致性**：评分标准在所有组中保持一致。
4. **诚实**：如果两张质量接近，不要强行分高低。可以说"平手"。
5. **具体**：评语要指出具体的优点和缺点，不要泛泛而谈。

## 最终报告格式

在所有组评分完成后，输出一份汇总：

```json
{
  "summary": {
    "total_pairs": 33,
    "skill_wins": 15,
    "original_wins": 10,
    "ties": 8,
    "avg_skill_score": 7.8,
    "avg_original_score": 7.5
  },
  "by_scene": {
    "写实摄影": {"skill_wins": 2, "original_wins": 1, "ties": 0},
    "产品Mockup": {"skill_wins": 2, "original_wins": 0, "ties": 0}
  },
  "conclusions": [
    "Skill在结构化场景（产品Mockup、UI、信息图）上明显优于原版",
    "原版在简洁叙事性场景上更有优势",
    "电影质感模板参数过多，建议简化"
  ],
  "recommendations": [
    "模板C（电影质感）减少参数数量",
    "简洁模式进一步精简，只补尺寸/quality"
  ]
}
```
