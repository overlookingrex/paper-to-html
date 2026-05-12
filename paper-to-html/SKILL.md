---
name: paper-to-html
description: Transform a specific academic paper into a single, complete `index.html` explainer page with Apple-style visual design, dynamic interactions, clear information hierarchy, Chinese-first exposition, and full LaTeX rendering for both block and inline math. Use when Codex is asked to deeply analyze a paper and present its motivation, mathematical formulation, methods, experiments, results, reviewer-style critique, and other important insights as a polished standalone HTML page that is detailed enough to capture roughly 90% of the paper and support reproduction of the experiments. Do not use for generic paper summaries, plain markdown notes, slide decks, React or Vue multi-file projects, non-academic webpages, or tasks where the user does not want a single-file HTML deliverable.
---

# Paper To HTML

Create a single-file academic paper explainer webpage as `index.html`.

## Goal

Turn a complex research paper into a polished, dynamic HTML page that feels like an Apple product page while remaining rigorous enough for technical study and partial reproduction.

Prioritize:
- research motivation
- mathematical representation and modeling
- experiment design and reproducibility details
- results, baselines, conclusions, and insights
- sharp reviewer-style commentary
- any other high-value material worth surfacing

Use Chinese for almost all explanatory prose. Keep formulas, symbols, and key technical terms in their natural notation. Preserve technical precision.

## Output Contract

Produce exactly one complete `index.html` file.

Ensure the file is self-contained enough to run directly in a browser. If external CDN dependencies are needed for math rendering or lightweight visualization, keep them minimal and reliable.

Do not output a project scaffold, multiple files, or a partial snippet unless the user explicitly asks for that instead.

## Required Page Sections

Include these sections, adapted to the paper:

1. Title and quick overview
2. Research motivation
3. Problem setting and core idea
4. Mathematical notation, formulation, and derivations
5. Method / algorithm / system pipeline
6. Experimental setup
7. Datasets, models, hyperparameters, prompts, training details, and appendix-derived implementation details
8. Main results and baseline comparisons
9. Ablations, analysis, and qualitative findings
10. Reviewer-style critique
11. One More Thing
12. References to cited figures/tables from the paper as used in the page

If the paper lacks some item, state that clearly and avoid inventing unsupported details.

## Workflow

### 1. Read and extract before writing

Extract:
- the problem the paper identifies
- why the problem matters
- the paper's main contribution claims
- notation and symbols
- objective functions and constraints
- derivation steps that are important for understanding
- algorithm flow or architecture
- dataset and benchmark details
- model settings
- training or inference hyperparameters
- prompts, templates, or evaluation protocols if present
- baselines and comparison axes
- key quantitative results
- ablations
- limitations or weak spots
- appendix details that improve reproducibility

Prefer primary evidence from the paper and appendix.

### 2. Organize for comprehension

Explain the paper so the reader can:
- understand the motivation
- follow the mathematical story from symbols to formulas to algorithm
- reconstruct the experiment setup
- interpret the results critically
- see both strengths and weaknesses

Use layered explanation:
- intuitive first
- formal second
- implementation detail third

### 3. Design like a premium product page

Aim for an Apple-inspired feel:
- clean typography
- restrained palette
- strong spacing rhythm
- elegant section transitions
- clear visual hierarchy
- polished cards, panels, and callouts
- smooth but not noisy interaction
- high legibility on desktop and mobile

Use dynamic behavior only when it improves understanding:
- sticky local navigation
- progressive reveal
- hover emphasis
- expandable derivation/details blocks
- anchored section jumps
- subtle scroll-based motion
- tabbed comparisons if helpful

Do not let visual flourish reduce density, accuracy, or readability.

## Math Rendering Rules

Support LaTeX throughout the page.

Requirements:
- render display equations correctly
- render inline math correctly
- never let inline formulas break awkwardly onto separate lines
- keep inline math visually integrated with surrounding text
- escape content carefully so the renderer does not fail
- test mentally for common edge cases such as `_`, `^`, `\arg\max`, matrices, aligned equations, and nested parentheses

Use a reliable math renderer such as MathJax or KaTeX.

If using inline math delimiters, apply them consistently across the page.

## Figures And Tables

Use actual figures and tables from the paper whenever possible.

For figures:
- embed the figure if the asset is available
- otherwise insert a clearly labeled placeholder with enough metadata for later retrieval
- name the source figure explicitly, such as `Figure 2 placeholder: overall framework`

For tables:
- if the table is central to experimental results, render the table contents in the page
- preserve the paper's values faithfully
- if appropriate, present important tables in LaTeX-style formatting or HTML that visually reflects the original structure
- highlight the rows/columns that support the main conclusions

Do not fabricate missing cells or unreadable values. Mark uncertain values explicitly.

## Reproducibility Standard

Write the experiment section with enough detail that a strong reader could get close to reproducing the paper.

Include whenever available:
- datasets and splits
- preprocessing
- model variants
- architecture choices
- training budget
- optimizer
- learning rate
- batch size
- epochs or steps
- decoding settings
- prompt format
- evaluation metrics
- hardware or runtime notes
- random seed or variance reporting
- appendix clarifications
- hidden assumptions or omissions you detect

If some reproduction-critical detail is absent from the paper, call that out explicitly.

## Reviewer Commentary Standard

Write the critique like a sharp, technically credible reviewer.

Cover:
- main strengths
- novelty level
- empirical rigor
- clarity of problem formulation
- fairness of baseline selection
- adequacy of ablations
- reproducibility gaps
- hidden confounders or threats to validity
- whether conclusions are fully supported
- what should be improved in the next version

Be incisive, specific, and evidence-based. Avoid empty praise and vague negativity.

## One More Thing

Add one extra section for material that meaningfully improves understanding, such as:
- historical context
- relation to adjacent methods
- failure cases
- practical deployment implications
- what the paper leaves unsolved
- how to extend the method
- a compact `how I would reproduce this tomorrow` checklist

Only include this if it adds real value.

## Writing Rules

Follow these rules strictly:
- use Chinese for most prose
- keep formulas, notation, and some core technical terms in their standard form
- do not oversimplify away technical substance
- do not invent claims not grounded in the paper
- distinguish clearly between paper claims and your own commentary
- keep dense sections readable with subheads, cards, bullets, and callouts where useful
- maintain a high information-to-noise ratio

## Suggested HTML Structure

Use a structure similar to:
- `header` for title and paper snapshot
- `nav` for local section navigation
- `main` for content sections
- reusable content blocks for theorem/formula/result/critique cards
- responsive layout with a strong reading width
- CSS variables for colors, spacing, radius, and typography
- lightweight JavaScript only for interaction and math bootstrapping

## Final Self-Check

Before emitting the final code, pause and verify all of the following:

1. The output is one single, complete `index.html`.
2. The page matches an Apple-style aesthetic rather than a generic dashboard.
3. All required major sections are present unless the paper truly lacks the source material.
4. Inline LaTeX is rendered inline and does not awkwardly wrap.
5. Display equations render correctly.
6. The math, notation, derivations, and algorithm story are technically coherent.
7. The experiment section is detailed enough to support near-reproduction.
8. Important figures/tables from the paper are represented faithfully or with explicit placeholders.
9. Results include baselines, metrics, conclusions, and insights.
10. The reviewer commentary is genuinely sharp and useful.
11. The prose is primarily Chinese except where formulas or technical terms should remain as-is.
12. The page is polished on both desktop and mobile.
13. No unsupported facts were invented.

## Response Style When Triggered

When using this skill:
- output the final answer as the complete `index.html` content
- do not prepend an essay about your process unless the user asks
- if critical paper details are unavailable, state the gap inside the HTML rather than switching formats
