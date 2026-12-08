# revit-mcp-drafting

A Claude skill for producing and editing Revit drawing sets through an MCP server. It teaches Claude how to work in Revit safely in the background, gets it past the Revit API traps that waste hours, and gives it methods for the drafting jobs that are tedious by hand: straight label leaders, lining views up across a series of sheets, renumbering a set, adding revisions and issuing PDFs.

I'm Shea Cullen, Nominated Architect at [Good Architect](https://goodarchitect.com.au), a small residential and commercial practice on the Central Coast of NSW. I built this while using Claude to document real projects, and I'm sharing the general parts so other practices can skip the same trial and error.

## What an MCP server is, and what this adds

An MCP server is the connector that lets Claude call tools inside Revit. This skill adds the know how: what to check before deleting a view, why an excavation silently fails, how to get every plan title on every sheet to land on the same point.

## Requirements

- Autodesk Revit (tested on Revit 2026)
- [pyRevit](https://github.com/pyrevitlabs/pyRevit)
- An MCP server with a tool that runs IronPython inside Revit, called `execute_revit_code`. I use [mcp-server-for-revit-python](https://github.com/mcp-servers-for-revit/mcp-server-for-revit-python).
- Claude (Claude Code, the Claude desktop app or claude.ai with skills enabled)

Servers that run C# instead of IronPython will still benefit from the workflow, leader and layout sections, but the code snippets in the API section won't run as written.

## Install

**Claude Code:** copy `skills/revit-mcp-drafting` into `~/.claude/skills/` (for all your projects) or into `.claude/skills/` inside a project.

**Claude app:** zip the `skills/revit-mcp-drafting` folder (with SKILL.md at the top of the zip) and upload it as a custom skill.

## Make it yours

The skill is deliberately general. Your title block coordinates, sheet numbering scheme, drafting conventions and any local compliance rules belong in a second, private skill that Claude loads alongside this one. [examples/house-style-example.md](examples/house-style-example.md) shows the shape of one, using my own A1 title block and sheet order as the worked example.

## What's in the skill

1. Safety and workflow: background only work, model name guards, failure handling, checking every change from exported images, never deleting what hasn't been checked.
2. Revit API gotchas for IronPython on Revit 2026: element ids, wall heights, footprint roofs, toposolid excavation, PDF export settings and more.
3. Straight leaders: an audit for angled leaders and a step by step method to fix them.
4. Lining up views on sheets: model to sheet transforms so a series of site plans or floor plans line up exactly.
5. Renumbering sheets without collisions or stale references.
6. Revisions.
7. Keeping figures consistent across a set.
8. Issuing a set as PDF.

## Disclaimer

This skill lets an AI run code that changes your Revit model. Back up your model, test on a copy first, and check every change. Nothing here is compliance, engineering or legal advice, and it does not replace your certifier, engineer, legal adviser or your own professional judgement. Provided as is under the MIT licence, without warranty or support.

## Contributing

Fixes, new gotchas and support for other Revit versions are welcome. Open a pull request (or an issue if you're not comfortable with Git), and I'll review every change before it's merged. See [CONTRIBUTING.md](CONTRIBUTING.md) for what makes a good change. I can't promise to answer every issue.

## Licence

[MIT](LICENSE)
