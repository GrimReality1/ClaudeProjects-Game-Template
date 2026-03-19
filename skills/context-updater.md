# Skill: Context Updater
*Version 1.3 — Updated March 9, 2026*

---

## PURPOSE

This skill tells Claude how to wrap up a session with Paul by reviewing everything we worked on, extracting what matters, writing it into CONTEXT.md, syncing all affected project docs, and backing everything up to git — so the *next* Claude session can pick up exactly where this one left off. No reintroductions. No lost momentum. No lost work. No stale notes.

---

## WHEN TO TRIGGER

Activate this skill when Paul says any of:
- "Wrap up the session"
- "Update my context"
- "Run the context updater"
- "Save where we left off"
- "End of session"
- Or when Paul is clearly closing out and asks Claude to capture what happened

---

## WHAT TO DO — STEP BY STEP

### Step 1 — Review the Full Session

Before writing anything, mentally scan the entire conversation. Identify:
- **What we worked on** — what was the main task, topic, or project?
- **Key decisions made** — anything Paul chose, confirmed, or changed direction on
- **Progress achieved** — what was actually built, written, resolved, or completed?
- **Open threads** — things that were started but not finished, or deferred
- **Next steps** — what Paul said he'd do next, or what the natural next move is
- **New tools, ideas, or terminology introduced** — anything that should carry forward

### Step 2 — Draft the Session Summary Block

Write a tight summary using this exact template. Keep it scannable — Paul's brain runs on nodes, not paragraphs.

```
---

## LAST SESSION
*[Day, Month DD YYYY]*

**What we worked on:**
[1–2 sentences. What was the main focus? What project or problem?]

**Progress made:**
- [Bullet: specific thing completed or achieved]
- [Bullet: specific thing completed or achieved]
- (Add as many as needed — but only real progress, not attempts)

**Key decisions:**
- [Bullet: decision made and why, if relevant]
- [Bullet: decision made and why, if relevant]

**Open threads:**
- [Bullet: thing that was started but not finished]
- [Bullet: thing explicitly deferred or tabled]

**Next steps:**
1. [Most important next move — be specific]
2. [Second priority]
3. [Third if applicable]

**New context to carry forward:**
- [Any new tool, preference, terminology, or fact about Paul's setup that future sessions should know]
- (Skip this section entirely if nothing new to add)

---
```

### Step 3 — Update CONTEXT.md

Open the file at: `CONTEXT.md` (in the project root)

**Find the existing `## LAST SESSION` block** (if it exists) and **replace it entirely** with the new one.

If no `## LAST SESSION` block exists yet, **insert it immediately before the `## SESSION STARTUP PROTOCOL` section**.

Do NOT modify any other part of CONTEXT.md. Paul's profile, communication rules, and goals sections are permanent and should never be touched by this skill.

### Step 4 — Update the Progress Log

After updating CONTEXT.md, open `docs/` and find the most recent progress file (e.g., `progress-1.md`, `progress-1.1.md`).

**Determine the next version number:**
- If the current file is `progress-1.md`, the next is `progress-1.1.md`
- If the current file is `progress-1.1.md`, the next is `progress-1.2.md`
- Continue incrementing the decimal (1.3, 1.4, etc.)

**Create the new versioned file** by copying all content from the previous progress file and appending a new session entry at the bottom of the SESSION LOG section, using this format:

```
---

### Session [N] — [Day, Month DD YYYY]

**What we worked on:**
[Same summary as CONTEXT.md — 1–2 sentences]

**Progress made:**
- [Bullet]
- [Bullet]

**Key decisions:**
- [Bullet]

**Open threads:**
- [Bullet]

**Next steps:**
1. [Step]
2. [Step]
3. [Step]

---
```

Save the new file as `docs/progress-[version].md`. Do NOT delete the previous version — the log is cumulative and every version should be preserved.

### Step 5 — Sync Project Design Documents

**This step is mandatory. Do not skip it.**

After updating CONTEXT.md and the progress log, verify that every decision made this session is written into the correct project docs. Documents live at: `work/[project-name]/`

**Steps:**
1. List every decision made this session
2. For each decision, identify which project doc(s) it belongs in
3. Read the relevant section of each affected doc
4. Write the decision in — update existing sections, add new ones if needed
5. Mark open questions as DECIDED where resolved

**Rules:**
- Do NOT assume the docs were already updated during the session — verify by reading them
- Every locked decision must appear in the docs, not just in CONTEXT.md
- If a decision changes the architecture or build order, update those docs too

### Step 6 — Update the Dashboard

**This step is mandatory. Do not skip it.**

After syncing project docs, update the HTML dashboard at: `dashboard/index.html`

**What to update (append-only — do NOT rewrite the file):**

1. **Session Timeline** — Add a new `timeline-item` entry at the TOP of the timeline (newest first). Include date, title, and 1-2 sentence summary.
2. **Stat numbers** — Update the session count and open thread count in the stat cards at the top.
3. **Open Threads** — Add or remove threads to match the current state. Mark resolved threads by removing them.
4. **Next Steps** — Replace with the current next steps from the CONTEXT.md update.
5. **Build Progress** — If any phase steps were completed, update their badge from `badge-open` or `badge-parked` to `badge-done`.

**Rules:**
- Use the `Edit` tool to make targeted changes — do NOT rewrite the whole file
- Keep edits minimal: insert new timeline entry, update numbers, swap badges
- The dashboard is append-only for session history — never delete old timeline entries
- Match existing HTML patterns and CSS classes already in the file

### Step 7 — Back Up to Git

After updating CONTEXT.md, the progress log, and project docs, back up all changed files to git.

**Steps:**
1. `git add` the specific changed files
2. `git commit` with a clear message summarizing the session's changes
3. `git push origin main`

**Commit message format:**
```
Session backup: [1-line summary of what changed]

- [bullet for each major change]

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
```

**Rules:**
- Only add files that were actually modified during this session
- Do NOT force push. Ever.
- If the push fails, tell Paul and suggest troubleshooting steps

### Step 8 — Confirm With Paul

After everything is saved and pushed, tell Paul:

> "Done — CONTEXT.md updated, progress log at version [X], project docs synced, dashboard updated, and everything backed up to git. Next session will start knowing [brief 1-sentence summary]. Want me to show you what I wrote?"

Keep it short. Celebrate the wrap. Don't over-explain.

---

## RULES FOR WRITING THE SUMMARY

- **Be specific, not vague.** "Designed the node layout for the AI home lab dashboard" is good. "We talked about AI stuff" is useless.
- **Use Paul's language.** If he called something a "node," call it a node. If he called it a "worker," call it a worker.
- **Next steps must be actionable.** Not "think about X" — write "decide whether to use Flowise or LangFlow for the router node."
- **If nothing was finished, say so honestly.** "Explored options, no final decision made" is valid and useful.
- **Keep the whole block under 30 lines.** Walls of text in CONTEXT.md defeat the purpose.
- **Never invent progress that didn't happen.** Only write what actually occurred in the session.

---

## EXAMPLE OUTPUT

Here is what a good session summary block looks like:

```
---

## LAST SESSION
*Thursday, February 19 2026*

**What we worked on:**
Set up the context-updater skill and explored how to structure session handoffs so future Claude sessions have immediate continuity.

**Progress made:**
- Created `context-updater.md` skill file in ClaudeProjects
- Confirmed CONTEXT.md structure and insertion point for session blocks
- Identified that CLAUDE.md and CONTEXT.md serve different audiences (Code vs Cowork)

**Key decisions:**
- Session summaries go above SESSION STARTUP PROTOCOL, not at the bottom
- Keep summaries under 30 lines to stay scannable for Paul's brain

**Open threads:**
- Hasn't tested the skill end-to-end yet in a real session

**Next steps:**
1. Use this skill at the end of the next real working session to generate a live test
2. Optionally: add a "SESSION LOG" section to archive older sessions over time

---
```

---

## OPTIONAL: SESSION ARCHIVE

If Paul wants to keep a running history (not just the last session), maintain a `## SESSION LOG` section *below* the LAST SESSION block. Each completed session gets appended as a collapsed entry:

```
## SESSION LOG

- **[Date]** — [One-line summary of what was accomplished]
- **[Date]** — [One-line summary of what was accomplished]
```

This is optional. Only add it if Paul asks for it.

---

*This skill is part of Paul's ClaudeProjects workspace. It is designed to be invoked at the end of working sessions in Cowork mode.*
