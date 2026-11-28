# FrameHarbor OS — One Drop

**One upload from the owner. Every platform handled.** Owner order 2026-11-02: "set up a system you just do one upload and it goes to all the platforms, save credit and time."

## The contract

The owner hands over ONE video file (any chat, any thread) and says "drop it" (with a caption, or none). Everything after that is the system's job — the owner only sees the finished scoreboard.

## Pipeline

1. **INSPECT** (FrameHarbor standard): full ffprobe format-tag dump + uuid/JUMBF provenance parse, loudness measurement, codec/dimension census. Provenance evidence is recorded, never hidden.
2. **DECIDE the branch from the content** (never from a checker result):
   - Branch A — real footage, AI-assisted edit: no AI label; correct any platform mislabel via its documented path.
   - Branch B — AI-generated realistic content: disclosure ON at upload on every platform. Non-negotiable.
3. **EXPORT**: one master — H.264, native resolution (no wasteful upscaling; platform-side enhancement covers delivery), metadata hygiene, two-pass loudnorm to **−14 LUFS / −1 dBTP**, AAC 48 kHz 192 kbps, faststart.
4. **PACKAGE**: one caption master + per-platform variants (YouTube gets a title + description; TikTok/IG/FB share the caption). Cover = a frame from the video itself, chosen from auto-extracted candidates (strongest pose, lead subject facing camera); never an external/created thumbnail unless the owner asks. **Song promos also carry burned-in kinetic lyric captions** (owner order 2026-11-03): built only from the verified lyric sheet, timed word-for-word via Whisper on the exact window (kc-kinetic-captions skill) — never a platform's raw auto-captions, which mishear his words.
5. **DISTRIBUTE** — native upload per platform, in parallel, each with its own native disclosure control set by hand:
   - TikTok: "AI-generated content" toggle (Branch B).
   - Instagram Reels: "Label as AI" in More options.
   - Facebook Page: AI-generated content label in composer; native upload, never a cross-post. Pre-flight: read Support Inbox / Account Quality first if the Page has any open strike.
   - YouTube Shorts: Altered content → Yes (Branch B). Upload-as-Private first when a claims check is prudent, then publish after the read. **PAUSED by owner order 2026-11-02: no YouTube uploads at all until the strike upload-ban lifts (~Nov 7, 2026). One Drop skips YouTube silently while the ban stands; the DistroKid case (allowlist / reference release) is the parallel relief route and is already watched by the `distrokid-case-monitor` (every 2h).**
   - Optional add-ons when the owner asks: X, Pinterest, Threads.
6. **CTA COMMENT** (owner order 2026-11-03): right after the drop verifies, the account posts its own first comment on each post — a save / share / follow ask with the album date, no links, no codes (e.g. "Save this one. Send it to a real one 👑 Follow for the album — CROWN COLD, VOL. 1, Dec 11. WEAR THE CROWN"). Pin it where the surface allows; TikTok and Instagram WEB offer no comment pinning (app-only) — post it and note the pin as an owner phone tap.
7. **VERIFY**: public-surface read-back per platform (live URL + label state + cover). A post is not "done" until it is seen live. Failures are reported with the platform's exact wording (bans, checks, restrictions) — never forced, never worked around.

## Why not a crossposting app (Buffer/Metricool/etc.)

- They cannot reliably set the per-platform AI disclosures that decide account safety (TikTok's AIGC toggle, YouTube's altered-content declaration, Meta's AI label). A crosspost that ships without the toggle is a compliance failure, not a convenience.
- They cost a subscription; this system costs nothing beyond the work itself.
- Native uploads keep each platform's own features (sounds, covers, checks) available.

## Gates that still bind (they outrank the automation)

- **Owner validation**: the final package (file + caption + cover) is the owner's to approve before posting when he asks to see it; his standing "upload it" for a package he has already seen is the approval.
- **Platform state**: an active upload ban (e.g. a YouTube strike window), an unread strike notice, or a health restriction stops that platform's drop and is reported — the rest of the drop continues.
- **Lane separation and pauses**: a drop runs only for the lane and accounts the owner names; a standing pause on a platform is lifted only by his explicit order for that post.
- **Disclosure is decided from the content**, never from a detector result. A checker "pass" changes nothing.

## Scoreboard (what the owner gets back)

Per drop: one compact report — platform → live URL → label state → cover — plus anything blocked and why, in the platform's own words. Logged to the drop's test/work log so the evolution loop can learn from outcomes (labels applied, checks hit, reach) without ever weakening the disclosure rule.
