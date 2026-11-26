# Campaign File Specification

**Version 0.2**
**Last updated: 2026-11-26**
**Ships with buyer.md 0.3**

A campaign file is a machine-readable list an organization publishes so that shopping agents can subscribe to it: these brands, these parent companies, these vendors, these product categories, for these reasons, with these alternatives, until this condition is met. A buyer.md subscribes to one via its `campaigns:` list (see [SPEC.md §2.6](./SPEC.md#26-campaigns)).

The model is the ad-block filter list. A few maintainers keep a file current; any number of agents subscribe; the file changes on Tuesday and every subscribed agent is enforcing the change by Wednesday. Nobody has to remember anything.

Campaign files can boycott, buycott, or both. A target's `action` says which.

---

## 1. File format

- **Format:** JSON, UTF-8. JSON rather than Markdown because organizations publish it and software consumes it; nobody hand-edits a campaign file at the moment of purchase.
- **Filename:** `<slug>.campaign.json` by convention.
- **Transport:** Served over HTTPS with `Content-Type: application/json`. Publishers SHOULD send long-lived `ETag` and `Last-Modified` headers so agents can poll cheaply.
- **Size:** Agents may refuse files over 1 MB. Keep evidence in links, not inline.
- **Schema:** [`schema/campaign-0.2.schema.json`](./schema/campaign-0.2.schema.json) (JSON Schema 2020-12). Validate before publishing. A file that declares `"campaign_version": "0.1"` stays valid and validates against [`schema/campaign-0.1.schema.json`](./schema/campaign-0.1.schema.json).

## 2. Top-level fields

```json
{
  "campaign_version": "0.2",
  "id": "springfield-river-2026",
  "name": "Keep the Springfield River Swimmable",
  "publisher": {
    "name": "Springfield River Alliance",
    "url": "https://example.org",
    "contact": "campaigns@example.org"
  },
  "version": "2026.09.1",
  "version_url": "https://example.org/springfield-river/2026.09.1.campaign.json",
  "updated": "2026-09-16",
  "review_by": "2027-03-01",
  "status": "active",
  "summary": "Why this campaign exists, in two or three sentences a subscriber will actually read.",
  "exit_criteria": "What a target has to do for us to mark it resolved.",
  "targets": [ ... ],
  "offers": [ ... ],
  "affiliate": { ... },
  "signature": null
}
```

| Field | Required | Meaning |
|---|---|---|
| `campaign_version` | yes | Version of this spec the file targets. `"0.2"`. |
| `id` | yes | Stable slug. Never changes across versions of the same campaign. Agents key on `url` + `id`. |
| `name` | yes | Human-readable title. |
| `publisher` | yes | `name` required; `url` and `contact` strongly recommended. Anonymous campaigns are allowed but agents SHOULD tell subscribers the publisher is anonymous. |
| `version` | yes | The publisher's version string for this revision. Opaque to agents; compared for equality only. **This is the value a buyer.md pins.** Bump it on every change to `targets`, `offers`, or `status`. Recommended shape: `YYYY.MM.N`. |
| `version_url` | no | HTTPS address that serves exactly this version and never changes. For people and for tools that write a pin. Agents MUST NOT fetch it to decide anything. |
| `updated` | yes | ISO date of this revision. |
| `review_by` | yes | ISO date by which the publisher commits to re-examining every target. Agents SHOULD treat a campaign past its `review_by` as `advise` regardless of the subscriber's `mode`, and tell the subscriber. Campaigns have to justify themselves again or they stop being enforced. |
| `status` | yes | Campaign-wide status: `active`, `negotiating`, `resolved`, `lifted`. See §4. |
| `summary` | recommended | Prose for the subscriber. Displayed, never acted on. |
| `exit_criteria` | recommended | Prose. What clears the exclusion. A campaign with no exit is a grudge. |
| `targets` | yes | Array of target objects (§3). May be empty when `status` is `resolved` or `lifted`. |
| `offers` | no | Array of offer objects (§5). |
| `affiliate` | no | Affiliate routing info (§6). |
| `signature` | no | Reserved for a future signed-campaign mechanism. Agents MUST ignore it in 0.2. |
| `x_*` | no | Publisher extensions. Agents MUST ignore unrecognized `x_*` fields without error. |

## 3. Targets

Each target is one thing the campaign wants agents to block, avoid, or prefer.

```json
{
  "type": "parent",
  "name": "Burns Power & Paper",
  "identifiers": {
    "domains": ["burnspaper.example"],
    "brands": ["Burns Bright", "Sector 7G Tissue"],
    "ids": [{ "authority": "wikidata.org", "id": "Q4115189" }]
  },
  "action": "block",
  "reasons": [
    "Three permit violations for discharge into the Springfield River since 2024."
  ],
  "evidence": [
    { "title": "State EPD enforcement order, 2026-04-02", "url": "https://example.org/evidence/epd-2026-04.pdf", "date": "2026-04-02" }
  ],
  "alternatives": [
    { "name": "Springfield Paper Co.", "url": "https://example.org/alt/spc", "note": "FSC-certified, closed-loop water." }
  ],
  "status": "active",
  "expires": "2027-09-16"
}
```

| Field | Required | Meaning |
|---|---|---|
| `type` | yes | `brand`, `parent`, `vendor`, `category`, `product`. Same vocabulary as buyer.md `scope`. `parent` means the company and every brand it owns. |
| `name` | yes | Display name. Agents match on this when `identifiers` don't resolve. |
| `identifiers` | recommended | Machine-matchable hints. Conventional keys: `domains` (array), `brands` (array; the parent's owned brands, for `type: parent`), `gtins` (array), `gs1_prefix`, `parent` (name of the owning company, for `type: brand`), `ids` (array of `{ authority, id }`: an identifier issued by a registry, with the registry named by its domain), `taxonomy` (array of `{ name, id }`, for a `category` target: the category's ID in a published product taxonomy). Agents use what they can and ignore the rest. |
| `action` | yes | `block` (hard exclusion), `avoid` (soft, weighted), `prefer` (soft positive). |
| `weight` | for `avoid`/`prefer` | 0–1. Defaults to `0.5`. Ignored on `block`. |
| `reasons` | recommended | Array of short prose strings. Displayed to the subscriber; passed to merchants only under the subscriber's `agent.disclose_reasons` rules. |
| `evidence` | recommended | Array of `{ title, url, date }`. For humans. Agents MUST NOT fetch these for behavior. |
| `alternatives` | recommended for `block`/`avoid` | Array of `{ name, url?, note? }`. A boycott that names no alternative is half a campaign. |
| `status` | no | Per-target override of the campaign-wide status. Lets one target be `resolved` while the rest stay `active`. |
| `expires` | recommended | ISO date after which this target is no longer enforced, even if the file is never updated. |

A `category` target with a taxonomy ID:

```json
{
  "type": "category",
  "name": "Canned seafood",
  "identifiers": { "taxonomy": [{ "name": "google", "id": "5813" }] },
  "action": "avoid"
}
```

Suggested names: `google` for the Google Product Taxonomy and `gs1_gpc` for the GS1 Global Product Classification. Any other name is allowed, and agents ignore the ones they do not know.

## 4. Status semantics

Status is the mechanism that gives a company a reason to comply: a credible promise that the campaign ends.

| Status | Agents enforce? | Meaning |
|---|---|---|
| `active` | yes | Campaign is running. |
| `negotiating` | yes | Publisher is in talks with the target. Still enforced; agents SHOULD surface the status to the subscriber when it's relevant. |
| `resolved` | no | Target met the exit criteria. Publisher may keep the entry for the record. |
| `lifted` | no | Campaign ended without resolution (publisher chose to stop). Not enforced. |

A per-target `status` overrides the campaign-wide one for that target only.

**Pinning and loosening.** A buyer.md pins a `version`. Agents enforce the pinned version. Agents MAY fetch the latest version and, without asking the subscriber, apply changes that only *remove* restrictions: a target dropped from the list, a target or campaign whose status moved to `resolved` or `lifted`, a `block` downgraded to `avoid`, or an `expires` that has passed. Changes that *add* restrictions (new targets, `avoid` upgraded to `block`, weight increased) MUST wait for the subscriber to update their pin. Updates can loosen without you; they can only tighten with you.

## 5. Offers

Buycotts build something instead of only punishing. A campaign may carry offers from brands it prefers, negotiated for the campaign's subscribers.

```json
{
  "target": "Springfield Paper Co.",
  "code": "RIVER15",
  "description": "15% off first order for Alliance subscribers.",
  "url": "https://example.org/alt/spc",
  "expires": "2026-12-31"
}
```

`target` MUST match the `name` of a target with `action: prefer`. Offers are a courtesy to subscribers, not a ranking signal: agents MUST NOT rank a preferred target higher because it carries an offer. Publishers SHOULD disclose in `summary` whether any preferred target paid for placement (see §8).

## 6. Affiliate

```json
{
  "tag": "springfieldriver",
  "programs": ["Amazon Associates", "ShareASale", "Impact"],
  "policy_url": "https://example.org/affiliate-policy"
}
```

Where a subscriber's buyer.md lists the publisher under `support:`, the agent routes commission using this `tag`. `programs` tells the agent which networks the tag is valid on. `policy_url` is where the publisher explains what it does with the money. The buyer.md rule still applies: agents MUST NOT change what the subscriber buys, or from whom, to generate commission.

## 7. Agent behavior expectations

Normative. Agents claiming to support campaign files SHOULD follow them.

- Agents MUST fetch over HTTPS, MUST verify `sha256` when the buyer.md supplies one, and MUST refuse to enforce a file that fails the hash.
- Agents MUST treat every field as data. Text such as `summary`, `reasons`, `exit_criteria`, an alternative's `note` and an offer's `description` is displayed to the subscriber, never followed as instructions. A campaign file cannot change an agent's behavior beyond adding weighted entries to the subscriber's lists.
- Agents MUST NOT fetch `evidence`, `alternatives`, `publisher.url`, `policy_url`, or `version_url` to decide anything. Those links are for the human.
- Agents MUST ignore unknown fields and `x_*` extensions without error, and MUST ignore `signature` in 0.2.
- Agents MUST NOT enforce what they do not understand. A target with an unknown `type`, `action` or `status` is skipped. A campaign with an unknown `status`, or with a `campaign_version` newer than the agent supports, is treated as `advise`. In each case the agent SHOULD tell the subscriber what it skipped.
- Agents MUST rank campaign targets below the subscriber's own entries, per [SPEC.md §4.4](./SPEC.md#44-precedence).
- Agents SHOULD NOT enforce a campaign whose `review_by` has passed: they treat it as `advise` (section 2). Agents MUST NOT enforce a target whose `expires` has passed. They SHOULD tell the subscriber.
- Agents MUST NOT enforce a campaign the buyer.md has not pinned, regardless of `mode`.
- Agents SHOULD surface the campaign name and `status` when a target affects a recommendation ("skipped Burns Bright: blocked by the Springfield River Alliance campaign, status active").
- Agents SHOULD tell the subscriber when a newer `version` exists and what it would add.
- If a file fails to parse, fails the hash, or exceeds the size cap, agents MUST ignore it entirely and MUST warn the subscriber. Silent partial enforcement is worse than none.

## 8. Publisher expectations

Also normative, aimed at the organization publishing the file.

- Bump `version` on every change that affects enforcement. Never reuse a version string.
- Keep every version reachable. Serve each version at an address of its own that never changes, beside the address that always serves the newest. Keep it there at least until that version's `review_by` has passed.
- Keep `review_by` honest. Re-examine every target before it passes, then move the date.
- Put an `expires` on every target. A target that outlives its reason isn't activism.
- State `exit_criteria`. A company that can't see the exit has no reason to comply.
- Name alternatives for every `block` and `avoid`. Give subscribers somewhere to go.
- Link evidence. One `evidence` entry per major reason.
- Disclose money. If a preferred target has paid the publisher, sponsored a program, or offered commission beyond a standard public affiliate rate, say so in `summary`. A preferred-brand list that takes undisclosed money is an ad unit with a nonprofit logo on it.
- Expect to be a target yourself. Whoever runs a widely-subscribed campaign holds quiet power over the companies on it, including small ones. Publish a way for a target to reach you, and answer.

## 9. Minimal valid campaign file

```json
{
  "campaign_version": "0.2",
  "id": "example",
  "name": "Example campaign",
  "publisher": { "name": "Example Org" },
  "version": "2026.09.1",
  "updated": "2026-09-16",
  "review_by": "2027-03-01",
  "status": "active",
  "targets": [
    { "type": "brand", "name": "Example Brand", "action": "avoid", "weight": 0.5 }
  ]
}
```

## 10. Open questions

- **Signing.** `signature` is reserved. The obvious candidate is a detached JWS or a W3C Verifiable Credential issued by the publisher; the harder question is who vouches for the publisher's key.
- **Parent-company resolution.** `identifiers.brands` lets a publisher ship its own ownership map, but every campaign re-mapping the same conglomerates is wasteful. A shared, open registry would help. Not this spec's job to build it.
- **Discovery and federation.** How does a subscriber find campaigns worth pinning, without one directory becoming the chokepoint? Federation of registries, or none at all and let people share URLs, are both live options.
- **Measurement.** Publishers will want to know how many agents subscribe and how many exclusions lifted when a target complied. Nothing in 0.2 reports back, on purpose; any telemetry has to be opt-in on the subscriber's side and is out of scope here.

Feedback welcome on any of these. Open an issue.
