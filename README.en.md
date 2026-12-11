<p align="center">
  <img src="./assets/before-after.png" alt="Two pages Claude Code made from the same request. Left: no skill. Right: with naruhodo." width="900">
</p>

# naruhodo

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

[日本語](./README.md)

Ask an AI to "make a page that explains X" and you usually get a long column of steps, tables and paragraphs. naruhodo is a skill that makes the agent build an explainer page where diagrams do the talking, so readers get it at a glance. *Naruhodo* is Japanese for "I see!"

The image above shows two pages Claude Code made from the same request: "Make an HTML page that explains the difference between ChatGPT, Claude and Gemini to someone who has never used them." The left page was made without any skill, the right one with `/naruhodo` in front of the request. Both ran on a Claude Code with an empty CLAUDE.md, no memory and no settings, on Opus 5.5 with high effort.

| | No skill | naruhodo |
|---|---:|---:|
| Diagrams and charts | 0 | 4 |
| Real assets (official logos, product screenshots) | 0 | 5 |
| Source links | 0 | 15 |
| Characters of text | 2,356 | 1,830 |
| Time to build | 1 min 57 s | 10 min 31 s |

naruhodo takes longer because it collects real assets and checks the rendered page. Diagrams were counted by eye.

Here are the parts of both pages that explain the same thing, how the three companies differ:

<p align="center">
  <img src="./assets/same-topic.png" alt="The same topic on both pages. Left: text cards. Right: a timeline of the companies and a chart of users." width="720">
</p>

## What naruhodo makes the agent do

- Draw each diagram from scratch to fit the content, instead of dropping text into cards
- Keep the text short and move details into tooltips and toggles
- Fetch real assets: photos of people, screenshots of services, logos from official sites, numbers from primary sources
- No emoji; line icons only
- Look at the rendered page and fix what breaks before handing it over

The whole skill is about 20 lines: [`skills/naruhodo/SKILL.md`](./skills/naruhodo/SKILL.md). It is written in Japanese and works for pages in any language.

## Install

### Claude Code plugin

```text
/plugin marketplace add nobunosuke/naruhodo
/plugin install naruhodo@naruhodo
```

### npx skills add

```bash
npx skills add nobunosuke/naruhodo
```

Works with Claude Code, Codex, Cursor and other agents that read skills.

### Claude.ai (web and desktop app)

Download [naruhodo.zip](https://github.com/nobunosuke/naruhodo/releases/latest/download/naruhodo.zip) and upload it, without unzipping, from the Skills section of Settings.

## Usage

naruhodo only runs when you call it by name.

```text
/naruhodo Make a page that explains our new expense flow to the team
```

When installed as a plugin, call it as `/naruhodo:naruhodo`. It builds a Claude artifact where artifacts are available, and a single HTML file elsewhere.

## License

[MIT](./LICENSE)
