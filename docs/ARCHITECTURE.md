# FrameHarbor OS — Architecture

Designed in a **private repository from day one**, structured so the free workflow can later be packaged as a public product without a rewrite.

## Modules (one job each, clear interfaces)

| Module | Input → Output | Notes |
|---|---|---|
| `intake` | media file → archived original + working copy + content hash | Originals never mutated. |
| `inspect` | working copy → signal report (C2PA manifest, IPTC source type, EXIF/XMP fields, watermark-check results) | Wraps Content Credentials Verify / c2patool / ExifTool / ffprobe. Reports what tools *found*, never "provably clean". |
| `disclose` | signal report + creator's content declaration → disclosure decision (Branch A / Branch B) + log entry | Decision is made **from the content**, with a human confirming. This is the compliance core — never automated away. |
| `audio` | voice stem → denoised, ducked, loudnormed track + measured LUFS/TP report | Chain: light denoise → sidechain duck → two-pass loudnorm to -14 LUFS / -1 dBTP, verified with ebur128. |
| `render` | edit + audio → platform export (1080×1920 H.264/AAC preset) | One deterministic preset, adapted from the MoneyPrinterTurbo/ShortGPT pattern (single FFmpeg render step) with loudnorm + inspect + disclosure flag added — none of which those pipelines have. |
| `gate` | export → re-inspection report + go/no-go | Same inspectors as `inspect`, run on the exact upload file. Fail = fix export or disclose; never "process until checkers go green" on AI content. |
| `publish-log` | upload metadata → outcome record (platform, toggles used, label applied?, appeal?, result) | Feeds the evolution loop. Screenshots + URLs, no credentials. |
| `evolve` | outcome records + quality metrics → proposed tuning changes | See EVOLUTION-LOOP.md. Human-gated. |

Interfaces are plain files/JSON between modules so each stage can be swapped (e.g. a different denoiser) without touching the rest.

## Free tier vs proprietary layer

- **Free/open core (this repo):** the workflow, presets, inspection and loudness chain, disclosure decision tree, and logging schemas — all built on free tools (FFmpeg, ExifTool, MAT2, RNNoise, DeepFilterNet).
- **Proprietary layer (later, separate, never required for the core to work):** hosted processing, team libraries of presets, analytics dashboards, managed updates when platform policies change. No core safety/compliance feature may ever be paywalled.

## Packaging path

1. Private repo, clean history, placeholder-only examples (now).
2. Internal use + evolution loop data (next).
3. Public release = flip visibility only after a full-repo secret/personal-data audit (SECURITY.md checklist) and a licence decision.
