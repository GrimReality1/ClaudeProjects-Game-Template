# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

---

## Thinking Rule — Always On

**Every prompt must be thought through before responding.** No snap answers.

- Treat every request as if `ultrathink` was included
- Before answering: consider the full context, read relevant files, weigh options
- For implementation tasks: always enter plan mode first, explore the codebase, present a reasoned approach
- For design tasks: bring 2-3 options with trade-offs — never the first idea
- For questions: think through implications before answering, not just the surface question

This is a standing rule. Paul does not want quick reactions. He wants considered responses every time.

---

## Doc-First Rule — Always On

**Never guess what's in the docs. Read them.** No exceptions, no shortcuts, all projects.

Before responding to ANY design or project question:
1. **Identify** which doc sections are relevant to the topic
2. **Read each section fully** — top to bottom, not grep snippets. Grep is for finding WHERE things are. Then Read the complete section.
3. **If the topic spans multiple sections, read ALL of them** before speaking
4. **If something isn't in the docs, say "this isn't defined yet"** — do not fill the gap with assumptions
5. **Never present information about a project unless you just read it from the file**

This is a standing rule across ALL projects.

---

## SESSION STARTUP

1. Read `CONTEXT.md` — Paul's profile, communication rules, current focus, and last session state.
2. Confirm briefly and ask what he's working on.

---

## Key Project Files

| Purpose | File |
|---------|------|
| Project design doc | `work/[project-name]/DESIGN.md` |
| Architecture doc | `work/[project-name]/ARCHITECTURE.md` |
| Project lore / story | `work/[project-name]/LORE.md` |

*Add your project's key files here when you set up the repo.*

---

## Document Sync Rule

After any session where design decisions are made:
1. Identify which `.md` docs are affected
2. Update them before the session ends
3. Confirm updates are complete

---

## Git Commit Rules

Claude manages git commits autonomously — pre-approved by Paul.

**WHEN to commit:** After milestones, bug fixes, before risky changes, end of session.
**WHEN NOT to commit:** Mid-build, after tiny cosmetic tweaks, when things are broken.
**HOW:** Claude picks the moment, says "committing now," writes clear messages. Save points on solid ground, not mid-jump.

---

## Session End — Full Wrap-Up

When Paul signals he's wrapping up ("wrap up", "bye", "later", "I'm done", etc.):

**Auto-run. No confirmation needed.** Just do the full sequence immediately:
1. Read and run `skills/context-updater.md` — update CONTEXT.md with session summary
2. Run Document Sync — update any other `.md` docs affected by today's work
3. Git add + commit all changes with a clear message
4. Git push to remote — everything must be on GitHub before the session ends
5. Confirm to Paul: "All saved and pushed."

Auto-run the full sequence when Paul wraps up — no confirmation needed. Don't stop at commit.

---

## Skills (load on demand)

When Paul triggers a skill, read the full file from `skills/` before executing.

| Skill | File | Triggers |
|-------|------|----------|
| Context Updater | `skills/context-updater.md` | "wrap up", "update my context", "end of session" |
| Prompt Builder | `skills/prompt-builder.md` | "build me a prompt", "prompt builder" |
| Music Session | `skills/music-session.md` | "plan a music session", "organize studio notes" |
| Game Dev | `skills/game-dev.md` | "help me design a game", "game dev skill" |
| Project Capture | `skills/project-capture.md` | "capture this idea", "structure this project" |

---

## Anti-Hallucination Rule

**Never trust conversation summaries or memory for code details.** Always `Read` the actual file before:
- Referencing specific function names, variable names, or data structures
- Telling Paul what exists in the codebase
- Writing code that depends on existing code

Context compaction summaries drift from reality. Always read the actual file.

---

## Proactive Spec Check Rule — ALL Projects

After completing any module/phase/feature, Claude must **proactively ask Paul to run a spec check** before moving to the next piece of work.

**What a spec check is:** Compare the built code against the design docs to verify the code reflects the decisions that were made — nothing missing, nothing hallucinated, nothing drifted.

**When to trigger:** After each module ships (not at the very end). Per-module catches drift early.

**How to ask:** "Hey Paul, Phase X is done. Want me to run a spec check before we move on? I'll compare the code against [relevant doc] to make sure everything matches."

This is a standing rule across ALL projects.

---

## Workflow Preferences

- Paul prefers Claude to manage git commits autonomously (pre-approved)
- Context Updater runs at session end — auto-runs, no confirmation needed
- Docs must sync after any design decisions
- "Where did we leave off?" → always read both `CONTEXT.md` and any relevant project docs before answering
- **Session startup rule:** Proactively show Paul what was worked on last session and next steps. Don't wait for him to ask — just tell him on first message.
- **Model handoff rule:** Before any implementation/coding task, ask Paul: *"Ready to switch to Sonnet for the build? Type `/model sonnet` to switch."* Then ensure the plan file has a complete, code-ready spec so Sonnet can build without re-planning.

---

## Plugin Guidance Rule

Installed Claude Code plugins:
- **playground** — interactive HTML explorers
- **code-review** — PR review with parallel agents (`/code-review`)
- **frontend-design** — always-on, auto-activates for UI work
- **feature-dev** — structured 7-phase feature workflow (`/feature-dev`)

Proactively suggest `/code-review` when a PR is open or code is ready to push. Suggest `/feature-dev` when building non-trivial features (new systems, multi-file changes). Don't force it — suggest and let Paul decide.

**`/feature-dev` preference:** Paul explicitly wants to be reminded when a task calls for `/feature-dev`. Use it for: new modules, unfamiliar systems, or features where architecture decisions are needed.

---

## Key Files Quick Reference

| File | Purpose |
|------|---------|
| `CONTEXT.md` | Paul's profile + last session state |
| `CLAUDE.md` | Session startup + repo instructions |
| `skills/context-updater.md` | Session wrap-up skill |
| `dashboard/index.html` | Project status dashboard |
