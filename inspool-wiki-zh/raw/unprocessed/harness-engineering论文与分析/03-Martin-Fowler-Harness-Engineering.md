# Harness Engineering

> **Source:** https://www.martinfowler.com/articles/exploring-gen-ai/harness-engineering.html
> **Author:** Birgitta Bockeler, ThoughtWorks
> **Published:** February 17, 2026 (memo); April 2, 2026 (full article)

---

## Overview

Published on Martin Fowler's eponymous blog, this article by Birgitta Bockeler of ThoughtWorks provides a rigorous analytical framework for understanding harness engineering in the context of coding agents. Bockeler narrows the broad definition of "harness" (everything except the model) into a bounded context for coding agents, distinguishing between the "builder harness" (built into the coding agent itself) and the "user harness" (built by the agent's users for their specific use case). The article introduces a cybernetics-inspired model of feedforward guides and feedback sensors, categorizes harness regulation into maintainability, architecture fitness, and behavior dimensions, and raises important open questions about the future of this emerging discipline.

---

## Detailed Summary

### Defining the Harness in Bounded Context

Bockeler begins by acknowledging that "harness" has emerged as a shorthand for everything in an AI agent except the model itself (Agent = Model + Harness), but argues this definition is too broad to be useful. She narrows it to the bounded context of coding agents, where part of the harness is already built in (via system prompts, code retrieval mechanisms, orchestration systems), but users also have many features to build an "outer harness" specifically for their use case.

She illustrates this with concentric circles: the model at the core, the coding agent's builder harness in the next ring, and the coding agent's user harness as the outermost ring. A well-built outer harness serves two goals: increasing the probability that the agent gets it right in the first place, and providing a feedback loop that self-corrects as many issues as possible before they reach human eyes.

### Computational vs. Inferential Controls

A key analytical contribution is the distinction between two execution types of guides and sensors:

- **Computational** -- deterministic and fast, run by the CPU. Tests, linters, type checkers, structural analysis. Results are reliable and run in milliseconds to seconds.
- **Inferential** -- semantic analysis, AI code review, "LLM as judge." Run by GPU or NPU. Slower, more expensive, and more non-deterministic.

Computational guides increase the probability of good results with deterministic tooling. Computational sensors are cheap and fast enough to run on every change alongside the agent. Inferential controls are more expensive and non-deterministic, but allow richer guidance and additional semantic judgment. Bockeler notes that inferential sensors can particularly increase trust when used with a strong model that is suitable to the task at hand.

She provides concrete examples: coding conventions as inferential feedforward (AGENTS.md, Skills), code mods as computational feedforward (OpenRewrite recipes), structural tests as computational feedback (ArchUnit tests checking module boundaries), and review instructions as inferential feedback (Skills).

### The Steering Loop

The human's job in this system is to **steer** the agent by iterating on the harness. Whenever an issue happens multiple times, the feedforward and feedback controls should be improved to make the issue less probable or even prevent it. Importantly, AI itself can be used to improve the harness: coding agents can help write structural tests, generate draft rules from observed patterns, scaffold custom linters, or create how-to guides from codebase archaeology.

### Timing: Keep Quality Left

Bockeler draws on established software engineering practices -- continuous integration and continuous delivery -- to argue that feedback sensors need to be distributed across the development lifecycle according to their cost, speed, and criticality. The earlier issues are found, the cheaper they are to fix. She maps specific controls to different lifecycle stages:

- **Pre-commit / pre-integration:** Linters, fast test suites, basic code review agents.
- **Post-integration pipeline:** Mutation testing, broader code review considering the bigger picture.
- **Continuous drift monitoring:** Dead code detection, test coverage quality analysis, dependency scanning.
- **Runtime feedback:** Monitoring degrading SLOs, AI judges sampling response quality, flagging log anomalies.

### Regulation Categories

The agent harness acts like a cybernetic governor, combining feed-forward and feedback to regulate the codebase toward its desired state. Bockeler identifies three categories:

**1. Maintainability Harness** -- The easiest type, leveraging extensive pre-existing tooling. Computational sensors catch structural issues reliably: duplicate code, cyclomatic complexity, missing test coverage, architectural drift, style violations. LLMs can partially address problems requiring semantic judgment -- semantically duplicate code, redundant tests, brute-force fixes, over-engineered solutions -- but expensively and probabilistically. Neither type reliably catches higher-impact problems like misdiagnosis of issues, overengineering, or misunderstood instructions.

**2. Architecture Fitness Harness** -- Guides and sensors that define and check architecture characteristics, essentially Fitness Functions. Examples include skills that feed forward performance requirements paired with performance tests that feed back, and skills describing coding conventions for observability paired with debugging instructions.

**3. Behavior Harness** -- The most challenging category: how to guide and sense if the application functionally behaves as needed. Current practice relies heavily on functional specifications as feedforward and AI-generated test suites as feedback, which puts a lot of faith in tests written by the same agent that wrote the code. Bockeler notes that the "approved fixtures" pattern shows promise but is not a wholesale answer.

### Harnessability

Not every codebase is equally amenable to harnessing. Strongly typed languages naturally provide type-checking as a sensor; clearly definable module boundaries afford architectural constraint rules; frameworks like Spring abstract away details the agent does not need to worry about. Greenfield teams can bake harnessability in from day one, while legacy teams -- especially those with significant technical debt -- face the harder problem: the harness is most needed where it is hardest to build.

### Harness Templates

Bockeler predicts that harnesses could become the new service templates. Most enterprises have common service topologies covering 80% of their needs. These could evolve into harness templates: bundles of guides and sensors tailored to specific topologies, tech stacks, and structures. Teams may start picking tech stacks partly based on what harnesses are already available for them. However, she notes these would face similar challenges as service templates -- versioning, contribution, and keeping instantiated templates in sync with upstream improvements.

### Open Questions

The article concludes with several important open questions: How do we keep a harness coherent as it grows? How far can we trust agents to make sensible trade-offs when instructions and feedback signals conflict? If sensors never fire, is that high quality or inadequate detection? We need ways to evaluate harness coverage and quality similar to code coverage and mutation testing. Building the outer harness is emerging as an ongoing engineering practice, not a one-time configuration.

---

## Key Quotes

> "A well-built outer harness serves two goals: it increases the probability that the agent gets it right in the first place, and it provides a feedback loop that self-corrects as many issues as possible before they even reach human eyes."

> "The human's job in this is to steer the agent by iterating on the harness."

> "The harness is most needed where it is hardest to build."

> "These might evolve into harness templates in the future: a bundle of guides and sensors that leash a coding agent to the structure, conventions and tech stack of a topology."

> "Building this outer harness is emerging as an ongoing engineering practice, not a one-time configuration."

---

## Core Takeaways

1. **Harness = guides + sensors.** The most useful mental model for a coding agent harness is a system of feedforward guides (instructions, conventions, references) and feedback sensors (tests, linters, reviews) that regulate agent output.

2. **Computational vs. inferential is a critical distinction.** Deterministic tools (linters, type checkers, structural tests) are cheap, fast, and reliable. AI-based tools (code review agents, semantic analysis) are expensive and non-deterministic but provide judgment that deterministic tools cannot. Both are needed.

3. **Three regulation dimensions.** Maintainability (code quality), architecture fitness (system characteristics), and behavior (functional correctness) represent distinct categories that require different harness strategies.

4. **Behavior harness remains the hardest problem.** We still lack reliable ways to verify that agent-built applications functionally behave as intended without heavy human supervision.

5. **Harnessability varies by codebase.** Technology choices and architectural decisions made early determine how governable a codebase will be by agent harnesses. This may push the industry toward fewer, more harness-friendly tech stacks.

6. **The steering loop is the human's core activity.** As agents handle more coding, the human role shifts to continuously improving the harness -- observing failures, strengthening controls, and raising the bar for autonomous quality.
