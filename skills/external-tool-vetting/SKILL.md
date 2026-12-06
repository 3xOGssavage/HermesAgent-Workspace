---
name: external-tool-vetting
description: Use when vetting outside repos, skills, or tools.
version: 1.0.0
author: Neohelper
license: MIT
metadata:
  hermes:
    tags: [evaluation, tooling, install-safety]
    related_skills: [qc-grading]
---

# External Tool Vetting

## When to Use

Deciding whether a third-party repo, skill, plugin, or service
belongs in this setup — before installing, cloning into the
pipeline, or wiring it to real work.

## Procedure

1. Score each candidate against the CURRENT house rules — the owner revises them, so never apply a remembered set; re-read the standing criteria in the pipeline skill at the start of every round. As of the last revision: free mandatory (recurring free credits count, one-time freebies don't), open-source optional; Claude-compatible fine (porting to our agent is expected work); English-first always; licenses ignored; Windows 10 native or ported; Shorts/Reels/TikTok 45-60s, long-form mostly 1080p 16:9. 'No Claude' means no Claude REQUIRED — a tool that runs fully without a Claude subscription passes even when its docs mention Claude among supported agents; only a tool that cannot function without Claude (Claude-gated path, Claude-only skill packaging with no portable core) fails.
   A candidate that fails a rule can still contribute parts —
   mark it partial and name exactly which files or rules transfer.
2. Demand an install runbook before touching the machine: exact
   version pin, every prerequisite, disk and RAM cost, known
   platform gotchas with doc links, and a rollback plan stated
   as what to delete.
3. Install isolated and read-only toward the working pipeline:
   separate folder, own virtualenv, never edit existing files to
   accommodate the newcomer. Fetch only the files needed; never
   the whole factory when a gate or recipe is the actual prize.
4. Prove it against ground truth before adopting: one positive
   case it must pass and one negative case it must fail, run on
   this machine. Fix what the proof exposes, then re-prove.
   Before declaring any install done, run an independent
   verification pass: fresh agents that did not perform the
   install re-run every check (files present, syntax clean,
   pass-case passes, fail-case fails, no secrets on disk) and
   the verdict stands only on their outputs, never on the
   installer's own claims.
5. Record the verdict (keep, partial with named parts, or skip
   with the failing rule) where the next session will find it —
   the running ledger lives in `references/tool-verdicts.md`.
   Provider notes with live endpoints live under `references/`
   by provider name (e.g. `references/opencode-go.md`).

## Pitfalls

- Star counts measure attention, not fitness: a 80k-star studio
  and a 300-star overlay library can both lose to the smaller one
  when only the smaller one runs without keys or a paid tier.
- Docs in another language still vet fine through the code:
  file names, schemas, and thresholds read the same; machine-
  translate only the pages that gate the install decision.
- Guessed file paths 404 silently into empty files — verify every
  fetched file has real content before building on it.
- Close calls need their fence written down: which license clause,
  which provider stays disabled, which default gets pinned to the
  free path — otherwise a later update quietly re-enables it.
- Read the license's scope, not just its name: AGPL constrains
  offering the software as a hosted service, not running it
  internally; free-tier API keys satisfy the no-paid-API rule
  while metered billing fails it; "free to use" is not OSI
  open-source, so never redistribute such code as your own.
- A free model in the catalog is not a free API: verify the free
  tier is callable from your harness before counting it — Zen
  free IDs return 403 outside OpenCode, so a listed free path
  that only works in the vendor's app is fiction for our wiring.
- Pass third-party keys via environment per run, never write them
  to config or data files: after wiring, grep the install for the
  key value and require zero hits on disk, or the secret has
  silently persisted where backups and logs can carry it. A key the
  owner pastes in chat stays visible to chat readers — once wired
  and proven, offer rotation (revoke in the provider dashboard,
  reissue, rewire) instead of leaving the exposed value live.
- When the owner narrows scope mid-task, halt adjacent installs at
  once and finish the approved items — side quests burn the window
  the approved work needed.
- Re-checks are diffs, not fresh vets: compare upstream HEAD,
  releases page, and raw LICENSE against the ledger entry;
  unchanged entries keep their verdict with a fresh date.
  When the owner changes the rules (new ban, new allowance),
  re-check rejects with one targeted question instead of a full
  re-vet: 'can it run compliant under the new rule?' — a cloud
  endpoint, header patch, or provider swap flips more rejects
  than any feature comparison, so check the compliance door
  first and stop there if it opens.
  Read the license text itself every time — never trust memory
  of which license a repo carries. Cross-check the releases page
  against the tags list — the releases index renders stale and
  hides the newest tag, so a missing new version is a cache
  artifact until tags confirm it. Match owner AND repo name
  before citing evidence — lookalike repos under different
  owners vet as different verdicts, and one wrong-repo pull
  poisons the ledger line. When the API quota dies mid-sweep,
  fall back to raw file fetches and note the provenance —
  a verdict resting on page extracts is weaker than one on API
  timestamps, and the next re-check should re-confirm it.
- A delegated checker's version or release number is a lead, not
  a fact: confirm the single decisive datum live yourself
  (tags page, package registry, pip show) before writing the
  ledger line — second-hand numbers rot silently into wrong
  pins and phantom upgrades.
- Constrain fan-out output shape up front: a checker told to
  'report fully' returns prose that the completion handoff
  truncates mid-verdict, and the loss looks like a count
  ('+2760 chars') instead of a decision. Demand one short row
  per repo (name | verdict | sub-20-word reason) and forbid
  intro paragraphs, so every verdict survives delivery.
  When a handoff arrives truncated anyway, read the checkers
  live transcript files directly before re-dispatching — the
  work is usually intact there and a re-run is pure waste.
  If a batch reports no live subagents yet no results arrived,
  the transcripts ARE the results: read task-N.log files first
  and reconcile from them — never re-dispatch the same sweep
  blind, or two identical fan-outs burn quota for one answer.
- A running install outranks a docs verdict: when a checker
  rejects on README framing (Claude mentioned, Chinese-primary
  docs, keyed optional path) but the tool demonstrably runs
  keyless without that dependency on our machine, keep the
  install and file the docs caveat as a fence — never uninstall
  working machinery on prose evidence alone.
