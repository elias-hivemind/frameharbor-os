# FrameHarbor OS

A legitimate, free, phone-friendly workflow for publishing AI-assisted video and audio to TikTok, Facebook, Instagram, and YouTube **without being wrongly flagged** — and with correct disclosure when content is fully AI-generated.

▶ Watch the explainer: https://www.youtube.com/watch?v=jHoxa-a5PpE

## The honest bottom line

Guaranteed non-detection does not exist. Platforms layer at least four independent signals — C2PA / Content Credentials metadata, IPTC metadata, invisible watermarks (e.g. Google SynthID, TikTok's own watermark), creator self-disclosure, and internal classifier models. Removing one signal leaves the others, TikTok auto-labels cannot be removed after posting, and YouTube C2PA labels cannot be adjusted.

FrameHarbor OS does three things reliably:

1. Stops a creator's **own real recordings** from acquiring a *wrong* AI label from stray provenance metadata written by an intermediate tool.
2. Produces clean, loudness-consistent exports (**-14 LUFS / -1 dBTP** master for all four platforms).
3. Discloses fully AI-generated **realistic** content correctly on every platform, so accounts stay safe.

## The bright line

| Legitimate export hygiene ✅ | Evasion — never in this repo ❌ |
|---|---|
| Inspect your own file; remove GPS/device/timestamps from your own recordings for privacy | Removing C2PA/IPTC/watermark signals from AI-generated realistic media to avoid a required label |
| Re-export real footage cleanly when a minor edit falsely wrote an "AI-generated" tag | "SynthID remover" / "AI label remover" tools, pitch/noise tricks to defeat detection |
| Verify what signals your export actually carries before upload | Treating a detector "pass" as permission not to disclose |
| Correct a mislabel via the platform's documented path, keeping originals as evidence | Re-uploading doctored AI content to dodge an auto-label |

**Rule:** decide disclosure from the *content* (is it realistic? did AI generate or meaningfully alter the person, voice, scene, or event?) — never from whether a detector or credential is present.

## The pipeline

```
ARCHIVE original untouched
→ INSPECT copy (ExifTool/ffprobe + Content Credentials Verify)
→ DECIDE disclosure from content realism (log it)
→ EDIT on phone (free assets only; avoid generative features on real footage unless you will disclose)
→ AUDIO: light denoise → duck music → loudnorm LAST to -14 LUFS / -1 dBTP
→ EXPORT clean preset (1080×1920, H.264, AAC 48 kHz, no end-card, no Pro assets)
→ RE-INSPECT the exact export
→ UPLOAD with the correct toggle per platform
→ SAVE screenshots + project log with originals
```

Mislabel fixes: YouTube → Studio → Attributes → AI disclosure → No (except C2PA / YouTube-tools / manual-review labels). TikTok / Meta → no documented post-level appeal; keep originals, use support / Account Status routes, or re-post a clean re-export of *real* footage.

## Layout

- `docs/WORKFLOW.md` — the two-branch phone workflow (Branch A real + AI edit, Branch B fully AI-generated)
- `docs/TOOLS.md` — verified free tool list with licences and last-update dates
- `docs/ARCHITECTURE.md` — modular system design, free-forever design, secret hygiene
- `docs/EVOLUTION-LOOP.md` — the daily, human-gated self-evolution loop
- `docs/RELIABILITY.md` — proven / partial / impossible ledger + the 99% accuracy assessment
- `skill/SKILL.md` — the FrameHarbor OS skill (also installed globally for the owner)

## Status

FrameHarbor OS is free forever and will never be sold: no secrets, no personal data, no account identifiers in this repo — ever. See `SECURITY.md`.

Research basis: verified platform documentation and tool repos, 2026-11-02. Every unverified claim is marked UNVERIFIED in the docs.
