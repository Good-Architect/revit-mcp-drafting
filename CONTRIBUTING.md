# Contributing

Thanks for helping improve this skill. Fixes, new Revit API gotchas, support for other Revit versions and clearer wording are all welcome.

## How it works

Nobody outside this repository can change it directly. You propose a change as a pull request, I review it, and I merge it only once I've checked it. I may ask for changes first, or decline a change that doesn't fit the skill.

## Proposing a change

1. Fork this repository and make your change on a new branch in your fork.
2. Keep each pull request to one topic, for example one new gotcha or one fixed method.
3. Open a pull request and fill in the template, including how you tested it.

If you're not comfortable with Git, open an issue instead and describe the change. I can make it for you.

## What makes a good change

- **Tested in Revit.** Say which Revit version, which MCP server and what you checked. A rule that hasn't been run against a real model isn't ready.
- **General, not practice specific.** Title block coordinates, sheet numbering schemes and drafting conventions belong in your own house style file. See [examples/house-style-example.md](examples/house-style-example.md).
- **No client or project information.** Use placeholder names such as `MyJob`. Never include addresses, client names, model file names or folder paths from real jobs.
- **No compliance rules.** Planning codes and standards vary by place and change over time, so they stay out of this skill.
- **Plain, specific instructions.** Write each rule so Claude can act on it, with the API call or the number that matters.
- **Version specific notes are labelled.** If a gotcha only applies to one Revit version, say so in the rule.

## Reporting a problem

Open an issue using the bug report template. Include the Revit version, the MCP server, what you asked Claude to do and what went wrong. Remove any client or project details from error messages and screenshots before posting.

## Conduct

Be kind and constructive. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Licence

By contributing, you agree that your contribution is licensed under the [MIT licence](LICENSE) that covers this repository.
