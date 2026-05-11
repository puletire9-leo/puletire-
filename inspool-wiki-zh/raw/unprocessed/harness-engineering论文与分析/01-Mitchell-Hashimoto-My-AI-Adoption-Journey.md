# My AI Adoption Journey

> **Source:** https://mitchellh.com/writing/my-ai-adoption-journey
> **Author:** Mitchell Hashimoto
> **Published:** February 5, 2026

---

## Overview

This is the blog post where the term "harness engineering" was first coined. Mitchell Hashimoto -- the creator of Vagrant, Packer, and Terraform -- shares his personal journey from AI skeptic to AI power user, describing a measured, six-step progression that transformed how he works. Unlike the hype-driven narratives common in AI discourse, Mitchell offers a grounded, practitioner-focused account of what it actually takes to derive value from AI coding tools. The post is notable for its honesty about the friction of adoption, the importance of understanding agent limitations, and the introduction of a framework -- "harness engineering" -- that has since become a foundational concept in the AI engineering community.

---

## Detailed Summary

Mitchell begins by framing his approach to adopting any meaningful tool as a three-phase process: (1) a period of inefficiency, (2) a period of adequacy, and (3) a period of workflow-altering discovery. He notes that he typically has to force himself through phases 1 and 2 because he already has workflows he is comfortable with. This pragmatic framing sets the tone for the entire post -- this is not a story of overnight transformation, but of deliberate, sometimes painful effort to find genuine value.

He is explicit that the blog post itself was "fully written by hand, in my own words," a meta-commentary on the subject matter that underscores his commitment to authenticity in a field awash with AI-generated content.

### Step 1: Drop the Chatbot

Mitchell's first recommendation is to stop using chatbots (ChatGPT, Gemini on the web, etc.) for meaningful coding work. While he acknowledges that chatbots have real value and remain a daily part of his AI workflow, he argues their utility in coding is "highly limited" because the user is mostly hoping the model produces correct results based on prior training, and correcting errors requires repeated human intervention.

He shares his own "oh wow" moment: pasting a screenshot of Zed's command palette into Gemini and asking it to reproduce the UI with SwiftUI. The result was impressive enough that the command palette shipped in Ghostty for macOS is only lightly modified from what Gemini produced. But when he tried to replicate this success for other tasks, particularly in brownfield projects, the chat interface consistently produced poor results, and the constant copy-pasting of code and command output made it "very obviously far less efficient than me doing the work myself."

His prescription is clear: to find real value, you must use an **agent** -- defined as an LLM that can chat and invoke external behavior in a loop, with at minimum the ability to read files, execute programs, and make HTTP requests.

### Step 2: Reproduce Your Own Work

Mitchell describes his initial experience with Claude Code as underwhelming. He was not getting good results and felt that touching up everything the agent produced was taking more time than doing the work himself. Rather than giving up, he adopted a rigorous approach: he **forced himself to reproduce all his manual commits with agentic ones**, literally doing the work twice -- once manually, then fighting an agent to produce identical results in quality and function (without the agent seeing his manual solution).

He calls this process "excruciating" because it got in the way of simply getting things done. But through this deliberate practice, he discovered from first principles what others had been saying, and the self-discovery led to a stronger fundamental understanding. His key findings were:

1. Break down sessions into separate clear, actionable tasks -- don't try to "draw the owl" in one mega session.
2. For vague requests, split the work into separate planning vs. execution sessions.
3. If you give an agent a way to verify its work, it more often than not fixes its own mistakes and prevents regressions.

He also learned the edges of what agents were good at and, importantly, when **not** to reach for an agent. Using an agent for tasks it will likely fail at is a big waste of time, and knowing when to avoid this leads to significant time savings.

### Step 3: End-of-Day Agents

Mitchell's next pattern was to block out the last 30 minutes of every day to kick off one or more agents. His hypothesis was that he could gain efficiency by having the agent make positive progress during times he could not work anyway. The categories of work that proved most useful included:

- **Deep research sessions** -- surveying fields, finding libraries with specific license types, and producing multi-page summaries with pros, cons, development activity, and social sentiment analysis.
- **Parallel agents attempting different vague ideas** -- not expecting shippable results, but illuminating "unknown unknowns" for the next day.
- **Issue and PR triage/review** -- using GitHub CLI to spin up parallel agents for triage, producing reports to guide high-value or low-effort task selection.

He emphasizes that he did not go as far as having agents running in loops all night. Most tasks completed in under 30 minutes. But the pattern gave him a "warm start" the next morning that accelerated his work.

### Step 4: Outsource the Slam Dunks

By this stage, Mitchell had high confidence about which tasks his AI excelled at. His next step was to let agents handle all high-confidence tasks while he worked on other things. Each morning, he would filter the prior night's triage results to find issues the agent would almost certainly solve well, then keep agents running in the background (one at a time) while he did deep, focused work on tasks he enjoyed.

A critical insight at this stage: **turn off agent desktop notifications.** Context switching is expensive, and it is the human's job to control when to interrupt the agent, not the other way around.

Mitchell also addresses the widely discussed Anthropic skill formation paper, noting that while you trade off skill formation for delegated tasks, you continue to form skills naturally in the tasks you continue to work on manually. At this point, he was firmly in "no way I can go back" territory.

### Step 5: Engineer the Harness

This is the most consequential section of the post, where Mitchell introduces the term that would spark an entire engineering discipline. He observes that agents are far more efficient when they produce correct results the first time, and the most reliable way to achieve this is to give agents fast, high-quality tools that automatically tell them when they are wrong.

He writes:

> "I don't know if there is a broad industry-accepted term for this yet, but I've grown to calling this 'harness engineering.' It is the idea that anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again."

This comes in two forms:

1. **Better implicit prompting (AGENTS.md)** -- For simple recurring issues like the agent running wrong commands or finding wrong APIs, update the AGENTS.md file. Mitchell links to a real example from the Ghostty project where each line in the file is based on a bad agent behavior, and the file "almost completely resolved them all."
2. **Actual, programmed tools** -- Scripts for taking screenshots, running filtered tests, and other automated verification mechanisms, typically paired with AGENTS.md changes to inform the agent about their existence.

Mitchell describes this as where he is at today: making an earnest effort to prevent agents from ever repeating mistakes, or conversely, enabling agents to verify they are doing the right thing.

### Step 6: Always Have an Agent Running

Mitchell's current goal is to have an agent running at all times. If an agent is not running, he asks himself whether there is something an agent could be doing. He particularly likes combining this with slower, more thoughtful models like Amp's deep mode (GPT-5.2-Codex), which can take 30+ minutes to make small changes but tends to produce very good results.

He is candid about his current effectiveness: he estimates he is only able to keep a background agent running 10-20% of a normal working day. He does not want to run agents for the sake of running agents -- only when there is a task that would be truly helpful. Part of the challenge is improving his own workflows to maintain a constant stream of high-quality delegable work.

---

## Key Quotes

> "I don't know if there is a broad industry-accepted term for this yet, but I've grown to calling this 'harness engineering.' It is the idea that anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again."

> "Immediately cease trying to perform meaningful work via a chatbot. Chatbots have real value and are a daily part of my AI workflow, but their utility in coding is highly limited."

> "To find value, you must use an agent. An agent is the industry-adopted term for an LLM that can chat and invoke external behavior in a loop."

> "I forced myself to reproduce all my manual commits with agentic ones. I literally did the work twice."

> "Very important at this stage: turn off agent desktop notifications. Context switching is very expensive."

> "I don't want to run agents for the sake of running agents. I only want to run them when there is a task I think would be truly helpful to me."

---

## Core Takeaways

1. **Adoption is a deliberate process.** Mitchell's six-step journey took sustained effort and willingness to push through frustration. There were no shortcuts -- value emerged from disciplined experimentation.

2. **Agents, not chatbots.** The shift from chat interfaces to agentic coding tools is the foundational prerequisite for deriving real productivity value from AI.

3. **Know your agent's boundaries.** Understanding what agents are good at -- and just as importantly, what they are bad at -- is essential for effective delegation. Using agents for tasks they will likely fail at wastes more time than it saves.

4. **Harness engineering is the key multiplier.** The most impactful practice is not just using agents, but systematically engineering the environment so that agents make fewer mistakes over time. This creates a compounding productivity advantage.

5. **AGENTS.md as a living document.** Every line in an AGENTS.md should trace back to a real agent failure. The file is not documentation -- it is a behavioral correction layer.

6. **Human attention is the scarce resource.** The goal is not to maximize agent usage, but to free human time and attention for the work that requires deep thinking and creative judgment.
