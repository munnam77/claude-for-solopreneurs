# claude-for-solopreneurs

> Run a software business solo. 10 Claude skills covering product, launch, support, docs, pricing.

If you're the engineer, the marketer, the support rep, and the accountant — this is the starter kit. Installs 10 opinionated skills into Claude Code. Each does one thing, well.

```bash
claude plugin install munnam77/claude-for-solopreneurs
```

---

## What you get

| Skill | What it does |
|---|---|
| `/product-planner` | Turns a rough idea into a scoped v0.1 spec |
| `/landing-page-writer` | Writes a conversion-focused landing page (headline + features + FAQ) |
| `/launch-checklist` | Generates a launch-day checklist for HN, Product Hunt, X, Reddit |
| `/metrics-dashboard-gen` | Outputs an HTML dashboard template from a description of your biz |
| `/support-reply` | Drafts empathetic, specific replies to support tickets |
| `/docs-writer` | Turns a feature diff into user-facing docs |
| `/pricing-tester` | Generates 3–5 pricing options with reasoning |
| `/changelog-human` | Writes changelogs for users, not developers |
| `/email-campaign` | Drafts a launch / follow-up / churn-save email sequence |
| `/mvp-scoper` | Cuts a feature list down to the minimum shippable thing |

## Why these 10

These are the skills I use every week running my own thing. Nothing here is speculative — if it's in this repo, I've used it on real revenue-generating work.

Solopreneur ops is different from being a CTO at a startup. You don't need "orchestration layer" skills. You need a skill that gives you the headline for your landing page in 90 seconds so you can get back to the code.

## Install

### Plugin install (recommended)

```bash
claude plugin install munnam77/claude-for-solopreneurs
```

### Manual

Clone this repo. Copy `skills/` into `~/.claude/skills/`.

```bash
git clone https://github.com/munnam77/claude-for-solopreneurs
cp -r claude-for-solopreneurs/skills/* ~/.claude/skills/
```

## Quick start

### Just shipped a feature?
```
/docs-writer
/changelog-human
/email-campaign the feature I just shipped
```

### About to launch?
```
/mvp-scoper          (trim the scope first)
/landing-page-writer (write the page)
/pricing-tester      (pick a price)
/launch-checklist    (day-of checklist)
```

### Inbox full?
```
/support-reply
```

(It reads the ticket, drafts a reply, waits for your approval. Doesn't send anything.)

## Design principles

1. **One job per skill.** If you see feature creep in a skill, it's broken — file an issue.
2. **User-facing, not contributor-facing.** These produce things a customer will read, not internal engineering docs.
3. **Honest defaults.** If a skill generates copy, it won't be written in hype voice. Plain language wins more conversions and I'm tired of pretending otherwise.
4. **No AI giveaways.** No "Generated with Claude." No em-dashes everywhere. No "delve," "tapestry," "revolutionize." Output reads like you wrote it.

## Related

- [ship-it](https://github.com/munnam77/ship-it) — one command, clean release
- [claude-hud](https://github.com/munnam77/claude-hud) — know what Claude is costing you
- [skill-lab](https://github.com/munnam77/skill-lab) — test your Claude skills like code
- [the-skill-cookbook](https://github.com/munnam77/the-skill-cookbook) — how to write a 100x skill
- [claude-for-solopreneurs](https://github.com/munnam77/claude-for-solopreneurs) — this repo

## Contributing

PRs welcome for:
- Bug fixes in skill output (show me the broken output)
- A new skill — but it must be one I'd use weekly, and it must not overlap with an existing skill

## License

MIT
