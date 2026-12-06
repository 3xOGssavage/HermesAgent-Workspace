# Backing Up a Live Agent Home to GitHub

For pushing an agent's own home folder (Hermes home, opencode config dir) to a
private repo: the folder holds live secrets next to shareable config, so the
order matters more than the commands.

## Procedure

1. Write `.gitignore` BEFORE `git init` or the first `add`: secrets
   (`.env`, `auth.json`, token dirs, pairing, `*.pem`, `*.key`, credential
   files), runtime junk (caches, logs, sessions, state DBs, checkpoints,
   backups, tool downloads, installs), regenerable maps, and chat history
   or pasted-content dirs.
2. Keep workspace memory, session history, and other private data out of public backups. Prefer local or owner-approved encrypted backups for that material; put only an explicit allowlist of non-private files in publishing scripts. Move credentials to owner-controlled secret storage and keep variable references in tracked config; an old commit may still contain the value.
3. Scan staged files locally for secret-shaped strings (API key prefixes, JWT segments, bearer tokens) before pushing. Never print suspected values, delete `.git`, or rewrite history without separate owner approval. If a suspected secret was pushed, have the owner revoke or rotate the affected credential; a history cleanup does not revoke it.
4. Verify remotes, auth, and scope BEFORE pushing: a fresh private repo
   plus a token without access to it fails the same way an expired token
   does. Read the full server error body, not the summary line.
5. Verify the remote shows the commit after pushing (`ls-remote`), never
   assume the push landed.

## Public exposure check

- Confirm public visibility and an exact file path via anonymous GitHub repository metadata and Git tree listings. Do not open or copy the file to verify exposure. Check reported forks by their tree metadata; matching blob IDs prove matching file bytes, while absence from a default tree says nothing about older refs or clones. Never publish links to the exposed file in alerts.
- On owner approval, pause the publishing job before another run and verify a private backup remains readable. Separately scope containment of the existing public copies. A private visibility change does not make public forks private, and a tip-only removal does not purge older commits. Follow GitHub's sensitive-data cleanup and repository-visibility docs; do not claim all copies are gone.

## Pitfalls

- Stage with `git add` only after the ignore file is final; unstage with
  `git rm -r --cached` when the ignore list changes mid-setup, and confirm
  the staged count drops before committing.
- On Windows set the repo-local credential helper to `manager` and export
  `GIT_TERMINAL_PROMPT=0` for every non-interactive push; the default
  helper selector pops a GUI dialog that hangs headless runs. Never leave
  the helper empty to dodge the popup — that also disables stored
  credentials and every push fails.
- Keep one writer convention: secrets live in the secrets file, settings
  in config; a value in both places drifts, and the wrong one wins silently.
