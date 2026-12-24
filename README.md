# unstuck-learner

English / [简体中文](README.zh-CN.md)

A skill for AI assistants: when stuck, don't brute-force it and don't open with "can't". Check your own memory and existing skills first, then learn from official docs and GitHub, vet what you find, let the user decide, and write down what worked so the next stuck point is shorter.

## What it fixes

- Retrying the same failing step unchanged.
- Saying "not possible" or quietly lowering the bar when a method is missing.
- Installing third-party tools without checking the author, scripts, or permissions.
- Forgetting a hard-won method and getting stuck in the same place again.

## Flow

1. **Check your own notes first** — memory, existing skills, the actual error.
2. **Think boldly** — list unconventional routes too; bottom lines stay (never borrow someone else's card or phone, no account farming).
3. **Verify before reporting** — official docs first, posts are claims; search has a budget, and queries are sanitized first.
4. **Vet anything external** — author, maintenance, script behavior, permissions, cost, license, in a short report.
5. **User decides before action** — trial small, back up before touching real things.
6. **Record what worked** — into existing memory with source and limits; propose a standalone skill after repeated use.

## Install

```bash
npx skills add WanCai8908/unstuck-learner
```

Or copy `SKILL.md` into your assistant's skill directory.

## Notes

Text-only skill, no code, no scripts. Built from real work: missing icon glyphs fixed with inline vector icons, a deploy blocked by human verification rerouted through the official API, chat identity moved to server-side binding. Written originally — the method is learned, the text is our own.

## License

MIT
