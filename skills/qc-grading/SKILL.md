---
name: qc-grading
description: Use when grading video quality — hooks, mids, audits.
version: 1.0.0
author: Neohelper
license: MIT
---

# QC Grading (any video, any duration, any subject)

## When to Use

Grade a clip or long video before shipping: hook frame, mid frame,
end frame, or dense per-N-second sweeps. Works for Shorts, long-form,
any subject (people, product, gameplay, montage).

## Procedure

1. Pick the mode by duration: under 90s → hook (t=1) + mid (dur/2)
   + end (dur-1). Over 90s → hook + end + one frame per 15s.
   Over 10min → hook + end + one frame per 60s plus any flagged
   chapter boundaries.
2. Run `scripts/qc_probe.py --video <path> --mode <short|long|sweep>`.
   It writes frames + `qc_report.json` (face boxes/scores,
   sharpness, brightness). Unreadable input exits non-zero with a
   `QC-PROBE-FAIL` line instead of a traceback. Machine pre-check
   for renders: `vendor/reelforge-qc/clip_qc_wrap.py <slug> [--only
   <mid>]` runs the 1fps strip gate (blank/frozen/low-contrast)
   after render and writes `strip-qc.json` — fail blocks shipping.
3. Grade each frame against the owner bar: whole faces (or whole
   subject for non-people: product readable, gameplay HUD intact),
   whole burned-in text, no blur below threshold, no empty frame,
   no backs unless the action reads, no edge slivers of people.
4. For stitched pairs: ALWAYS instruct the grader to ignore the
   center seam and judge outer edges only.
4b. For style A/B (two renders of the same clip): build side-by-side
   pairs at identical timestamps (hook t≈1 + mid) with PIL paste and
   a divider — never ffmpeg tile. Label sides neutrally (LEFT/RIGHT,
   never the style names) and ask per-item verdicts (reads faster /
   premium feel / clipping) so the grader compares presentation, not
   content. Sample mids inside caption chunks, never on chunk edges.
   Ship a challenger only on readability wins; a trust-feel win alone
   keeps the incumbent.
5. Verdict per clip: PASS only if hook AND mid pass. Fails get a
   defect class (face-cut, text-cut, empty, blur, backs, sliver,
   baked-subs, graphic) + the fix pattern it maps to.
6. Log verdicts append-only to the campaign grade file; never
   overwrite — history is the audit trail.

## Pitfalls

- Vision models flag stitching seams as cuts — the seam disclaimer
  in step 4 is mandatory, not optional.
- A still mid-phrase caption is not a defect (video moves on);
  fail only text cut by frame edges.
- Blinking eyes in one frame are motion, not a defect — fail only
  persistent blur/softness across seconds.
- Face gates: 0.5 for crop decisions (load-bearing), 0.3 minimum
  for text-placement probes with crowd veto kept. Never lower the
  crop gate to pass a grade.
- Empty frames at fades/transitions (first/last 0.5s) don't fail
  content frames — grade t=1 and dur-1, not t=0.
- Probe frames are evidence, not verdicts: metrics filter, the bar
  decides. Borderline frames always get an owner-bar read.
- Stills prove no-regression, never motion improvement: a before/after
  still pair that both pass says the change broke nothing, not that an
  ease/pop/overshoot feels better. Motion claims need frame sequences
  across the move or owner eyes on playback — without either, report
  feel unverified and let the owner decide.

## Verification

- Every PASS clip's file must exist on disk, exceed 1MB, and probe
  a sane duration before it counts.
- Re-grade after ANY render (new visual, new composition, new text
  positions) — caches strand old frames.
- Validate the probe itself before trusting a batch: assert the
  report schema (required keys, score ranges), confirm one known
  face frame scores a box, and confirm unreadable input exits
  non-zero with a one-line reason instead of a traceback. Every
  automated metric earns trust against ground-truth fixtures first:
  a black video must FAIL the blank check, a still-image video must
  FAIL the frozen check, a real clip must PASS — and thresholds must
  match the actual pixel range (limited-range black reads ~16, not
  0). When ffmpeg numbers look wrong, check which stream they came
  from: stats print to stderr, not stdout.
