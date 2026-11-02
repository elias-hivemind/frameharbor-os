# FrameHarbor OS — Phone workflow (two branches)

Research basis: platform documentation verified 2026-11-02. Items marked UNVERIFIED were not confirmed against official sources.

## Shared steps (both branches)

1. **Archive** the untouched original. Never clean the only copy — originals + edit history are your only evidence in any review.
2. **Inspect a copy** before editing decisions:
   - Content Credentials Verify (browser, works on phone): https://contentcredentials.org/verify — tells you if a signed C2PA manifest is present and what it asserts. "No credentials" does **not** prove content is real.
   - Android: EXIF Remove (F-Droid, GPLv3+) views/strips EXIF/XMP/IPTC on JPEG/PNG/WebP and MP4/MOV/3GP without re-encoding.
   - Desktop (optional, gold standard): ExifTool / ffprobe.
3. **Audio** (voice first, music ducked under it):
   - Light denoise only: Adobe Podcast Enhance free tier (browser; audio only, ≤30 min / ≤500 MB per file, ≤1 hr/day, no strength control) or DeepFilterNet (desktop/HF Space, speech only — never run it on a finished music mix).
   - Denoise cannot un-clip, fully de-reverb, or restore speech that was never captured.
   - **Loudnorm LAST:** one master at **-14 LUFS integrated / -1 dBTP** for TikTok, Facebook, Instagram, and YouTube. (YouTube ≈ -14 LUFS is reported playback normalisation, not a Help spec; TikTok/Meta targets UNVERIFIED. Broadcast -23 LUFS is wrong for social.)
4. **Export preset:** 1080×1920, H.264, AAC 48 kHz, ~10–16 Mbps, no editor end-card, no Pro/paywalled assets.
   - Phone editors: CapCut (free manual exports, no watermark; its AI features can create a real disclosure duty) or VN (free-tier terms UNVERIFIED — test-export 10 seconds first).
5. **Re-inspect the exact export file** (same checks as step 2). Then upload.

## Branch A — Real footage, edited with AI assistance

Goal: maximise the chance of **no wrong label**, legitimately.

- Avoid generative features (generative fill, AI background replacement, AI voice) on real footage. A single generative pass can make an editor write an IPTC/C2PA "AI generated" tag that misdescribes the finished piece — the classic mislabel cause.
- If that already happened: fix at the source — bypass the generative step, or use the editor's own option to export without Content Credentials for that export — then re-export clean. Log what you did.
- Strip only privacy metadata (GPS, device serial) from your copy; re-inspect.
- Disclosure toggles: **OFF / No** — the content is real, edits are minor. Meta places edited-only "AI info" in the post menu rather than on the post when signals indicate edit-only.
- If mislabelled anyway:
  - **YouTube:** Studio → video → Attributes → AI disclosure survey → **No**. Works "in most cases" — except C2PA / YouTube-tools / manual-review labels, which cannot be adjusted (fix those pre-upload next time).
  - **TikTok:** no documented appeal; the auto label cannot be removed from the post. Options: keep the post, contact in-app Support with originals (success UNVERIFIED), or delete and re-post the clean re-export of the real footage.
  - **Meta:** no official post-level AI-label appeal found (blog claims UNVERIFIED). If reach/account is restricted, Account Status → Request a Review is the documented route for restrictions.

## Branch B — Fully AI-generated realistic people, scenes, or voices

Goal: disclose correctly and make the content perform **with** the label on. Compliance protects the account; evasion risks removal and penalties.

- Disclosure toggles: **ON / Yes**, every platform, every time:
  - **TikTok:** More options → AI-generated content ON.
  - **Meta (FB/IG):** Add AI label toggle when posting (mandatory for photorealistic video and realistic-sounding audio).
  - **YouTube:** Studio → Attributes → AI use → **Yes**. Disclosure does not limit audience or monetisation, per YouTube Help.
- Do not process the file to chase a "clean" checker result. SynthID and similar in-waveform/in-pixel watermarks are designed to survive re-encoding, EQ, loudness changes, and small pitch/speed changes; destructive attempts damage the content and are evasion.
- Performance with the label: hook in the first 3 seconds, native platform sound attached in-app where the lane requires it, captions on, consistent series identity, first-comment question to drive replies. The label is not the reach problem — missed cadence and weak hooks are.
- Expect TikTok to add its own auto-label on top of yours. That is normal, not a penalty.
