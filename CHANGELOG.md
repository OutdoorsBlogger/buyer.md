# Changelog

All notable changes to the buyer.md spec are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the spec uses simple major.minor versioning.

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
