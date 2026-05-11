# Harness Design for Long-Running Apps

> **Source:** https://www.anthropic.com/engineering/harness-design-long-running-apps
> **Author:** Prithvi Rajasekaran, Anthropic Labs
> **Published:** March 24, 2026

---

## Overview

This article from Anthropic Labs describes the evolution of long-running agent harnesses, drawing on insights from both frontend design and full-stack application development. Inspired by Generative Adversarial Networks (GANs), Prithvi Rajasekaran designed a three-agent architecture -- planner, generator, and evaluator -- that produces rich full-stack applications over multi-hour autonomous coding sessions. The article documents the progression from a two-agent system (Opus 4.5 with context resets) to a simplified three-agent system (Opus 4.6 without context resets), and provides concrete cost and quality comparisons between solo agent runs and full harness runs. The work demonstrates that the space of interesting harness combinations does not shrink as models improve -- it moves.

---

## Detailed Summary

### Why Naive Implementations Fall Short

Rajasekaran begins by building on earlier work with the long-running coding agent harness (the initializer/coding agent two-agent system). While that approach improved Claude's performance well above baseline, it eventually hit ceilings. Two persistent failure modes remained:

**1. Context anxiety and loss of coherence.** Models tend to lose coherence on lengthy tasks as the context window fills. Some models also exhibit "context anxiety" -- they begin wrapping up work prematurely as they approach what they believe is their context limit. The earlier harness addressed this with **context resets** (clearing the context window entirely and starting a fresh agent with a structured handoff), which differs from compaction (summarizing earlier conversation in place). Context resets provide a clean slate but add orchestration complexity, token overhead, and latency. In testing, Claude Sonnet 4.5 exhibited context anxiety strongly enough that compaction alone was insufficient, making context resets essential.

**2. Self-evaluation bias.** When asked to evaluate their own work, agents tend to confidently praise it -- even when quality is obviously mediocre. This is particularly pronounced for subjective tasks like design, where there is no binary check equivalent to a verifiable software test. Separating the agent doing the work from the agent judging it proves to be a strong lever: tuning a standalone evaluator to be skeptical is far more tractable than making a generator critical of its own work.

### Frontend Design: Making Subjective Quality Gradable

Rajasekaran first experimented on frontend design, where the self-evaluation issue was most visible. Two insights shaped the approach:

1. While aesthetics cannot be fully reduced to a score, they can be improved with grading criteria that encode design principles. "Is this design beautiful?" is hard to answer consistently, but "does this follow our principles for good design?" gives Claude something concrete to grade against.
2. By separating generation from grading, a feedback loop drives the generator toward stronger outputs.

He developed four grading criteria:

- **Design quality** -- Does the design feel like a coherent whole rather than a collection of parts? Colors, typography, layout, imagery, and details should combine to create a distinct mood and identity.
- **Originality** -- Is there evidence of custom decisions, or is this template layouts, library defaults, and AI-generated patterns? The criteria explicitly penalized "AI slop" patterns like purple gradients over white cards.
- **Craft** -- Technical execution: typography hierarchy, spacing consistency, color harmony, contrast ratios. A competence check rather than a creativity check.
- **Functionality** -- Usability independent of aesthetics. Can users understand what the interface does and complete tasks without guessing?

Design quality and originality were weighted more heavily, as Claude already scored well on craft and functionality by default but produced bland outputs on design and originality. The evaluator was calibrated using few-shot examples with detailed score breakdowns.

The generator-evaluator loop ran on the Claude Agent SDK, with the evaluator using the Playwright MCP to interact with live pages directly before scoring. Each run involved 5 to 15 iterations, with full runs stretching up to four hours. In one notable example, a Dutch art museum website went through nine iterations of incremental refinement before the tenth cycle scrapped the approach entirely and reimagined the site as a spatial 3D experience with a checkered floor rendered in CSS perspective -- a creative leap not seen before from single-pass generation.

### Scaling to Full-Stack Coding: The Three-Agent Architecture

Rajasekaran then applied the GAN-inspired pattern to full-stack development, building on the earlier two-agent harness with a three-agent system:

**Planner** -- Takes a simple 1-4 sentence prompt and expands it into a full product spec. Prompted to be ambitious about scope and to stay focused on product context and high-level technical design rather than granular implementation details. The concern was that if the planner specified technical details upfront and got something wrong, errors would cascade downstream. Also asked to find opportunities to weave AI features into the product specs.

**Generator** -- Works in sprints, picking up one feature at a time from the spec. Implements with a React, Vite, FastAPI, and SQLite (later PostgreSQL) stack. Instructed to self-evaluate at the end of each sprint before handing off to QA. Uses git for version control.

**Evaluator** -- Uses the Playwright MCP to click through the running application as a user would, testing UI features, API endpoints, and database states. Grades each sprint against bugs found and criteria covering product depth, functionality, visual design, and code quality. Each criterion has a hard threshold; if any falls below it, the sprint fails and the generator gets detailed feedback.

**Sprint contracts** -- Before each sprint, the generator and evaluator negotiate a contract: agreeing on what "done" looks like before any code is written. The generator proposes what it will build and how success will be verified, and the evaluator reviews to ensure the generator is building the right thing. Communication is handled via files -- one agent writes, another reads and responds.

### Results: Retro Video Game Maker

The first test used Claude Opus 4.5 with the prompt: "Create a 2D retro game maker with features including a level editor, sprite editor, entity behaviors, and a playable test mode."

| Harness | Duration | Cost |
|---------|----------|------|
| Solo | 20 min | $9 |
| Full harness | 6 hr | $200 |

The solo run produced an application where the initial screen seemed functional, but the actual game was broken -- entities appeared on screen but nothing responded to input. The wiring between entity definitions and the game runtime was broken with no surface indication.

The full harness run started from the same one-sentence prompt but the planner expanded it into a 16-feature spec across ten sprints, going well beyond the core editors to include sprite animation, behavior templates, sound effects, AI-assisted sprite generation, and game export with shareable links. The app showed significantly more polish, and crucially, the play mode actually worked -- entities responded to input and the game was playable.

The evaluator caught specific, actionable bugs. For example, Sprint 3 alone had 27 criteria, and the evaluator identified issues like a rectangle fill tool that only placed tiles at drag start/end points instead of filling the region, and a FastAPI route ordering bug where `PUT /frames/reorder` was matched incorrectly.

### Iterating on the Harness: The Opus 4.6 Transition

With the release of Opus 4.6, which "plans more carefully, sustains agentic tasks for longer, can operate more reliably in larger codebases, and has better code review and debugging skills," Rajasekaran systematically simplified the harness. The key principle: every component in a harness encodes an assumption about what the model cannot do on its own, and those assumptions are worth stress testing as models improve.

**Removing the sprint construct** -- Given Opus 4.6's improvements, the model could natively handle decomposition that Opus 4.5 needed scaffolding for. The planner and evaluator were kept (both continued to add obvious value), but sprints were removed. The evaluator moved to a single pass at the end rather than grading per sprint.

The practical insight: the evaluator is not a fixed yes-or-no decision. It is worth the cost when the task sits beyond what the current model does reliably solo. On Opus 4.5, the evaluator caught meaningful issues across the build. On Opus 4.6, some tasks that previously needed evaluator checks were now within the generator's solo capability, making the evaluator unnecessary overhead for those tasks -- but it continued to provide real lift for tasks at the edge of the generator's capabilities.

### Results: Digital Audio Workstation (DAW)

The updated harness was tested with: "Build a fully featured DAW in the browser using the Web Audio API."

| Agent & Phase | Duration | Cost |
|--------------|----------|------|
| Planner | 4.7 min | $0.46 |
| Build (Round 1) | 2 hr 7 min | $71.08 |
| QA (Round 1) | 8.8 min | $3.24 |
| Build (Round 2) | 1 hr 2 min | $36.89 |
| QA (Round 2) | 6.8 min | $3.09 |
| Build (Round 3) | 10.9 min | $5.88 |
| QA (Round 3) | 9.6 min | $4.06 |
| **Total** | **3 hr 50 min** | **$124.70** |

The builder ran coherently for over two hours without the sprint decomposition that Opus 4.5 had needed. The QA agent still caught real gaps in both rounds: display-only features without interactive depth, missing instrument UI panels, stub-only audio recording, and unimplemented clip resize and split functionality. The final app had all core pieces of a functional music production program, and the integrated Claude agent could drive the app autonomously to create a simple song from end to end.

### Model Evolution Insights

The article traces a clear model evolution:

- **Sonnet 4.5** -- Exhibited context anxiety strongly enough that compaction alone was insufficient; context resets became essential to the harness design.
- **Opus 4.5** -- Largely removed context anxiety behavior, allowing context resets to be dropped entirely in favor of automatic compaction.
- **Opus 4.6** -- Could plan more carefully, sustain tasks longer, and operate more reliably in larger codebases, allowing the sprint construct to be removed.

### What Comes Next

Rajasekaran's conviction is that "the space of interesting harness combinations doesn't shrink as models improve. Instead, it moves, and the interesting work for AI engineers is to keep finding the next novel combination." Three lessons carry forward: experiment with the model you are building against and tune performance; decompose tasks and apply specialized agents when working on complex problems; and when a new model lands, re-examine the harness by stripping away pieces that are no longer load-bearing and adding new pieces for greater capability.

---

## Key Quotes

> "When asked to evaluate work they've produced, agents tend to respond by confidently praising the work -- even when, to a human observer, the quality is obviously mediocre."

> "Separating the agent doing the work from the agent judging it proves to be a strong lever to address this issue."

> "Every component in a harness encodes an assumption about what the model can't do on its own, and those assumptions are worth stress testing, both because they may be incorrect, and because they can quickly go stale as models improve."

> "The evaluator is not a fixed yes-or-no decision. It is worth the cost when the task sits beyond what the current model does reliably solo."

> "The space of interesting harness combinations doesn't shrink as models improve. Instead, it moves."

---

## Core Takeaways

1. **GAN-inspired architecture works for software.** The generator-evaluator pattern from machine learning translates effectively to software development, where the evaluator serves the same structural role as code review and QA.

2. **Separate evaluation eliminates self-evaluation bias.** Agents cannot reliably judge their own work. A separate evaluator, tuned to be skeptical, provides far more useful feedback than self-assessment.

3. **Sprint contracts prevent misalignment.** Having the generator and evaluator agree on what "done" looks like before any code is written ensures the generator builds the right thing and the evaluator tests against clear criteria.

4. **Context resets vs. compaction is a model-dependent choice.** Sonnet 4.5 needed context resets; Opus 4.5 did not. Harness design must be calibrated to the specific model's strengths and weaknesses.

5. **Harness simplification is an ongoing process.** As models improve, harness components that were once load-bearing become unnecessary overhead. Systematic removal testing (one component at a time) is essential for maintaining an efficient harness.

6. **Cost-quality tradeoffs are real but favorable.** A full harness run costs 20x more than a solo run ($200 vs. $9) but produces dramatically better output. For complex tasks, the additional cost is justified by the quality improvement.

7. **The harness space expands, not contracts.** As models improve, old harness components become unnecessary but new possibilities emerge. The frontier of what harnesses can achieve moves outward with each model generation.
