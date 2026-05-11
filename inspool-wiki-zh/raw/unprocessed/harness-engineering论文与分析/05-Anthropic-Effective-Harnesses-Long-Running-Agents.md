# Effective Harnesses for Long-Running Agents

> **Source:** https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
> **Author:** Justin Young, Anthropic
> **Published:** November 26, 2025

---

## Overview

This article from Anthropic addresses one of the fundamental challenges of AI-assisted software development: how to get agents to make consistent progress on complex tasks that span hours or even days. The core insight is that context windows are limited, and most complex projects cannot be completed within a single window. Anthropic's solution is a two-agent architecture -- an initializer agent that sets up the environment and a coding agent that makes incremental progress per session -- combined with structured artifacts (feature lists, progress files, git commits) that bridge the gap between coding sessions. The article identifies four common failure modes of long-running agents and provides concrete solutions for each.

---

## Detailed Summary

### The Long-Running Agent Problem

The Claude Agent SDK is a powerful, general-purpose agent harness adept at coding and other tasks requiring tool use for context gathering, planning, and execution. It has context management capabilities such as compaction, which theoretically should enable an agent to work for an arbitrarily long time. However, compaction alone is not sufficient. Even a frontier coding model like Opus 4.5 running on the Claude Agent SDK in a loop across multiple context windows will fall short of building a production-quality web app if given only a high-level prompt.

Claude's failures manifested in two primary patterns:

1. **Attempting to one-shot the app.** The agent tries to do too much at once, often running out of context mid-implementation, leaving the next session to start with a feature half-implemented and undocumented. The agent then has to guess at what happened and spend substantial time getting the basic app working again. This happens even with compaction, which does not always pass perfectly clear instructions to the next agent.

2. **Premature victory declaration.** After some features have been built, a later agent instance looks around, sees that progress has been made, and declares the job done -- even though significant work remains.

This decomposes the problem into two parts: first, setting up an initial environment that lays the foundation for all features; second, prompting each agent to make incremental progress while leaving the environment in a clean state at the end of each session.

### The Two-Agent Solution

Anthropic's solution uses two agent types with different prompts but the same underlying harness:

**1. Initializer Agent** -- The very first agent session uses a specialized prompt that asks the model to set up the initial environment: an `init.sh` script, a `claude-progress.txt` file that keeps a log of what agents have done, and an initial git commit that shows what files were added.

**2. Coding Agent** -- Every subsequent session asks the model to make incremental progress, then leave structured updates. The key insight is finding a way for agents to quickly understand the state of work when starting with a fresh context window, accomplished with the claude-progress.txt file alongside git history.

The inspiration for these practices came from knowing what effective software engineers do every day: leave clear notes, commit often, and ensure the codebase is in a clean state before handing off.

### Feature List

To address the problem of the agent one-shotting an app or prematurely declaring the project complete, the initializer agent is prompted to write a comprehensive feature requirements file expanding on the user's initial prompt. In the claude.ai clone example, this meant over 200 features, each described with category, description, steps, and a `passes: false` flag.

The team chose JSON over Markdown for this file because the model is less likely to inappropriately change or overwrite JSON files. Strongly-worded instructions like "It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality" further reinforce the integrity of the feature list.

Coding agents are prompted to edit this file only by changing the `passes` field -- never by removing or modifying feature descriptions. This creates a structured, tamper-resistant record of what needs to be built and what has been completed.

### Incremental Progress

Given the initial environment scaffolding, each coding agent works on only one feature at a time. This incremental approach turned out to be critical to addressing the agent's tendency to do too much at once. After making a code change, the model is asked to commit its progress to git with descriptive commit messages and write summaries in the progress file. This allows the model to use git to revert bad code changes and recover working states.

### Testing with Browser Automation

A major failure mode observed was Claude's tendency to mark a feature as complete without proper testing. Without explicit prompting, Claude would make code changes and do some testing with unit tests or curl commands, but would fail to recognize that the feature did not work end-to-end. Providing Claude with browser automation tools (Puppeteer MCP) dramatically improved performance, as the agent could identify and fix bugs that were not obvious from the code alone.

The article includes screenshots taken by Claude through the Puppeteer MCP server as it tested the claude.ai clone, demonstrating the agent's ability to interact with the application as a human user would. Some limitations remain: Claude cannot see browser-native alert modals through the Puppeteer MCP, and features relying on these modals tended to be buggier as a result.

### Getting Up to Speed

Every coding agent follows a structured onboarding sequence at the start of each session:

1. Run `pwd` to see the working directory.
2. Read git logs and progress files to understand recent work.
3. Read the feature list and choose the highest-priority incomplete feature.
4. Run `init.sh` to start the development server.
5. Run a basic end-to-end test to verify the app is not in a broken state.
6. Only then begin implementing a new feature.

This approach saves tokens in every session and ensures the agent catches any existing bugs before making them worse with new changes.

### Failure Mode Summary

The article provides a clear table summarizing four common failure modes and their solutions:

| Problem | Initializer Agent | Coding Agent |
|---------|------------------|--------------|
| Declares victory too early | Set up a structured JSON feature list | Read feature list, choose one feature at a time |
| Leaves environment in broken state | Create initial git repo and progress file | Read progress file and git logs, run basic tests, commit and update progress |
| Marks features done prematurely | Set up feature list with passes flags | Self-verify all features, only mark as "passing" after careful testing |
| Has to figure out how to run the app | Write an init.sh script | Read init.sh at session start |

### Future Work

The article identifies open questions: whether a single general-purpose coding agent performs best across contexts, or if specialized agents (testing, QA, code cleanup) could do better at sub-tasks. It also notes that the demo is optimized for full-stack web app development and that generalizing these findings to other fields like scientific research or financial modeling is a future direction.

---

## Key Quotes

> "The core challenge of long-running agents is that they must work in discrete sessions, and each new session begins with no memory of what came before."

> "Claude's failures manifested in two patterns. First, the agent tended to try to do too much at once -- essentially to attempt to one-shot the app."

> "After some features had already been built, a later agent instance would look around, see that progress had been made, and declare the job done."

> "The key insight here was finding a way for agents to quickly understand the state of work when starting with a fresh context window."

> "It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality."

---

## Core Takeaways

1. **Compaction alone is insufficient for long-running tasks.** Even with context compaction, agents lose coherence and make poor decisions about scope and completion across multiple sessions.

2. **Structured artifacts bridge sessions.** Feature lists (JSON with passes flags), progress files, and git commits give each new agent session a clear picture of what has been done and what remains.

3. **One feature at a time is critical.** The incremental approach prevents agents from attempting to one-shot complex applications and leaving the environment in a half-implemented state.

4. **Browser automation is essential for end-to-end verification.** Unit tests and curl commands are not enough; agents need to interact with applications as a human user would to catch real bugs.

5. **Clean state handoffs prevent cascading failures.** Each session should end with the codebase in a mergeable state -- no major bugs, orderly code, and clear documentation of what was done.

6. **JSON is more robust than Markdown for structured data.** Agents are less likely to inappropriately modify JSON files, making them better suited for feature lists and other structured artifacts that must maintain integrity across sessions.
