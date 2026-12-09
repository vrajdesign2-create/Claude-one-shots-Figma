# Claude one-shots Figma

**figma-one-shot** is a skill that makes Claude design in Figma the way a senior designer would, so screens come out right the first time. Fewer revision rounds, less back and forth, fewer tokens spent.

Designing in Figma with Claude usually turns into a loop: Claude builds a screen, you write a long list of fixes, Claude fixes them, repeat. Most of that feedback is the same every time. This skill bakes it in.

## What it fixes

- Hardcoded fonts, colors and shadows instead of the file's text styles, variables and effect styles
- New components built from scratch when the design system already has them
- Spacer rectangles instead of proper auto layout
- A subtitle under every single heading
- Long, generic UI copy
- Screens handed over without a proper design review

## How it works

The skill covers the full product design loop, in five phases:

| Phase | What happens |
| --- | --- |
| Exploration | 3 to 5 truly different UI style versions for the client to choose from |
| Design System Update | The chosen style is carried into your base design system (variables, styles, components) |
| Module Design | Screens for one module, built only from your library, straight flow first |
| Revision Loop | Your feedback becomes a checklist; Claude fixes, checks and confirms each item |
| Review | A structured design review that reports issues without changing anything |

After every build, Claude screenshots its own work, reviews it against 18 principles as a senior designer would, fixes every HIGH and MEDIUM issue, and only then reports back.

## The 18 principles

1. Inspect before you build
2. Text styles only
3. Color variables only
4. Effect styles only
5. Spacing and radius on the scale
6. Reuse before you create
7. Never detach instances
8. Auto layout everywhere, no spacers
9. Correct Fill, Hug and Fixed sizing
10. Match existing auto layout structure
11. No meta line under every heading
12. UX copy from real Mobbin references
13. One term for one thing
14. Realistic, consistent data
15. Straight flow only (edge states come at the end)
16. Name everything by meaning
17. Stay in scope
18. Accessibility basics

## Review output

Every review and self-review ends with a findings table like this:

| Severity | Location | Before | After | Why |
| --- | --- | --- | --- | --- |
| HIGH | `Invoices / Detail > Body` | 24px spacer rectangles between sections | Parent gap set to `spacing/24` | Spacers break resizing and do not match existing screens |
| MEDIUM | `Invoices / Detail > Payments > Header` | "Payments" + "View and manage all payments for this invoice" | "Payments" only | The subtitle repeats the heading and adds noise |

Plus a coverage table, rejected candidates, Mobbin references used, and a verdict: `Block`, `Needs changes` or `Approve`.

## Requirements

- **Figma MCP server** (required). Claude needs it to read and edit your Figma files. See [Figma's MCP server guide](https://developers.figma.com/docs/figma-mcp-server/).
- **Mobbin MCP** (recommended). Used to pull UX copy from real products. Needs a Mobbin account and plan.
- A Figma design system or component library in your file.

## Install

### Claude (web, desktop, mobile)
1. Download this repo as a zip, or zip just the `figma-one-shot` folder.
2. In Claude, open Settings and find the Skills section.
3. Upload the zip.

Code execution and file creation must be turned on in Claude's settings for skills to work.

### Claude Code
Copy the `figma-one-shot` folder into one of these:

```bash
# Available in every project
~/.claude/skills/figma-one-shot/SKILL.md

# Available in one project only
your-project/.claude/skills/figma-one-shot/SKILL.md
```

Or clone and copy in one go:

```bash
git clone https://github.com/<your-username>/claude-one-shots-figma.git
cp -r claude-one-shots-figma/figma-one-shot ~/.claude/skills/
```

### Other agents
The skill follows the open [Agent Skills](https://agentskills.io) format, so Cursor, Codex and other agents that read `SKILL.md` can use it too. Copy the folder into that tool's skills directory.

## Usage

Claude loads the skill on its own when your request matches. You can also name it to be sure, or run `/figma-one-shot` in Claude Code.

Example prompts:

```
Explore 4 UI style directions for a fintech dashboard: overview and transactions screens.
```
```
Update the design system in this file to match the approved Direction B.
```
```
Design the Invoices module: list, detail and create invoice.
```
```
Fix this feedback on the Invoices screens: [paste feedback]
```
```
Review the Settings module in quick mode.
```

Tip: use one chat per module. It keeps context focused and saves tokens.

## Contributing

Found a mistake Claude keeps making in Figma that this skill does not catch? Open an issue or a pull request with the mistake and the fix.

## License

MIT
