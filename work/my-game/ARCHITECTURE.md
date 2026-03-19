# [Game Name] — Architecture Blueprint
*Version 0.1 — Started: [Month Year]*

---

## Standing Instructions for Claude Code

These rules apply to every file, every function, every session. No exceptions.

**1. Comment level: Medium to Heavy**
Every function gets a plain-English comment explaining what it does and why it exists. Variable names that aren't obvious get an inline comment. Never assume Paul knows what a term means — if it's jargon, explain it.

**2. Nothing hardcoded — always use Dev Panel flags**
Every number, threshold, timer, and cost defined in GAME_DESIGN.md has a Dev Panel flag. Use the flag. Never hardcode a value that appears in the Dev Panel flag list.

**3. Build the smallest working thing first**
Don't build the full system in one session. Build one piece that works. Get it running. Expand from there. Every session should end with something that runs.

**4. Refer to GAME_DESIGN.md as the source of truth**
All mechanic behavior, edge cases, and Dev Panel defaults live in GAME_DESIGN.md. When in doubt, read the spec. Don't invent behavior that isn't there.

---

## Tech Stack

| Layer | Technology | Notes |
|-------|------------|-------|
| Frontend | React | |
| Styling | CSS / Tailwind | |
| Backend | Node.js + Express | |
| Real-time | Socket.IO | |
| Schema validation | Zod | |
| Package manager | npm | |

---

## Project Structure

```
work/[game-name]/
├── [game-name]code/        ← The actual game code (separate git repo)
│   ├── src/                ← React frontend
│   ├── server/             ← Node.js backend
│   ├── shared/             ← Shared schemas and utilities
│   └── docs/               ← Design doc copies for git backup
├── GAME_DESIGN.md          ← Rules and mechanics (source of truth)
├── ARCHITECTURE.md         ← This file
├── LORE.md                 ← Story and world
└── PHYSICAL_GAME.md        ← Physical game translation
```

---

## Build Phases

| Phase | Name | Status | Description |
|-------|------|--------|-------------|
| 1 | Foundation | Open | Server setup, room codes, app shell |
| 2 | Board | Open | Canvas, tiles, zones |
| 3 | Cards | Open | Card system, types, effects |
| 4 | Turn Engine | Open | Turn structure, card effects |
| 5 | Animation & Audio | Open | Event sequences, sound |
| 6 | AI Integration | Open | Story Wizard, character AI |

---

## Key Systems

### [System Name]
**Purpose:** [What it does]
**Files:** [Where it lives]
**Status:** [Not started / In progress / Done]
**Notes:** [Any important decisions or gotchas]

---

## Dev Panel Architecture

The Dev Panel is a runtime configuration system that exposes all tunable game values. It is organized into collapsible bundles by category:

- Bundle 1: [Category]
- Bundle 2: [Category]

Three access layers:
1. Difficulty Mode selection (presets for players)
2. Bundle toggles (grouped settings)
3. Full Panel (individual flag control for testing)

---

## Schema Files

| File | Purpose |
|------|---------|
| `shared/schema/gameConfig.schema.js` | Root game configuration |
| `shared/schema/cardSchema.js` | Card type definitions |

---

## Port Configuration

- Dev server: `5174` (avoid 5173 — reserved for other projects)
- Backend: `3001`

---

## Open Architecture Questions

- [ ] [Question 1]
- [ ] [Question 2]

---
