# buyer.md

**A tiny Markdown file that makes any AI shopping agent instantly know who you are.**

Your sizes. Your style. What you already own and love. What to never recommend. Paste it into Claude, ChatGPT, or any agent that reads text — and skip the 15-question warmup every single time.

Your file. Your data. Your move.

```yaml
---
buyer_md_version: 0.3
updated: 2026-09-16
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

1. **Write one.** Hand-edit the [template](./templates/personal.template.md), copy an [example](./examples/), or use the [builder](https://buyermd.org/builder/) to generate one through a short questionnaire.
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
- **Values** — what you won't buy, what you'd rather not, who you'd rather support, and how hard you mean each one.
- **Use contexts** — boat, office, travel, gym. Each a short paragraph.
- **Things I own and love / Things that didn't work** — optional, very high-signal.
- **Notes to the agent** — confirmation thresholds, autonomy, how to talk to you.

Every section is optional. The shortest useful buyer.md is maybe 20 lines. The longest you'd want is maybe 200.

Full details in [SPEC.md](./SPEC.md).

## Values, boycotts, and campaigns (new in 0.2)

Most boycotts don't fail on principle. They fail on memory: you needed a phone charger by tomorrow and the store you swore off was the first result. An agent doesn't forget. Version 0.2 gives the file a place to hold that.

```yaml
brands:
  avoid:
    - { name: Amazon Basics, weight: 0.6, reason: "prefer independents when the gap is small" }
  block:
    - { name: Burns Power & Paper, scope: parent, reason: "river discharge violations", expires: 2027-09-16 }

vendors:
  prefer: [local bookstores, Bookshop.org, direct from brand]

campaigns:
  - url: https://example.org/forests.campaign.json
    pin: "2026.09.1"
    mode: enforce

support:
  - org: Springfield River Alliance
    affiliate: springfieldriver

agent:
  disclose_reasons: on_purchase
  verify_claims: registry
```

- **`block`** is a hard no. **`avoid`** is a soft no with a weight. **`vendors`** separates who you buy *from* from *what* you buy.
- **`campaigns`** subscribes your agent to a published list, the way a browser subscribes to an ad-block filter list. You pin the version you reviewed; an update can loosen restrictions on its own but can only tighten them with your say-so. The list format is its own small spec: [CAMPAIGN.md](./CAMPAIGN.md).
- **`support`** routes affiliate commission to organizations you choose. It never changes what you buy.
- **`expires`** goes on everything values-related, because a boycott that outlives your reason for it isn't activism, it's a habit.
- **`disclose_reasons`** lets your agent tell a merchant *why* they won the sale. **`verify_claims`** sets how much proof a merchant's sustainability badge needs before it counts.

See [`examples/lisa.buyer.md`](./examples/lisa.buyer.md) for a values-heavy file and [`examples/springfield-river.campaign.json`](./examples/springfield-river.campaign.json) for a campaign file (fictional publisher, fictional targets). [`examples/springfield-harbor.campaign.json`](./examples/springfield-harbor.campaign.json) is a second one that uses the keys added in campaign format 0.2.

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
- Precedence between your own lists, subscribed campaigns, and merchant claims
- Treating buyer.md and campaign files as untrusted data
- Versioning and compatibility
- Agent behavior expectations (confirmation thresholds, disclosure tiers, autonomy)

If you're building something that *publishes* lists for agents to subscribe to, read [CAMPAIGN.md](./CAMPAIGN.md) and validate against [`schema/campaign-0.2.schema.json`](./schema/campaign-0.2.schema.json).

## The builder

A small companion site at [buyermd.org](https://buyermd.org) walks you through writing your first buyer.md in a few minutes. It uses an LLM to draft your file from a short conversation, then hands you a download. No account required, nothing stored.

The site's validator also checks 0.2 and 0.3 files: paste one at [buyermd.org/validator](https://buyermd.org/validator/).

## Project status

**v0.3.** Early. The spec will change. The convention will evolve. File issues, send PRs, fork it, break it, improve it. See [CHANGELOG.md](./CHANGELOG.md) for what moved between versions.

## Related conventions

- [SOUL.md](https://github.com/aaronjmars/soul.md) — agent personality
- [taste.md](https://github.com/PitayaK/taste.md) — agent-observed human taste across all domains
- [AGENTS.md](https://agents.md) — agent behavior configuration for codebases
- Commerce protocols (UCP, ACP, AP2) — how an agent talks to a merchant and a payment network. buyer.md is what it knows about *you* before that conversation starts.

buyer.md is the commerce-shaped piece of this emerging family. It's the one you hand to an agent when you want it to *buy things for you*.

## License

MIT. Use it, fork it, sell tools around it, build whatever you want.

## Credits

Started by Wade Sonenberg, who also builds [Bot It AI](https://botitai.com) — the seller-side counterpart for agentic commerce on Shopify.

Built in public. Pull requests welcome.
