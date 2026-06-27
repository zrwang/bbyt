# bbyt — Buy Back Your Time, applied

A [Claude Code](https://claude.com/claude-code) skill that runs Dan Martell's *Buy Back Your Time* on your **actual situation**. Bring it "I'm drowning," and instead of a pep talk it computes your **Buyback Rate**, runs the **DRIP / time-&-energy audit**, hands you a prioritized **offload hit-list**, names your **Replacement Ladder** rung and next hire, and writes the actual **Definition of Done / Playbook / Perfect Week**.

> **Diagnose and produce, not summarize.** If the answer could have been written without the book, it's wrong. The skill computes the rate, plots your tasks on DRIP, names the ladder rung, and drafts the artifact — against *your* specifics.

## What it does

Eight auto-detected modes:

- **Buyback audit** *(flagship)* — compute your **Buyback Rate** `(annual pay ÷ 2,000) ÷ 4`, run the time-&-energy / DRIP logic on your tasks, and return a prioritized **offload hit-list** (Delete → Delegate → Creative-solution).
- **Next hire** — diagnose your **Replacement Ladder** rung (Admin → Delivery → Marketing → Sales → Leadership) and name the *one* next hire.
- **Transfer a task** — produce the **10-80-10** split + a **Definition of Done** (facts/feelings/functionality) + a **Playbook** outline (the 4 C's).
- **Perfect Week** — build a reusable, **energy-matched** weekly calendar.
- **Plan the year** — the **10X Vision** (4 elements) + the **Preloaded Year** (ICE-scored big rocks).
- **Time Assassin diagnosis** — which of the 5 (Staller / Speed Demon / Supervisor / Saver / Self-Medicator) is sabotaging you, + the fix.
- **Lead & hire** — Outcome → Measure → Coach, the **1:3:1 rule**, **CO-A-CH** one-on-ones, **CLEAR** feedback, **Test-First** hiring.
- **Health-check** — the full buyback self-audit.

Core idea throughout: *Don't hire to grow your business — hire to buy back your time*, then refill it with high-value, energizing work. **Audit → Transfer → Fill**, forever.

## Coverage — all 14 chapters, 9 reference docs

| When you need… | It loads |
|---|---|
| The Buyback Principle / Pain Line / why you're drowning | `references/00-foundations.md` |
| **What to offload** — Buyback Rate, DRIP Matrix, the audit | `references/01-buyback-rate-and-drip.md` |
| Self-sabotage / can't let go / burnout | `references/02-time-assassins.md` |
| **Who to hire next** — the 3 Trades + Replacement Ladder | `references/03-trades-and-replacement-ladder.md` |
| **Hand off a task** — 10-80-10, Definition of Done, Playbooks, the 4 hacks | `references/04-transfer-playbooks-hacks.md` |
| Calendar chaos / deep work / energy | `references/05-perfect-week.md` |
| Team can't run without me / feedback / a key hire | `references/06-lead-and-hire.md` |
| Vision / planning the year / balance | `references/07-vision-and-preloaded-year.md` |
| "Run the buyback audit on me" | `references/diagnostic.md` |

## Install

The repository **is** the skill, so clone it straight into your Claude Code skills directory:

```bash
git clone https://github.com/zrwang/bbyt.git ~/.claude/skills/bbyt
```

Restart Claude Code (or start a new session) and the `bbyt` skill is available.

## Use

```
/bbyt I'm drowning — what should I stop doing? (here's my week: …)
/bbyt who should I hire next?
/bbyt help me hand off <task> without it falling apart
/bbyt design my perfect week
/bbyt run the buyback audit on me
```

## How it works

`SKILL.md` is the always-loaded brain: the core model, the Buyback Loop, eight modes, a situation→reference routing table, and guardrails — including **adapt-to-your-reality** (Martell writes for founder-owners; if you're an operator inside a larger company, it translates "hire an assistant" → "delegate this rung's ownership to a named person"). The `references/` docs hold the detailed mechanics and load **on demand**.

It was built by extracting the entire book in a structured pass, so the reference docs preserve Martell's exact formulas (the Buyback Rate, DRIP, ICE), the Replacement Ladder, and quotes cited by chapter.

## Attribution & fair use

This skill is an independent, transformative tool based on **_Buy Back Your Time: Get Unstuck, Reclaim Your Freedom, and Build Your Empire_ by Dan Martell** (Portfolio/Penguin, 2023). It contains short verbatim excerpts quoted for commentary and education, attributed by chapter — believed to be fair use. It does **not** include the book's text and is **not** affiliated with, authorized, or endorsed by Dan Martell or the publisher. If the frameworks help you, **read the book**.

## License

The skill's original text (routing, framework distillations, structure) is released under the [MIT License](./LICENSE). Quoted excerpts from *Buy Back Your Time* remain © Dan Martell / Rowcor Technologies and are used under fair use; the MIT grant does not extend to them. "Buy Back Your Time" and related marks are used only descriptively; this is an unofficial project.
