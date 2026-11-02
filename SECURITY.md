# Security & secret hygiene

FrameHarbor OS is private now and intended to become public later. Treat every commit as if it will be public tomorrow.

## Hard rules

1. **No secrets in the repo.** No API keys, tokens, passwords, cookies, session files, or credential values — in code, docs, examples, or commit history. Configuration goes in `.env` (gitignored) with a placeholder-only `.env.example`.
2. **No personal data.** No real names, home addresses, phone numbers, personal emails, or account identifiers. Examples use fictional placeholders.
3. **No user media.** Original recordings, exports, and project logs stay outside the repo (see `.gitignore`).
4. **Pre-push check.** Before every push: `git grep -n -i -E 'api[_-]?key|token|password|secret' $(git rev-list --all)` plus a manual scan of new files. If anything sensitive is found, stop — do not push.
5. **If a secret is ever committed:** rotate the credential first, then rewrite history. Deleting the file in a new commit is not enough.
6. **Third-party pipelines:** never hand social-account session cookies to auto-posting services. Uploads happen in the platform apps or official Studio surfaces only.

## Disclosure ethics (product-level)

FrameHarbor OS must never ship a feature whose purpose is removing provenance or watermarks from AI-generated realistic media to evade a platform's mandatory disclosure. Export-hygiene features operate on the creator's own recordings only, and the disclosure decision is always made from the content, logged, and owned by a human.
