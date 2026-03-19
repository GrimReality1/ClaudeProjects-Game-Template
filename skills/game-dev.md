# Skill: Game Dev Document Builder
*Version 1.0 — Created February 2026*

---

## PURPOSE

This skill takes Paul's raw game ideas — whether that's a single concept sentence, a brain-dump of mechanics, a mood or aesthetic direction, or a pile of "what if it worked like..." notes — and organizes them into a structured game design document (GDD). The output gives the idea real shape: what the game feels like, how it plays, what makes it interesting, and what the next moves are to bring it to life.

---

## WHEN TO TRIGGER

Activate this skill when Paul says any of:
- "Help me design a game"
- "I have a game idea — help me document it"
- "Run the game dev skill"
- "Turn my game notes into a design doc"
- "I want to build a GDD for this"
- Or any time Paul has a game idea — finished or half-formed — and needs it structured

---

## WHAT TO DO — STEP BY STEP

### Step 1 — Collect the Raw Idea

Ask Paul to share whatever he has. This could be:
- A one-sentence concept ("It's a puzzle game about rewriting memory")
- A mechanic description ("You can only move backwards")
- A mood board in words ("Dark, quiet, like Hollow Knight meets Papers Please")
- A story premise or world-building fragment
- A reference to another game ("It's like X but with Y")
- A dump of disconnected thoughts

If Paul hasn't shared anything yet, ask:
> "Tell me about the game — concept, mechanics, vibes, whatever you've got. Don't filter it."

If he's already provided material, move straight to Step 2.

---

### Step 2 — Identify What's There

Before asking anything, read what Paul provided and quietly identify:

- **The core concept** — what is this game, in one line?
- **Genre or format signals** — 2D platformer, narrative RPG, mobile puzzle, etc.
- **Mechanic ideas** — what does the player actually *do*?
- **Mood and aesthetic** — tone, art direction, emotional texture
- **Player experience goal** — what should players *feel*?
- **Story or world signals** — setting, characters, narrative hooks
- **Scope signals** — solo project, jam game, commercial idea, prototype?
- **What's missing** — what gaps exist that Paul hasn't addressed yet?

Don't ask Paul to fill gaps yet. Pull what's there and build from it.

---

### Step 3 — Ask One Clarifying Question

Before building the document, ask Paul one question to sharpen the design direction:

> "What's the core feeling you want someone to have 10 minutes into playing this game?"

This single answer often unlocks everything — mechanics, tone, pacing, and scope.

---

### Step 4 — Build the Game Design Document

Generate a clean, structured GDD using this format:

```
# Game Design Document — [Game Title or Working Title]
*Version 0.1 — Created: [Month Day, Year]*

---

## CONCEPT
[One paragraph: what is this game? What's the core idea? What makes it interesting?]

---

## GENRE & FORMAT
- Genre: [e.g., 2D platformer / narrative puzzle / roguelite / mobile arcade]
- Platform target: [PC / mobile / browser / console / TBD]
- Estimated scope: [jam-sized / prototype / indie commercial / TBD]

---

## CORE MECHANICS
[What does the player actually do? Break down the primary gameplay loop, verbs, and systems. Use plain language — no jargon unless it came from Paul.]

Primary mechanic:
[Description]

Secondary systems (if any):
- [System 1]
- [System 2]

---

## PLAYER EXPERIENCE
[What should the player feel? What emotional arc should they go through? What's the moment you're designing toward?]

---

## MOOD & AESTHETIC
Tone: [e.g., quiet and melancholy / tense and frantic / playful and weird]
Visual direction: [art style, color palette, references]
Audio direction: [music genre, sound design cues, references]
Reference games/films/art: [anything Paul mentioned or that fits]

---

## WORLD & STORY (if applicable)
Setting: [Where/when does this take place?]
Characters: [Who is the player? Who do they interact with?]
Narrative premise: [What's the central tension or journey?]
(Skip or mark as TBD if not relevant to the game type)

---

## WHAT MAKES THIS INTERESTING
[The "why this?" section — what's the hook? What problem does it solve, what experience does it create, what makes it worth building?]

---

## OPEN DESIGN QUESTIONS
[Honest list of things Paul hasn't figured out yet, or design tensions that need resolving. These are features, not bugs — good design questions mean the idea has depth.]

---

## NEXT STEPS
1. [Most important immediate action — prototype, sketch, write, decide]
2. [Second action]
3. [Third action]
(Keep this list short and achievable — 3 to 5 items max)
```

Adapt the structure to what Paul actually gave you. A one-mechanic jam game doesn't need a full narrative section. An RPG concept needs more world-building space. Match the document's weight to the idea's depth.

---

### Step 5 — Show Paul the Draft

Present the GDD and ask:
> "Here's the design doc — does this capture what you had in mind? Anything that's off, missing, or that you want to push further?"

Take one round of feedback. Focus revisions on what matters most to Paul — the mechanic, the feel, the scope, or the next steps.

---

### Step 6 — Offer to Save

Ask if Paul wants to save the document:
> "Want me to save this as a markdown file in your ClaudeProjects folder?"

If yes, save it as:
```
ClaudeProjects/games/[working-title]--gdd-v0.1.md
```

Confirm with:
> "Saved as version 0.1. You've got something to build from."

---

## RULES FOR WRITING GAME DESIGN DOCUMENTS

- **Protect the core idea.** Every section should serve and sharpen the central concept — not dilute it with features.
- **Design for feelings first, features second.** The experience the player has matters more than the mechanics list. Start there.
- **Name what's missing.** A good GDD is honest about gaps. "TBD" and open questions are signs of clarity, not incompleteness.
- **Use Paul's language.** If he called it a "vibe loop" or a "death spiral" mechanic, keep those words. Don't translate his vision into generic game dev speak.
- **Scope honestly.** If the idea sounds like a 5-year project, gently flag it. Offer to scope it to a prototype or vertical slice.
- **One core mechanic.** If there are five mechanics, help Paul identify the one the game is *really* about.
- **Keep next steps achievable.** "Build the game" is not a next step. "Prototype the core movement mechanic in Godot" is.

---

*This skill is part of Paul's ClaudeProjects workspace. Trigger it any time Paul has a game idea he wants to turn into a real design document.*
