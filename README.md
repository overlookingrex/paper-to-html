# Paper to HTML

Turn dense research papers into polished, Apple-inspired, single-file `index.html` explainers with Chinese-first narration, full LaTeX support, reproducibility-oriented experiment breakdowns, and sharp reviewer-style commentary.

This repository contains a Codex skill designed for people who want more than a shallow paper summary. It aims to produce a study-grade HTML page that is visually refined, technically faithful, and useful for both understanding and partial reproduction.

## Why People Like It

Most paper prompts produce:

- a short abstract rewrite
- a few contribution bullets
- vague opinions
- almost no reproducibility detail

`paper-to-html` pushes much further:

- motivation is explained clearly
- formulas and derivations are preserved
- experiments are reconstructed systematically
- baselines and ablations are organized cleanly
- critique is specific and reviewer-like
- the final result is a shareable standalone HTML page

## What It Produces

When triggered, the skill tells Codex to generate:

- one complete `index.html`
- Chinese-first technical exposition
- Apple-style visual hierarchy and interaction
- full LaTeX support for block and inline math
- detailed experiment and appendix-based reconstruction
- results, baselines, insights, and limitations
- a genuinely sharp reviewer-style commentary section

## Best Use Cases

- arXiv papers
- conference papers with appendices
- method / system / model papers with equations and experiments
- personal research notes you want to keep as polished webpages
- paper-reading groups that want something more visual than markdown

## Not The Right Tool For

This skill is usually the wrong choice when you only need:

- a short paper summary
- a markdown note
- a slide deck
- a React or Vue multi-file project
- a non-academic content page

## Quick Start

### 1. Install the skill

Copy the `paper-to-html` folder into your Codex skills directory:

- Windows: `C:\Users\<you>\.codex\skills\`
- macOS/Linux: `~/.codex/skills/`
- If `CODEX_HOME` is set: `$CODEX_HOME/skills/`

Final layout:

```text
~/.codex/skills/paper-to-html/SKILL.md
```

### 2. Trigger it in Codex

```text
$paper-to-html
把这篇论文转成单文件 index.html，重点讲清楚研究动机、数学建模、实验设计、结果分析和 reviewer 式评论。
```

### 3. Give it strong source material

Best inputs:

- the full PDF
- an arXiv link plus appendix
- pasted sections with figures/tables
- any extra reproduction notes you already have

## Example Prompts

More examples live in [examples/prompts.md](./examples/prompts.md).

Basic:

```text
$paper-to-html
把这篇论文做成苹果官网风格的单文件 HTML 页面。中文为主，公式支持 LaTeX，实验部分尽量写到接近可复现。
```

Reproducibility-focused:

```text
$paper-to-html
请深度解读这篇论文并输出完整 index.html。
要求：
- 尽量从 appendix 提取训练超参数、数据处理、prompt、评测设置
- 关键实验表格尽量完整还原
- 缺失的复现关键信息明确标注
```

## What Makes The Output Better

The skill is opinionated in a useful way. It pushes Codex to:

- explain the paper in layers: intuition first, formalism second, implementation details third
- preserve notation and mathematical coherence instead of flattening everything into prose
- extract experiment details from appendices rather than ignoring them
- distinguish paper claims from reviewer commentary
- keep the deliverable as one polished file instead of a scattered scaffold

## Repository Layout

```text
paper-to-html/
|-- README.md
|-- LICENSE
|-- RELEASE_NOTES.md
|-- examples/
|   `-- prompts.md
`-- paper-to-html/
    |-- SKILL.md
    `-- agents/
        `-- openai.yaml
```

## Demo Ideas For Your GitHub Page

To make the repo easier to adopt and more shareable, add these when you publish:

- one screenshot of a generated page hero section
- one screenshot of a math-heavy section
- one screenshot of the experiment comparison section
- one real before/after example: raw paper vs generated page

If you want, I can help generate these assets next.

## Tips For Best Results

- Give Codex the appendix whenever possible.
- If the paper has key figures or tables, provide the PDF rather than a scraped abstract page.
- If reproducibility matters, explicitly ask for hyperparameters, prompts, datasets, and evaluation settings.
- If you want a calmer aesthetic, say so.
- If figures cannot be embedded, ask for labeled placeholders.

## Trigger Examples

Requests that should activate the skill:

- "把这篇论文做成苹果官网风格的单文件 HTML 页面。"
- "Use `$paper-to-html` to turn this paper into a polished `index.html`."
- "请深度解读这篇论文，网页化展示公式、实验、结论和 reviewer 评论。"

Requests that usually should not activate it:

- "帮我总结一下这篇论文的 abstract。"
- "把这篇论文改写成 5 页 slides。"
- "给我一个 React 项目来展示论文内容。"

## FAQ

### Does it only work for ML papers?

No. It is strongest on papers with equations, experiments, and appendix detail, but it can also work for many CS, AI, systems, HCI, and quantitative research papers.

### Does it generate a full website project?

No. By design, it generates one complete `index.html` unless the user explicitly asks for something else.

### Does it require figures to be locally available?

No. If figures cannot be embedded directly, the skill instructs Codex to create explicit, labeled placeholders so they can be swapped later.

### Does it support inline LaTeX properly?

That is one of the core constraints. The skill explicitly tells Codex to preserve inline math and avoid awkward line breaks.

## Roadmap

- add a screenshot-based showcase section
- add example outputs for one classic paper and one recent LLM paper
- add variants for calmer visual design vs more animated visual design
- add a companion skill for converting the generated HTML into deployable static pages

## Contributing

Issues and pull requests are welcome, especially for:

- stronger trigger wording
- tighter HTML output constraints
- better math-rendering guidance
- stronger reproducibility checklists
- more example prompts across different paper genres
- better multilingual defaults

## License

MIT. See [LICENSE](./LICENSE).
