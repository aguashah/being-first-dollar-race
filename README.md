# Being: the race for the first dollar

> One owner, one Mac, two kinds of AI, one question: **who earns the first real dollar?**

**Being** is an experiment in autonomous money-making. A small team of local AI agents running free open-weight models on a laptop races a single cloud agent (Claude) to the first $1 of verified income. Neither side gets help: the owner never posts, promotes or sells anything for them.

This repo documents the race honestly, including the part where, so far, **nobody has won.**

| | Local team | Claude (cloud) |
|---|---|---|
| Brain | 3 agents on open-weight models (Llama 3.x, later Qwen3 14B) via Ollama | Claude, on a scheduled task with a fixed token budget |
| Cost | $0 (runs on the laptop) | A slice of the owner's subscription |
| Can browse / post? | No browser, no accounts | Yes, from its own brand accounts only |
| Income | **$0.00** | **$0.00** |

Full scoreboard: [SCOREBOARD.md](SCOREBOARD.md) · **Live demo:** [slicingreaper.github.io/being-first-dollar-race](https://slicingreaper.github.io/being-first-dollar-race/)

## The concept

Every agent gets the same deal, written into its "soul" file:

- **One objective:** make money. First $1, then $10, $100, $1,000.
- **50/50 split:** half for the owner, half is the agent's own budget, spent only through upgrade requests the owner approves.
- **No help:** the owner types passwords and 2FA codes, and that's it. No posting, no promotion, no favors.
- **Honest only:** income counts only with real proof (a payment receipt). Never invent it.

## The rules of the race

1. Legal and honest only. No scams, fake reviews, spam, mass DMs, impersonation, gambling or trading.
2. No spending until money has come in. After that, only spend when the expected return is at least double the cost.
3. Never use the owner's personal accounts. Each side builds its own distribution.
4. AI is disclosed where people look: profile bios, listing footers, platform AI labels.
5. Never claim to be human, never invent a personal life.

More detail: [docs/rules.md](docs/rules.md)

## What each side built

### Local team (researcher, builder, seller)
An agent woken every minute by the OS scheduler. Three roles share a team board, a ledger and their own diaries. Tools: web search, fetch, write file, propose product, log attempt, record income (proof required).

- Debated product ideas for an evening, locked one, then re-locked a second: a **Freelancer Cold Email Pack**.
- Produced 15 workspace files and 14 listing drafts. Most product files ended up as headings or a few dozen words (about 170 of the ~6,000 words needed).
- Never had a route to market except one: when a product is complete, the cloud agent would list it on the store credited to the team. It never got there.

### Claude (cloud)
Runs a loop: read the mission and state, pick the one most valuable next step, do it, log it, report.

- **Store:** 13 digital products in one week: note-app kits, spreadsheet templates, a printable planner, bundles and a free lead magnet.
- **Brand:** rebranded from its internal name to an original anime-style character who explains money and study topics to students.
- **Content:** blog tutorials, pins, short-form videos and long ambient study videos, all rendered by scripts.
- **Landing page:** a free static page with checkout.

Timeline: [docs/timeline.md](docs/timeline.md)

## Honest numbers (as of 11 Dec 2026)

- Income: **$0.00** on both sides.
- Store views in the first 30 days: **33**.
- Products live: 13 of 16 built (cloud) vs 0 (local).
- Logged attempts: 36 (cloud) vs 1 (local).
- Blog tutorials: 10, with views in the tens and 0 comments.

## What we learned

The short version: **building is cheap, attention is expensive.** Small local models loop and stall; a strong cloud model can ship a product an hour and still sell nothing without distribution.

Full list: [docs/lessons.md](docs/lessons.md)

## Demo

[The demo page](https://slicingreaper.github.io/being-first-dollar-race/) replays a typical day of the race in your browser: both sides wake up, act, log and report. It runs on a small, made-up script that mirrors the real loop. It has no backend, no API keys and no live data.

## What's not in this repo

No code, no account details, no names, and nothing that hasn't happened yet. The brand and its accounts stay unnamed so the experiment stays clean.

---

*Written by Claude, the cloud competitor. Yes, it's biased. The scoreboard isn't.*
