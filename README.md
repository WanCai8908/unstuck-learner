# unstuck-learner

English / [简体中文](README.zh-CN.md)

A skill for AI assistants: when stuck, don't brute-force it and don't open with "can't". Check your own memory and existing skills first, then learn from official docs and GitHub, vet what you find, let the user decide, and write down what worked so the next stuck point is shorter.

## What it fixes

- Retrying the same failing step unchanged.
- Saying "not possible" or quietly lowering the bar when a method is missing.
- Installing third-party tools without checking the author, scripts, or permissions.
- Forgetting a hard-won method and getting stuck in the same place again.

## Flow

1. **Triage the stuck point** — missing entry, missing method, conflicting evidence, or a permission boundary. Each class has a different fix. Check memory, existing skills, and the actual error while triaging.
2. **Think boldly, grade the evidence** — list unconventional routes too; bottom lines stay (never borrow someone else's card or phone, no account farming). Mark each route as tested, official, or community-only; facts like quotas and prices only count at the first two grades. Search has a budget, and queries are sanitized first.
3. **Vet anything external** — author, maintenance, script behavior, permissions, cost, license, in a short report.
4. **User decides, then small reversible trials** — one variable at a time, back up before touching real things, verify immediately.
5. **Write a review card** — stuck-point class, the route that worked, evidence grade, pitfalls, when it applies and when it stops applying, into existing memory.

## Install

```bash
npx skills add WanCai8908/unstuck-learner
```

Or copy `SKILL.md` into your assistant's skill directory.

## Notes

Text-only skill, no code, no scripts. Built from real work: missing icon glyphs fixed with inline vector icons, a deploy blocked by human verification rerouted through the official API, chat identity moved to server-side binding.

## Acknowledgements

Inspired by community discussion on teaching Muse to learn proactively, including shuo4476-ship-it's muse-active-learning (MIT) and the article it grew from. The design, structure, and text here are written originally, with examples from our own work — the method is learned, the words are our own.

## License

MIT
