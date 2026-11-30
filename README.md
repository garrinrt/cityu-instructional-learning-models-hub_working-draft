# CityU Instructional & Learning Models — Hub (Working Draft)

An integrated, browser-based reference that presents City University's **Learning Model** (how adults learn) and **Instructional Model** (how the university designs and facilitates learning) as a single framework built on one shared foundation. It is designed for a worldwide, primarily working-adult student body — including many first-generation, returning, and multilingual learners — and for teaching faculty who are themselves working adults.

**🔗 Live site:** https://garrinrt.github.io/cityu-instructional-learning-models-hub_working-draft/

> ⚠️ **Working draft for institutional review — not a published standard.** Content should be validated against a formal literature review and institutional context before adoption.

---

## What this is

A single, self-contained HTML page. The two models are presented side by side as two "cards" that expand into their full detail, sitting on top of a shared foundation they both depend on:

- A **shared journey spine** — the same process seen from two sides (the learner *experiences* it; the institution *designs* for it).
- A **cross-model map** (inline SVG diagram) showing how the two models align, converge, and relate.
- A **Community of Inquiry** foundation — teaching, social, cognitive, and learning presence — as the shared environment both models operate inside.

## Repository contents

| File | Purpose |
|------|---------|
| `index.html` | **The hub** — the primary, canonical document (the live site). |
| `CityU_CrossModel_Map.html` | The cross-model map as a standalone figure (also embedded in the hub). *Optional.* |
| `CityU_Instructional_Model_Integrated.html` | The Instructional Model as a standalone page. *Optional.* |
| `CityU_Learning_Model_Integrated.html` | The Learning Model as a standalone page. *Optional.* |
| `README.md` | This file. |

> The hub is the **single source of truth**. The standalone files are convenience copies for circulating one model on its own; if you keep them, edit the hub first and regenerate/update them to avoid drift.

## Viewing it

- **Online:** open the live link above.
- **Locally:** download or clone the repository and open `index.html` in any modern browser. There is **no build step and no dependencies** — it is one self-contained file (HTML, CSS, and a small amount of vanilla JavaScript for the tabs).

## The two models

| | Learning Model | Instructional Model |
|---|---|---|
| **Question it answers** | How do adults actually learn? | How does the university design and facilitate that learning? |
| **Student / faculty arc** | CONNECT → EXPLORE → PRACTICE → DEMONSTRATE → TRANSFER | ALIGN → ENGAGE → APPLY → ASSESS → IMPROVE |
| **Underlying detail** | Seven research-grounded learning processes (Activate, Acquire, Construct, Practice, Interact, Regulate, Integrate & Transfer) | Design dimensions (Align, Structure, Engage, Support, Apply, Assess, Transfer) + continuous Improve |

Each model also includes cross-cutting principles, guidance across fully online and hybrid environments, a module-level design cycle, implementation roles, a research foundation, and scholarly cautions.

## Shared foundation

- **One journey, two viewpoints.** Every learner process has a matching institutional design responsibility, and vice versa.
- **Community of Inquiry** is the connective tissue: *cognitive presence* = what the learner does, *teaching presence* = what the institution does, *social presence* = the shared relational field, *learning presence* = the self-regulation both aim to build. Its integration is explained in each dimension rather than merely cited.
- **Situated learning** runs as an explicit thread — the working-adult student's workplace is treated as a built-in community of practice, with cognitive apprenticeship as a design method, balanced by a deliberate "situate *and* generalize" counterweight for transfer.

## Theoretical foundations

The models synthesize established frameworks, including: Backward Design / Constructive Alignment, Cognitive Load Theory, Universal Design for Learning, Community of Inquiry, Self-Regulated Learning, Active Learning / ICAP, Transfer of Learning, Situated Learning and Communities of Practice, Cognitive Apprenticeship, and Self-Determination Theory.

## Features

- **Self-contained** — one HTML file, works offline, nothing to install.
- **Expandable sections** — every dimension/process opens and closes; all start collapsed.
- **Card tabs** — switch between the two models; keyboard-navigable (ARIA roles).
- **Cross-model SVG diagram** — scales to the page and prints cleanly.
- **Print-friendly** — tabs flatten and both models print in full.

## Status & scope

- This is an **integrated working draft** assembled from internal source drafts. Provenance labels have been removed; the document reads as one consolidated framework.
- It states instructional and learning *principles*. A separate course design-and-development process (analysis, design, development, QA, evaluation) should govern implementation.
- Validate each component against a targeted literature review and the CityU student and faculty population before formal adoption.

## Editing & maintenance

- Edit `index.html` directly. Markup, styles, and script live in the one file.
- For GitHub Pages, the served page is `index.html` at the repository root.
- The cross-model diagram is inline SVG inside the page; the standalone `CityU_CrossModel_Map.html` can be regenerated or screenshotted for slide decks.

## License & attribution

_Add your institution's preferred license and authorship/attribution here (e.g., internal use only, CC BY-NC, or All Rights Reserved)._
