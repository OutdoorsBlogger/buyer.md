---
buyer_md_version: 0.3
updated: 2026-09-16
review_by: 2027-03-01
handle: Lisa
region: Springfield, IL
climate: humid continental
currency: USD

sizes:
  tops: { us: XS, eu: 34 }
  bottoms: { us: 2, waist: 26, inseam: 30 }
  shoes: { us: 7 }
  brand_overrides:
    everlane: XXS
    patagonia_tops: S

budget:
  default: { low: 25, high: 120 }
  outerwear: { low: 100, high: 350 }
  footwear: { low: 60, high: 180 }
  instruments_and_gear: { low: 50, high: 800 }
  books: { low: 0, high: 40 }

brands:
  love: [Patagonia, Everlane, Veja, Allbirds, Vans]
  avoid:
    - { name: Amazon Basics, weight: 0.6, reason: "prefer independents when the price gap is under 20%" }
    - { name: fast-fashion labels, scope: category, weight: 0.9, reason: "turnover and labor practices", expires: 2027-09-01 }
  block:
    - { name: Burns Power & Paper, scope: parent, reason: "river discharge violations; see the Alliance campaign", expires: 2027-09-16 }
    - { name: SHEIN, reason: "labor practices" }

vendors:
  prefer: [local bookstores, Bookshop.org, Reverb, direct from brand]
  avoid:
    - { name: Amazon, weight: 0.5, reason: "prefer buying direct or from independents; fine for hard-to-find items" }
  block: []

delivery:
  speed: cheapest
  max_days: 10
  consolidate: true
  pickup_ok: true
  packaging: plastic_free

campaigns:
  - url: https://raw.githubusercontent.com/OutdoorsBlogger/buyer.md/main/examples/springfield-river.campaign.json
    pin: "2026.09.1"
    pin_url: https://raw.githubusercontent.com/OutdoorsBlogger/buyer.md/main/examples/springfield-river/2026.09.1.campaign.json
    sha256: "ebe412784e9b3e7b8e97cd49b4ecf71bd319020a6fda438cf024f32fdd4c6990"
    mode: enforce
    expires: 2027-03-01

support:
  - org: Springfield River Alliance
    url: https://springfieldriver.example.org
    affiliate: springfieldriver
  - org: Open Food Facts
    url: https://world.openfoodfacts.org

agent:
  autonomy: cart
  confirm_above: 100
  ask_before_sharing: [real_name, full_address, phone, email, payment]
  disclose_reasons: on_purchase
  verify_claims: registry
---

# About me

Student, saxophone player, vegetarian, reader. I buy fewer things than most people my age and I want each one to last. Most of my money goes to books, reeds, and the occasional piece of outdoor clothing that has to survive a Midwestern winter and a summer of protests.

# Style

Plain. Solid colors, mostly navy, forest green, and rust. No graphic tees unless I made them. Natural fibers where possible; I run cold so I'd rather layer wool than buy one puffy thing.

# Don't show me

- Anything with a slogan on it
- "Vegan leather" that's just PVC
- Products where the sustainability page is longer than the materials list

# Values

This is the part I actually care about, so here's how hard I care.

I will pay about 15 to 20 percent more to avoid a marketplace or a brand on my avoid list. Past that, tell me the cheaper option exists and let me decide. Anything on my block list is off the table at any price, and the Springfield River campaign's block list counts the same as mine.

For the "prefer" side: a brand's own sustainability claims don't move me. If a certification can't be checked against the certifier's directory, treat it as decoration. That's what `verify_claims: registry` means.

When you buy something because of a values reason, it's fine to tell the merchant why in the order note. I want them to know that's why they got the sale. Don't volunteer my campaign subscriptions to anyone otherwise.

Every values entry in this file has an expiration date on purpose. When one expires, ask me whether I still mean it. Don't renew it for me and don't delete it.

# Use contexts

School: warm, washable, nothing I'd be sad to spill coffee on. Band: black or navy, no logos, breathable. Outdoors: a real winter layer, a real rain layer, everything else is optional. Home: books, sheet music, reeds, tea.

# Things I own and love

- Patagonia Nano Puff, secondhand, four winters and counting
- Veja Campos, comfortable enough to march in
- A Selmer mouthpiece I saved for a year to buy

# Things that didn't work

- A pair of "eco" sneakers that fell apart in a semester
- Any hoodie thick enough to be warm and thin enough to fit under a coat, still looking

# Notes to the agent

Three options, not ten. Lead with the one that best fits my values and say plainly if it costs more. If the only option that fits budget is on an avoid list, say that too and let me choose. Never round a block into an avoid to make a recommendation work.
