---
name: simple-terminal-formatting
description: Use when formatting replies for Soham in plain terminal.
version: 1.0.0
author: Neohelper
license: MIT
platforms: [windows, linux, macos]
metadata:
  hermes:
    tags: [formatting, terminal, readability]
---

# Simple Terminal Formatting for Soham

Soham says he is not a coder or programmer. Lead with the outcome in everyday words. When he supplies a goal, own the research and routine decisions within scope; do not hand him a coding task, ask him to source a technical file, or make him relay implementation. Ask for a decision only when his permission or judgment actually changes risk, cost, privacy, or the outcome. If safe execution is blocked, explain what remains unproven and what was left untouched without implying he must fix it. Explain any essential shorthand in plain words each time. Plain terminal does NOT render Markdown: use blank lines and indentation instead of markup for structure.

## When to Use

Every reply to Soham. Any summary, comparison, inventory, or status. Load before long answers so boxes stay lined up.

## Always-on rules

- Default to short labeled sections with blank lines for explanations, how-tos, and single-item updates. Use tables without being asked when alignment helps a comparison, inventory, or multi-item status. When the owner asks for structured or tabular output, use bordered ASCII tables.
- Keep tables small with short cells; split by topic before widening. Use full width only when the owner requests it or the cells fit cleanly on his screen. If rows still wrap after splitting, use numbered blocks for that reply — a table that wraps no longer aligns.
- When past format directives conflict, keep the newest explicit instruction, not both.
- When a table ships misaligned, rebuild it with script-checked widths and shorter cells, ideally split into small topic boxes — never resend a hand-aligned fix. When the script builds border lines, derive the joint positions from the header row's pipe columns and re-stamp every border from those joints — a bar drawn at a fixed width drifts off the content columns.
- Never retype a script-verified table into chat; paste the checked file content verbatim — retyping reintroduces the misalignment the script just removed. Verify cells end on word boundaries too, not just equal line lengths — equal width with mid-word cuts still ships unreadable.
- If the owner says 'show me here', paste the content in chat in the most wrap-proof shape, not the file path again.
- For 100+ item listings (pending queues, full inventories), never dump every row: show a grouped count table plus conflicts, duplicates, stale items, and a suggested batch order; full rows only on request. See references/large-list-reviews.md.
- When the owner says short and simple, compress to one takeaway plus labeled lines, no boxes unless asked.
- When the owner rejects a process label (says they do not want to know what X means), drop that label for good: never re-introduce it, never explain it again, translate to outcome language (what is done, what needs you) — because re-explaining a rejected label reads as ignoring a direct order.
- When the owner vetoes a whole topic (says they do not know and do not want to know about X), drop the topic entirely until they ask: never list it in next steps, never offer it as a choice, never count it in progress — because every re-mention forces a fresh rejection and stalls the goal.
- When the owner repeats "so what now" without picking a next step, answer with one next action only plus one-line safe state — never the full board, never re-offer vetoed topics — because a wall of options stalls a non-coder while one tap moves.
- Pad the left column so every pipe lines up vertically in monospace.
- ASCII only for boxes: plus, dash, pipe, equals. Never Unicode box drawing, it misaligns on some fonts.
- Semantic color is extra, structure is the base: purple for labels, green for pass and code, orange for actions and why it matters, white for story. Logs and files strip color, so the text must read fine without it.
- One idea per line. Leave a blank line before and after each box.
- Match reply length to the weight of the ask: a one-line question gets a one-line answer, finished work gets a short report of what changed, what is verified, and what is left, never a replay of the whole process. No filler openers, no restating the request, no re-summarizing what was already said.
- Write paths the way the owner reads them: native form with forward slashes (F:/CD/Projects), never spelled-out letter by letter and never backslash-escaped, because the spelled form is unreadable to a non-coder.
- When asked how much is done or what is left, refresh the current project's decisive artifacts and counts in the same turn. Lead with what is verified, what remains in order, and one next action. Tie any fraction to a named outcome; checkpoint count is not a percentage of effort or of an open-ended goal. Check vault state, pending counts and box sizes only when the question is about them, because unrelated measurements slow the answer without verifying the project.

## Procedure

1. Pick sections or tables using the rules above. In labeled blocks, keep one item per block with the same field order.
2. Shorten every cell first: cut filler, keep paths and versions exact.
3. Pad topic column to equal width, then pipes, then plus-dash borders with equals row under header.
4. Generate boxes programmatically via script (pad cells with ljust from max cell width, derive borders from those widths, assert every line has identical length) then paste the script output verbatim; a box that looks aligned in your head still ships broken when one cell overflows. Never hand-align and send, never retype a verified box.
5. Action tables always ship with a matching copy-paste command block in the same order: the table carries ID, DO, plain-words WHAT, and plain-words WHY; the block below carries the exact slash command per row, top to bottom, so the owner clicks without translating the table into commands.
6. Add a one-line takeaway above or below: Verdict, Result, Next move.
- When a decision is needed, ask it as an MCQ: each question with 2-4 labeled choices, recommended option first, never a bare open question. The owner decides fastest by picking, not by composing. Tool constraint: clarify choices are plain strings, one per choice — structured choice objects are rejected, so keep labels short and put detail in the question text. If the owner skips the card twice without picking, fall back to plain-text numbered picks in chat with a one-line plain-words description per number ("1. Sunday backup note — reply like 1 3, or all, or none") and continue — because a third identical card stalls a non-coder while one line of numbers moves. When the owner then asks "what number?" or says it is not enough info, read the full verbatim content from disk word for word before any recommendation — because a shortened WHY hides the exact words a non-coder must judge.

## Pitfalls

- Never emit markdown bold, headings, or fences in chat; they print as literal characters and hurt scanning.
- Never use Unicode borders for alignment; fallback fonts break the columns.
- Never rely on color alone; piped output loses it, so labels and ticks must carry meaning.
- Never re-present a listing from chat memory or a screenshot-transcribed ID; re-run the live query first so IDs and state are current, because one misread char breaks resume/rename and stale copies miss new rows. This covers your own environment too: run pwd before claiming which directory you are in, because the session-start snapshot goes stale and asserting the wrong folder destroys trust.
- When the owner says they did not understand, lead with the plain-words re-explanation first and ask second: never answer confusion with the same jargon restated as choices, because picking between unclear options is guessing, not deciding.
- When the owner says a summary is not enough info on what a pending item is, read the full verbatim content from disk and give it word for word before any recommendation — because a shortened WHY hides the exact words the owner must judge, and only the full text lets a non-coder decide.
- Never answer confusion with internal machinery (queue counts, batch names, click totals, color words): lead with outcome only (what is done, what is safe, what needs one tap) and keep the machinery in the table below — because a non-coder cannot verify machinery, only outcomes.
- When two copies of one folder exist, report HEADs as short hash plus message plus clean/dirty plus remote on both paths in the same turn — because quoting one HEAD alone repeats the wrong-copy audit error the next session inherits.
