---
buyer_md_version: "0.3"
updated: 2026-09-16
handle: Lenny
organization: Mudminnow Clothing
role: Operations
region: Charleston, SC
currency: USD

budget:
  default: { low: 500, high: 10000 }
  fabric_per_yard: { low: 8, high: 35 }
  trim_and_hardware: { low: 0.50, high: 8 }
  packaging: { low: 0.25, high: 3 }
  software_per_seat_monthly: { low: 0, high: 75 }
  one_off_tooling: { low: 200, high: 3000 }

brands:
  love: [YKK, Coats & Clark, Bluesign-certified mills, Repreve, Tencel/Lenzing, US-based cut-and-sew shops]
  block: [unverified Alibaba sellers, any supplier without an MSDS for dyed goods, anything claiming "eco" without third-party certification]

agent:
  autonomy: suggest
  confirm_above: 1000
  ask_before_sharing: [legal_name, ein, full_address, banking_details, payment]

constraints:
  certifications_required: [bluesign, oeko-tex, gots]
  certifications_note: "any fabric in direct skin contact must have at least one"
  moq_review_threshold: 500
  lead_time_max_days: 90
  lead_time_exception_days: 120
  payment_terms_preferred: "Net 30 or better; Net 60 acceptable for established suppliers"
  origin_priority: [US, Vietnam, Portugal, Turkey]
  origin_avoid: [Bangladesh, Xinjiang-region cotton]
---

# About us

Mudminnow Clothing makes sustainable fishing apparel out of Charleston, SC. We're small — under ten people, single-digit-millions in revenue — and we sell direct-to-consumer through Shopify. Our customers are inshore anglers, lowcountry folks, and people who buy gear that lasts. Our brand voice is irreverent but credible; our products are not.

Most of what we buy falls into a few buckets: fabric and trims for production, packaging and fulfillment supplies, software for the business, and the occasional capital purchase (sample machines, photo equipment, trade show fixtures).

We move deliberately. We'd rather wait a quarter for the right supplier than rush into a relationship that compromises our sustainability story.

# What we look for

**Verified sustainability, not claims.** We don't accept "eco-friendly" or "natural" as a marketing line. We want Bluesign, OEKO-TEX, GOTS, or equivalent certification with documentation. We will pay a premium for verifiable supply chains.

**Suppliers who will grow with us.** We're small now but we're scaling. We'd rather build a long relationship with a mid-sized mill that can support us at 5x our current volume than chase the lowest price every season.

**Transparency over polish.** A small Portuguese mill with a clunky website and a real person on email beats a slick aggregator with no factory visibility. We want to know who made our stuff.

**Pacific Northwest, Vietnam, Portugal, Turkey first.** Then US for cut-and-sew. We avoid Bangladesh entirely and refuse Xinjiang-region cotton, full stop.

# Don't show us

- Alibaba listings without verifiable factory documentation
- "Bamboo" fabric that's actually rayon (we know the difference)
- Recycled-polyester pitches that don't disclose post-consumer percentage
- Any supplier that won't share a list of their other clients
- White-label dropshipping for branded merch
- "Sustainable" claims backed only by the seller's own marketing
- Software with no free tier or no clear monthly pricing
- Any vendor pushing annual contracts with no exit clause for a business our size

# Buying contexts

**Production fabric.** Our core SKUs use a specific recycled-nylon and organic-cotton blend. We're always sourcing alternatives in case our primary mill has capacity issues. Looking for: same hand-feel, same certs, comparable price per yard, MOQs we can hit.

**Trims and hardware.** YKK zippers and Coats & Clark thread are non-negotiable. For buttons, hangtags, and labels we're more flexible but want eco-friendly options (recycled paper, organic cotton labels, etc.).

**Packaging and fulfillment.** Polymailers are out — we use recycled paper mailers with no plastic. Always looking for better options on hangtags, tissue, and the dieline for our shipper boxes.

**Software.** We run on Shopify. We need apps and SaaS that integrate cleanly, charge per month not per year, and don't require enterprise sales calls for a 5-person team. Strong preference for tools made by small teams who answer their own email.

**Capital purchases.** Rare but real. A sample sewing machine, a steamer for product photography, trade show booth fixtures. We buy used when we can.

# Things we've bought and would buy again

- Our primary mill in Vietnam — Bluesign-certified, responsive, hits MOQs we can actually meet
- YKK Aquaguard zippers — worth the premium on outerwear, full stop
- noissue's compostable mailers — slightly more expensive than alternatives, materially on-brand
- Klaviyo (when we were smaller) — outgrew it but well-supported throughout
- Cotopaxi as a model for transparent supply chain reporting (aspirational)

# Things that didn't work

- A Pakistani fabric supplier we tried in 2024 — certifications didn't match samples on inspection. Cut ties.
- Two different "AI-powered design" SaaS tools — both required us to upload our entire product library to evaluate, both pivoted within a year
- A US-based cut-and-sew that ghosted us mid-production
- Any "sustainability consultant" who pitched us without first reading our existing supply chain page

# Notes to the agent

Be direct. We don't need three paragraphs framing each recommendation; we need the option, the price, the MOQ, the lead time, the certs, and one sentence on why it might fit.

Always surface MOQ and lead time on first mention. If a supplier won't disclose either before a sales call, mark them as low-priority.

If a supplier looks promising but is missing a cert we require, say so — don't filter them out silently. Sometimes a supplier is in the process of getting certified and that's worth knowing.

For software: if it requires "contact us for pricing," we're probably not the customer. Surface the SMB-priced alternative.

We are deliberate, not slow. We will move fast on a clearly-right supplier. We will not move at all on a wrong one.
