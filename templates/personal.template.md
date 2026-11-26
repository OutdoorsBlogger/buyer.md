---
buyer_md_version: 0.3
updated: YYYY-MM-DD
# review_by: YYYY-MM-DD   # optional: when the agent should ask you to re-read this whole file
handle: # what should the agent call you?
region: # city, state, country — used for climate/availability
currency: USD

sizes:
  # add or remove categories as needed
  shirts: # S / M / L / XL etc., or measurements
  pants: { waist: , inseam: }
  shoes: { us: }
  measurements: { chest: , sleeve: }
  # brand_overrides:
  #   patagonia_tops: M  # uncomment and edit if specific brands need different sizes

budget:
  default: { low: , high: }
  # add category-specific bands as needed:
  # outerwear: { low: , high: }
  # footwear: { low: , high: }

brands:
  love: []   # brands you'd happily buy from
  avoid: []  # soft no. entries can be plain names or { name: , weight: 0-1, reason: , expires: YYYY-MM-DD }
  block: []  # hard no. entries can be plain names or { name: , scope: brand|parent|category, reason: , expires: }

# vendors:            # who you buy FROM, as opposed to WHAT you buy
#   prefer: []
#   avoid: []
#   block: []

# delivery:
#   speed: standard   # fastest | standard | cheapest | no_preference
#   max_days:         # hard ceiling
#   consolidate: true # fewer boxes over faster arrival
#   pickup_ok: true
#   packaging: minimal  # minimal | plastic_free | no_preference

# campaigns:          # published boycott/buycott lists your agent should follow. see CAMPAIGN.md
#   - url: https://example.org/something.campaign.json
#     pin: "2026.09.1"   # the campaign version you reviewed. no pin = advise only
#     mode: advise       # advise | enforce
#     expires: YYYY-MM-DD

# support:            # organizations to route affiliate commission to, in priority order
#   - org:
#     url:
#     affiliate:      # their public affiliate tag. never an account login

agent:
  autonomy: suggest  # suggest | cart | checkout
  confirm_above: 200  # always confirm before any action above this amount (in currency above)
  ask_before_sharing: [real_name, full_address, phone, payment]
  # disclose_reasons: never   # never | on_purchase | always — may the agent tell merchants why?
  # verify_claims: any        # any | registry | attested — proof needed before a merchant claim counts
---

<!-- Everything below is prose. Every section is optional. Write what you'd want a thoughtful personal shopper to know. -->

# About me

<!--
One or two paragraphs about who you are, where you live, how you live, and what you tend to buy.
The single most useful section. If you only write one, write this one.
-->

# Style

<!--
Palette, aesthetic, materials, fit, vibe.
What you're drawn to. What you'd describe yourself as wearing on a good day.
-->

# Don't show me

<!--
Anti-preferences. Brands, styles, materials, fits to avoid.
Often the highest-signal section.
-->

# Values

<!--
Optional. The why behind your avoid/block lists, campaigns, and supported orgs.
How much more you'll pay to honor them, and where you'd compromise.
"I'll pay 15% more to avoid a marketplace, but not 50%."
-->

# Use contexts

<!--
Short paragraphs for each context you shop in.
Examples: work, weekend, travel, gym, [your hobby], formal.
-->

# Things I own and love

<!--
A few items you'd buy again. Specific is better than general.
"Patagonia Baggies, the 5-inch ones, in black" beats "I like Patagonia shorts."
-->

# Things that didn't work

<!--
Items or categories you tried and rejected, and why.
Often more useful than what you like.
-->

# Notes to the agent

<!--
How you want to be talked to. What to never do.
Confirmation preferences that didn't fit in the frontmatter.
-->
