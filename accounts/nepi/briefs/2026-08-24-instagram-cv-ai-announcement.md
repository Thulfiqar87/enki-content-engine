# NEPI — Instagram announcement: free AI CV enhancement

- **Objective**: Announcement — engineers can now use AI to enhance their CV on NEPI, for free.
- **Platform / format**: Instagram Reels/Stories, motion (video), 9:16, 15s.
- **Core message**: NEPI now offers free AI-powered CV enhancement for registered engineers.
- **Language**: Arabic (primary, RTL) — brand's primary language per brand.md.

## Copy

**Voiceover (Arabic)**
1. (0–4s, silent — visual only)
2. "سيرتك الذاتية تستحق الأفضل" — Your CV deserves the best
3. "الآن، الذكاء الاصطناعي يُطوّرها لك — مجاناً" — Now, AI enhances it for you — free

**On-screen end card**
- NEPI seal (official master asset, not AI-generated)
- "في البوابة الوطنية للمهندسين" — On the National Engineers Portal
- CTA: "جرّب الآن" — Try now

## Creative concept — "من ورقة إلى فرصة" (From a page to an opportunity)
A plain CV treated with the precision of the seal's caliper/measuring motif: an azure scan-light sweeps and reorganizes it into a polished, structured layout, subtle green verified-style highlights appear. No actors, no hype, no baked-in text or logos in the AI-generated portion — captions and the seal are composited precisely in post per brand.md's rule against distorting/recoloring the seal.

## Production notes
- Visuals: Higgsfield Kling 3.0, 13s, 9:16, no on-screen text/logo in the generation itself.
- Voiceover: Higgsfield seed_audio (Arabic).
- Captions + end card: composited locally (ffmpeg + Noto Kufi Arabic as a Cairo-equivalent stand-in, since Cairo itself isn't installed locally) — reshaped/bidi-corrected before burning in, per brand.md RTL rules.
- brand-qa check required before export (see `.claude/skills/brand-qa/`).
