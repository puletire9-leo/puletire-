# The Anatomy of an Agent Harness

> **Source:** https://blog.langchain.com/the-anatomy-of-an-agent-harness/
> **Author:** Vivek Trivedy, LangChain
> **Published:** March 10, 2026

---

## Overview

This article from LangChain is the first to formally define the equation **Agent = Model + Harness** and to systematically derive the core components that a harness needs. Vivek Trivedy works backwards from desired agent behaviors to identify the harness features required to achieve them, building a comprehensive taxonomy that covers filesystems, code execution, sandboxes, memory, context rot management, and long-horizon autonomous execution. The article also explores the co-evolution of model training and harness design, and the implications of this feedback loop for generalization and performance.

---

## Detailed Summary

### Defining the Harness

Trivedy opens with the cleanest and most memorable definition of a harness to date:

> **Agent = Model + Harness**
>
> **If you're not the model, you're the harness.**

A harness is defined as every piece of code, configuration, and execution logic that is not the model itself. A raw model is not an agent, but becomes one when a harness gives it state, tool execution, feedback loops, and enforceable constraints. Concretely, a harness includes system prompts, tools/skills/MCPs and their descriptions, bundled infrastructure (filesystem, sandbox, browser), orchestration logic (subagent spawning, handoffs, model routing), and hooks/middleware for deterministic execution (compaction, continuation, lint checks).

The article argues that this definition forces us to think about **designing systems around model intelligence** rather than treating the model as the entire system.

### Why Harnesses Exist: From a Model's Perspective

The fundamental insight is that there are things we want agents to do that models cannot do out of the box. Models mostly take in data (text, images, audio, video) and output text. Out of the box, they cannot maintain durable state across interactions, execute code, access real-time knowledge, or set up environments and install packages. These are all harness-level features. The main idea is to convert desired agent behaviors into actual features in the harness.

### Core Harness Components

Trivedy derives six core harness components by working backwards from desired agent behaviors:

#### 1. Filesystems for Durable Storage and Context Management

**Desired behavior:** Agents need durable storage to interface with real data, offload information that does not fit in context, and persist work across sessions.

**Harness solution:** Filesystem abstractions and tools for filesystem operations. The filesystem is arguably the most foundational harness primitive because it gives agents a workspace to read data, code, and documentation; enables incremental work that can be offloaded instead of held in context; and serves as a natural collaboration surface where multiple agents and humans can coordinate through shared files. Git adds versioning so agents can track work, rollback errors, and branch experiments.

#### 2. Bash + Code Execution as a General Purpose Tool

**Desired behavior:** Agents should autonomously solve problems without humans needing to pre-design every tool.

**Harness solution:** A bash tool so models can solve problems autonomously by writing and executing code. This is a big step toward giving models a computer and letting them figure out the rest. The model can design its own tools on the fly via code instead of being constrained to a fixed set of pre-configured tools. Code execution has become the default general-purpose strategy for autonomous problem solving.

#### 3. Sandboxes for Safe Execution and Verification

**Desired behavior:** Agents need an environment with the right defaults so they can safely act, observe results, and make progress.

**Harness solution:** Sandboxes give agents safe operating environments with secure, isolated code execution. For more security, harnesses can allow-list commands and enforce network isolation. Sandboxes also unlock scale because environments can be created on demand, fanned out across many tasks, and torn down when done. Good environments come with good default tooling: pre-installed language runtimes and packages, CLIs for git and testing, and browsers for web interaction and verification. Tools like browsers, logs, screenshots, and test runners enable self-verification loops where agents write code, run tests, inspect logs, and fix errors.

#### 4. Memory and Search for Continual Learning

**Desired behavior:** Agents should remember what they have seen and access information that did not exist when they were trained.

**Harness solution:** The filesystem is again a core primitive for memory. Harnesses support memory file standards like AGENTS.md which get injected into context on agent start. As agents add and edit this file, harnesses load the updated version into future sessions -- a form of continual learning. For knowledge beyond the training cutoff, Web Search and MCP tools (like Context7) help agents access up-to-date information such as new library versions or current data.

#### 5. Battling Context Rot

**Desired behavior:** Agent performance should not degrade over the course of work.

**Harness solution:** Context Rot describes how models become worse at reasoning and completing tasks as their context window fills up. Three key strategies address this:

- **Compaction** -- Intelligently offloads and summarizes the existing context window so the agent can continue working when approaching capacity.
- **Tool call offloading** -- Keeps only the head and tail tokens of large tool outputs above a threshold, offloading the full output to the filesystem for access if needed.
- **Skills** -- Address the issue of too many tools or MCP servers loaded into context on agent start. Skills use progressive disclosure to protect the model against context rot before work even begins.

Trivedy notes that "harnesses today are largely delivery mechanisms for good context engineering."

#### 6. Long Horizon Autonomous Execution

**Desired behavior:** Agents should complete complex work, autonomously, correctly, over long time horizons.

**Harness solution:** This is where earlier primitives compound. Long-horizon work requires durable state, planning, observation, and verification across multiple context windows. Key mechanisms include:

- **Filesystems and git** for tracking work across sessions. Agents produce millions of tokens over long tasks; the filesystem durably captures work. Git allows new agents to quickly get up to speed on project history.
- **Ralph Loops** for continuing work. This harness pattern intercepts the model's exit attempt via a hook and reinjects the original prompt in a clean context window, forcing the agent to continue against a completion goal. The filesystem makes this possible because each iteration reads state from the previous one.
- **Planning and self-verification** to stay on track. Planning decomposes goals into steps. After completing each step, agents verify correctness via self-verification -- hooks run test suites and loop back with error messages, or models self-evaluate independently. Verification grounds solutions in tests and creates feedback signals for self-improvement.

### The Co-Evolution of Model Training and Harness Design

A particularly insightful section explores how model training and harness design are becoming coupled. Today's agent products like Claude Code and Codex are post-trained with models and harnesses in the loop, improving models at actions that harness designers think they should be natively good at. This creates a feedback loop: useful primitives are discovered, added to the harness, and then used in training the next generation of models.

However, this co-evolution has interesting side effects for generalization. Changing tool logic can lead to worse model performance -- a form of overfitting to the specific harness used during training. Trivedy cites the Codex-5.3 prompting guide's `apply_patch` tool as an example: a truly intelligent model should have little trouble switching between patch methods, but training with a harness in the loop creates overfitting.

Critically, Trivedy argues that the best harness for your task is not necessarily the one a model was post-trained with. He cites the Terminal Bench 2.0 Leaderboard, where Opus 4.6 in Claude Code scores far below Opus 4.6 in other harnesses, and LangChain's own experience improving their coding agent from Top 30 to Top 5 by only changing the harness.

### The Future of Harnesses

As models get more capable, some of what lives in the harness today will be absorbed into the model. Models will get better at planning, self-verification, and long-horizon coherence natively. But just as prompt engineering continues to be valuable, harness engineering will continue to be useful. Harnesses patch over model deficiencies, but they also engineer systems around model intelligence to make them more effective. A well-configured environment, the right tools, durable state, and verification loops make any model more efficient regardless of its base intelligence.

---

## Key Quotes

> "Agent = Model + Harness. If you're not the model, you're the harness."

> "There are things we want an agent to do that a model cannot do out of the box. This is where a harness comes in."

> "Harnesses today are largely delivery mechanisms for good context engineering."

> "The best harness for your task is not necessarily the one a model was post-trained with."

> "A well-configured environment, the right tools, durable state, and verification loops make any model more efficient regardless of its base intelligence."

---

## Core Takeaways

1. **Agent = Model + Harness is the foundational equation.** Everything that is not the model is the harness, and designing the harness is the primary engineering discipline for building effective agents.

2. **Six core components derive from desired behaviors.** Filesystems (durable state), bash/code execution (autonomous problem-solving), sandboxes (safe environments), memory/search (continual learning), context rot management (sustained performance), and long-horizon execution (complex multi-session tasks).

3. **The filesystem is the most foundational primitive.** It enables durable storage, cross-session persistence, collaboration between agents, and serves as the basis for memory, planning, and git-based version control.

4. **Context rot is a real and addressable problem.** Compaction, tool call offloading, and skills-based progressive disclosure are concrete strategies for maintaining agent performance over long tasks.

5. **Model-harness co-evolution creates overfitting risk.** Models post-trained with specific harnesses may perform worse in different harness environments. The best harness is the one optimized for your specific task, not necessarily the one the model was trained with.

6. **Harness engineering will persist even as models improve.** While some harness features will be absorbed into models, the fundamental need to engineer systems around model intelligence -- environments, tools, state, verification -- will remain valuable.
