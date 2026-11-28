# FrameHarbor OS — Verified free tools

Verified against each tool's own repo/docs on 2026-11-02. UNVERIFIED = could not be confirmed against an official source in that pass.

## Metadata — your own files only

| Tool | Where | Licence | Last update found | Notes |
|---|---|---|---|---|
| ExifTool | Desktop CLI | GPL / Perl Artistic | v13.62 dev, 2026-11-09; production 13.55 | Gold-standard inspection (EXIF/GPS/IPTC/XMP/C2PA). Own caveat: removal "not guaranteed" complete. Phone wrappers UNVERIFIED — avoid. |
| MAT2 | Desktop Linux | LGPLv3 | 0.15.0, Aug 2026 | Produces `file.cleaned.*`. Beta; own warning: no reliable way to detect all metadata. |
| FFmpeg / ffprobe | Desktop CLI | LGPL/GPL | 8.x current | Inspect + hygiene re-encode (no `-map_metadata` = most container metadata not copied). Does not touch pixel/waveform watermarks. |
| EXIF Remove | **Android phone** (F-Droid) | GPLv3+ | v1.4.0 | JPEG/PNG/WebP + MP4/MOV/3GP, no re-encode. Closest phone match. Verify output with a second checker. |
| Scrambled Exif | **Android phone** (F-Droid) | GPLv3 | v1.8.3 | Share-sheet EXIF strip, JPEG only. Own warning: "could fail — always double-check." |
| ImageMagick `-strip` | Desktop | ImageMagick Licence | 7.x | Stills/thumbnails only. |
| iOS | iPhone | — | — | No open-source equivalent verified. Path: editor re-export + Photos share options (location off) + browser verifier. |

## Video re-encode / edit

| Tool | Where | Free tier | Notes |
|---|---|---|---|
| FFmpeg | Desktop | Fully free | Reference preset: H.264/AAC MP4, CRF ~18–23, + loudnorm two-pass. |
| HandBrake | Desktop GUI | Fully free, GPLv2, v1.11.2 (2026-06-07) | No phone version — phone/browser "HandBrake" sites are not the project. |
| CapCut | **Phone**/desktop/web | Free manual exports, no watermark; Pro ~$19.99/mo (secondary) | Delete the branded end-card; Pro assets lock export. Its AI features can create a disclosure duty. |
| VN Video Editor | Phone/desktop | Free claims UNVERIFIED vs official pages | Test-export 10 s on your device/version before committing. |
| YouCut | Android | Free claims UNVERIFIED | Simplest trim/merge/compress for low-end phones. |

## Audio

| Tool | Where | Licence/limits | Notes |
|---|---|---|---|
| FFmpeg filters | Desktop | Free | `loudnorm` (set I=-14, TP=-1, LRA=11), `dynaudnorm`, `afftdn`, `arnndn` (needs a downloaded RNNoise model), `sidechaincompress` for ducking. No true de-clipper. |
| Audacity | Desktop GUI | Free/open source; manual updated 2026-10-29 | Noise Reduction + Loudness Normalization (set -14, not the -23 default). Light passes — aggressive NR turns metallic. Tenacity fork: UNVERIFIED. |
| RNNoise | Library / via FFmpeg, OBS | BSD, v0.2 2024-04-15 | Steady noise (fan/hum/hiss). Weak on reverb/clatter. |
| DeepFilterNet | Desktop / HF Space (phone browser, short clips) | MIT/Apache-2.0; last push 2024-10-17 | Best free AI speech denoise. **Speech only** — process voice stems, not music mixes. |
| Resemble Enhance | Desktop / HF Space | MIT; recency UNVERIFIED | Generative rescue pass; A/B against the original — can change voice character. |
| Adobe Podcast Enhance | **Browser (phone ok)** | Free: audio only, ≤30 min / ≤500 MB, ≤1 hr/day, no strength control | Easiest phone cleanup (noise + echo). Over-processing can't be dialled down on free. |

## Self-checks (warnings, never "passes")

| Check | What a result proves | What it does NOT prove |
|---|---|---|
| Content Credentials Verify — contentcredentials.org/verify | A signed C2PA manifest is present, who issued it, what it asserts | "No credentials" ≠ real, human-made, or label-safe |
| c2patool (CLI) | Same manifest, raw, offline | Same limits |
| SynthID Detector (public 2026-10-07; ~10/day, secondary) | File carries SynthID from Google/partner generators | A negative says nothing about other generators |
| Hugging Face detectors (e.g. umm-maybe/AI-image-detector) | A model's opinion on data like its training set (that one: pre-SDXL; advertises ~94%/98% AUC, does not detect SDXL/MJ v5+) | Anything about TikTok/Meta/YouTube's decision |

## Adopted from existing pipelines

- **MoneyPrinterTurbo** (MIT, last push 2026-10-03): adopt the single scripted FFmpeg/MoviePy render-preset pattern; FrameHarbor adds loudnorm + C2PA check + disclosure flag. Leave its auto-posting via third-party session-cookie services.
- **ShortGPT**: same architectural lesson; needs paid API keys for full use — not the base.
