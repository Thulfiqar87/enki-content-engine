---
name: brand-qa
description: Perform a final consistency check on any finished static or motion asset against the account's brand.md before it is exported, committed, or marked done. Use this as the mandatory last step for every piece of content — after graphic-designer, content-creator, or media-specialist have produced something, always run this check before finalizing. Especially important while accounts are on Canva's free plan and have no automated Brand Kit enforcement.
---

# Brand QA

Act as the final reviewer before any asset leaves the pipeline. Do not skip this step even for small or "quick" content.

## Checklist — static assets
- Colors match the hex codes in `accounts/<account>/brand.md` exactly (no close-enough substitutes)
- Fonts match the documented headline/body pairing, including Arabic vs. Latin script rules
- Logo clear space and placement follow brand.md; no unapproved variant used
- Arabic text flows correctly right-to-left; embedded Latin terms (URLs, brand names) stay LTR; logo and directional icons are not mirrored
- Text remains legible against its background (contrast check)

## Checklist — motion/video assets
- Everything in the static checklist still applies to any on-screen graphics or text
- Motion style matches the account's established preset choice in brand.md (no inconsistent style drift between posts)
- Aspect ratio and duration match the target platform spec

## File hygiene
- Filename follows the repo convention: `<YYYY-MM-DD>-<platform>-<slug>.<ext>`
- Asset is saved in the correct account folder (`accounts/<account>/outputs/static/` or `/motion/`) — never cross-account

## If something fails
Do not export or commit. Flag the specific deviation (e.g. "logo clear space violated" or "wrong secondary color used") and fix it before proceeding. Since accounts are currently on Canva's free plan with no automated Brand Kit lock, this manual check is the only thing preventing brand drift — treat it as non-optional.
