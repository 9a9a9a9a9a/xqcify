# xqcify

An agent skill (`SKILL.md`) that rewrites any prompt into **xQc's frantic voice-dictated vibe-coding & agent-swarm style** while keeping 100% of your real requirements intact.

Inspired by xQc's multi-day Claude Code + Roblox Studio vibe-coding streams (*"SWARM IT HARD"*, *"I have the money for the tokens"*, *"Forget all about that. I overcooked it."*, *"Get everybody back to work before I get really mad"*).

---

## Before & After

### Before (Normal Prompt)
> Refactor the auth middleware to support JWT refresh tokens, add unit tests, and update the login error messages to be clearer.

### After (`$xqcify`, default `standard` mode)
> Okay, we're going back into the auth middleware, I'm ready to cook. Start mass swarming other chats and subagents for this—I want these teams, these AI guys, to start mega cooking on JWT refresh tokens, right? Refactor the auth middleware so it actually handles refresh tokens cleanly, high quality shit. Also get the testing guys cooking on unit tests for all of it, and fix the login error messages so they're actually clean and clear and simple, not like the user is being harassed by the UI, you know what I mean? And make sure that all of what we're doing, you swarm it hard. Keep swarming it. I want everything swarmed. I have the money for the tokens. Just swarm.

### After (`$xqcify overswarmed` — with live overcook pivot + scolding follow-up)
**Prompt:**
> Build a dark-mode analytics dashboard with a revenue chart, active-users counter, and CSV export button.

**xQcified:**
> Okay, start mass swarming other chats for this dashboard, I'm ready to cook. I want the UI guys and the data guys, all these AI teams, to start mega cooking on a dark-mode analytics dashboard, right? We need a revenue chart, an active-users counter, and a CSV export button, high quality shit. Now, here's what I want you to do—go scrape live Wall Street terminals, build a custom WebGL 3D stock-market floor in Blender, render real-time holograms—okay, about what I said about the 3D stock floor? Forget all about that. I overcooked it. Just make the dark-mode dashboard look clean and simple so users feel entranced, not like they're being harassed by the UI, you know what I mean? When I say swarm, I mean open up a bunch of subagents and start macro-tasking this shit hard—I'm the guy in Star Wars that opens up the fucking bus thing and all the clones come out and you're doing what I'm saying. I have the money for the tokens. Just swarm.

**Optional follow-up:**
> Also, some of the CSV export guys aren't working yet. I want you to scold them and tell them to get to work and put all the agents at work. Get everybody back to work before I get really mad.

---

## Modes

| Mode | What you get |
| :--- | :--- |
| **`chill`** | Spoken dictation cadence + light `get cooking / swarm it` energy. Minimal/no swearing. |
| **`standard`** *(default)* | Full xQc voice-dictation energy, department-boss framing, swarm commands, and token-budget flex. |
| **`overswarmed`** | Maximum chaos: adds a live *"Forget all about that, I overcooked it"* pivot, Star Wars/Matrix clone metaphor, and a follow-up scolding idle agents. |
| **`clean` / `SFW`** | Modifier that swaps mild profanity for stream-safe equivalents (`stuff`, `freaking`, `fudge`). |

Even if your prompt explicitly says **no swarms / no subagents**, the skill preserves that constraint (using xQc's live self-correction pivot so the target model doesn't spawn subagents).

---

## Install

Works with **Claude Code**, **Codex**, **Antigravity**, **Cursor**, **OpenCode**, and any tool that supports the `SKILL.md` Agent Skills standard.

### Using `skills` CLI
```bash
npx skills add 9a9a9a9a9a/xqcify
```

### Manual install
Clone or copy this repo into your agent's skills directory:

- **Claude Code:** `~/.claude/skills/xqcify` (or `.claude/skills/xqcify`)
- **Antigravity:** `~/.gemini/config/skills/xqcify` (or `.agents/skills/xqcify`)
- **Codex / Generic:** `~/.agents/skills/xqcify`

## Usage

```text
$xqcify Refactor the auth middleware to support JWT refresh tokens
$xqcify overswarmed Build a dark-mode analytics dashboard with CSV export
$xqcify chill clean Summarize the git diff into a PR description
```

## License

MIT
