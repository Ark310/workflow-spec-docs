# Workflow Spec Docs

Functional specifications for configurable **project → category → status** workflows in a ticket-tracking support portal. They are self-contained HTML documents that open in any browser and are GitHub Pages-ready.

![HTML](https://img.shields.io/badge/HTML-self--contained-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-inline-1572B6?logo=css3&logoColor=white)
![Docs](https://img.shields.io/badge/type-functional%20spec-14624a)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757?logo=anthropic&logoColor=white)

<!-- showcase:banner:start -->
> 🧭 Part of **Abdul Raqeeb Khatri's portfolio**: [📂 Hub](https://github.com/Ark310/portfolio) · [🌐 Site](https://portfolio.khatris.ca) · [💼 Experience](https://github.com/Ark310/experience)
<!-- showcase:banner:end -->

## Overview

In the support portal, which statuses a ticket may move through depends on both its **project** and its **category**. Those rules lived in people's heads and a hand-maintained document. That caused misfiled tickets (see [support-portal-dashboard-widgets](https://github.com/Ark310/support-portal-dashboard-widgets)), and any change needed a developer.

This repo holds the two documents that fixed that:

| Document | What it is |
|---|---|
| [`specs/project_category_status_flow_combined.html`](specs/project_category_status_flow_combined.html) | The **reference**: every project, the categories it allows, and the statuses allowed on each branch. Collapsible per-project sections, plus a flat matrix. |
| [`specs/status_flows_admin_spec.html`](specs/status_flows_admin_spec.html) | The **functional spec** (v0.1) for a *Status Flows* tab under Administration that makes those rules editable in the portal. Written for the development team. |
| [`index.html`](index.html) | Landing page linking both (the GitHub Pages entry point). |

<!-- showcase:why-impact:start -->
## 💡 Why I Built It

Which statuses a ticket could use depended on its project and category, but those rules lived in people's heads and a hand-kept document. That caused misfiled tickets, and any change needed a developer.

## 📈 Impact

- A single reference document became the source of truth for every allowed workflow branch.
- An admin spec makes the rules editable in the portal, with draft → impact → publish and rollback.
- Reverse-engineering showed that 15 category profiles were really 4.

`84 branches` · `15 → 4 profiles`
<!-- showcase:why-impact:end -->

## Features of the admin spec

- **Data model derived from the real rules.** The reference encodes 1,987 valid rows, but the rule is exactly *project set ∩ category set* on all 84 branches. The 15 category status sets collapse to **4 reusable profiles**, and the 9 active projects to 4 sets.
- **Transition graphs, not just membership.** Transitions are authored once per category and inherited by every project branch, with targeted overrides. This avoids 84 hand-maintained graphs.
- **Dead-end detection.** When a project excludes a middle status in a category's path, a ticket could be stranded. Validation checks reachability, orphans and terminal states before publishing.
- **Safe change management.** Draft → impact report (how many live tickets would sit in a now-invalid state) → publish, with version history, diffs and one-click rollback.
- **Data-quality traps called out.** Status codes are *not* unique (two statuses share `06`, two share `18`) and 8 statuses have no code, so the spec forbids treating `code` as a key.
- **Stack-agnostic.** A logical model, operation contract, validation rules, UI behaviour and migration plan, with no framework lock-in.

## Getting Started

```bash
git clone https://github.com/Ark310/workflow-spec-docs.git
cd workflow-spec-docs
start index.html        # Windows;  open index.html on macOS
```

To publish with **GitHub Pages**, go to *Settings → Pages → Deploy from branch → `main` / root*. Both documents are single files with inline CSS and no build step.

## Project Journey

| When | What |
|---|---|
| Jun 2026 | Combined flow document built as the single source of truth for which statuses each project/category branch may use. |
| Aug 2026 | Used as the rulebook for the misclassified-tickets widget. This exposed name drift between the document and the database. |
| Aug–Sep 2026 | Admin spec designed through a structured brainstorming session. Decisions made along the way: membership plus a real transition graph; stack-agnostic; inheritance with overrides; draft → impact → publish with rollback; catalog management (create, rename, retire, reorder) included as baseline. |
| 2 Sep 2026 | v0.1 draft of the Status Flows administration spec issued for review. |

## 🤖 Built with AI

- The admin spec was written with **Claude Code** in **1 session** (28 Aug – 2 Sep 2026). It used the `brainstorming` skill: explore, ask one decision at a time, propose approaches, then write.
- Claude **reverse-engineered the reference document programmatically** before designing anything. It verified the intersection rule on all 84 branches, found that the 15 category profiles are really 4, and found the duplicate status codes.
- Claude identified the dead-end risk from inherited graphs. The design choices (inheritance with overrides, publish with rollback) were made by the author.
- History: **2 commits reconstructed from file timestamps**, plus finishing commits. All commits are co-authored with Claude.

## License

[MIT](LICENSE) © 2026 Abdul Raqeeb Khatri

---

Author: **Abdul Raqeeb Khatri** · `git clone https://github.com/Ark310/workflow-spec-docs.git`

<sub>History was reconstructed from the documents' modification times. Company, product and colleague names are anonymized, and ticket examples are fictional.</sub>

<!-- showcase:footer:start -->
---

<p align="center"><a href="https://github.com/Ark310/portfolio">← Back to the portfolio hub</a> · <a href="https://portfolio.khatris.ca">Interactive site</a> · <a href="https://github.com/Ark310/experience">Experience</a></p>

**Related projects:** [Confluence to Guide Converter](https://github.com/Ark310/confluence-to-guide-converter)
<!-- showcase:footer:end -->
