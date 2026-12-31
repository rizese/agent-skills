# agent-skills

Personal Claude Code skills, packaged as one plugin named `rizese`. Every skill shows up as `rizese:<skill>`.

## Install

```
/plugin marketplace add rizese/agent-skills
/plugin install rizese@rizese
```

## Skills

- **cleanup**: `/rizese:cleanup` reviews the branch's changes and recommends what to optimize, refactor, or remove.
- **coordinate-issues**: `/rizese:coordinate-issues` works through a batch of GitHub issues in the current repo: one fresh session per ticket in dependency-ordered waves, with PR checks and merges sequenced by a coordinator. Needs the Claude desktop app's session tools.
- **dumbdown**: `/rizese:dumbdown` answers in as few plain sentences as possible until you say stop.
- **engineer-recipe**: `/rizese:engineer-recipe` turns a recipe (URL, open page, or pasted text) into Michael Chu's Cooking for Engineers bracket table: ingredients on the left, one-action step cells spanning the rows they combine.
- **socratic-review**: `/rizese:socratic-review` reviews PRs and posts inline comments written only as questions, so the author finds the problem themselves.
- **typeface-discovery**: `/rizese:typeface-discovery` finds iconic, culturally significant original typefaces with authentic visual specimens and verified historical context.

## Adding a skill

Put it in `skills/<skill>/SKILL.md` and push. No manifest change is needed: the plugin has no `version`, so each commit counts as a new version and `/plugin marketplace update rizese` (or auto-update) picks it up.
