# Paper to HTML

> Turn dense research papers into polished, Apple-inspired, single-file `index.html` explainers with Chinese-first narration, full LaTeX support, reproducibility-oriented experiment breakdowns, and sharp reviewer-style commentary.

![Skill](https://img.shields.io/badge/Codex-Skill-black)
![Output](https://img.shields.io/badge/output-single--file%20index.html-blue)
![Focus](https://img.shields.io/badge/focus-paper%20understanding%20%2B%20reproducibility-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

`paper-to-html` is a Codex skill for people who want more than a shallow paper summary. It is built to produce a study-grade HTML page that is visually refined, technically faithful, and useful for both understanding and partial reproduction.

## At a Glance

- Turn one paper into one polished `index.html`
- Explain the paper mostly in Chinese while preserving formulas and technical terms
- Render both block math and inline math with LaTeX support
- Reconstruct experiments from the main paper and appendix
- Add reviewer-style strengths, weaknesses, and improvement directions
- Keep the result shareable as a standalone webpage

## Why It Stands Out

Most paper prompts stop at:

- abstract rewrites
- a few contribution bullets
- metric snapshots
- vague praise or vague criticism

`paper-to-html` pushes much further:

- motivation is unpacked clearly
- notation and derivations are preserved
- experiments are reconstructed systematically
- baselines and ablations are organized for comparison
- critique is specific and evidence-based
- the final artifact is a page you can actually study or share

## What It Produces

When triggered, the skill tells Codex to generate:

- one complete `index.html`
- Chinese-first technical exposition
- Apple-style visual hierarchy and interaction
- full LaTeX support for block and inline math
- detailed experiment and appendix-based reconstruction
- results, baselines, insights, and limitations
- a genuinely sharp reviewer-style commentary section

## Who It Is For

- researchers and students reading ML / AI / CS papers
- people building shareable paper notes
- paper-reading groups that want something richer than markdown
- anyone who wants both presentation quality and technical depth

## Who It Is Not For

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
- extra reproduction notes if you have them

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

## Suggested Showcase For The Repo Page

If you want this repository to feel more alive on GitHub, add these assets later:

- `docs/preview-hero.png`: generated page hero section
- `docs/preview-math.png`: formula-heavy section
- `docs/preview-results.png`: experiment comparison section
- one before/after example: raw paper vs generated page

Recommended placement:

- one hero screenshot near the top of the README
- one compact gallery under a `Showcase` section
- one linked sample output in a future `examples/outputs/` folder

## Why The Output Is Better

The skill is intentionally opinionated. It pushes Codex to:

- explain the paper in layers: intuition first, formalism second, implementation details third
- preserve notation and mathematical coherence instead of flattening everything into prose
- extract experiment details from appendices rather than ignoring them
- distinguish paper claims from reviewer commentary
- keep the deliverable as one polished file instead of a scattered scaffold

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

No. It is strongest on papers with equations, experiments, and appendix detail, but it can also work for many CS, AI, systems, HCI, and other quantitative research papers.

### Does it generate a full website project?

No. By design, it generates one complete `index.html` unless the user explicitly asks for something else.

### Does it require figures to be locally available?

No. If figures cannot be embedded directly, the skill instructs Codex to create explicit, labeled placeholders so they can be swapped later.

### Does it support inline LaTeX properly?

Yes. That is one of the core constraints. The skill explicitly tells Codex to preserve inline math and avoid awkward line breaks.

## Repository Layout

```text
paper-to-html/
|-- .gitignore
|-- LICENSE
|-- README.md
|-- RELEASE_NOTES.md
|-- GITHUB_LAUNCH_KIT.md
|-- examples/
|   `-- prompts.md
`-- paper-to-html/
    |-- SKILL.md
    `-- agents/
        `-- openai.yaml
```

## Roadmap

- add a screenshot-based showcase section
- add example outputs for one classic paper and one recent LLM paper
- add variants for calmer visual design vs more animated visual design
- add a companion skill for turning generated HTML into a deployable static page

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
