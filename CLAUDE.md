# Enki Content Engine — Orchestration Rules

This repo produces social media content (static graphics, motion graphics, animated video) for multiple accounts using Canva and Higgsfield.

## Accounts
- `accounts/enki-tech/` — Enki Tech LLC (contech, Arabic/English)
- `accounts/nepi/` — NEPI

Each account is fully isolated: separate brand identity, separate Canva Brand Kit, separate Higgsfield workspace/media library if applicable, separate output folders. Never mix assets or brand elements across accounts in a single task.

## Pipeline per content piece
1. Read the brief from `accounts/<account>/briefs/`
2. Consult the `graphic-designer` and `content-creator` skills for static pieces; add `media-specialist` if motion/video is needed
3. Generate the static design in Canva using that account's Brand Kit
4. If motion is required, animate via Higgsfield
5. Run the `brand-qa` skill against the account's `brand.md` before exporting — this is a mandatory last step, not optional
6. Export to `accounts/<account>/outputs/static/` or `/motion/`
7. Commit with message: `<account>: <short description> (<date>)`

## Naming convention
`outputs/<static|motion>/<account>/<YYYY-MM-DD>-<platform>-<slug>.<ext>`

## Standing rule
Never publish or export final content without the account's `brand.md` being checked first — brand colors, fonts, and RTL rules are non-negotiable and must be applied exactly as documented.
