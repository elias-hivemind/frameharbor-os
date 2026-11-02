# FrameHarbor OS — Daily self-evolution loop

Runs daily. **Human-gated:** the loop proposes; a human approves anything that changes the workflow, presets, or disclosure guidance. Nothing auto-publishes, auto-posts, or auto-pushes.

## What it collects

- **Label outcomes:** per upload — platform, branch (A/B), toggles used, whether a platform label appeared, whether it matched the disclosure decision.
- **Appeal results:** platform, path used, outcome, days to resolution.
- **Processing quality metrics:** measured LUFS/true-peak of every export (target -14 / -1, tolerance ±0.5 LU), denoise before/after notes, export preset compliance (resolution/codec/end-card/Pro assets).
- **Checker snapshots:** C2PA Verify + metadata re-inspection results on the exact exported file.
- **User-reported issues:** mislabels, artefacts, over-processed audio, editor/paywall surprises.
- **Policy watch:** dated re-checks of TikTok Support, Meta Newsroom/Help, and YouTube Help AI-label pages; any wording change is flagged with the date seen.

## How the data is used

- Tune presets and checklists (e.g. an editor update starts writing new provenance fields → add an inspect step).
- Update the tool table when a tool's licence, free tier, or maintenance status changes.
- Promote a fix into the workflow docs only after it is **proven twice** (two separate uploads/issues, same result). One-off observations stay in the log as observations.
- Retire or mark UNVERIFIED any step whose evidence goes stale.

## Regression guards

- A golden set of archived test exports (real footage + disclosed AI samples) is re-run through `inspect` + `gate` after any change; a change that alters a past correct outcome is blocked until reviewed.
- Every workflow change is a dated changelog entry tied to the outcome data that justified it.
- Disclosure guidance can only change when the underlying platform documentation changes — never because outcomes would be more convenient.

## What the loop must never do

- Optimise toward avoiding labels on content that requires disclosure.
- Treat detector/checker scores as a target to beat.
- Collect or store credentials, personal data, or user media inside the repo.
