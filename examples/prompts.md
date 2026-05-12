# Example Prompts

## Basic

```text
$paper-to-html
把这篇论文转成单文件 index.html。请重点讲清楚研究动机、数学建模、实验设计、结果分析和你的评论。
```

## With arXiv Link

```text
Use $paper-to-html on this paper:
https://arxiv.org/abs/xxxx.xxxxx

Requirements:
- Chinese-first explanation
- full LaTeX rendering
- detailed experiment section
- reviewer-style critique
```

## Reproducibility Focus

```text
$paper-to-html
请把这篇论文做成完整 index.html，特别关注可复现性。

要求：
- 尽可能从 appendix 提取训练超参数、数据处理、prompt、评测设置
- 关键实验表格尽量完整还原
- 缺失的复现关键信息要明确标注
```

## Minimal Motion

```text
$paper-to-html
把这篇论文做成苹果风格网页，但风格克制一些，少动画，重内容密度和可读性。
```

## Figure Placeholder Preference

```text
$paper-to-html
如果原论文图片无法直接嵌入，请保留带图号和标题的占位符，方便我后续检索替换。
```
