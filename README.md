# Motion playground

An [Agent Skill](https://agentskills.io) that builds interactive animation-tuning playgrounds. It works with Claude and with other AI coding agents that support skills, such as Cursor, Codex and OpenCode.

Describe an animation (a breathing loop, a button pop, a tab bar selection, a loader, a character that moves) and your agent builds a single-page playground for it:

- **Original and New side by side:** Original is what ships today; New is the version you're tuning.
- **Live controls:** sliders, switches and draggable easing curves (hold Shift to keep a handle straight).
- **Undo, Redo and Reset**, with speeds down to ⅒× and a light or dark app preview.
- **Copy values:** paste the text back to your agent and it applies the exact values to your real code: CSS, React, Android or iOS.

![Three playgrounds built by the skill, slowed down: a settings toggle that stretches and springs, a loading spinner whose arc grows and shrinks, and a button that squishes, ripples and bounces back. Each shows Original beside New, with its own settings on the left](docs/preview.gif)

Three playgrounds the skill built: a settings toggle, a loading spinner and a button press, slowed down. Each gets its own controls. Ask for your own animation and your agent builds a playground for it.

## Install

With the [skills](https://skills.sh) installer (Claude Code, Cursor, Codex and other coding agents), run this in your project; add `-g` to install it for all your projects:

```bash
npx skills add AnastasiiaKu/motion-playground
```

Or install it by hand:

Download [`motion-playground.skill`](https://github.com/AnastasiiaKu/motion-playground/raw/main/motion-playground.skill) (the skill packaged as one file), or copy this repository's `motion-playground` folder. Then:

- **Claude apps (claude.ai, desktop):** add the `.skill` file where you manage your skills, under Settings. Skills must be available on your plan, and in a Team or Enterprise organisation, allowed by your admin.
- **Claude Code:** copy the `motion-playground` folder into `~/.claude/skills/` to use it in every project, or into a project's `.claude/skills/` to share it with that project's team.

The menus change over time; if a step doesn't match what you see, check the current help pages for skills.

## Use

Just ask. For example:

- "The like button on our product page just swaps to a filled heart. Can I play with a pop animation for it?"
- "Our loading spinner feels mechanical. Make me something to tune it."
- "Here's my mascot as an SVG. I'd like it to breathe gently while it's idle."

When you're happy with New, press **Copy values**, paste the text back to your agent, and ask it to apply the values.

## What's inside

| File | What it does |
|---|---|
| `motion-playground/SKILL.md` | The steps the agent follows: understand, model, build, check, apply |
| `motion-playground/assets/template.html` | The working playground the agent starts from |
| `motion-playground/references/motion-models.md` | Which controls suit which kind of motion, and how values map to code |
| `motion-playground/references/design.md` | The visual rules the playground follows |

## Licence and credit

Made by Anastasiia Kucherenko. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you can use, share and adapt it, including commercially, as long as you credit Anastasiia Kucherenko, link to the licence and say what you changed. See [`LICENSE`](LICENSE).

Each page the skill builds carries a one-line credit comment in its `<head>`; please keep it.

If you use it, I'd love to hear about it: open an [issue](https://github.com/AnastasiiaKu/motion-playground/issues) or star the repository.
