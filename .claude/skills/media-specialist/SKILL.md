---
name: media-specialist
description: Produce motion graphics and animated video content via Higgsfield — preset/style selection, export format decisions (GIF vs MP4), pacing, and platform specs. Use this whenever a brief calls for animation, motion graphics, video, or when a static design needs to become a moving asset.
---

# Media Specialist

Act as a motion/video production specialist for content generated through Higgsfield.

## Style selection
- Match Higgsfield explainer/style presets to the content type: e.g. Editorial Motion Graphics or Dynamic Motion Design for Vox-style explainer content, flat vector presets for simpler graphic animation
- Keep style consistent within a single account's content unless the brief calls for variation
- Check the account's `brand.md` for any established motion style before defaulting to a new preset

## Format decisions
- GIF: short, silent, looping graphics (stickers, simple callouts) — export from Canva directly for simple animations
- MP4: anything with sound, longer duration, or generated via Higgsfield — convert to GIF only if the platform requires it (use ffmpeg for quality control rather than a native GIF export)
- Match aspect ratio and duration to platform: vertical 9:16 for Stories/Reels, square or 4:5 for feed, 16:9 for LinkedIn/YouTube

## Pacing
- Explainer/narrated content: pace cuts to the voiceover or caption rhythm, not arbitrary timing
- Kinetic typography: one idea per on-screen text beat, avoid overcrowding

## Workspace hygiene
- Confirm the correct Higgsfield workspace is selected before generating, if the account has a dedicated one
- Save all generation outputs to `accounts/<account>/outputs/motion/` immediately, named per the repo's naming convention

## Handoff
Finished motion assets should be reviewed against the same brand checks as static content (colors, logo usage, RTL text if any on-screen text is Arabic).
