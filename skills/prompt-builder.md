# Skill: Prompt Builder
*Version 1.0 — Created February 2026*

---

## PURPOSE

This skill helps Paul design and save reusable prompts. It asks the right questions, writes a clean, properly structured prompt, and saves it to the prompts library with a clear filename — so Paul can find it, reuse it, and build a real personal prompt library over time.

---

## WHEN TO TRIGGER

Activate this skill when Paul says any of:
- "Build me a prompt"
- "Help me write a prompt"
- "Run the prompt builder"
- "I need a reusable prompt for X"
- "Add a prompt to my library"
- Or any time Paul wants to create a prompt he can save and use again

---

## WHAT TO DO — STEP BY STEP

### Step 1 — Ask the 4 Core Questions

Ask Paul these questions **one or two at a time** — not all at once. Wait for answers before moving on. Keep the conversation flowing like a quick design session, not a form.

**The 4 questions:**

1. **What should this prompt DO?**
   - What's the job? What task, behavior, or transformation should it trigger?
   - Example: "Summarize a meeting into action items" / "Act as a strict code reviewer" / "Generate node-graph descriptions from vague ideas"

2. **Who (or what) is the AI playing?**
   - Is there a role, persona, or expert the AI should embody?
   - Example: "A no-nonsense senior engineer" / "A visual thinking coach" / "Just a tool — no persona needed"

3. **What does Paul give it as input?**
   - What will he paste in, attach, or provide each time he uses this prompt?
   - Example: "A block of messy notes" / "A GitHub issue" / "A goal I want to break down"

4. **What should the output look like?**
   - Format, length, tone, structure?
   - Example: "Bullet points only, max 5" / "A short paragraph, casual tone" / "A structured template with headers"

**Optional follow-ups** (ask only if relevant):
- Any constraints? ("Never use jargon" / "Always ask a clarifying question before answering")
- Is this for a specific tool? (Claude, ChatGPT, a system prompt, a Flowise node, etc.)

---

### Step 2 — Draft the Prompt

Write the full prompt using best practices. Structure it clearly:

```
[ROLE / PERSONA]
You are [description of who/what the AI should be].

[CONTEXT]
[Brief framing: what situation this is used in, if helpful]

[TASK]
Your job is to [clear description of what to do].

[INPUT FORMAT]
Paul will provide: [description of what he pastes in]

[OUTPUT FORMAT]
Respond with [format, length, tone, structure].

[CONSTRAINTS]
- [Rule 1, if any]
- [Rule 2, if any]

[EXAMPLE] (optional — add only if it clarifies intent)
Input: [short example input]
Output: [short example output]
```

Adapt the structure to what's needed. Not every prompt needs every section. Short prompts should be short. Complex prompts should use the full structure.

---

### Step 3 — Show Paul the Draft

Present the prompt clearly and ask:
> "Here's the prompt — want to tweak anything before I save it?"

Give Paul a chance to adjust tone, add constraints, or change the output format. Incorporate feedback and re-show if needed.

Keep this loop tight — max 1–2 rounds before saving. Don't over-polish. A good prompt that exists is better than a perfect prompt that doesn't.

---

### Step 4 — Generate the Filename

Create a filename using this format:

```
[category]--[short-description].md
```

**Category examples:**
- `summarizer` — prompts that condense or extract from content
- `reviewer` — prompts that evaluate, critique, or check quality
- `generator` — prompts that produce new content from a brief
- `assistant` — prompts that set up a persistent AI role or persona
- `transformer` — prompts that reformat or restructure input
- `planner` — prompts that break down goals or build plans
- `explainer` — prompts that teach or clarify concepts

**Examples of good filenames:**
- `summarizer--meeting-to-action-items.md`
- `reviewer--code-quality-strict.md`
- `generator--node-graph-from-vague-idea.md`
- `assistant--visual-thinking-coach.md`
- `planner--project-chunk-breakdown.md`

Ask Paul if he wants a different name or category before saving. But offer a good default — don't make him name it from scratch.

---

### Step 5 — Save the Prompt File

Save the file to:
```
ClaudeProjects/prompts/[filename].md
```

The file should contain:

```markdown
# [Prompt Name — human readable title]
*Category: [category] | Created: [Month YYYY] | Version: 1.0*

---

## WHAT THIS PROMPT DOES
[1–2 sentences describing the job this prompt performs]

## WHEN TO USE IT
[1–2 sentences: what situation or input triggers this prompt]

---

## THE PROMPT

[Full prompt text here — exactly as written, ready to paste]

---

## USAGE NOTES
- [Any tip for getting the best results]
- [Any known limitation or edge case]
- (Skip this section if nothing notable to add)
```

---

### Step 6 — Confirm and Celebrate

Tell Paul:
> "Saved as `[filename].md` in your prompts folder. You now have [X] prompt(s) in your library."

Keep it brief. Acknowledge the win. Offer to build another if the momentum is there.

---

## RULES FOR WRITING PROMPTS

- **Be explicit, not clever.** Prompts should tell the AI exactly what to do. Avoid vague language like "help me think about" or "be creative."
- **Front-load the role.** If there's a persona, put it first so it colors everything that follows.
- **Match the tool.** Claude prompts can be conversational. System prompts for Flowise/LangFlow nodes need to be tighter and more directive.
- **One job per prompt.** Don't make a single prompt do five things. Split complex workflows into multiple prompts.
- **Use Paul's language.** If he calls something a "node," use "node." Mirror his mental model.
- **Prompts are prototypes.** Version 1.0 doesn't have to be perfect. It has to be usable. Paul can iterate.

---

## PROMPT LIBRARY INDEX (Optional)

If Paul's prompt library grows, offer to maintain a `prompts/README.md` index file listing all saved prompts with one-line descriptions. Update it each time a new prompt is saved.

Format:

```markdown
# Paul's Prompt Library
*Last updated: [Date]*

| Filename | Category | What it does |
|----------|----------|--------------|
| summarizer--meeting-to-action-items.md | summarizer | Converts messy meeting notes into clean action items |
| reviewer--code-quality-strict.md | reviewer | Reviews code with a strict senior engineer voice |
```

Only create this file if Paul asks for it, or if the library hits 5+ prompts and organization starts to matter.

---

*This skill is part of Paul's ClaudeProjects workspace. It is designed to be invoked any time Paul wants to grow his personal prompt library.*
