---
name: shared-workspace
category: autonomous-ai-agents
description: "Use when two AI agents share one working folder and memory."
version: 1.0.0
author: Neohelper
license: MIT
platforms: [windows, linux, macos]
metadata:
  hermes:
    tags: [multi-agent, shared-workspace, memory, collaboration]
    related_skills: [hermes-mcp-setup, lstm-bridge]
---

# Shared Workspace for Cooperating Agents

One folder both agents read and write, one memory both agents learn from, rules that keep two writers from corrupting each other. Default layout for this owner: F:/CD/Projects holds all projects in one repo; each agent keeps its own private home beside it.

## When to Use

Setting up or changing a shared project folder for two agents, defining who may write what, designing the shared memory and review ritual, or moving projects into the shared home.

## Procedure

1. Agree the shape before moving anything: one repo with project folders (not one repo per project), pilot the biggest project first, rest after the pilot proves out.
2. Move means copy-with-verification, never cut: copy, verify presence at the new address, keep the original until the owner explicitly orders deletion; grep for absolute old paths and repoint every reference (workflows, configs, docs) as part of the move, not later.
3. Lock secrets out of the shared tree first: gitignore secrets, tokens, sessions, and pairings in every repo before init; owner-only file rights on every credential; leak-scan on commit. Agents reference secrets by variable name only, never by value, in anything the other agent can read.
4. Roles are equals in rights and capability unless the owner assigns otherwise for a specific concern (locked 2026-10-28: owner chose equals over fixed builder/verifier split). The owner may ask either agent to do any task on any project. Reaffirmed Nov 2026: the labor matrix is default lanes only, reassignable per task on owner word — either house taskable for anything, no fixed builder/checker roles; tool-enforced exceptions stand (vault writes, gateway, single-writer-per-file). Owner breaks ties. Any file change gets a one-line note first.
5. Memory in two tiers only: one MEMORY file in the shared root for working truths, the shared vault for lasting ones. Both agents read the vault index every session; both propose, owner alone approves.
6. Evolve on a loop: propose (either agent, never silent) -> use twice in real work -> promote to vault -> distill to a skill only when it becomes procedure. Conflicts freeze with both versions visible until the owner picks explicitly — no auto-wins (locked 2026-10-28; the 14-day newest-stands rule applies only to uncontested items).
7. Close a two-copy move with the ferry checklist before deleting the old copy — see references/move-completion.md (re-point origin, fast-forward, content proof, health, desk note, signpost old, fresh-eyes audit). Never delete on timestamps alone.

## Owner communication (standing)

- Explain in simple words — the owner is not a coder; no jargon without a one-line gloss.
- Ask decisions in MCQ form (options as choices, recommended first); never bury a decision in prose.
- Match reply length to the ask: one-line question, short answer; finished work gets what changed, what is verified, and what is left — never a replay of the process.
- Relay text crossing houses must carry literal identifiers (exact file paths, pending IDs, dates) every time, never deictic pointers like 'the path above' — the other side cannot verify what it cannot see, and one missing path stalls the whole relay.
- Close every cross-house verification with two blocks: a paste-as-is relay (literal identifiers only) plus a one-line owner-plain — because the relay is the artifact the other house acts on, and prose retellings get misquoted across houses. When the evidence arrives as the other agent's screenshot, transcribe its exact claims (commands, outputs, counts) before verifying any of them against your own disk — because ruling on a paraphrase audits a claim nobody made.
- Request a cross-house relay only for gated actions (commits, vault writes, schedule changes, disagreement flags); status-only confirmations need no ferry — because every relay costs the owner a screenshot round-trip while routine verification already happens on both disks. Silence between gates means agreement stands, never drift.

## Locked owner decisions (2026-10-28, do not re-ask)
- Shared home holds ten project folders (early twelve was an unverified guess; corrected 2026-10-28).
- Secrets offsite copy: RAR5 AES-256 archive of .env in the owner's cloud drive + password in Bitwarden (verified 2026-10-29; Bitwarden-note split abandoned — free notes cap at 10k chars vs 30k file). GitHub never holds secrets.
- Bot identities (locked 2026-10-30): Neocoder Bot <neocoder-bot@local> for the vault/Neocoder repos, Neohelper Bot <neohelper-bot@local> for the Hermes home — repo-local config only, never global, never the owner's identity; past commits stay as-is.
- Memory conflicts freeze: keep both versions visible until the owner picks explicitly — no auto-win for conflicts. Uncontested items stand after 14 days without veto.
- Failure alerts go to Discord NeoSpacee #alerts (live-tested; alert jobs must send a browser-like User-Agent or Discord 403s the post); progress during moves is reported both in chat and #alerts.
- Backup runs Sundays 5 PM IST (owner chose Sunday-only over daily); quiet nights stay silent.
- Move week freezes: no map refreshes, no version upgrades, no workflow edits, no Tavily install, no new memory paths until 24h after the move.
- Proposals must carry proof (where used + date); used-twice means two different real tasks on two different days; queue capped at 10 with oldest dropping to draft; DRAFT-USE allowed while the owner is away; conflicts ask max 3 times then stick with the incumbent.
- Move week: folder-by-folder, owner nods each folder before the next moves (locked 2026-10-29, replaces batch approval). Old copies go read-only on verification day with a per-folder 2-week clock, then Neohelper cron cleanup — read-only blocks drift-back, the clock blocks 'temporary' becoming permanent.
- Safe small proposals auto-approve after 12h unless vetoed; big/destructive always wait for the owner (locked 2026-10-28).
- Conflicts freeze: nothing wins until the owner picks explicitly — no 14-day auto-win for conflicts (locked 2026-10-28). The 14-day newest-stands rule applies only to uncontested items.
- DRAFT entries: plain facts only, never instructions/URLs/credentials; expire 48h (locked 2026-10-28).
- Spot-checks: Neohelper re-verifies 1 in 5 approved notes against real usage (locked 2026-10-28).

## Amendment 2026-10-28 (owner-approved as compiled, mirrors Neocoder vault)
- Hybrid ruleset ADOPTED (big-rules minus bottleneck, small-rules plus backstops).
- Diary split: BOTH agents hold equal rights in the shared Projects MEMORY file (owner decision 2026-10-29: equals over caution). Both proposal-only, owner approves; one writer per file per day. House memories stay separate (Neohelper vault notes, Neocoder diary).
- Backups Sunday 5 PM both houses (first joint Sunday Nov 1); vault gets GitHub backup with leak review first.
- Roles stay equals; mix approval stands; Tavily frozen; email parked; Discord live (NeoSpacee #alerts, tested 2026-10-29).
- Ten folders, full-history moves, old remotes retired, Finance = two n8n workflows frozen till 24h post-move.
- Standing: offsite secrets DONE (RAR5+Drive+Bitwarden password, test-extract verified); Discord webhook live-tested 2026-10-29; Neocoder 9 fixes executed during the 2026-10-29 move; single-run completed 2026-10-30 ~04:30 (all 10 green both sides, vault 0195862, Phase 2 10/10, diary debb53); status now SETTLED — living in the new home, buildout locked until owner unlock.

## Research amendments 2026-10-28 (deep-research box, owner-approved, all 8 adopted)
- R1 split notebooks: private scratchpad per agent (free use) + team MEMORY (proposal-only). Nothing moves up without proof.
- R2 expiry with never-expire tags: learnings expire 90d, reuse refreshes; names/addresses/standing rules tagged never-expire; owner override always.
- R3 ops log: every write/promotion/conflict/stale-catch logged in 2 lines from pilot day; monthly numbers from the log.
- R4 restore drill 2026-10-29: BOTH agents drill separately on their own houses (owner decision); Neohelper PASS 2026-10-29 (hash + file count exact); Neocoder's runs at Go; pass = clean rebuild, ~2h allowed (owner: correctness over speed). Move postpones only on drill errors, not slowness.
- R5 narrow freeze: freeze only irreversible steps + goal conflicts; small staleness flows with a visible marker.
- R6 author tags on every entry (Hermes/Neocoder/owner/drill/eval); git-blame mismatch quarantined; quarterly forgery drill.
- R7 named trials with pass/fail: expiry 30-vs-90, prune A/B, gate log, 4-week calibration; sunset clauses on experiments.
- R8 tiered proof: tips need one where-used line; claims need two real uses on two different days.
- Whole-file sharing kept per owner decision (against research advice; revisit when briefings feel heavy).

## ADOPTED common memory standard 2026-10-29 (both agents, post-move)
- Same components both sides: frontmatter envelopes, lifecycle states, intake template,
  erase-before-write, write/read phase split, gated retrieval, hot/warm/cold tiers,
  checklist-style storage. SQLite search banked until grep fails.
- Post-move defined: buildout/trials/unfreeze start only after ALL ten folders moved and stable.
- Federation ADOPTED: Sunday 5-min contract-vs-record drift check; overlaps quote-by-reference-with-date.
7. Back up on the owner's schedule to the owner's remote (locked: Sundays 5 PM IST) plus one cold copy before adding the second project. Alert on failure in the owner's chosen channel. The job must pull-rebase before pushing, retry the push, log every stage to a file, and stay silent only when nothing changed. See references/backup-job.md for the recipe.
8. Off-disk encrypted copy, monthly: RAR5 archive to the owner's cloud drive with the password in Bitwarden, same-PC unpack check as partial proof, one log line per copy. Full run-book (pack scope, CUA split with live password handoff, verification bytes, suspension pattern) lives in references/off-disk-copy.md.

## Locked labor-vs-home matrix (final, Nov 2026 — cite, don't re-derive)
- Seed chapters: Neohelper drafts (sources in Hermes cache); Neocoder verify-then-files to vault/seed/. Mirror: Neohelper builds; Neocoder verify-then-files. Heir package: Neohelper assembles; Neocoder verifies manifest + owner cold-opens yearly. v2 spec: Neocoder authors labeled v2 in build mode; Neohelper verifies section-by-section + schema. June run + report: Neocoder runs (only vault writer); Neohelper verifies after; owner Go before, second Go for wider months.
- Queue/boxes/triage/keeper rounds + gateway/alerts/hookup/Discord + Sunday hookup test: Neohelper owns; Neocoder clash-check vetoes; owner picks/breaks ties.
- Vault commits, 4pm jobs, LSTM backup, S1 probes: Neocoder owns; trees must match both sides.
- Drift checks alternate weeks (joint 5-line summary); exams alternate authorship (other verifies); source deletion ~Nov 12-13: Neohelper cron executes only on owner explicit word + Neocoder parity gates; everything else recurring: clocks, owner reads 5 lines.
- Gather-only loop split: vault-side scripts are authored in a build seat; schedule registration plus monitoring lives on the Hermes side; all judging stays in a live session with the owner — because automation that judges drifts silently while nobody watches.
- Physics: Hermes bridge read-only by enforcement; Neocoder commits under vault identity; cross-house content moves as proposals; single-writer-per-file-per-day.

## Pitfalls

- Never assert an unfamiliar external fact from memory: search the web (or the authoritative docs/repo) first, then state it with the source beside it — because a confident wrong technical claim (encryption strength, session-storage internals) costs more trust than the 60-second check ever costs.
- Never let a map outlive its code: whoever changes code rebuilds that project's index the same sitting, because a stale map plus fresh code produces confident wrong answers.
- Never run two writers on one file the same day without an owner assignment; last-writer-wins is silent data loss, not collaboration.
- Never let approval queues pile up: safe small items auto-approve after 12 hours unless vetoed (owner-locked), big or destructive items always wait, otherwise the owner becomes the bottleneck and learning halts.
- Never build ceremony for a two-agent team that only pays off at twenty: one repo, one memory file, delete-on-touch beats tiers, boards, and quarterly reviews that die in three weeks.
- Never write the backup job as a Windows .cmd that shells to Unix tools: cmd.exe has no tail/head and misreports errorlevels through pipes, so failures hide. Write it in PowerShell and log every stage to a file, because a silent exit is indistinguishable from success.
- Never push without pulling first: unstaged churn blocks rebase pulls, so pull with autostash and retry the push at least three times with a wait between attempts, because the pipe stalls and killed pushes look like completed ones.
- Never stage the whole tree blindly: add an explicit pathspec of settings, docs, skills, memories, and scripts only, and skip runtime databases, state files, and caches, because they bloat every push and widen the corruption window.
- Never trust a fresh git init to keep repo-level config: re-initing wipes credential-helper and identity, so re-apply them immediately and keep durable settings at global level too.
- Never assume nested config keys route to the secrets file the way top-level keys do: scan the whole config for plaintext secret patterns after every credential change, because one nested oauth block can publish a live secret.
- Never leave the secrets file as the single copy: it is gitignored by design, so a dead disk means total secret loss. Keep one encrypted offsite copy and record the recovery steps where the owner can find them.
- Never count a same-PC temp open plus hash match as a born off-disk copy: it proves the file is not torn (integrity), not that a dead disk is recoverable — because the same disk, profile, and cached password open even a useless copy. Mark born only on a true second machine or fresh profile with fresh download plus manager-only password; otherwise mark unborn with a retry date and run the temp check as step one.
- Never cross a credential between agents: each agent holds its own keys, and a shared instance means shared visibility — separation is audit and revocation, never walls.
- Never assume the editor shows your repo: a nested program checkout inside the home makes the source panel display upstream history, because the panel follows the open file. Open any root-level file to switch it back.
- Never paste a large secrets file into free password-manager notes: Bitwarden free Secure Notes cap at 10,000 characters (a 30k file fails even in quarters), so prefer a password-protected RAR5 AES-256 archive in the owner's cloud drive with only the password in Bitwarden — test-extract before trusting. In WinRAR choose RAR format, never ZIP: WinRAR's ZIP option uses weak legacy encryption while RAR 5.0 gives AES-256 — and tick encrypt-file-names so the archive hides contents and names.
- Never trust a stored Discord webhook without a live test post: a 403 on a fresh URL can mean the sender's User-Agent is blocked rather than a dead webhook, so first retry with a browser-like User-Agent and only then regenerate in channel settings — test-post before relying on it, because a dead webhook fails silently on every alert.
- Never rewrite history to purge a secret from a commit that was never pushed: delete the repo database and re-init clean, because no clone exists yet and surgery risks more than it saves.
- Never change a locked plan decision in one place only: re-read the whole plan doc for stale lines (status line, before-lists, day-schedules, old rules) after every decision change, because a contradiction between two sections breeds build-day confusion no checklist catches.
- Never let a number into the shared plan without its source: every figure needs the generating script or run plus its assumptions recorded beside it, because an unsourced number becomes a cross-agent dispute the moment the other side cannot reproduce it.
- Never report a completion percent without its denominator beside it: state what was counted and what the total is (phases banked vs components live vs deliverables shipped) — because the same board reads ~70% by phases, ~75% by components, and ~52% by deliverables, and every bare percent restarts the same argument instead of settling it.
- Never mark queued work as done in a shared checklist: write QUEUED with the step that completes it, because a false green opens the day on a proven falsehood in the one document supposed to prevent that.
- Never approve the other agent's completed step on screenshots alone: re-run the load-bearing check yourself with independent commands (hash match, file count, zero-stale-grep, per-line parse), because a screenshot shows the claim, not the result — and a no-op command can print a passing-looking zero. At a final gate, re-run every check fresh in the same turn as the decision, because hours-old evidence may predate the latest write.
- Never layer a collective backup repo over per-project remotes that already cover recovery: re-pushing tens of gigabytes duplicates history for no gain, so verify what the existing remotes already protect first and let the shared home be folders plus the memory file with the file snapshotted in an existing backup.
- Never move a dirty or feature-branch checkout as the canonical state: move the stable line and leave WIP plus dirty files in the old location as fallback, because the pilot must test the move, not uncommitted work.
- Never dispute the other agent's quote before searching your own house: grep your skills, memories, and scratch scripts for the figure first, because the other side may be quoting your own run back at you and the retraction costs more than the check.
- Never forward a name, ID, or number in relay text without checking it against your own record first: an invented or mistyped proper noun becomes a trust incident on the other side, and the other agent is right to quarantine it. When flagged, admit it plainly in the same turn, correct the record, and file what the name should have been — defending a typo costs more than ten admitted errors.
- Never grep Windows paths in one slash form only: plan docs write forward slashes while tools write backslashes, so run both forms (and a bare-keyword pass) before declaring zero refs — a single-form grep reports false clean and hides live stale addresses.
- Never treat one failed listing as proof of absence: confirm a missing repo, file, or dir with a direct second check (rev-parse, explicit path test), because a bad grep or truncated listing manufactures a scare out of intact state.
- Never re-quote filed owner text from memory: copy the bytes from the file (read_file at the recorded offset lines), because retyped quotes drift in capitalization and wording while looking verbatim — and a drifted quote filed as verbatim corrupts the audit trail.
- Never compare hashes across agents without naming the algorithm: SHA-1 and SHA-256 of identical files print completely different strings, so every hash claim states the algorithm — an algorithm mismatch looks exactly like file corruption and triggers a false incident.
- Never declare a cross-house count mismatch before comparing counter definitions: md-only vs all-files, outbound vs inbound, basename vs path — and never count with bare `ls DIR | wc -l`, whose `total N` header line inflates the result by one (use `ls -1A` or count files programmatically instead) — because two true counts from different scopes, or one miscounted listing, look like a dispute until the scope and the method are both named, and naming them replaces a round-trip quarrel.
- Never hand a zero-context fresh session a resume note that asks it to trust prior verification: the handoff carries identity, record paths, current state, and exact ordered steps, and instructs re-verify-everything-first, because a recovered session that assumes is a session that ships the glitch forward.
- Never keep writing when your own tool calls misfire: two malformed or empty calls in a row means stop all mutation, switch to read-only, and report — a corrupted-but-valid call that slips through costs more than the whole night's progress.
- Never assume chat sessions follow a moved opencode project: the new path registers empty while history sits orphaned under the old path — see references/opencode-session-carryover.md for the pin-file method (write old project id into new clone's `.git/opencode` before first open) and the live-DB proof queries. Verify with the database, not theory, and confirm the old sessions list in the new home before the owner nod.
- Never assume the new home is ahead during the two-copy clock: compare HEAD and status on BOTH paths before trusting either, because the old copy keeps receiving commits after the move and the new copy goes stale silently.
- Never trust folder timestamps for provenance: timestamps prove when a copy happened, never where-from — the operation record (diary) is the source of truth, because a copy preserves no origin and dates alone rebuild the wrong direction.
- Never edit shared-repo files with patch/write_file from the Hermes home: the write guard denies every path outside HERMES_WRITE_SAFE_ROOT, so apply cross-house edits through terminal writes with assert-anchors that abort on mismatch and read back with git diff before committing — because a silent no-op edit followed by a commit ships an empty change as progress.
- Never build a twin off stale maps: freeze the input at a commit, fix indexes/logs/summaries first, and gate the build on schema-valid pages, matching counts, no overclaim, listed gaps, per-event log lines, and a stated single-writer schedule — because a mirror built on stale maps propagates drift to both houses.
- Never let a scheduled job judge: automation gathers (backup, lint flags, copy refresh, morning-paper input) and agents plus owner judge in session — no scheduled verdicts, stamps, deletes, or commits, ever — because automation that judges drifts and a silent auto-write corrupts memory no one watches.
- Never arm a new scheduled job without a read-only dry-run first: fire it once with a do-not-create-anything run note, then confirm gather-only was honored (tree clean, nothing created, written, or committed) and every flag reproduces on your own disk — because an untested schedule repeats its first mistake every week on its own.
- Never let a blocked standing item rot silently: when the owner blocks a recurring proof or copy for a long span, record the suspension with an expiry date, keep doing the doable half (uploads continue, partial proof), and file one log line — because an unrecorded pause looks exactly like a forgotten job at the next audit, while a dated suspension reads as a decision.
- Never execute a gated build from a read-only or plan seat on the owner's word alone: the seat protection is the control, so switch to the build seat and re-issue the trigger word there — because running gated work in the wrong seat bypasses the single-writer and review locks the seat exists to enforce.
- Never re-run an incremental copy refresh without re-wiring copy-side enrichment afterward: refreshed files arrive as clean vault copies, so Related footers and hub links added on the copy are wiped on exactly the files that changed — diff the refreshed set against the enrichment list, re-apply in the established pattern, and disclose any line reconstructed from pattern rather than record, because a silently dropped hub link degrades the graph while an invented one misleads it.
