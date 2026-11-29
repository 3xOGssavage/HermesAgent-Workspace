# Candidate-list research (fresh, non-mirror rosters)

Use when the roster must be built from scratch — award nominees, SOTY winners, best-of lists — instead of mirroring a prior batch. Produces a verified, de-duplicated URL list ready for `references/batch-bootstrap.md` freezing.

1. Harvest names from listing pages (year/nominee indexes) with an extract pass queried for names plus URLs — listing cards are often JS-rendered, so expect names without hrefs and treat every extracted URL as unverified.
2. Resolve each name to its canonical site URL with one targeted search per name; prefer the studio's own profile page (most-awarded lists carry per-studio SOTY counts, which double as claim citations).
3. Liveness-sweep every resolved URL with the same curl method as batch-bootstrap; keep 200s, flag 403/429 as browser-decides walls, drop DNS-dead (000 after full timeout).
4. Diff survivors against the covered-URL inventory (grep all prior rosters) and drop anything already swept — re-capturing a covered site burns a cycle for zero new evidence.
5. If short of the target count, sweep winner-profile pages and recent SOTM/SOTD indexes for the next tier; record every rejected candidate under Backups with its reason (dead, unknown URL, already covered).
6. Freeze only after the list is all-new, all-alive-or-walled, and counted — the roster header carries the research date and source pages so a later session can audit it.
