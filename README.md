# Boris Way

[English](README.md) · [فارسی](README.fa.md)

A small agent skill for working like a capable colleague: understand the goal, load only the context that matters, prove the work right before claiming it, and, after a miss, look first for missing context or a missing tool.

Based on Boris Cherny's thread on how he uses Claude Code: https://x.com/bcherny/status/2135821781680509089

The habits draw on the thread; the detailed rules (how to check numbers, when to offer or coach, the finish report, the pocket card, the approval limits) are additions, not Boris's words. This is an unofficial project, not affiliated with or endorsed by Boris Cherny or Anthropic.

## Install

```bash
npx skills add alifiction/boris-way
```

Or copy the whole `skills/boris-way` folder into your agent's skills folder (for Claude Code: `~/.claude/skills/boris-way/`), or paste the contents of its `SKILL.md` into your agent's instructions.

The agent loads the skill when a task matches. In Claude Code you can also call it with `/boris-way`.

## The four habits

1. **Aim** — goal + purpose + "done looks like"; the agent chooses the steps.
2. **Context** — load only what can change the result.
3. **Check** — decide how to prove it right first, run the check, show the evidence.
4. **Misses** — when output is wrong, look first for missing context or a missing tool, and record the fix so it does not recur.

This skill grants no permission: your approval rules for committing, sending, publishing, deleting and spending stay exactly as they are.

## Example

Step-by-step brief (what this skill replaces):

> First open the price list, then check the totals, then format it, then send me the file.

Goal brief (what this skill teaches):

> Get this price list ready for the client; the totals must be exact.

The agent then chooses the steps, checks the totals itself, and reports with evidence: "Totals recalculated from the line items; two rows were off and are fixed. Checked against the source file; formatting not checked."

## License

MIT
