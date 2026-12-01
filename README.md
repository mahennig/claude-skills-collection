# Claude Skills Collection

Good Claude skills I've found, in one place. Each one stays in its author's repository; this repo only links to them.

## Skills

| Skill | Category | What it does | Author | License |
| --- | --- | --- | --- | --- |
| [marketing-skills](https://github.com/coreyhaines31/marketingskills) | Marketing | CRO, copywriting, SEO, paid ads, analytics, pricing, launches and more | [coreyhaines31](https://github.com/coreyhaines31) | MIT |
| [apple-design](https://github.com/dickwu/apple-design-skill) | Design | Reviews UI/UX against Apple's Human Interface Guidelines, for native and cross-platform apps | [dickwu](https://github.com/dickwu) | MIT |

## Install

In Claude Code, add this collection once:

```
/plugin marketplace add mahennig/claude-skills-collection
```

Then install what you want:

```
/plugin install marketing-skills@claude-skills-collection
/plugin install apple-design@claude-skills-collection
```

## Adding a skill

1. Add a row to the table above.
2. Add an entry to [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).
3. Run `claude plugin validate .`

Skills run with your agent's permissions, so read a skill and its scripts before adding it. This list tracks each upstream repo's latest version, which can change after you've reviewed it.
