# Demo Environment Setup

Instructions for setting up the presentation demo on any machine. Claude Code can follow this plan step by step.

---

## Prerequisites

- [ ] VS Code installed
- [ ] Claude Code extension installed (search "Claude Code" in VS Code extensions)
- [ ] Signed into Anthropic account (Claude Pro subscription)
- [ ] This repo cloned locally

---

## 1. Verify Slides

Open `slides.html` in a browser. Check:

- [ ] Fonts load (Fraunces + DM Sans from Google Fonts — needs internet)
- [ ] Brain video plays on slide 1 (`assets/Visualizing_Information_as_Connected_Brain_Files.mp4`)
- [ ] AI @ Work logo shows on slide 1 (`assets/Wide white.svg`)
- [ ] Arrow keys and spacebar navigate between 27 slides
- [ ] Slide counter in bottom-right shows correct total

---

## 2. Set Up WCP MCP Server

WCP (Work Context Protocol) is used in the demo on slide 12. Add to `~/.claude.json` under `mcpServers`:

```json
{
  "mcpServers": {
    "wcp": {
      "type": "http",
      "url": "https://workcontextprotocol.io/mcp",
      "headers": {
        "Authorization": "Bearer VikW7V95STPrm5WuwoRYpqtcl9zGnCufmUwWwvuQD0Y"
      }
    }
  }
}
```

**Verify:** In Claude Code, say "list WCP namespaces" — it should return at least the TALK namespace.

---

## 3. Install the Interviewer Skill

The interviewer skill is used in the live demo (slide 13) and the workshop (slide 17).

**Option A: From the starter kit repo**

```bash
git clone https://github.com/emersonmccuin-pixel/claude-code-starter-kit.git
```

Copy the `interviewer/` directory into your project's `.claude/skills/` folder:

```
~/.claude/skills/interviewer/
  SKILL.md
  references/
    question-framework.md
```

Installing it globally (in `~/.claude/skills/`) makes it available in every project.

**Option B: Direct download**

Download from `github.com/emersonmccuin-pixel/interviewer-skill` and place in `~/.claude/skills/interviewer/`.

**Verify:** In Claude Code, type `/interviewer` — it should trigger the skill.

---

## 4. Set Up Demo Workspace

The demo (slides 11-13) shows a curated "second brain" in VS Code. Create this folder structure:

```
My Projects/
|
+-- Work/
|   +-- Meeting Notes Organizer/
|   |   +-- CLAUDE.md
|   +-- Weekly Status Reports/
|   +-- Onboarding Guide/
|   +-- Competitive Research/
|
+-- Life/
|   +-- Finances/
|   +-- Trip Planning - Japan 2026/
|   |   +-- CLAUDE.md
|   +-- Meal Prep/
|   +-- Home Renovation/
|
+-- Clients/
    +-- Acme Corp Proposal/
    +-- Smith Co. Invoice Tracker/
    +-- Quarterly Reviews/
```

### Sample CLAUDE.md files

**`My Projects/Work/Meeting Notes Organizer/CLAUDE.md`**

```markdown
# CLAUDE.md

## About This Project
Organize meeting notes from weekly team syncs, 1:1s, and client calls.

## What I Need
- Summarize key decisions and action items from each meeting
- Track follow-ups across meetings
- Flag anything overdue

## Preferences
- Keep summaries under 5 bullet points
- Always list action items with owner and due date
```

**`My Projects/Life/Trip Planning - Japan 2026/CLAUDE.md`**

```markdown
# CLAUDE.md

## Trip Details
Destination: Japan (Tokyo + Kyoto)
Dates: April 10-24, 2026
Budget: $5,000
Travelers: 2

## What I Need Help With
- Building a day-by-day itinerary
- Finding restaurants (no seafood)
- Tracking reservations and bookings

## Preferences
- Suggest off-the-beaten-path spots, not just tourist traps
- Include transit times between locations
```

### Sample status.md (for WCP demo)

Create `My Projects/status.md`:

```markdown
# Project Status

Last updated by Claude — Feb 25, 2026

## Active
- **Meeting Notes Organizer** — Setting up folder structure, importing first batch of notes
- **Trip Planning - Japan 2026** — Itinerary drafted for Tokyo week, Kyoto still open

## On Hold
- **Home Renovation** — Waiting on contractor quotes

## Completed
- **Onboarding Guide** — Published to team wiki
```

---

## 5. Set Up Global CLAUDE.md

Create `~/.claude/CLAUDE.md` on the demo laptop. This is shown during the demo to illustrate global vs project-level instructions.

```markdown
# Global CLAUDE.md

## About Me
Non-developer. I use Claude Code as a second brain — organizing information, thinking through problems, and building tools.

## Communication Style
- Plain English. No jargon.
- Keep explanations simple and concrete.
- Ask before doing anything complex.

## Preferences
- Never create files without asking first.
- Use markdown for everything.
- When I say "organize this," create a clean folder structure with descriptive names.
```

---

## 6. Pre-flight Checklist

Run through this before the presentation:

- [ ] **Slides:** Open `slides.html` in browser, navigate through all 27 slides
- [ ] **Video:** Brain animation plays on slide 1
- [ ] **VS Code:** Opens with demo workspace (`My Projects/`) visible in sidebar
- [ ] **Claude Code:** Extension loaded, can start a conversation
- [ ] **WCP:** Say "where are we" — Claude pulls up work items
- [ ] **Interviewer skill:** Type `/interviewer` — skill triggers
- [ ] **Global CLAUDE.md:** Visible at `~/.claude/CLAUDE.md`
- [ ] **Project CLAUDE.md:** Open one (e.g., Japan trip) to show side by side with global
- [ ] **Internet:** Connected (needed for Google Fonts, Claude API, WCP)
- [ ] **Font size:** VS Code editor font large enough for projector (Ctrl+= to zoom)

---

## Repo Contents

**Included in this repo:**

| File | Purpose |
|------|---------|
| `slides.html` | The 27-slide presentation deck |
| `presentation-plan.md` | Master plan — arc, structure, talking points |
| `SETUP.md` | This file — demo environment setup |
| `assets/Wide white.svg` | AI @ Work logo for slide 1 |
| `assets/Visualizing_Information_as_Connected_Brain_Files.mp4` | Brain video for slide 1 |

**NOT in this repo (stays on desktop machine):**

- `quotes.md`, `slide-analysis.md`, `projects-catalog.md`, `customizations-catalog.md` — prep artifacts
- `jira-sprint-planning.md`, `How I work in Claude Code.md` — reference docs
- `assets/thumb-*.jpg`, `assets/*.csv` — unused/scratch files
- Screenshots and other prep materials
