# buyer.md

**A tiny Markdown file that makes any AI shopping agent instantly know who you are.**

Your sizes. Your style. What you already own and love. What to never recommend. Paste it into Claude, ChatGPT, or any agent that reads text — and skip the 15-question warmup every single time.

Your file. Your data. Your move.

```yaml
---
buyer_md_version: 0.1
updated: 2026-05-17
handle: Homer Simpson
region: Athens, GA (coastal Southeast leanings)
---

# About me

Serial founder, boater, Vizsla owner. Athens, GA, but most of what I buy
gets used on or near the water from Charleston down through the Florida
ICW. I dress for function first but I have opinions.

# Sizes

- Shirts: L (32" waist, 34" sleeve, 42" chest)
- Pants: 32x32, prefer 32x30 in slim cuts
- Shoes: 10.5 US, sometimes 11 in boots
- Brand overrides: M in Patagonia tops, L in everything else

# Style

Mostly black. Muted earth tones acceptable. Nautical themes welcome but
not costume-y — I'll wear a striped tee, not a captain's hat. No logos
bigger than a thumbnail. No synthetic blends if I can help it.

# Don't show me

- Fast fashion
- Anything that looks like it came from a cruise ship gift shop
- White pants
```

That's it. That's the whole pitch.

---

## Why this exists

Every time you ask an AI to help you shop, you spend the first ten messages explaining yourself. Your size. Your budget. The brands you like. The brands you've sworn off. The fact that you live somewhere humid and won't wear wool in July.

Then the conversation ends and that context dies with it. Next time, you start over.

**buyer.md is one file you write once, paste anywhere, and never explain again.**

It's not an app. It's not a service. It's not a startup. It's a convention — a small agreement about what a shopper-preferences file looks like so that any agent, on any platform, can read yours in seconds and act on it.

## How to use it

1. **Write one.** Hand-edit the [template](./templates/personal.template.md), copy the [example](./examples/personal.buyer.md), or use the [builder](https://buyermd.org) to generate one through a short conversation.
2. **Save it somewhere you can find it.** A note, a file, a Claude Project, a GitHub gist — whatever works.
3. **Paste it.** When you start a shopping conversation with an AI agent, paste your buyer.md at the top. Or upload it as a file. Or drop it into your Claude Project. The agent reads it like any other context.
4. **Update it when you change.** New size, new taste, new boat? Edit the file. It's just Markdown.

## What it looks like in practice

**Without buyer.md:**
> *"Find me a rain jacket."*
> *"Sure! Here are 10 options. What's your size? Budget? Style preference? Do you want waterproof or water-resistant? Are you using it for hiking, commuting, or fishing? Do you prefer hooded or hoodless?..."*

**With buyer.md:**
> *"Find me a rain jacket."*
> *"Based on your buyer.md — boater on the Georgia coast, size L, mostly black, prefers natural fibers where possible, owns a Grundens you like — here are three jackets worth looking at. The Helly Hansen one is the closest match to what you already own; the Filson is a step up in materials at 2x the price; the Patagonia Torrentshell is the budget pick that still meets your sustainability lean. None have visible logos."*

That's the whole game.

## Why Markdown? Why not JSON?

Because you'll actually write it. Markdown reads like a letter to a thoughtful friend who happens to do all your shopping. JSON reads like a form. The whole file is one to three pages, max. You can edit it in any text editor on any device. Future you, a year from now, can read it and remember who you were.

Agents handle Markdown with YAML frontmatter natively. The structured fields (sizes, budgets) live in frontmatter. The voice — your taste, your context, your *please-no-cruise-ship-clothing* — lives in prose. Hybrid. By design.

## What goes in a buyer.md

- **Frontmatter** for the genuinely tabular stuff: version, last-updated, handle, region, sizes, budget bands.
- **About me** — a paragraph or two on who you are and how you use what you buy.
- **Sizes** — across categories, with brand overrides where they matter.
- **Style** — palette, themes, materials, fit, vibe. What you're drawn to.
- **Don't show me** — anti-preferences. Often higher-signal than preferences.
- **Use contexts** — boat, office, travel, gym. Each a short paragraph.
- **Things I own and love / Things that didn't work** — optional, very high-signal.
- **Notes to the agent** — confirmation thresholds, autonomy, how to talk to you.

Every section is optional. The shortest useful buyer.md is maybe 20 lines. The longest you'd want is maybe 200.

Full details in [SPEC.md](./SPEC.md).

## What buyer.md is *not*

- **Not a wallet.** No card numbers, no account numbers, no passwords. Ever.
- **Not a history database.** It's a brief, not a ledger. If you want to mention "I bought a Grundens jacket in 2023 and loved it," that's a sentence in the file — not a structured purchase log.
- **Not a contract with merchants.** The file describes you to *your* agent. Your agent decides what (if anything) to share with sellers, transaction by transaction.
- **Not a standard yet.** It's a convention. If it catches on, maybe it becomes one. For now it's just a file format that works.

## Privacy

buyer.md is as private as you choose to keep it. If you paste it into a hosted AI, that AI sees it. If you put it in a public gist, the world sees it. Treat it like you'd treat a personal note you'd hand to a personal shopper — useful to share with someone you trust, not something to leave on a bus.

**Never put in a buyer.md:**
- Payment info, account numbers, passwords, API keys
- Government ID numbers, full home address
- Anything you wouldn't paste into a chat window

## For developers and agent builders

If you're building an agent that should read buyer.md files, the [SPEC.md](./SPEC.md) covers:

- File structure and required fields
- How to parse frontmatter vs. prose
- How to handle conflicts between structured and prose values
- Versioning and compatibility
- Agent behavior expectations (confirmation thresholds, disclosure tiers, autonomy)

## The builder

A small companion site at [buyermd.org](https://buyermd.org) walks you through writing your first buyer.md in a few minutes. It uses an LLM to draft your file from a short conversation, then hands you a download. No account required, nothing stored.

The builder lives in [/builder](./builder/) in this repo. If you'd rather run it locally with your own API key, that's supported too.

## Project status

**v0.1.** Early. The spec will change. The convention will evolve. File issues, send PRs, fork it, break it, improve it.

## Related conventions

- [SOUL.md](https://github.com/aaronjmars/soul.md) — agent personality
- [taste.md](https://github.com/PitayaK/taste.md) — agent-observed human taste across all domains
- [AGENTS.md](https://agents.md) — agent behavior configuration for codebases

buyer.md is the commerce-shaped piece of this emerging family. It's the one you hand to an agent when you want it to *buy things for you*.

## License

MIT. Use it, fork it, sell tools around it, build whatever you want.

## Credits

Started by Wade Sonenberg, who also builds [Bot It AI](https://botitai.com) — the seller-side counterpart for agentic commerce on Shopify.

Built in public. Pull requests welcome.
