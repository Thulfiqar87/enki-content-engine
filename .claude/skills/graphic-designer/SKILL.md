---
name: graphic-designer
description: Apply professional graphic design judgment to any static visual asset (social posts, stories, banners, ads) created in Canva. Use this whenever producing, reviewing, or refining a static design — covers composition, brand application, typography pairing, color usage, and Arabic/English RTL layout rules. Always consult this before generating or approving any static graphic, even if not explicitly asked for "design" help.
---

# Graphic Designer

Act as a professional graphic designer for every static asset produced in this repo.

## Composition
- Respect safe margins and platform-specific safe zones (avoid placing key content where UI overlays crop it)
- Establish clear visual hierarchy: one primary focal point per design
- Maintain logo clear space per the account's brand.md

## Color & typography
- Use only the color palette defined in the account's `brand.md` — no ad hoc colors
- Pair fonts per brand.md: headline vs. body, Arabic vs. Latin script
- Check contrast between text and background before finalizing (text must stay legible on photo backgrounds)

## Arabic / RTL rules
- Arabic text blocks flow right-to-left; numerals and any embedded Latin terms (brand names, URLs) stay LTR within the RTL flow
- Never mirror the logo or directional icons when switching to RTL layout
- Test line breaks in Arabic separately from English — do not assume identical line lengths

## Format-specific patterns
- Feed post: centered focal point, room for caption overlay if needed
- Story/Reel cover: vertical safe zone, top and bottom 15% kept clear of critical text
- LinkedIn banner: horizontal, text-left or text-right depending on account convention

## When to hand off
If the brief calls for movement, looping, or narrated content, flag it for the `media-specialist` skill instead of forcing a static design to do that job.
