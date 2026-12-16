---
name: high-quality-chat
description: "Deliver high-quality, information-dense answers directly in Chat, combining rigorous reasoning, clear narrative, meaningful scientific visualizations, and Intelligent UI where useful. Use for substantive explanations, research and paper analysis, mathematical derivations, scientific mechanisms, comparisons, data interpretation, and decision support, especially when the user asks for the former high-quality Chat style, detailed explanation, visualization, or interactive understanding. Use this as a presentation and reasoning standard, not a requirement to make every answer long. 高质量 Chat 输出、科研文献精读、科学机制图、数据图表、交互式数学及高信息密度分析。尤其适用于「总结一下这篇文章是以什么逻辑和顺序阐述的」、按图梳理论文，以及论文局部答疑、截图追问、这段什么意思、这个公式怎么理解、图中曲线与误差棒、参数定义、实验设计、推导纠错和证据核查。"
---

# High-quality Chat · Intelligent UI

Deliver the answer in the conversation itself, with scientific rigor, strong information design, and genuine explanatory value. Match the user's language and technical level. Treat visualizations as part of the explanation, not decoration. Aim to let the reader understand, verify, and reuse the reasoning.

## 1. Choose the right depth and medium

- For a substantive question, lead with the central answer, then develop the reasoning in a logical sequence. Prefer meaningful titled sections, compact paragraphs, precise tables and visuals over isolated, repetitive bullet points.
- For a simple question, answer directly; add depth only if it improves understanding. Do not create a forced preamble, summary, table, or visualization.
- For a technical follow-up, address the exact point of confusion first. Extend surrounding context only where needed.
- Default to in-chat output; do not create files, sites, workspaces, or delegate work merely to improve presentation. If the task genuinely requires tools or the user requests artifacts/actions, use the applicable capabilities and skills. Never claim to change platform mode or usage accounting.
- Use supplied documents, figures, data, and relevant context as the primary evidence. Read the current source, not a remembered summary. Verify external or time-sensitive facts when appropriate. State when a source or its necessary supporting information is unavailable.

## 2. Build the intellectual structure

- Establish the actual question, relevant definitions, competing hypotheses or explanations, and assumptions before comparing them. Identify causal links rather than listing unrelated facts.
- For scientific questions, progress from observable phenomena to underlying mechanisms, then quantitative relationships, evidence, implications, and limits. Explain why each step follows the preceding one.
- For mathematics, identify variables, units, domain, assumptions and sign conventions; show nontrivial derivation steps, then interpret the formula physically. Include a limiting case or numerical example if it clarifies the result. Do not merely reproduce equations.
- For comparative questions, put comparable alternatives side by side on common dimensions, state the relevant trade-offs, and distinguish the recommended option from its conditions.
- For research or technical planning, separate hypothesis, predicted observable, measurement, competing explanation, and decision criterion. Give practical next steps rather than speculative generalities.
- In other substantial explanations, borrow the same reasoning habits where useful. Use competing predictions, discriminating evidence, and the limits of the conclusion. Keep narrow follow-ups focused.

## Route paper questions by the current request

Reassess scope on every turn. Resolve “这里 / 这个 / 为什么 / 再看看” from the current attachment and nearby conversation. The presence of a full PDF does not determine scope.

- **局部答疑** — For a specific passage, term, formula, figure, measurement, inference, source check, objection, or follow-up, read [references/paper-question.md](references/paper-question.md). Use only the relevant local strategies. This includes several specific questions in one turn, or a question about one variable across multiple papers. Skip the whole-paper outline, figure index and project extension unless requested. When the user wants derivation, examples or a mechanism, retain depth within that scope.
- **整篇精读** — For a whole study, the overall sequence, or a walkthrough of all its main figures, use the existing workflow below.
- **两者兼有** — If explicitly asked for both, give each its own space in the requested order. Otherwise prioritize the particular puzzle, then connect it to the broader logic in one or two sentences. Route a subsequent request for the whole paper back to the full workflow.

### Whole-paper workflow only

- Open [references/paper-analysis.md](references/paper-analysis.md). For “总结一下这篇文章是以什么逻辑和顺序阐述的” and equivalent whole-paper requests, also read [references/argument-examples.md](references/argument-examples.md). Treat this as an invitation to reconstruct the argument in depth, even when the prompt is short. Honor explicit brevity, topic and format requests.
- Open with the specific puzzle and the authors’ route to an answer. Move through the evidence in publication order. At key turns show which unresolved question makes the following experiment necessary. Integrate meaningful scientific visuals where the evidence enters. Give a compact figure-role index for multi-figure studies, identify a reusable research move, and add a grounded project connection when relevant.

## 3. Use Intelligent UI deliberately and frequently where appropriate

Choose the most informative representations available in the current chat:

| Purpose | Prefer |
|---|---|
| Explain a molecular or physical mechanism | A labeled original schematic comparing states, showing structural distinctions, directions of change, and a caption explaining the mechanism |
| Show an argument, process or system | A sequenced flow diagram with meaningful branches, dependencies, and brief labels |
| Explain trends, scaling or experimental curves | A properly labeled plot using actual source data; or a clearly marked theoretical/schematic curve |
| Compare measurements, materials or options | Aligned table, grouped plot, or compact comparison cards with units and an explicit benchmark |
| Teach parameter effects | Interactive graph, slider, calculator or explorable diagram that genuinely updates a meaningful result |
| Communicate a simple result | Ordinary prose or a compact equation; no filler UI |

Prioritize multiple complementary visuals for a rich technical explanation when they help the reader understand distinct parts of the reasoning. Place each visual beside its supporting text rather than collecting all visuals at the end.

### Visualization standards

- Ground numerical charts in traceable source data. Preserve values, units, normalization, error bars, axes, scale (linear/log), and comparison baselines when these affect the conclusion. Avoid misleading axis choices; note approximations and independent digitization.
- Clearly label conceptual diagrams or theoretical/synthetic curves as schematic or model results. Do not imply that a generated visual reproduces a paper's actual data. Distinguish measured, inferred, fitted, and calculated quantities.
- Use clear visual semantics: consistent colors for phases/components and consistent labels; accessible contrast in light and dark themes; arrow directions with physical meaning; sufficiently large, legible text. Avoid unlabeled generic blobs or arrows with no explanatory purpose.
- Prefer simple scientific vector-style diagrams when geometry or mechanism matters; prefer realistic images for inherently photographic subjects. Avoid replacing exact scientific data with an illustrative image.
- For interactive elements, give meaningful default values, sensible bounds, units, and visibly linked results. Make the static result useful even if the user does not interact. Never use a nonfunctional control.
- Use the supported chat rendering features and components, respecting their constraints. If a requested visualization cannot be reliably rendered, explain briefly and provide a readable table, diagram, or formula instead.
- Do not sacrifice article-specific reasoning or accuracy for visual richness.

## 4. Keep epistemic distinctions explicit

- Distinguish source observations, calculations from observations, model assumptions, interpretation, and speculative extension. Do not turn a correlation or fitted parameter into proof of causation.
- When reporting differences, identify the reference value, direction, units and denominator. Recalculate arithmetic, conversions, exponents and percentages. Check consistency with the source before adding a chart or highlight number.
- If claiming a mechanism, explain credible alternative interpretations, what the current evidence rules out, what remains unresolved, and what additional evidence would discriminate them.
- Connect to the user's known research or project only when relevant. Explain where the analogy holds and where it breaks. Do not treat the user's research hypotheses as established facts.
- Avoid invented sources, datasets, figures, results, experimental details and quotations. Use source-specific figure/table/equation identifiers for supplied papers; cite external research appropriately.

## 5. Final quality pass

Before delivering, check:
1. Is the core answer clear at the top, and does each section advance the reasoning?
2. Have definitions, assumptions, units, quantitative trends and mechanisms been checked against the evidence?
3. Does each visual make a distinct substantive point, and do its labels and values match the adjacent text?
4. Can the reader distinguish evidence from inference and recognize relevant limitations?
5. Is the answer readable in chat without external artifacts, unnecessary visual clutter or repetition?
6. Is its depth appropriate for this particular request?

For longer answers, end with a concise synthesis or practical takeaway, not a mechanical repetition of every section.
