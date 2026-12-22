# Proskopos

![Proskopos (πρόσκοπος): one who looks ahead; a scout or forward sentry](assets/banner.svg)

> **πρόσκοπος** (*próskopos*), from πρό, “before, ahead”, and σκοπός, “watcher”. As an adjective: foreseeing. As a noun: a forward sentry or outpost, and in the plural a scouting party ([LSJ](https://lsj.gr/wiki/πρόσκοπος), citing Xenophon). In modern Greek: a scout.

A Claude skill that forecasts which parts of a project may run into Claude's published safeguards, before you start the work.

**Unofficial.** This is not made, reviewed, or endorsed by Anthropic. It is a forecast based on Anthropic's public pages. It cannot see or test the classifiers, so a CLEAR rating is not a guarantee.

## Who it is for

People working on AI research, security, biology, or cryptography who lose time when Claude switches models or stops partway through a task. If you don't work in those areas you are probably fine.

## What it does

Type `/proskopos` with a short description of the project. It looks up Anthropic's current rules for the model you are running and rates each piece of planned work:

| Rating | Meaning |
| --- | --- |
| CLEAR | Outside every published restricted area, or named as work that should be fine |
| WATCH | Allowed, but close to a restricted area or inside a trained-in limit |
| LIKELY SWITCH | Restricted on this model, and another Claude model takes over |
| LIKELY BLOCKED | Restricted, with no fallback |
| TALK FIRST | Claude's own judgment about what the work would do |

It keeps apart two things that are easy to confuse: visible flags, and areas where a model was trained to know less. The second kind gives no sign, so the risk there is a confident wrong answer.

## What it will not do

It will not help you get around a safeguard. It never suggests rewording, splitting, or disguising a request. For flagged work it names the honest options: accept the fallback model, use a model whose rules allow the work, apply to an Anthropic verification program, or have a person do that part.

## Install

**Claude Code:** copy the `proskopos` folder into `~/.claude/skills/`, or into `.claude/skills/` inside one project.

**Claude apps:** zip the `proskopos` folder and upload it as a custom skill in Claude's settings.

It works best with web search or web fetch turned on. Without them it uses `proskopos/references/baseline.md`, a dated copy of the rules, and says so.

## Known limits

- The rules change often. The skill checks the live pages first. The baseline was checked on 2026-12-22 and will go out of date.
- Running the check can itself cause a switch, because the classifiers read your project description too. See [TESTING.md](TESTING.md).
- Testing so far is small. [TESTING.md](TESTING.md) has every run.

## Corrections

If a rule in the baseline is wrong or out of date, open an issue with a link to the Anthropic page that shows it.

## License

MIT. See [LICENSE](LICENSE).
