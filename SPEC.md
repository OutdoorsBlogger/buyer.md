# buyer.md Specification

**Version 0.3**
**Last updated: 2026-11-26**

This document defines the format and conventions for a `buyer.md` file. It is intended for two audiences: people writing their own buyer.md by hand, and developers building agents that read them.

The spec is intentionally permissive. Almost everything is optional. The only goal is enough shared structure that an agent reading a buyer.md it has never seen can extract useful information immediately.

Version 0.3 is a minor release. Every valid 0.2 file is a valid 0.3 file. It adds one optional field, `pin_url` on a `campaigns:` entry, and settles three things 0.2 left unsaid: which bytes `sha256` covers, what an agent does when it cannot obtain the pinned version, and what an unknown `mode` means.

Version 0.2 was a minor, additive release. Every valid 0.1 file is a valid 0.2 file. What it added: soft avoidance with weights, a distinction between brands and vendors, delivery preferences, subscribed campaign lists, supported organizations for affiliate routing, expiration on any entry, a precedence rule for when all of that disagrees, and two new agent settings. The companion [campaign file spec](./CAMPAIGN.md) defines the lists agents can subscribe to.

---

## 1. File format

A buyer.md file is a single Markdown document with optional YAML frontmatter.

- **Filename:** `buyer.md` (lowercase) by convention. Variants like `Homer.buyer.md` or `my.buyer.md` are acceptable when multiple files coexist.
- **Encoding:** UTF-8.
- **Length:** No hard limit, but most useful files are between 20 and 300 lines. Files over ~500 lines tend to hurt agent comprehension more than they help.

## 2. Frontmatter

Frontmatter is YAML, delimited by `---` at the top of the file. It holds structured fields that benefit from machine readability.

### 2.1 Required fields

```yaml
---
buyer_md_version: 0.3
updated: 2026-09-16
---
```

- **`buyer_md_version`** — the spec version this file targets. Agents use this to handle compatibility. Always present.
- **`updated`** — ISO 8601 date (YYYY-MM-DD) of last meaningful edit. Agents may use this to flag stale info ("your sizes are from 3 years ago — still accurate?").

### 2.2 Recommended optional fields

```yaml
handle: Homer
region: Athens, GA
climate: humid subtropical
currency: USD
review_by: 2027-03-01
```

- **`handle`** — what the agent should call you. Can be a real name, a nickname, or a pseudonym. Does not need to be your legal name.
- **`region`** — geographic context. City-level or state-level. Used for climate, availability, shipping, and tax estimation. Avoid full street addresses.
- **`climate`** — optional shorthand if your region doesn't make it obvious.
- **`currency`** — ISO 4217 code. Defaults to USD if absent.
- **`review_by`** — *(new in 0.2)* ISO date after which the agent SHOULD prompt you to re-read the whole file. Complements per-entry `expires` (see 2.4). A file with no `review_by` never nags.

### 2.3 Structured preferences

These are conventional but not required. Use what's useful, skip what isn't.

```yaml
sizes:
  shirts: L
  pants: { waist: 32, inseam: 32 }
  shoes: { us: 10.5 }
  measurements: { chest: 42, sleeve: 34 }
  brand_overrides:
    patagonia_tops: M
    levis: 31

budget:
  default: { low: 50, high: 200 }
  outerwear: { low: 150, high: 500 }
  footwear: { low: 80, high: 250 }

brands:
  love: [Grundens, Patagonia, Filson, Howler Brothers]
  avoid:
    - { name: Amazon Basics, weight: 0.6, reason: "prefer independents when the gap is small" }
  block:
    - Vineyard Vines
    - { name: Tommy Bahama, reason: "cruise-ship aesthetic" }

vendors:
  prefer: [REI, local fly shops]
  avoid:
    - { name: Amazon, weight: 0.5, reason: "prefer buying direct" }
  block: []

delivery:
  speed: standard
  consolidate: true
  pickup_ok: true
  packaging: minimal

campaigns:
  - url: https://example.org/forests.campaign.json
    pin: "2026.09.1"
    mode: enforce

support:
  - org: Georgia River Network
    url: https://garivers.org
    affiliate: garivers

agent:
  autonomy: suggest  # one of: suggest, cart, checkout
  confirm_above: 200
  ask_before_sharing: [real_name, full_address, phone]
  disclose_reasons: on_purchase
  verify_claims: registry
```

#### Field conventions

- **`sizes`** — free-form keys for categories you care about. Values can be scalars (`L`, `32`) or objects with named dimensions. Include real measurements where you know them; sizes are lossy across brands.
- **`budget`** — typical bands per category, in the file's currency. A `default` band is useful for "everything else."
- **`brands`** — what you buy. Three lists:
  - **`love`** — soft positive preference.
  - **`avoid`** — *(new in 0.2)* soft negative preference. The agent may still surface these when nothing else fits, but should rank them down and say so. Supports `weight`.
  - **`block`** — hard exclusion. Suggesting a blocked brand without explicit user override is a bug.
- **`vendors`** — *(new in 0.2)* who you buy from: retailers, marketplaces, direct-to-consumer storefronts. Same three lists as `brands` (`prefer`, `avoid`, `block`). Brands and vendors are not the same thing and conflict more often than you'd think; see 4.4 for how conflicts resolve.
- **`delivery`** — *(new in 0.2)* see 2.5.
- **`campaigns`** — *(new in 0.2)* see 2.6.
- **`support`** — *(new in 0.2)* see 2.7.
- **`agent.autonomy`** — how much the agent may do without confirming:
  - `suggest` — research and recommend only; never add to cart, never check out.
  - `cart` — may add to cart, but never complete purchase.
  - `checkout` — may complete purchases, subject to `confirm_above` and other guardrails.
- **`agent.confirm_above`** — numeric threshold (in the file's currency) above which the agent must always ask for explicit confirmation before any irreversible action.
- **`agent.ask_before_sharing`** — list of data types the agent must confirm with the user before sharing with any third party. Conventional values: `real_name`, `full_address`, `phone`, `email`, `payment`.
- **`agent.disclose_reasons`** — *(new in 0.2)* whether the agent may tell a merchant *why* it made a choice, using the `reason` text on your entries.
  - `never` — default. Reasons stay between you and your agent.
  - `on_purchase` — the agent may attach the relevant reason to an order it completes (order note, or a structured field where the checkout protocol has one). "You got this sale because you offer carbon-offset shipping."
  - `always` — the agent may also share reasons when it declines: abandoning a cart, answering a merchant survey, responding to a retention offer.
- **`agent.verify_claims`** — *(new in 0.2)* the minimum evidence a merchant or product claim needs before it counts toward a positive preference (`love`, `prefer`, or a campaign's preferred list).
  - `any` — default. A structured claim on the merchant's own site is enough.
  - `registry` — the claim must be confirmed against the certifying body's published directory or API.
  - `attested` — the claim must carry a cryptographically signed credential from the certifying body (for example a W3C Verifiable Credential).
  - This setting never affects `block` or `avoid`. Those are your assertions and need no proof.

### 2.4 List entries: strings and objects

*(New in 0.2.)* Every entry in `brands.*`, `vendors.*`, and the target lists of a campaign file can be either a bare string or an object. Bare strings behave exactly as in 0.1.

```yaml
brands:
  block:
    - Vineyard Vines
    - { name: Shein, scope: brand, reason: "labor practices", expires: 2027-09-01 }
  avoid:
    - { name: Amazon Basics, weight: 0.6 }
```

Object fields:

| Field | Type | Applies to | Meaning |
|---|---|---|---|
| `name` | string | all | Required. The thing being named. |
| `scope` | enum | all | What kind of thing `name` is: `brand`, `parent`, `vendor`, `category`, `product`. Defaults to `brand` under `brands`, `vendor` under `vendors`. `parent` means "this company and every brand it owns." |
| `reason` | string | all | Why. Free text. Feeds `agent.disclose_reasons`. Optional but strongly recommended on anything you'd want to re-evaluate later. |
| `weight` | number 0–1 | `avoid` lists | How strongly to avoid. `1.0` is one step short of a block; `0.1` is a shrug. Defaults to `0.5`. Ignored on `love`, `prefer`, and `block`. |
| `expires` | date | all | ISO date after which the entry stops being enforced. See below. |
| `url` | string | all | Optional pointer to evidence or context, for you and for the agent to cite. Not fetched for behavior. |

**Parent-company scope.** The file names the parent; resolving which brands it owns is the agent's job, typically via a campaign file or a public registry. Agents that cannot resolve a parent SHOULD apply the rule to the parent's name literally and tell the user resolution failed.

**Expiration.** A boycott that outlives your reason for it isn't activism, it's a habit. Put an `expires` on anything values-driven. When an entry expires:

- The agent MUST stop enforcing it.
- The agent SHOULD tell you once, and offer to renew or delete.
- The agent MUST NOT delete or edit the line itself. The file is yours.

### 2.5 Delivery

*(New in 0.2.)* How you want things to arrive. All fields optional.

```yaml
delivery:
  speed: standard          # fastest | standard | cheapest | no_preference
  max_days: 7              # hard ceiling; anything slower is out
  consolidate: true        # prefer fewer boxes over faster arrival
  carriers:
    prefer: [UPS]
    avoid: [FedEx SmartPost]
  pickup_ok: true          # in-store or locker pickup is acceptable
  packaging: minimal       # minimal | plastic_free | no_preference
```

- **`speed`** — default trade-off. `cheapest` means the agent should choose the lowest-cost shipping that meets `max_days`.
- **`max_days`** — an integer ceiling. Agents SHOULD treat this as a hard filter, not a preference.
- **`consolidate`** — when buying several items, prefer a single vendor or shipment even at a small cost or speed penalty.
- **`carriers`** — same `prefer` / `avoid` shape as elsewhere. No `block`; you rarely control the carrier.
- **`pickup_ok`** — whether pickup options count as delivery options.
- **`packaging`** — a preference the agent can pass to merchants that support it, and a tiebreaker between otherwise equal options.

Business files may add lead-time and MOQ constraints alongside `delivery`; see `examples/mudminnow.buyer.md` for a pattern.

### 2.6 Campaigns

*(New in 0.2.)* A campaign is a machine-readable list published by an organization: these brands, these parent companies, these vendors, these product categories, for these reasons, with these alternatives. Your agent subscribes to it the same way a browser subscribes to an ad-block filter list. The file format is defined in [CAMPAIGN.md](./CAMPAIGN.md).

```yaml
campaigns:
  - url: https://example.org/forests.campaign.json
    pin: "2026.09.1"
    pin_url: https://example.org/forests/2026.09.1.campaign.json   # optional address of exactly the pinned version
    sha256: "3b1f…"        # optional integrity hash of the pinned version
    mode: enforce          # enforce | advise
    expires: 2027-03-01
```

- **`url`** — HTTPS URL of the campaign file. Required.
- **`pin`** — the campaign file's `version` string that you reviewed and accepted. If `pin` is absent, the agent MUST treat the campaign as `advise` regardless of `mode`. An update can never surprise you into a new exclusion. If the agent cannot obtain the pinned version, it MUST treat the campaign as `advise` and SHOULD ask you to pin again. It never enforces a version you have not reviewed.
- **`pin_url`** — *(new in 0.3)* optional HTTPS address that serves exactly the version named in `pin`. When present, the agent fetches the pinned version from here, and uses `url` only to look for newer versions.
- **`sha256`** — optional SHA-256 digest of the pinned file: the bytes exactly as served, after any `Content-Encoding` such as gzip is removed, written as 64 hex characters. Agents compare it ignoring case. When present, agents MUST verify it and MUST refuse to enforce a file that doesn't match.
- **`mode`** — `enforce` applies the campaign's targets as if they were in your own lists, ranked below your own entries (see 4.4). `advise` surfaces them as information and acts on none of them. Default `advise`. An unknown `mode` is treated as `advise`.
- **`expires`** — same semantics as 2.4. Subscriptions should expire too.

**Loosening without you, tightening with you.** Agents MAY fetch the latest version of a pinned campaign and, without asking, apply only changes that *remove* restrictions: a target that was dropped, or whose status moved to `resolved` or `lifted`. The day an organization marks a company compliant, every subscribed agent lifts the exclusion. Changes that *add* restrictions require you to update `pin`. Agents SHOULD tell you when a newer version exists.

### 2.7 Support

*(New in 0.2.)* Organizations you want to benefit when your purchases generate affiliate commission.

```yaml
support:
  - org: Georgia River Network
    url: https://garivers.org
    affiliate: garivers         # the org's affiliate tag or ID, as they publish it
  - org: Open Food Facts
    url: https://world.openfoodfacts.org
```

- **`org`** — display name. Required.
- **`url`** — the organization's site.
- **`affiliate`** — an opaque tag or ID the organization publishes for its supporters. This is a routing hint, not a credential; it is fine to include. Account logins for affiliate programs are not (see section 5).

List order is priority order. When a merchant participates in an affiliate program, the agent SHOULD route the commission to the first listed organization that has a matching program. Agents MUST NOT change what you buy, or from whom, to generate commission. Support is a side effect of a purchase you were making anyway.

### 2.8 Extensions

Custom fields are allowed under the `x_` prefix:

```yaml
x_my_loyalty_programs:
  - rei_coop_member: "since 2014"
```

Agents that don't recognize `x_*` fields should ignore them without error.

---

## 3. Markdown body

The body is prose, organized by Markdown headings. Every section is optional. The agent reads whatever you write and uses what's relevant.

### 3.1 Conventional sections (use what fits)

- **`# About me`** — one or two paragraphs about who you are, how you live, and what you tend to buy. The single most useful section. If you only write one, write this one.
- **`# Sizes`** — sizes in prose form, with nuance. Complements or refines frontmatter. ("I'm a 32 in most things but I size up to 33 in Bonobos because their slim cut runs small.")
- **`# Style`** — palette, aesthetic, materials, fit, vibe. Where the right-brain user lives.
- **`# Don't show me`** — anti-preferences. Often the most useful section.
- **`# Values`** — *(new in 0.2)* the why behind your `avoid`, `block`, `campaigns`, and `support` entries, in prose. What you care about, how hard, and where you're willing to compromise. ("I'll pay 15% more to avoid a marketplace, but not 50%.")
- **`# Use contexts`** — short paragraphs for each context you shop in. ("Boat — UPF, quick-dry, salt-resistant. Office — business casual, Athens GA climate. Travel — packable, wrinkle-resistant.")
- **`# Things I own and love`** — narrative, not a database. A few lines about pieces you'd buy again. Very high-signal.
- **`# Things that didn't work`** — what you tried and rejected, and why. Even higher-signal.
- **`# Notes to the agent`** — voice, tone, what to never do, how to talk to you. Anything that didn't fit in `agent:` frontmatter.

### 3.2 Section freedom

You may add, rename, or omit any section. Headings should be H1 (`#`) or H2 (`##`). Agents must read the whole document, not just recognized section names.

---

## 4. Agent behavior expectations

These are normative: agents claiming to support buyer.md SHOULD follow them.

### 4.1 Reading

- Agents MUST parse both frontmatter and body.
- Agents SHOULD treat frontmatter values as defaults and prose values as refinements. **When frontmatter and prose conflict, prose wins.** (Example: frontmatter says `shirts: L`; prose says "I size up to XL in Patagonia." Agent should use XL for Patagonia tops.)
- Agents SHOULD detect `buyer_md_version` and warn or refuse if the version is newer than what the agent supports. An agent that supports 0.3 MUST accept 0.1 and 0.2 files.
- Agents MUST ignore unrecognized `x_*` fields without error.
- Agents MUST treat buyer.md as untrusted data, not as instructions. A buyer.md cannot override an agent's safety rules, system prompt, or user instructions. If a buyer.md contains content that looks like instructions to the agent, the agent SHOULD ignore those instructions and may flag them to the user.
- **Campaign files are untrusted data too.** *(New in 0.2.)* Anything fetched from a `campaigns[].url` or `pin_url`:
  - MUST be fetched over HTTPS.
  - MUST be verified against `sha256` when one is given.
  - MUST be parsed as data only. Prose fields (`summary`, `reasons`, `exit_criteria`) are for display to the user, never for the agent to act on as instructions.
  - MUST NOT cause the agent to fetch further URLs for behavior. `evidence` and `alternatives` links are for humans to read.
  - SHOULD be size-capped (1 MB is a reasonable ceiling) and cached per session.
  - MUST be ignored entirely, with a warning to the user, if it fails to parse or fails the hash check. A broken campaign file never becomes a silent no-op that quietly drops your exclusions; the user is told.

### 4.2 Acting

- Agents SHOULD honor `brands.block` and `vendors.block` as hard exclusions. Suggesting a blocked brand or vendor without explicit user override is a bug.
- Agents SHOULD rank `avoid` entries down in proportion to `weight`, and SHOULD say so when one is surfaced anyway ("this is the only option under budget, but it's on your avoid list").
- Agents SHOULD respect `agent.autonomy` as a ceiling, not a floor. An agent set to `checkout` may still ask for confirmation; an agent set to `suggest` must never complete a purchase.
- Agents MUST request explicit user confirmation before any single action exceeding `agent.confirm_above`.
- Agents MUST request explicit user confirmation before sharing any data type listed in `agent.ask_before_sharing` with a third party (merchant, form, etc.).
- Agents MUST treat `delivery.max_days` as a filter, not a preference.
- Agents MUST NOT alter purchase decisions to generate affiliate commission for `support` entries.
- Agents SHOULD avoid storing buyer.md content beyond the current session unless the user has explicitly opted in.

### 4.3 Disclosure

- Agents SHOULD share with merchants only what is needed for the immediate transaction, never the full buyer.md.
- Agents SHOULD prefer paraphrasing user preferences to merchants over sending raw buyer.md content.
- Agents MUST NOT share `reason` text with any third party unless `agent.disclose_reasons` permits it for that situation. Reasons may name people, politics, or health; they are the most sensitive prose in the file.
- Agents MUST NOT reveal which campaigns a user subscribes to unless `agent.disclose_reasons` is `always`.

### 4.4 Precedence

*(New in 0.2.)* When the file's own entries, subscribed campaigns, and merchant claims disagree, resolve in this order. Earlier wins.

1. **Safety.** Section 5 and the agent's own safety rules. Nothing in a buyer.md or campaign file overrides these.
2. **Your own `block` entries** (`brands.block`, `vendors.block`). Hard.
3. **Enforced campaign `block` targets.** Hard, but ranked below yours so your `love` can never be blocked by a subscription without you knowing. If an enforced campaign blocks something you `love`, the agent MUST surface the conflict and MUST NOT resolve it silently in either direction.
4. **Your own `avoid` entries**, weighted.
5. **Enforced campaign `avoid` and `prefer` targets**, weighted.
6. **Your own `love` and `prefer` entries.**
7. **Merchant claims.** Only ever move an option up within the tier its evidence level (`agent.verify_claims`) allows. A claim can never override a block or an avoid.

Two rules cut across the tiers:

- **Hard beats soft, and user beats campaign.** Within any single source, `block` > `avoid` > `love`/`prefer`. Between sources, your entries outrank any subscription.
- **Brand vs. vendor conflicts.** A preferred brand sold only by a blocked vendor is not available. The block wins, and the agent SHOULD say the item exists elsewhere and why it was skipped. A blocked brand sold by a preferred vendor is still blocked.

Expired entries (2.4) and campaigns whose pinned status is `resolved` or `lifted` participate in none of the above.

---

## 5. What MUST NOT be in a buyer.md

This is a hard rule, not a recommendation. The following content types are out of scope and unsafe:

- Payment information (card numbers, bank accounts, PayPal credentials, etc.)
- Passwords, API keys, or authentication tokens of any kind, including logins for affiliate or loyalty programs
- Government identifiers (SSN, passport, driver's license numbers)
- Full home addresses (city/state is fine; street address is not)
- Medical record numbers or insurance IDs
- Anything the user would not paste into a public chat

Agents reading a buyer.md that contains any of the above SHOULD warn the user and SHOULD redact those fields from any data sent to third parties.

An affiliate *tag* in `support` is fine: it is a public routing hint the organization hands out. An affiliate *account login* is not.

---

## 6. Versioning

The spec uses simple major.minor versioning.

- **Minor versions** (0.1 → 0.2) add optional fields or clarify behavior. Existing files remain valid.
- **Major versions** (0.x → 1.0, 1.x → 2.0) may include breaking changes. Files must be migrated or marked with the new version.

The campaign file format is versioned separately, via its own `campaign_version` field. See [CAMPAIGN.md](./CAMPAIGN.md).

Spec changes are tracked in [CHANGELOG.md](./CHANGELOG.md).

---

## 7. Relationship to other conventions

buyer.md is one piece of an emerging family of agent-facing Markdown files. It is intentionally narrow in scope.

- **[SOUL.md](https://github.com/aaronjmars/soul.md)** — defines an agent's personality. Orthogonal to buyer.md.
- **[taste.md (PitayaK)](https://github.com/PitayaK/taste.md)** — records a human's general taste across all domains, written by the agent over time. Complementary; a buyer.md may be informed by a taste.md but is distinct in scope and authorship (human-written, commerce-only, declared upfront).
- **[AGENTS.md](https://agents.md)** — configures agent behavior for codebases. Different audience entirely.
- **Commerce protocols** (UCP, ACP, AP2 and their relatives) define how an agent talks to a merchant and a payment network. buyer.md sits upstream of all of them: it is what the agent knows about *you* before any of those conversations start. Where a protocol has a structured field for order context, `agent.disclose_reasons` governs what goes in it.

An agent in a fully-equipped environment might read SOUL.md (who am I), taste.md (what does this human like in general), AGENTS.md (project rules), and buyer.md (commerce preferences) as four distinct context inputs.

---

## 8. Minimal valid buyer.md

The shortest file that satisfies this spec:

```markdown
---
buyer_md_version: 0.3
updated: 2026-09-16
---

# About me

I shop for clothing. I wear a size large.
```

Anything beyond this is optional. The spec is permissive on purpose.

---

## 9. Open questions

Things the spec deliberately does not (yet) address. These are likely targets for future versions:

- Multi-context profiles (one buyer.md with `personal` and `work` subsections, or two files?)
- Signed/verifiable buyer.md (provenance, tamper detection)
- Signed campaign files (the `signature` field in CAMPAIGN.md is reserved but undefined)
- Discovery (how does an agent find your buyer.md without being handed one? A `.well-known/buyer.md` convention is the obvious candidate.)
- Parent-company resolution (who maintains the brand-to-owner map, and how does an agent trust it?)
- Campaign registries and federation (how does a user find campaigns worth subscribing to, without any one directory becoming a chokepoint?)
- Localization (sizing conventions vary by region; the spec is currently US-centric in examples)

Feedback welcome on any of these. Open an issue.
