---
buyer_md_version: 0.1
updated: YYYY-MM-DD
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
  block: []  # brands to never suggest

agent:
  autonomy: suggest  # suggest | cart | checkout
  confirm_above: 200  # always confirm before any action above this amount (in currency above)
  ask_before_sharing: [real_name, full_address, phone, payment]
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
