# Claude Skills Collection

Good Claude skills I've found, in one place. Each one stays in its author's repository; this repo only links to them.

## Skills

| Skill | Category | What it does | Author | License |
| --- | --- | --- | --- | --- |
| [marketing-skills](https://github.com/coreyhaines31/marketingskills) | Marketing | CRO, copywriting, SEO, paid ads, analytics, pricing, launches and more | [coreyhaines31](https://github.com/coreyhaines31) | MIT |
| [apple-design](https://github.com/dickwu/apple-design-skill) | Design | Reviews UI/UX against Apple's Human Interface Guidelines, for native and cross-platform apps | [dickwu](https://github.com/dickwu) | MIT |
| [anatomy](https://github.com/wheresryan22/anatomy) | Design | Interactive isometric SVG figures that explain a technical idea as a physical machine (needs Node.js 20.10+ and Chrome) | [wheresryan22](https://github.com/wheresryan22) | MIT |
| [logo-design](https://github.com/kaankiziltug/logo-design-skill) | Design | Logo and brand-mark design from brief to production files (needs Python 3) | [kaankiziltug](https://github.com/kaankiziltug) | MIT; bundled third-party logos excluded |
| [motionsites-web-builder](https://github.com/Motionsites-AI/claude-skill) | Design | Cinematic landing pages and hero sections from MotionSites reference designs (asks Claude to include a MotionSites credit link in its first delivery) | [Motionsites-AI](https://github.com/Motionsites-AI) | MIT; examples and media restricted |
| [mattpocock-skills](https://github.com/mattpocock/skills) | Engineering | Workflow skills for grilling plans, specs and tickets, TDD, code review and domain modelling | [mattpocock](https://github.com/mattpocock) | MIT |
| [humanizer](https://github.com/blader/humanizer) | Writing | Rewrites AI-sounding text so it reads like the writer without changing what it says | [blader](https://github.com/blader) | MIT |
| [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Design | 99 code-rendered film styles with a style prompt and demo film each; your agent directs, draws, scores and mixes a short film (needs Node 20+, ffmpeg 7+, Python 3.11+; downloads the style library and packages on first run) | [lemomo-ai](https://github.com/lemomo-ai) | MIT code; docs CC BY-NC 4.0, commercial use needs a licence |
| [impeccable](https://github.com/pbakaus/impeccable) | Design | Design commands for AI coding agents to improve and check UIs, plus a detector with 62 rules for AI-typical design patterns (installs edit and stop hooks that run a downloaded engine binary) | [pbakaus](https://github.com/pbakaus) | Apache 2.0 |
| [last30days](https://github.com/mvanhorn/last30days-skill) | Research | Researches a topic across Reddit, X, YouTube, TikTok, Hacker News, Polymarket and more, ranks results by real engagement and writes one cited brief (needs Node and Python 3; some sources need API keys; installs a Stop hook that archives briefs locally) | [mvanhorn](https://github.com/mvanhorn) | MIT |
| [voicestudio](https://github.com/debpalash/VoiceStudio) | Audio | Speech generation, voice cloning and design, transcription and dubbing through a locally running VoiceStudio app, via its REST API or MCP server (needs the VoiceStudio app) | [debpalash](https://github.com/debpalash) | AGPL-3.0; default model weights non-commercial |

## Install

In Claude Code, add this collection once:

```
/plugin marketplace add mahennig/claude-skills-collection
```

Then install what you want:

```
/plugin install marketing-skills@claude-skills-collection
/plugin install apple-design@claude-skills-collection
/plugin install anatomy@claude-skills-collection
/plugin install logo-design@claude-skills-collection
/plugin install motionsites-web-builder@claude-skills-collection
/plugin install mattpocock-skills@claude-skills-collection
/plugin install humanizer@claude-skills-collection
/plugin install lemo-opuscar@claude-skills-collection
/plugin install impeccable@claude-skills-collection
/plugin install last30days@claude-skills-collection
/plugin install voicestudio@claude-skills-collection
```

## Adding a skill

1. Add a row to the table above.
2. Add an entry to [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).
3. Run `claude plugin validate .`

Skills run with your agent's permissions, so read a skill and its scripts before adding it. This list tracks each upstream repo's latest version, which can change after you've reviewed it.
