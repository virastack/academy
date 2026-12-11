---
title: "Agentic coding"
description: "The plan, code, test loop and subagents in tools like Claude Code and Grok Build (Cursor)."
lastVerified: "2026-12-11"
translationKey: "ai/agentic-coding"
quiz:
  - question: "The result the agent built from the plan is not what you expected. What does the Grok Build (Cursor) team suggest?"
    options:
      - "Revert the changes, write the plan more clearly and run it again"
      - "Fix it step by step with follow-up messages"
      - "Delete the tests and have them rewritten"
      - "Switch to a bigger model in the same conversation"
    answer: 0
    explanation: "The Grok Build (Cursor) team says this is often faster and cleaner. If the agent adds abstractions you did not ask for, set a limit: \"Make only the requested change.\""
  - question: "Why do Claude Code's `/rewind` checkpoints not replace git?"
    options:
      - "They do not write commit messages"
      - "They only cover the last hour"
      - "They only work in plan mode"
      - "They only cover files the agent edited with its own file tools; files changed only by a terminal command and remote actions such as deploys are not covered"
    answer: 3
    explanation: "So commit small and often; each commit is a save point you can return to when the agent next goes wrong."
  - question: "What do you gain by giving \"look at every `fetch` call in the project and report those without error handling\" to a subagent?"
    options:
      - "The subagent uses a more capable model"
      - "The contents of the files it reads stay out of the main conversation; only a summary comes back"
      - "The subagent cannot write files"
      - "The subagent spends fewer tokens"
    answer: 1
    explanation: "A subagent works in its own context window. It does not give a better answer for the same job and it costs tokens; the gain is parallelism, keeping long output out of the main context, and a fresh review."
---

Working with an agent is nothing like the *"ask a question, copy the answer"* pattern of a chat. You give the agent a job: it opens files, changes code, runs commands. Your job is to set the task up properly and to check what comes out.

## The agent loop

The [!claudeCode] docs describe how an agent works in three stages: it **gathers context**, it **takes action**, it **verifies the result**. It repeats the loop until the goal is met, and at each step it picks what to do next based on what it learned from the step before.[^1] You are inside the loop too, and you can stop it and steer it whenever you want.[^1]

When you say *"the cart total is coming out wrong, fix it"*, the agent moves like this: it runs the tests, reads the failure output, searches the relevant files, edits `CartSummary.tsx` and runs the tests again.[^1] So the quality of the result depends on there being a check the agent can use: a test, a linter, a type check. In the [Prompt and context engineering](/academy/ai/prompt-and-context-engineering) guide we called that the "definition of done".

## Plan, implement, test, commit

The Grok Build ([!cursor]) team starts here: the most effective change you can make is to plan before you code.[^2]

### 1. plan

Not every job needs a plan. Plan mode is for changes you want to review before they reach the disk.[^3]

Switch to Plan mode with `Shift+Tab` *(the same shortcut in both tools)*. The agent reads the project without touching any files, asks you questions where it needs to, and produces a plan.[^2][^3] You can edit the plan.

| A plan helps | A plan is overkill |
| --- | --- |
| Adding filtering and sorting to the product list | Changing the text on a button |
| Moving the cart state to another library | Adding a log line |
| Adding a feature in a codebase you don't know | Something you have done many times before |

### 2. implement

Approve the plan and have the agent write the code by following it. If the result is not what you expected, don't try to patch it with follow-up messages: undo the changes, write the plan more clearly and run it again. Grok Build says this usually gives a faster and cleaner result.[^2]

Sometimes the agent adds files, abstractions or flexibility you didn't ask for. When you see that, draw the line: *"Make only the requested change. Don't add features, refactors or abstractions."*[^4]

### 3. test

When the agent says "done", ask for proof: the test output, the command it ran, a screenshot. Reading the proof is faster than verifying everything from scratch.[^5] Having the tests written first also works well (Grok Build's TDD flow):[^2]

1. Have the agent write tests from the expected input-output pairs. Tell it not to write a fake implementation for code that does not exist yet.
2. Run the tests and watch them fail. It should not write application code at this stage.
3. Commit the tests.
4. Ask the agent to write code without touching the tests, until they all pass.
5. Commit the implementation.

In frontend work this means giving the agent the component tests you wrote in the [Component testing with Vitest](/academy/vitest) guide as its target.

**Passing the tests isn't the goal by itself.** The agent sometimes writes code that fits the test inputs instead of a general solution. Say *"Don't special-case the test inputs or hard-code values. If a test is wrong, tell me."*[^4]

### 4. commit

Commit small and often. Every commit is a checkpoint you can return to the next time the agent gets something wrong. [Addy Osmani](https://addyosmani.com)'s rule is clear: do not commit code you cannot explain.[^6]

`/rewind` rolls the code, the conversation or both back to an earlier request, which makes the bolder approach cheap to try.[^5] [!claudeCode]'s checkpoints still don't replace git, though. They cover only the files the agent edited with its own file tools. They do not roll back a file that only a terminal command changed, or operations on remote systems *(a deploy, a database)*.[^1][^5]

> [!TIP]
>
> The faster the agent gets, the more your review matters.[^2] Read the diff, and stop it when it heads the wrong way. Don't leave the agent unattended and expect a flawless result. [Addy Osmani](https://addyosmani.com) also writes that he uses the agent under supervision, watching every step and intervening where he has to.[^6]

## Subagents

A subagent is **a helper agent with its own context window**. It does the heavy work there and returns only a summary to the main conversation.[^7][^8] That keeps your main conversation's context from filling up (see [Prompt and context engineering](/academy/ai/prompt-and-context-engineering)).

For example: *"Look at every `fetch` call in the project and report which ones have no error handling."* The agent is going to read dozens of files. If you hand that to a subagent, the contents of those files never enter the main conversation; only the summary *"these four are missing it"* comes back.

Handing a job to a subagent doesn't get you a better answer, since it runs the same model or a smaller one. What you get is parallelism, long output kept out of the main conversation, a fresh pair of eyes and a restricted set of tools. The price is tokens, and a subagent starting from nothing has to gather context first, so it can end up slower than doing the job directly.[^5] Current models delegate on their own, sometimes more than they should. For simple work, tell them to stay in the main conversation.[^4]

### When a subagent, when the main conversation?

| Use a subagent | Stay in the main conversation |
| --- | --- |
| Work that produces long output you will not look at twice: test output, logs, code searches | Work that needs constant back and forth |
| Independent pieces of research (auth, API, the data layer) | Work where planning, implementing and testing share the same context |
| Having the finished work verified by someone independent | Fast, small changes |

**The ready-made ones:** in [!claudeCode], **Explore**, which is read-only and searches fast, and **Plan**, which researches in plan mode, kick in on their own. Grok Build has **Explore** and **Browser**, which drives the browser and summarizes the noisy DOM output.[^7][^8] You don't have to set these up.

**Writing your own subagent:** if you keep giving the same job with the same instruction, write the subagent into a Markdown file. It goes under `.claude/agents/` in [!claudeCode] and `.cursor/agents/` in Grok Build (Grok Build reads the `.claude/agents/` folder too).[^7][^8] The most important field is `description`: the agent reads it to decide when to hand over.[^7][^8]

```markdown
---
name: a11y-reviewer
description: Reviews accessibility problems in changed components. Use after a component has been written or changed.
tools: Read, Grep, Glob
---

You are a frontend developer who is meticulous about accessibility.
In the changed components, look for: form fields without labels, images
with no `alt` text, interactions you cannot reach with a keyboard, and
insufficient contrast. Do not write to files; report what you find with
the file and line number.
```

In [!claudeCode] you restrict the tools with `tools`. In Grok Build the equivalent is `readonly: true`.[^7][^8]

> [!TIP]
>
> **Keep the writer and the checker separate.** One session writes the code, and another session or a subagent reviews it in a clean context, with no attachment to what was just written.[^5] In the terminal, `/code-review` reviews the diff in a fresh subagent that never saw the conversation.[^5] Put your team's review rules in a `REVIEW.md` at the repository root on the default branch and `/code-review` follows them too.[^9] Grok Build's `verifier` example is the same idea: it tests the work the agent called "done" with suspicion instead of taking the claim at face value.[^8]

> [!WARNING]
>
> A reviewer told to *"find the gaps"* will find something even in solid work, and chasing it produces needless abstraction and defensive code. Tell the reviewer to report only the gaps that affect correctness or the stated requirements.[^5]

Running several agents at once is in [Parallel agents](/academy/ai/parallel-agents), and connecting the spec, code and test roles into one line is in [Building an agent team](/academy/ai/agent-teams). Every subagent spends its own tokens. Start with two or three focused subagents; don't open dozens of general *"helper"* ones.[^8]

<details>
<summary>Debug Mode (Grok Build)</summary>

<ul>
<li>Grok Build's Debug Mode does not fix things by guessing. It produces a few hypotheses first, adds logs to the code, asks you to reproduce the bug, looks at the runtime data to find the root cause and fixes it accordingly. It helps with race conditions, performance problems and *"it used to work"* bugs.[^2]</li>
</ul>

</details>

> [!TIP]
>
> You can watch Cat Wu and [Boris Cherny](https://borischerny.com), who build [!claudeCode], talk about how they use plan mode and subagents in their own workflows.[^10]

## Try it yourself

1. Pick a small feature that touches a few files (sorting the product list by price, say). Ask for it in plan mode, read the plan, then delete or add a step and have it implemented.
2. For the same feature, have the tests written first, watch them fail, then have code written until they pass. Note how many rounds it took.
3. Have a subagent answer *"are there accessibility problems in this change? only report them"*. If you are in [!claudeCode], use `/context` to see how much the main conversation's context moved.

## Going deeper

- **Full course:** Claude Academy, "Claude Code 101" and "Introduction to subagents"; your first tasks with Claude Code and handing work to subagents.[^11][^12]

## Sources

1. [Claude Code: How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) *(doc)* — The agent loop, tools, permission modes and checkpoints.
2. [Cursor: Best practices for coding with agents](https://cursor.com/blog/agent-best-practices) *(article)* — January 9, 2026. Lee Robinson. Plan mode, the TDD flow, parallel agents and Debug Mode.
3. [Claude Code: Common workflows](https://code.claude.com/docs/en/common-workflows) *(doc)* — Plan mode and reviewing a change before it reaches the disk.
4. [Anthropic: Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) *(doc)* — Overengineering, fixating on passing tests, and overusing subagents.
5. [Claude Code: Best practices](https://code.claude.com/docs/en/best-practices) *(doc)* — Asking for proof, `/rewind`, `/code-review`, what subagents cost, and independent review.
6. [Addy Osmani: My LLM coding workflow going into 2026](https://addyosmani.com/blog/ai-coding-workflow/) *(article)* — Frequent commits, not committing code you cannot explain, and using the agent under supervision.
7. [Claude Code: Subagents](https://code.claude.com/docs/en/sub-agents) *(doc)* — What a subagent is, when to use one, how to write one.
8. [Grok Build (Cursor): Subagents](https://docs.grok.com/build/agents-window/subagents) *(doc)* — Subagents in Cursor, running them in parallel and their cost.
9. [Claude Code: Review locally with /code-review](https://code.claude.com/docs/en/code-review-local) *(doc)* — How `/code-review` runs in a subagent and follows `CLAUDE.md` and `REVIEW.md` rules.
10. [Every: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/how-to-use-claude-code-like-the-people-who-built-it) *(video)* — How Claude Code's own developers use plan mode, subagents and code review.
11. [Claude Academy: Claude Code 101](https://academy.claude.com/courses/claude-code-101) *(doc)* — 12 lessons, about 1.5 hours. An introduction to using Claude Code on your own codebase.
12. [Claude Academy: Introduction to subagents](https://academy.claude.com/courses/introduction-to-subagents) *(doc)* — 4 lessons, about 45 minutes. Handing work to subagents that run in their own context window and return a summary.
