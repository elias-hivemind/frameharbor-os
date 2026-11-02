# FrameHarbor OS — Reliability ledger & the 99% question

Research date: 2026-11-02. Full sources in the research report; key claims summarised here.

## Proven (rely on these)

- Inspect-before-upload (ExifTool/ffprobe, Content Credentials Verify).
- Clean re-export of real footage to replace stray/incorrect provenance.
- Privacy stripping of GPS/device data from your own files, with re-inspection.
- FFmpeg two-pass loudnorm to -14 LUFS / -1 dBTP within ~±0.5 LU (measured example: -14.0 target → -13.9 LUFS verified).
- Light speech denoising for steady noise (RNNoise / DeepFilterNet / Audacity / Adobe Podcast free tier).
- Correct self-disclosure with each platform's toggle.
- YouTube Studio Attributes → No correction for internal-detection errors (except C2PA / YouTube-tools / manual-review labels).

## Partial (helps, no guarantee)

- AI denoising on hard recordings (reverb, clipping, overlapping speech, music beds). Benchmarks: noisy PESQ ~1.97 → RNNoise ~2.29 → DeepFilterNet ~2.81 (max 4.5); SOTA DNSMOS overall ~3.2/5.
- Meta/TikTok support contact for a mislabel — no documented success route.
- VN / YouCut free tiers — terms UNVERIFIED against official pages; test-export first.
- Self-checks as early warnings only.

## Impossible (do not promise, do not buy)

- Guaranteed non-detection / guaranteed no AI label.
- Removing a TikTok auto-label after posting; adjusting a YouTube C2PA label.
- Proving content is "not AI" from a negative C2PA/SynthID/detector result.
- Removing an in-waveform/in-pixel watermark by re-encoding, EQ, loudness, or small pitch/speed changes.
- 99% detector accuracy, 99% denoise restoration, or provably complete metadata removal.

## The 99% target, honestly

99% is an **aspirational benchmark, not a reachable spec**, except where the task is measurement rather than judgement:

| Task | Realistic today |
|---|---|
| Loudness | Near-deterministic: ±0.5 LU routinely. "99%" is a category error — LUFS is a defined measurement. |
| Metadata stripping verification | Best tools disclaim completeness (ExifTool: "not guaranteed"; MAT2: "no reliable way to detect every metadata"). Report "none found by X and Y", never "zero". |
| Speech denoising | Perceptual scales, not %: clearly better, audibly imperfect; studio quality from a bad phone recording is not achievable free. |
| AI-media classification | Lab AUC ≈ 0.997 collapses to 0.938 under platform transforms (fake→real errors 1% → 35.6%); in-the-wild best accuracy ~0.80, missing ~1 in 3 synthetic images; voice anti-spoof EER 0.5–0.8% in-domain → 25–40% cross-dataset, 38–50% with music/noise. |

Anyone selling a guarantee past this ledger is selling evasion, and evasion of mandatory disclosure risks removal and account penalties on every platform covered here.
