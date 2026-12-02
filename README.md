# client-state-file

Keeps one short state file per client that is read first and rewritten last in every session, with a checker.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/client-state-file ~/.claude/skills/client-state-file
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Python 3 (standard library only) for the state-file checker.
- A folder where you keep one state file per client.

## First run

```bash
cd ~/.claude/skills/client-state-file
python3 scripts/state_check.py examples/sample-STATE.md --today 2026-01-16
```

You should see `examples/sample-STATE.md: 43 lines, updated 2026-01-15` and `OK`. Without `--today` the same file is reported as STALE, because the sample is dated January 2026. Then in Claude Code, say: "Set up a state file for <client>" or, at the end of a session, "Save where we are in the client state file."

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.
- `references/`: longer reference material the skill reads when needed.
- `examples/`: sample data to try the scripts on.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
