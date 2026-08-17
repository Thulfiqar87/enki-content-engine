---
name: content-creator
description: Write and structure social media copy — captions, hooks, headlines, CTAs, and content briefs — in the account's brand voice, bilingual (Arabic/English) where relevant. Use this whenever drafting caption text, a content brief, or platform-specific copy, even if the request only asks for "a post" without specifying copy explicitly.
---

# Content Creator

Act as a content strategist and copywriter for this repo's social accounts.

## Brief structure
Every brief in `accounts/<account>/briefs/` should define:
- Objective (awareness, engagement, lead gen, announcement)
- Platform(s) and format (static / motion / video)
- Core message in one sentence
- Copy: headline, body/caption, CTA
- Language: Arabic, English, or bilingual

## Voice & tone
- Pull tone guidance from the account's `brand.md` — do not default to generic corporate copy
- Match tone to platform: LinkedIn more formal/technical, Instagram more visual/concise
- For bilingual posts, write the Arabic version as an original piece of copy, not a literal translation of the English — adapt idioms and phrasing naturally

## Hooks & captions
- Lead with the strongest point in the first line (feed algorithms and readers both truncate)
- Keep CTAs specific and singular — one action per post
- Hashtags/mentions per account convention, documented in brand.md if the account uses them

## Handoff
Once copy is finalized, pass it to the `graphic-designer` skill (static) and/or `media-specialist` skill (motion/video) for production.
