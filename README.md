<!--
  LiMMy template repository (early version)
  =========================================
  This is a blank task repository pre-rigged with LiMMy, a tutor that helps
  students understand a task and get unstuck while they work, without doing
  the work for them. To create a new task from it:

  1. Replace the placeholder sections below with your task content. LiMMy is
     topic-agnostic — the task can be a programming exercise, a proof, a data
     analysis, an essay, or anything with clear criteria.
  2. Put any supporting material where it suits the task (e.g. `src/`, `docs/`,
     `data/`). LiMMy reads the README first and follows links from it, and it
     points students to your material rather than replacing it.
  3. State the learning goals explicitly — LiMMy uses them to see which ideas
     the task relies on.
  4. Do NOT ship reference solutions.
  5. Edit POLICY.md to match your course's AI policy. It ships with the strict
     default (hints and explanations only); assistants follow whatever it
     says, and fall back to the strict default where it is silent.
  6. Keep the "Get help with LiMMy" section and the rigging files:
     POLICY.md and AGENTS.md in the root, .agents/LIMMY.md,
     .claude/CLAUDE.md, .claude/commands/limmy.md and
     .github/agents/limmy.md. (.claude/CLAUDE.md only imports AGENTS.md, so
     edit agent instructions in AGENTS.md.)

  Delete this comment block when the task is ready.
-->

# Task title 📝

*Introduce the task here: context, what the student will produce, and why it matters.*

### 💀 Deadline

*When the work should be completed.*

### ✅ Learning Goals

*List the concrete skills this task develops.*

1. …
2. …
3. …

### 🏛 Assignment

*The task itself: exercises, criteria, deliverables. Split into numbered exercises if helpful.*

### ❎ Checklist

- [ ] Completed all exercises to the best of your ability
- [ ] Submitted your work

### 🧭 Get help with LiMMy

While you work on the task, **LiMMy** (*Learn in the Moment, Myself*) can help you understand it and get unstuck. Ask it to rephrase a prompt you find hard to read, explain a concept the task relies on, look at an error with you, or think a problem through. It explains ideas as directly as you like, and when you are stuck it starts with a small hint and gives more only if you need it. It will not write your submission: what help AI assistants may give with the task itself is set out in [`POLICY.md`](POLICY.md) — and whatever it allows, remember that you must be able to explain the work you submit.

LiMMy works with whatever AI assistant you already use:

- **VS Code / Codespaces with Copilot:** select the **LiMMy** agent in the Copilot Chat agent picker, or just ask: *"Run LiMMy"*.
- **CLI agents (Claude Code, Codex, Gemini CLI, …):** open the agent in this repository and say *"Run LiMMy"* (in Claude Code you can also type `/limmy`).
- **Web chat (ChatGPT, Claude, …):** paste the contents of [`.agents/LIMMY.md`](.agents/LIMMY.md) and [`POLICY.md`](POLICY.md) into the chat along with the task description and your work, then ask your question.

You can ask in any language. LiMMy is an early version; tell your teacher what works and what does not.
