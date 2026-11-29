# Tool verdicts — video production (13 repos, one batch)

Kept only where the free path is real and verified on this box.
Ratings are pipeline benefit 1–10. Install order: strip gate,
AutoClip, OpenFilm spike, motion libs, upload last.

## Keep (9)

- reelforge strip gate + direction lint — vendored to
  `F:/CD/Projects/Clipping/vendor/reelforge-qc/` with wrapper
  `clip_qc_wrap.py`. Proven vs black/frozen/real renders.
  Rating 9. Caveat fixed in port: signalstats prints to stderr;
  limited-range black reads ~16, thresholds adjusted.
- autoclip (artbyjazi, local-first) — highlight finder only;
  isolated venv + faster-whisper under F:/CD/AutoClip, proven
  (3 scored clips, 141s on Ollama). Ollama REMOVED per owner
  decision — LLM call now on the OpenCode Go lane (base
  `https://opencode.ai/inference/go/openai/v1`, key via
  `AUTOCLIP_*_KEY` env per run, zero hits on disk).
  `openai_provider.py` patched to send
  `x-opencode-session` for opencode.ai URLs (Go lane requires
  it) plus a responses-endpoint adapter (`_uses_responses`) for
  responses-only models. Model settled to muse-spark-1.3
  contributor at minimal effort after proof: xhigh and high
  scored zero clips twice (strict prompt + reasoning = reject
  everything; none is rejected by the API), minimal shipped
  two verified proof jobs. Rating 9.
- openfilm 0.4.1 — spike rendered 90s 1080p keyless (NVENC) despite
  Node 22.14 < 22.18 gate. A/B vs HyperFrames completed on a
  6s caption fixture: both render text correctly (an early
  missing-text read was a boundary-sample artifact, not a
  compositor failure). Rule: OpenFilm for NEW motion work,
  HyperFrames stays on the caption pipeline. Rating 8.
- herk-edit-kit (MIT, free path pinned) — 406 cards + SOPs +
  validators. Rating 7. Localize fonts, skip paid defaults.
- openmontage (AGPL) — clip factory + footage corpus patterns.
  Rating 7. Borrow with attribution; copyleft bites only if hosted.
- youtube-automation-agent (MIT) — upload queue + metadata lift.
  Rating 7. OAuth on test channel only; paid providers stay off.
- hyperframes-motion-library (MIT) — 27 overlay templates.
  Rating 6. Docs Chinese-first; few 1080x1920 variants.
- huashu-design (MIT) — thumbnails + text lint. Rating 6.
  Use base skill only, never closed-env image-gen siblings.
- animated-diagrams-skill (Apache) — SVG explainer overlays.
  Rating 5. GSAP free-to-use, do not redistribute as ours.

## Partial (3) — named parts only

- video-use — self-eval QC loop + 12 rules + render/grade scripts.
  Transcription needs paid ElevenLabs: swap local faster-whisper.
  Rating 4.
- anatomy (MIT) — figure PNGs only, never the hot path. Rating 3.
- ai-design-skills (MIT) — copy formulas + web-only type tokens (never captions/thumbnails; no-hyphens never touches speech). Rating 3.

## Skip (1)

- RedInk — CC BY-NC-SA (non-commercial) plus paid image APIs.
  Fails two house rules. Rating 1.

## New vets 2026-11-28 (proof: raw LICENSE + README fetched live this date;
  GitHub REST was rate-limited, so tree counts verified via raw-file HTTP
  checks + repo tree pages instead of the API)
  Re-verified 2026-11-28 ~12:44 UTC: all three repos HTTP 200 live;
  raw LICENSEs re-fetched (MIT alchaincyf / CC0 zhuyansen / MIT CloudAI-X).
  Verdicts CONFIRMED with corrections noted inline.

- huashu-art-motion (alchaincyf, MIT per raw LICENSE, (c) 2026 alchaincyf) —
  KEEP with fence. Same author as huashu-design (v3.5.0 vendored locally);
  sibling, not successor: design = static/interactive design + lint/verify,
  art-motion = code-painted motion (53 style recipe cards, 9 explainer
  grammars, breakdown/qa/film_gate/deliver scripts, long-scroll skeleton).
  Base path is keyless (uv + ffmpeg + Playwright Chromium; SKILL.md pins
  `uv run` + `playwright install chromium`, voice/image only via
  `capabilities.py status`, paid calls need explicit flags). Fence: Huashu
  persona art, Clawd/Mario cameo demos are third-party/persona IP — do not
  redistribute (Met paintings themselves are CC0, redrawn in code).
  CORRECTION 12:44 UTC: no strokes.js/Arphic found anywhere live (grep over
  SKILL.md, brush.js, eras.js, author-norm doc all clean; stroke engine is
  original brush.js). Actual bundled third-party: fonts = OFL 1.1, NOT MIT
  per scripts/engine/lib/fonts/LICENSES.md; three.js vendored with
  THREE_LICENSE.txt. Fence substance stands, attribution corrected.
  Counts live: 36 implemented + 17 research (38-55, incl 敦煌) = 53 cards;
  9 grammar files (t1-t3, y1-y6) confirmed via tree page; engine
  (render.py, scenes/, clips/, demos/, lib/, reference_films/) + gates
  (qa.py, deliver.py, film_gate.py, clip_lint.py, storyboard_lint.py)
  all 200 live. Rating 7.
- awesome-claude-video-skills (zhuyansen) — KEEP AS INDEX ONLY, never install
  from it blind. List itself CC0 1.0 per raw LICENSE; each of the ~564
  entries keeps its own license — vet each pick individually. Value: 10
  categories (frameworks, promo, explainers, editing 69, shorts 73, avatars,
  stories, motion, craft, music) + 2026-10-11 end-to-end test of 16 skills
  (all passed 4/4 checks; explainroo fastest at 2.0 min, hyperframes slowest
  23.5 min). Not-yet-covered leads: explainroo, onetake, remotion-dev/skills,
  digitalsamba/claude-code-video-toolkit, motion-video-kit, guizang,
  iart-ai/motion-skills, vibe-motion/skills. Rating 6 as sourcing index.
  RE-CHECK 12:44 UTC: total still "564 repos" in raw README; category counts
  drifted slightly (98/101/96/68/73/9/38/40 live vs 101/104/98/69/73/9/38/41
  at vet — list refreshes every 8h, expected). Test table live in raw:
  explainroo 2.0 min 4/4, hyperframes 23.5 min 4/4, 16-for-16 pass same
  four checks; LICENSE tail confirms "Each listed project has its own
  license; check it before reuse." INDEX verdict unchanged.
- threejs-skills (CloudAI-X, MIT per raw LICENSE, (c) 2026) — PARTIAL:
  reference docs only. 13 skills pinning three.js r186 + R3F 9.8 + drei 10.7
  + gltf-transform 4.5 with verified examples and Common-Mistakes lists.
  Keyless, no paid APIs, but it is 3D-web knowledge, not a video pipeline —
  use for code-rendered motion segments (three.js/canvas clips) alongside
  OpenFilm/HyperFrames, never as the renderer itself. Rating 4.
  RE-CHECK 12:44 UTC: all 13 SKILL.md raw URLs return 200
  (fundamentals/geometry/materials/lighting/textures/animation/loaders/
  shaders/postprocessing/interaction/performance/react-three-fiber/
  asset-pipeline); pins live in README (r186, three@0.186.1, fiber@9.8.2,
  drei@10.7.9, gltf-transform/cli@4.5.1); zero paid/API-key/account
  mentions in README (grep clean) — keyless confirmed; content is 3D-web
  knowledge (no video renderer), PARTIAL unchanged.
