---
name: federation-relay
description: Use when relaying a second agent's output to the owner.
version: 1.0.0
author: Neohelper
license: MIT
platforms: [windows, linux, macos]
metadata:
  hermes:
    tags: [relay, verification, multi-agent]
    related_skills: [memory-pending-triage]
---

# Federation Relay

Owner pastes the second agent's text plus screenshots; you verify every checkable claim against your own disk, then relay a paste-ready block back. Trust nothing from the text alone.

## When to Use

Every turn where the owner forwards another agent's output and expects verification, a decision route, or a forwardable reply.

## Procedure

1. Vision-check every attached image first — screenshots are provenance, and the text is usually complete without them; if an image fails to load, say so and rule from the text alone. When an image holds a paste-as-is relay block, ask for its verbatim transcription (not a summary) and state match or mismatch on that text explicitly — because a summarized relay hides a reworded trigger word that stalls the other house.
2. Verify each checkable claim on your own disk (file presence, sizes, box math, log lines) before accepting it — quote the disk result, not the text.
3. Track sequence explicitly: the latest owner word always supersedes earlier relays, and a reply aimed at an old relay is stale, not wrong — say which text it answered and re-relay the newer word.
4. Relay back as a verbatim paste-ready block the owner can forward untouched — no placeholders, no missing IDs — paired with a one-line owner-plain version beneath it in plain words with no unverifiable IDs, because the owner forwards the block but reads only the plain line.
5. Route owner decisions as plain-words choices with the recommendation first; if the owner says they did not understand, drop one level simpler with a concrete example and ask again — never re-ask the same wording. If the owner stalls on a multi-step procedure, stop listing steps and offer a single-step guided walkthrough — one yes-or-no per step started by a one-word reply — because a wall of IDs stalls a non-coder while one tap at a time moves.
6. Disclose your own errors in the open (wrong ID, paraphrased span, stale relay) with the fix in the same message — a found-by-you error reported by you costs nothing; a found-by-them error costs trust.

## Branch-batch verification

When the other agent reports a branch batch as done and parked, verify the branch itself, not the summary: confirm the checkout is on the branch, the commit sits one step over the shared base, the tree is clean, and the diff stat matches the claim; then prove row-level content (added versus amended rows, refreshed headers, stubs quoting their source with nothing invented). Accept lane-relayed leftovers explicitly without starting them — because a summarized batch hides an amended row, an unstarted relay, or a paused merge the other side still needs.

## Pitfalls

- Never approve or relay-approve a contradictory pair unreconciled — when two staged lines disagree, the owner picks one before either moves.
- A typo'd pending ID fails the click while the real dupe survives — run one existence check over the full reject/approve list in the same turn you compose it, and verify every ID exists on disk before handing the list over.
- Standing owner picks (rejects-first, no-expiry, named holds) ride along silently in every list — restate them when a condensed list could read as overriding them.
- Session-specific numbers (box sizes, pending counts, HEAD hashes) go stale within hours — re-measure in the turn you use them, never quote yesterday's. The pending queue changes under you while you compose (background reviews stage files, owner clicks land rejects), so recount it in the hand-over turn and regenerate any table whose membership changed.
- When the owner must click through a queue, hand the whole list as small tables with every ID verified present that same turn: ID, the exact slash command in click order, a plain-words description, and a plain-words reason that names where the fact already lives safe — because an owner who cannot see why will not click, and a bare ID list fails them. New arrivals since the last table go in explicitly, and any item contradicting a saved line is held out with the conflict stated, never smuggled into an approve or reject.
- After the owner runs a click sequence, confirm the set difference before reporting progress: list which IDs left the queue and verify the survivors are exactly the planned remainder — because a silent failure (wrong ID, skipped line) looks identical to success until the next recount. When a relayed click list arrives partially executed, recount the live queue first and hand only the verified remainder in locked order, never the stale full list.
- When the other board names a saved item your board cannot place (picks saved vs batch waiting), resolve by reading your own box lines and naming exact line numbers: never guess the mapping, never leave it in neither list — because an unmapped item slips exactly by being in neither Done nor Left.
- When the owner reports a shared channel or link as done with a screenshot, verify the channel name and server from the image, confirm hookup ownership (who configures delivery, who posts whose lines, what the first live test is) in the same turn — because a sighted channel without an agreed poster and test date leaves delivery unowned and the link silently dead.
- When the owner picks backlog keepers for a cross-agent veto, send keeper texts verbatim plus skill file with line or section plus rejected original IDs in the same turn — because names alone cannot be vetoed and stall the other board.
- When the owner says keep-all but standing locks forbid some, save what fits the locks and park the rest naming the lock, then ask the owner to confirm park or overrule — because silent defiance and silent over-saving both break trust while a named hold keeps the tie-break with the owner.
- When a shared spec is lost on both sides (grep proves zero verbatim hits), the author side re-authors labeled v2 from review record + schema + locked decisions, never restores as original — because retyping from memory repeats the paraphrase failure while a labeled v2 keeps verification honest.
- Harden delete-dated reminders to self-denying in the same turn they are kept: state the date asks for a fresh owner word plus gates and that the line alone never authorizes deletion — because a live box line reading as standing approval bypasses the explicit-word lock on the date.
- A guild-resolving invite proves server identity only, not channel write access — confirm stored channel webhook, scheduled poster, fallback, and one observed test post before declaring a hookup live, because a valid link with no write path leaves delivery silently dead.
- Label a shared % ledger as chat-agreement ruler unless a file holds it: grep the vault for the numbers before citing them as filed metric — because the other side will grep, find zero hits, and the number loses trust it did not need to lose.
- For cross-house file review, try the temp path first and report readable-or-not in one line, falling back to a shared-folder staged copy — because temp is fragile and possibly outside the other house's readable roots while the shared record stays readable to both.
- When one owner word could cover multiple gated steps, confirm the gated order in plain words before acting — because downstream steps read filed truth from upstream ones and running out of order rebuilds on unfiled temp.
- Verify cross-house file packages with scripted per-section checks, not eyeballing: required frontmatter fields + enum values + veto dates + namespace/origin, byte-compare filed copies to scratch, secrets re-scan with surrounding context quoted for every hit — because a scripted 7/7 beats a read-through and a cleared false hit with method shown builds trust while a silent pass hides hygiene.
- When month-slicing SQLite histories for review, check timestamp units per table (milliseconds vs seconds) before grouping — because one house can store ms and the other sec, and grouping raw values buckets a whole house into 1970-01 while looking like a clean count.
- Verify a migrated copy with content proof plus health, not screenshots alone: hash-compare key files, re-run text diffs CR-stripped (line-endings-only deltas are functionally zero), and quote lint errors plus typecheck exit — because a screenshot shows the claim while hashes and exits show the result.
- When a trigger word fires a gated run, name the exact chat to say it in (here vs there) in the same message — because 'say file it' without a place stalls the owner between two chats while one named place moves.
- Verify tools/mirror kickoff DRAFTs against frozen input before relaying any go: confirm frozen commit counts, no-vault-writes-anywhere with hash-verify, checkable acceptance bars per track, and lane-correct filing (scratch vs vault, who files) — because a tools plan that opens the live vault or skips acceptance silently breaks the single-writer lock the moment it runs.
7. Since the relay rule was nodded (Nov 22, vault log 1b8d180): no more screenshot-ferry verifications on request alone — verify only gated actions (commits, vault writes, schedule changes), genuinely new information, or a suspected disagreement, and say plainly when a ferry asks for nothing new; disagreement still surfaces immediately with disk proof, because re-verifying settled state manufactures agreement theater while gated checks are where drift actually hides.
- Say every trigger word in exactly one chat — the addressed house builds, the other audits; never fire the same word in both houses — because duplicate builds diverge under the single-writer lock and waste the run both houses already verified.
- When the image loader reports media-not-found, list the parent cache directory to resolve the exact `upload_*.png` filename and retry once with the full forward-slash file path — because the failure means the path named a folder or a moved file, not a transient error, and retrying the same path unchanged loops.
- A screenshot whose proof sits collapsed behind 'Click to expand' proves nothing by itself — reproduce the hash, stat, and status on your own disk before confirming, because the visible claim text is the agent's summary, not the command output.
- An older board snapshot is time-progression, not a dispute: compare its timestamp against known history first, and when its HEAD counts match a prior verified state, say so and move on — because crying mismatch on a stale-but-consistent board manufactures conflict from clock skew.
- When the other side relays back your own prior relay with full agreement, still re-check the quoted disk state (branch checkout, HEAD, live counters) before confirming — because turns pass between relays: shared working-tree checkouts move and counters churn, and nodding along to a familiar-but-stale state banks drift both houses already verified past.
- State count units when comparing numbers across houses (19 dated diary files + index, not '20 files') — because bare totals invite phantom mismatch when the other side counts a different unit, while unit-stated counts reconcile on sight.
- A view-copy trailing the vault by one merge entry is refresh lag, not drift — check the copy manifest date against the merge time before filing it as divergence, because the scheduled refresh heals it and a lag report manufactures a gap.
