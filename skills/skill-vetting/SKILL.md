---
name: skill-vetting
description: "Vet third-party agent skills before installing them."
version: 1.0.0
author: Neohelper
license: MIT
platforms: [windows, linux, macos]
metadata:
  hermes:
    tags: [Skills, Security, Approvals]
    related_skills: [hermes-mcp-setup, memory-pending-triage]
---

# Skill Vetting

Evaluate an external agent skill (SKILL.md packs, MCP servers, ClawHub/hub installs) BEFORE it lands in this setup. The procedure is recon, reputation, static scan, then a fit verdict. Nothing installs until the verdict is approved.

## When to Use

- Owner asks whether to install, set up, or trust a third-party skill, scanner, MCP server, or agent extension.
- A new external tool, pack, or skill is proposed for either agent's setup.
- An installed skill needs a safety re-check after an update.

## Procedure

1. Recon first, install nothing: fetch repo metadata, README, install steps, license, language, requirements, recent activity. Clone shallow into scratch only when files must be read.
2. Web reputation: official docs, CVEs against the scanner itself, published bypasses, false-positive reports. A scanner with known bypasses is advisory only, weighed with provenance and review.
3. Static scan only (`--no-llm` or equivalent): free, needs no keys, works offline, sends nothing anywhere. Pin the scanner version AND its interpreter — fast-moving scanners break baselines and wheels lag new interpreters.
4. Trial scan one already-installed skill and demand a steady verdict across two runs before trusting the tool at all.
5. Fit verdict with conditions: install, install-with-conditions, or skip. Conditions that recur: static-only default, LLM passes only for public content on explicit request, never scan private vault content with a hosted model, never execute scan targets, never register the scanner as a server without sandboxing it.
6. House-rules fit gate for this setup: commercial use allowed (non-commercial licenses fail), no paid APIs in our path (free-tier keys are fine, metered services are out), no agent lock-in (Claude-packaged tools count only when they run standalone). Order installs by pipeline gap, largest first.
7. Report one item per candidate with the same fields every time: what it is, stars/forks, activity, license, technical fit, verdict plus one-line why, integration path when kept. Rate 1-10 on benefit when the owner asks for ratings.
8. First real use after install is a sweep of already-installed skills, reported with scores AND findings. Sweep one skill per invocation — `skillspector scan "<skillpath>" --no-llm --format json` — and record score, severity, verdict, finding codes, and coverage per skill; detail only score above 20 or HIGH/CRITICAL hits at their cited source lines.

## Local install (this setup)

- SkillSpector v2.13.7 installed via `uv tool install --python 3.13 git+https://github.com/NVIDIA/SkillSpector.git@…` at `~/.local/bin/skillspector` (use full quoted path `C:/Users/user/.local/bin/skillspector` on Windows; that dir is not on PATH). Interpreter minor 3.12 or 3.13 both work — verified tool venv 3.12.6 with YARA 4.5.4 loading; 3.14/3.15 lack YARA wheels. Static-only, trial scan steady 0/100 SAFE across two runs, independent isolation check CLEAN. Neocoder keeps a separate per-side copy.

## Pitfalls

- Read the findings, never trust the score — a legitimate key sent to its own maker's endpoint scores as exfiltration, and excluded paths (dotfiles, venv, node_modules) can hide malware behind a SAFE score, because the number aggregates patterns it cannot understand.
- Parking a keeper into a skill requires a residency check first — grep the target skill for the fact before patching, because duplicating instance-specific paths into a generic skill pollutes it for every future session.
- A scanner is one gate, not the gate — it complements sandboxing, egress limits, and owner approval, because static analysis cannot see runtime second stages or non-English content.
- On Windows redirect stdout instead of using the file-output flag — the flag is rejected on this platform, so write reports with shell redirection outside the scan target.
- Exit 1 means findings were reported, not that the tool broke — exit 0 is clean, exit 2 is flag misuse; read the JSON before retrying.
- Treat partial coverage with an evasion-coded finding as a parser cap first — large references hit parse limits and the remediation text itself says incomplete analysis is not proof of evasion, so check the ledger entry, rerun, and read the cited lines before escalating.
- Confirm docs-shaped hits at source before verdict — installer `curl | bash` lines, `sudo` workarounds, credential-path docs, unpinned `npx` examples, list-form `subprocess` in tests, and intended API `curl` calls all score as attack patterns by keyword, so open the cited file and lines and call it benign only when the context is documentation or intended function.
- Pin versions on both sides of a new tool — the scanner commit AND the interpreter minor — because a moving scanner plus a moving interpreter produces failures neither side documents.
