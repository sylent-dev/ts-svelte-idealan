# ts-svelte-idealan

> **Project stopped on 2026-12-30.** The site is no longer online and its data is deleted; the repository is archived, read-only, and kept as a reference.

Idealan (« idée » + « LAN ») is a small web application for a LAN party between friends: before the event, each friend pastes the link of a Steam game they would like to play into a shared bag; on the day, the group opens the page and picks what to play.

Built with Svelte 5 and Vite in TypeScript, Netlify Functions and Netlify Blobs, hosted on Netlify. The project follows the conventions and the process of [ts-astro-static-website-template](https://github.com/aunimhsn/ts-astro-static-website-template) and [rust-cli-template](https://github.com/aunimhsn/rust-cli-template).

![The process: the backlog feeds the roadmap; each change goes through the tools it needs to a pull request; a cycle ends with the launch and the retrospective.](docs/process.svg)

## Status

Stopped. Version 1 was built and launched in November 2026: the bag, the votes, the filters, the moderation and the renames ([roadmap.md](roadmap.md)). Nothing more is planned; the ideas left are in [backlog.md](backlog.md).

## What it contains

| File | Content |
|---|---|
| `process.md`, `docs/process.svg` | How the application goes from an idea to online and keeps growing: a toolbox (specifications, structure, wireframes, mock-up, design system, build, launch, retrospective) picked for each change, a backlog and a roadmap, the urgent fixes and the explorations. |
| `CLAUDE.md` | Rules for Claude Code: communication, the project, naming, language and French typography, specifications and roadmap, Git workflow, commit messages, code review, checks, deployment. |
| `specs.md` | The starting notes of the idea, and the skeleton of the specifications. |
| `roadmap.md`, `backlog.md` | The steps of the first cycle, and the ideas noted for later. |
| `docs/technical-choices.md` | The stack and its reasons, the use of Steam, the commands, the naming exceptions. |
| `docs/external-services.md` | Netlify and the Steam Store: what to check of their limits and terms, and the risks accepted by the owner. |
| `docs/branding.md` | The visual identity and every design decision, with the tokens. |
| `design-journal.md` | The design experiences of past projects: a source of ideas, not rules. |
| `.claude/agents/` | The `code-reviewer` and `dependency-reviewer` subagents, which write their notes, in French, to `outputs/`. |
| `~/.claude/skills/` (not in the repository) | The shared skills used here (`excalidraw-wireframes`, `html-mockups`), from [sylent-dev/claude-skills](https://github.com/sylent-dev/claude-skills), installed once per computer (see its README). |
| `.claude/settings.json` | The claude.ai connectors turned off and the unused skills hidden from the model, to save tokens. |
| `inputs/`, `outputs/` | Untracked working folders: temporary references given to Claude Code, and temporary files it produces (see `CLAUDE.md`). |

## Start

1. Set the pull request settings: allow only squash merging, and delete the branches once merged:

   ```sh
   gh repo edit --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge
   ```

2. Protect `main` (**Settings › Rules › Rulesets**): require a pull request, block force pushes and deletion; the CI check is added once step 0 has created it.
3. Open Claude Code in the project folder and ask it to start step 0 of [roadmap.md](roadmap.md).

## Requirements

- Node.js 24 and npm (pinned in `.nvmrc`); the Netlify CLI comes with `npm install`
- Python 3, for the skills (wireframes and mock-up server)
- Firefox, for the headless screenshots of the mock-up

## Development

```sh
npm install
npx playwright install --only-shell chromium   # once, for the width check
npm run dev                                    # http://localhost:8888
npm run check                                  # before every commit
```

Every command is listed in [docs/technical-choices.md](docs/technical-choices.md#commands).

## Deployment

The application is no longer deployed: its Netlify site was deleted when the project stopped. To put it online again, link the repository to a new Netlify site and set the variables of `.env.example` in its environment. The bag starts empty.

## License

[MIT](LICENSE)
