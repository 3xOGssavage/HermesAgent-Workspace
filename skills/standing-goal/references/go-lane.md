# Go inference lane (verify-cycle note)

Applies when a Verify round must call the metered Go lane (moment scoring,
patched-app smoke tests). Key handling: pass the key via env var only,
never write it to files, logs, or memory.

- Endpoint: `https://opencode.ai/inference/go/openai/v1/chat/completions`
- Model used here: `glm-5.3-flash`.
- Required headers: `Authorization: Bearer <key>` plus
  `x-opencode-session: autoclip-<rand12>` (any fresh random suffix works).
- Without the session header the lane answers MissingSessionID.
- Send a browser User-Agent or Cloudflare answers 1010/403 to library
  default UAs (urllib, reqwest) — the call fails before auth is even read.
- Diagnose in order: 1010/403 without UA means blocked client, not bad key;
  MissingSessionID means header missing; only a clean 401/403 with both
  headers set means the key itself is bad.
