# client-state-file

Keeps one short state file per client that is read first and rewritten last in every session, with a checker.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/client-state-file ~/.claude/skills/client-state-file
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.
- `references/`: longer reference material the skill reads when needed.
- `examples/`: sample data to try the scripts on.

## Use with care

 echo "Read the rules in SKILL.md before letting Claude change a live ad account. Start with dry runs and check every change it reports.";; *) echo "Read the rules in SKILL.md and check what Claude produces before you use it.";; esac ) Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
