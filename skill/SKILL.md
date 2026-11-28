# FrameHarbor OS — Skill

Legitimate, free, phone-friendly workflow for publishing AI-assisted video/audio to TikTok, Facebook, Instagram, and YouTube without being *wrongly* flagged — with correct disclosure for fully AI-generated realistic content.

Full system: `~/workspace/frameharbor-os/` (README + docs/WORKFLOW.md, TOOLS.md, ARCHITECTURE.md, EVOLUTION-LOOP.md, RELIABILITY.md). Research basis: verified platform docs + tool repos, 2026-11-02.

## Hard rules (never break)

1. **Guaranteed non-detection does not exist.** Never promise it, never buy it, never build toward it.
2. **Bright line:** export hygiene on the creator's OWN real recordings (inspect, strip privacy metadata, clean re-export, verify) is legitimate. Removing provenance/watermarks from AI-generated realistic media to avoid a required label is evasion — refuse that step, offer the compliant path.
3. **Disclosure is decided from the content** (realistic? did AI generate/meaningfully alter the person, voice, scene, or event?) — never from a detector/checker result. A checker "pass" proves nothing.
4. **No secrets or personal data** in the FrameHarbor repo, ever. Pre-push secret scan is mandatory (see repo SECURITY.md).

## The pipeline

ARCHIVE original untouched → INSPECT copy (Content Credentials Verify + ExifTool/ffprobe or Android EXIF Remove) → DECIDE disclosure (log it) → EDIT on phone (free assets only; no generative features on real footage unless disclosing) → AUDIO light denoise → duck music → loudnorm LAST to **-14 LUFS / -1 dBTP** → EXPORT 1080×1920 H.264/AAC, no end-card, no Pro assets → RE-INSPECT exact export → UPLOAD with correct toggle → SAVE screenshots + log with originals.

## Branch A — real footage, AI-assisted edit

- Avoid generative steps that make editors write false "AI generated" IPTC/C2PA tags; if one fired, bypass it or use the editor's no-Credentials export, re-export clean, log it.
- Toggles OFF/No.
- Mislabel fixes: YouTube Studio → Attributes → AI disclosure → No (except C2PA/YouTube-tools/manual-review labels — unadjustable). TikTok: no documented appeal, auto-label irremovable — keep post, Support with originals (success UNVERIFIED), or re-post clean re-export of the real footage. Meta: no official post-level appeal found; Account Status → Request a Review only for restrictions.

## Branch B — fully AI-generated realistic content

- Toggles ON/Yes everywhere: TikTok More options → AI-generated content; Meta Add AI label; YouTube Attributes → AI use → Yes (disclosure doesn't limit reach/monetisation per YouTube Help).
- Never process to chase a clean checker result. SynthID-class watermarks survive re-encode/EQ/loudness/pitch by design.
- Perform WITH the label: 3-second hook, native sound in-app, captions, series identity, first-comment question. Expect TikTok's own auto-label on top — normal, not a penalty.

## Audio truths

- Denoise: steady noise yes; un-clip no; full de-reverb no; music under voice — process voice stems only (DeepFilterNet/RNNoise treat music as noise).
- Free phone path: Adobe Podcast Enhance free tier (≤30 min/≤500 MB, ≤1 hr/day, no strength dial). Desktop: Audacity (set loudness to -14, not -23 default), FFmpeg loudnorm two-pass.
- One master: -14 LUFS / -1 dBTP for all four platforms. TikTok/Meta official LUFS targets: none published (UNVERIFIED).

## Accuracy honesty

- Loudness: ±0.5 LU routine — measurement, not classification.
- Metadata verification: best tools disclaim completeness; report "none found by X and Y", never "zero metadata".
- Detectors in the wild: lab AUC 0.997 → 0.938 under platform transforms; best in-wild accuracy ~0.80. 99% is aspirational only.

## Self-evolution

Daily loop (human-gated): collect label outcomes, appeal results, LUFS/TP metrics, checker snapshots, user issues, and dated platform-policy re-checks → propose tuning → promote only twice-proven fixes → golden-set regression check before any workflow change → never optimise toward avoiding required labels. Detail: repo docs/EVOLUTION-LOOP.md.

## One Drop (owner order 2026-11-02)

One owner upload → all platforms. Full spec: `docs/ONE-DROP.md` in the frameharbor-os package. Owner hands over one file and says "drop it": INSPECT → branch decision (content-based disclosure) → EXPORT master (-14 LUFS / -1 dBTP) → PACKAGE (one caption, per-platform variants, cover = frame from the video) → DISTRIBUTE natively in parallel with each platform's own AI-disclosure control set by hand → VERIFY on the public surface and report a compact scoreboard. Never substitute a crossposting app: they cannot set TikTok's AIGC toggle, YouTube's altered-content declaration, or Meta's AI label reliably, and they cost a subscription. Platform bans/notices stop that platform only and are reported in the platform's exact words.
