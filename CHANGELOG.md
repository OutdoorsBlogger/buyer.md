# Changelog

All notable changes to the buyer.md spec are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the spec uses simple major.minor versioning.

## [0.2] — 2026-09-16

Minor, additive release. Every valid 0.1 file is a valid 0.2 file. The theme is values: giving a person a place to say what they will and won't buy, how hard they mean it, and when to ask again.

### Added
- **List entries as objects.** Any entry in `brands.*` and `vendors.*` may be a bare string (as in 0.1) or an object with `name`, `scope`, `reason`, `weight`, `expires`, `url`. Bare strings behave exactly as before.
- **`brands.avoid`** — soft negative preference with a 0–1 `weight`, alongside the existing `love` and `block`.
- **`vendors`** — `prefer`, `avoid`, `block` for who you buy from, distinct from the brands you buy.
- **`scope`** on entries: `brand`, `parent`, `vendor`, `category`, `product`. `parent` means the company and every brand it owns.
- **`expires`** on any entry, and a top-level **`review_by`**. Expired entries stop being enforced; the agent flags them and never edits the file.
- **`delivery`** block: `speed`, `max_days`, `consolidate`, `carriers`, `pickup_ok`, `packaging`.
- **`campaigns`** — subscribe to published boycott/buycott lists by URL, pinned to a reviewed `version`, with optional `sha256`, `mode: enforce | advise`, and `expires`. Unpinned campaigns are always `advise`. Agents may auto-apply updates that only loosen restrictions; tightening requires a new pin.
- **`support`** — organizations to route affiliate commission to. Agents must never change a purchase to generate commission.
- **`agent.disclose_reasons`** — `never | on_purchase | always`. Whether the agent may tell a merchant why, using entry `reason` text.
- **`agent.verify_claims`** — `any | registry | attested`. Minimum evidence for a merchant claim to count toward a positive preference. Never affects blocks or avoids.
- **Precedence rule** (SPEC §4.4): safety, then your blocks, then enforced campaign blocks, then your avoids, then campaign avoids/prefers, then your loves, then merchant claims. Hard beats soft; user beats campaign. Brand-vs-vendor conflict resolution.
- **Untrusted campaign content** rules (SPEC §4.1): HTTPS only, hash-verified when given, data not instructions, no follow-on fetches for behavior, size-capped, and never silently ignored on failure.
- **Disclosure rules** for `reason` text and campaign subscriptions (SPEC §4.3).
- Conventional body section **`# Values`**.
- **Campaign file specification** ([CAMPAIGN.md](./CAMPAIGN.md), version 0.1): JSON format with publisher, version, `review_by`, status (`active | negotiating | resolved | lifted`), typed targets with `block | avoid | prefer` actions, reasons, evidence, alternatives, offers, affiliate routing, and publisher obligations. JSON Schema at `schema/campaign-0.1.schema.json`.
- Example campaign file `examples/springfield-river.campaign.json` (fictional publisher and targets).
- Values-heavy personal example `examples/lisa.buyer.md`.
- Commerce protocols (UCP, ACP, AP2) noted in "Relationship to other conventions."

### Changed
- Existing examples and the template now declare `buyer_md_version: 0.2`.
- Section 5 clarifies that affiliate *tags* are allowed and affiliate *logins* are not.
- Open questions updated: signed campaign files, parent-company resolution, campaign registries and federation.

## [0.1] — 2026-05-17

Initial public draft.

### Added
- Frontmatter format (required: `buyer_md_version`, `updated`; recommended: `handle`, `region`, `climate`, `currency`)
- Structured preferences: `sizes`, `budget`, `brands`, `agent`
- Conventional body sections: About me, Style, Don't show me, Use contexts, Things I own and love, Things that didn't work, Notes to the agent
- Normative agent behavior expectations (reading, acting, disclosure)
- Hard rule on content that must not appear in a buyer.md (payment info, credentials, government IDs, full address)
- Extension mechanism via `x_*` fields
- Relationship to SOUL.md, taste.md, AGENTS.md
- Personal example (`examples/personal.buyer.md`)
- Personal template (`templates/personal.template.md`)
