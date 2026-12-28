# Changelog

Newest first.

- 2026-12-28 — Retired five skills that never loaded since usage logging began: `checker-agent`, `decision-partner`,
  `decision-review`, `diagnose-broken-integration` and `practice-partner` (riley-thinking-skills). `SKILLS.md`, README count
  and marketplace description updated. 13 / 28 / 10 skills.

- 2026-12-28 — Weekly tidy. No mismatches or duplicates in the public repos. riley-coding-skills: `antislop`
  re-synced to v4.1.10 and Anthropic `claude-api` to 719bc4d. 13 / 28 / 15 skills.

- 2026-12-21 — Weekly tidy. Hub README counts riley-coding-skills as 28 and `SKILLS.md` gains a row for
  `antislop-pixel` (vendored 2026-12-18). No duplicates in the repos. riley-coding-skills: `antislop` re-synced
  to v4.1.4 and `windows-agent-shell` to 118c17b. 13 / 28 / 15 skills.

- 2026-12-18 — Retired six skills that never loaded since usage logging began: `competitive-research-report` and
  `stakeholder-deck-builder` (riley-pm-skills), `canadian-financial-modeler`, `chess-coach`, `french-tutor` and
  `reflection-partner` (riley-thinking-skills). `SKILLS.md`, README counts and marketplace descriptions updated. 13 / 27 / 15 skills.

- 2026-12-14 — Weekly tidy. No mismatches or duplicates found. riley-pm-skills: Dean Peters `roadmap-planning`
  re-synced to v0.87. riley-coding-skills: `superpowers` re-synced to v7.1.0 (narrowed `using-superpowers`
  description kept), `antislop` to v4.1.1, `windows-agent-shell` to 50b2873. 15 / 27 / 19 skills.

- 2026-12-07 — Weekly tidy. No mismatches or duplicates found. riley-coding-skills: `antislop` re-synced to
  upstream v4.1.0 and Anthropic `claude-api` to c82f95b. 15 / 27 / 19 skills.

- 2026-11-30 — `self-improve` synced from the saved account copy (updated 2026-11-25): it is now Claude Code
  only, and in the Claude app it leaves "remember this" to the app's built-in memory.

- 2026-11-30 — Weekly tidy. `SKILLS.md` drops the row for the removed `product-manager-skills` (Gene Dai).
  Marketplace descriptions in riley-pm-skills, riley-coding-skills and riley-thinking-skills no longer name
  skills removed on 2026-11-25. riley-coding-skills: `antislop` re-synced to upstream v4.0.1. 15 / 27 / 19 skills.

- 2026-11-25 — Added the `windows-agent-shell` plugin (riley-coding-skills, vendored from phuryn/product-engineering, MIT). 15 / 27 / 19 skills.

- 2026-11-25 — Skills review. Dropped the `pm-skills-digidai` plugin (removed from riley-pm-skills), `code-cowork-handoff` (riley-coding-skills) and the vendored `algorithmic-art`, `brand-guidelines` and `slack-gif-creator` (riley-thinking-skills); updated plugin descriptions and `SKILLS.md`. Rewrote trigger descriptions for chess-coach, decision-partner, visual-output and using-superpowers. 15 / 26 / 19 skills.

- 2026-11-23 — Weekly tidy. riley-pm-skills: Dean Peters skills re-synced to upstream v0.86 (merged).
  riley-coding-skills: `antislop` re-synced to upstream v3.2.32 (merged). A private repo: draft PR to
  remove a duplicate skill backup. Marketplace, README counts and `SKILLS.md` all match; 16 / 27 / 22 skills.

- 2026-11-04 — Weekly tidy. Backfilled the changelog entries below for 2026-10-19 and 2026-10-28. In
  riley-thinking-skills, the `avoid-ai-writing` sensitivity check no longer names a specific employer.
  No duplicate skills found across the four repos; marketplace, README counts and `SKILLS.md` all match.

- 2026-10-28 — README notes that the skills follow the open Agent Skills standard, now at the Agentic AI
  Foundation.

- 2026-10-21 — Dropped the vendored `avoid-ai-writing` plugin. `avoid-ai-writing` is now Riley's own skill
  (blader/humanizer plus his voice profile) inside the `riley-thinking-skills` plugin. 12 plugins.

- 2026-10-19 — `fdd-writer` and `deterministic-logic-spec` moved from riley-pm-skills to a private repo;
  `SKILLS.md` marks them Private and no longer carries employer details. README intro shortened and skill
  counts fixed (16 / 27 / 22). `riley-pm-skills` plugin description updated. `backup-claude-setup` synced
  with the saved copy. README no longer links the agent-eval-harness repo (now private).

- 2026-10-15 — Routine backups (`routines/`) and `scripts/format_routines.py` moved to a private repo.
  `backup-claude-setup` now writes routines there and only settings here. Routine prompts describe which
  personal sources Claude reads, so they no longer belong in a public repo.

- 2026-10-14 — `SKILLS.md` now lists `diagram-design` under Creative & design.

- 2026-10-14 — Hub `riley-thinking-skills` blurb now lists `visual-output`. Weekly Review no longer flags
  `riley-context` as missing from GitHub (it is account-only by design).

- 2026-10-14 — The marketplace now sources the `diagram-design` plugin (Cathryn Lavery's
  diagram-design, vendored in the thinking repo), so the hub covers all 13 plugins. Weekly Review's
  chat step now loads the past-chat tools by name before giving up, with a memory-store fallback;
  `routines/weekly-review.json` updated to match. Bumped the marketplace to 2.5.0.

- 2026-10-08 — Weekly Review now checks the three skills saved in the Claude app as fixed copies
  (`self-improve`, `backup-setup`, `avoid-ai-writing`) against their repo versions and flags drift;
  `routines/weekly-review.json` updated to match. In the app, 15 standalone duplicates of plugin
  skills were removed, so the plugin versions are the only ones left.

- 2026-10-07 — Routines backup refreshed. Added `weekly-review.json` and
  `weekly-skills-marketplace-check.json`. Four routines no longer on the account moved to
  `routines/retired/` with their state files and docs (chess review, First Light Brief /
  Throughline, weekly rollup, weekly task review). The two shared-expenses routines are
  deliberately not backed up in this public repo.

- 2026-10-07 — `SKILLS.md` now covers all 69 skills: added rows for `context-engineering-advisor`,
  `vibe-design-loop`, `visual-output`, and `code-cowork-handoff`.

- 2026-10-07 — The marketplace now sources the `riley-coding-skills` plugin (`code-cowork-handoff`,
  `vibe-design-loop`) from the coding repo, so the hub covers all 12 plugins. README counts corrected
  to 12 plugins and 21 thinking skills. Bumped the marketplace to 2.4.0.

- 2026-09-29 — Added `scripts/sync-claude-setup.ps1` (Windows) and `.sh` (Mac/Linux). One pasted
  line copies the `## Learnings` section of `config/global-learnings.md` into `~/.claude/CLAUDE.md` and
  installs a SessionStart hook that re-syncs every local session, so new learnings need no manual steps.
  `self-improve` now treats the repo file as the source of truth and never hands over multi-step terminal
  walkthroughs: it does the work itself or gives one line for the machine's OS.

- 2026-09-23 — Added `SKILLS.md`, a cheat sheet of all 66 skills grouped by task, with kind and trigger
  phrases. The review behind it found four gaps, now fixed: five account-only skills published to the
  domain repos (`fdd-writer` and `deterministic-logic-spec` to pm; `checker-agent`,
  `diagnose-broken-integration`, and vendored `avoid-ai-writing` to thinking; `riley-context` stays
  account-only because it holds personal details); the marketplace now sources the `antislop` and
  `avoid-ai-writing` plugins; README counts corrected to 18 / 25 / 20. Bumped the marketplace to 2.3.0.

- 2026-09-12 — Added `self-improve` under `control-plane/`: a global, cross-project
  version of the "reflecting plugin appends lessons to CLAUDE.md" pattern. Unlike a
  per-project version, a single global memory file is loaded unconditionally into
  *every* session regardless of relevance, so this skill classifies each lesson first —
  a universal preference goes to `~/.claude/CLAUDE.md` (mirrored here as
  `config/global-learnings.md` for diff/rollback), a pattern that's recurred in a
  domain gets promoted into a real skill instead (via `skill-creator` /
  `publish-skill-to-github`, so it only loads when relevant), and a project-specific
  fact is left alone in that project's own `CLAUDE.md`. Bumped the marketplace to
  2.2.0.

- 2026-09-12 — Set up the *Weekly Chess.com Review* routine (Mondays, fresh session) and backed
  it up to `routines/chess-weekly-review.json`. It pulls the last 7 days of games from Chess.com's
  public API, analyzes them with the `chess-coach` skill, draws hand-authored SVG board diagrams
  of the week's key mistake and its fix, and publishes the write-up as a styled HTML Artifact.
  Added `routines/chess-weekly-review-artifact.json` to hold the current artifact URL — the routine
  reads it (via this repo's public raw URL) at the start of each run and republishes to the same
  URL, so the link stays stable across weeks instead of a new artifact appearing every Monday.

- 2026-09-12 — Added `config/mcp-servers.baseline.json` and documented two personal-account MCP
  servers in `config/README.md`: `chess` ([pab1it0/chess-mcp](https://github.com/pab1it0/chess-mcp),
  Docker-only, no auth) and `whatsapp` ([lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp),
  QR-scan auth + a locally-running Go bridge). These are live tools rather than prompts, so they're
  wired in via Claude Code's MCP config (`claude mcp add`) instead of the plugin/skill system.

- 2026-09-02 — **Fixed the plugin install path, which had been broken since the split.** All three domain
  marketplaces declared `"strict": true` while carrying no `.claude-plugin/plugin.json`. That combination
  is invalid (strict:true *requires* a plugin.json; strict:false means the marketplace entry is the whole
  definition), so every `marketplace sync` against them failed. Set to `false` in all three
  — riley-thinking-skills 1.1.1, riley-pm-skills 1.0.1, riley-coding-skills 1.0.1. Separately, the four
  plugins installed on the account were still the **pre-split 17 August packages**: `anthropic-example-skills`
  was serving the old combined `anthropic/` folder (13 skills, including the coding ones), and
  `superpowers` had never been installed at all. Removed and reinstalled from the three domain
  marketplaces — 8 plugins, 51 of 53 skills live. `claude-api` and `claude-academy-guide` still do not
  load: their frontmatter `description` exceeds the ~1024-character limit and both are vendored, so
  fixing them means either a re-vendor against a newer upstream or a documented local patch.

- 2026-08-23 — Made this hub the **control plane** for the whole setup, not just skills. Added
  `routines/` (scheduled triggers backed up as restore-ready JSON, generated by
  `scripts/format_routines.py`), `config/` (a portable, secret-free `settings.json` baseline), and a new
  `backup-claude-setup` skill under `control-plane/` that snapshots routines + settings to this repo and
  restores them. Registered it in `marketplace.json` as the `riley-control-plane` plugin (9 plugins now)
  and bumped the marketplace to 2.1.0. Skills themselves still route to the domain repos via
  `publish-skill-to-github`.

- 2026-08-23 — Split this library into three domain repos. Skills now live in
  [riley-pm-skills](https://github.com/rileytrottier23/riley-pm-skills) (16),
  [riley-coding-skills](https://github.com/rileytrottier23/riley-coding-skills) (19), and
  [riley-thinking-skills](https://github.com/rileytrottier23/riley-thinking-skills) (17). Removed the
  in-repo skill folders (`pm/`, `personal/`, `anthropic/`, `third-party/`); full pre-split history
  remains in git. Rewrote `marketplace.json` as an **aggregator** that sources all 8 plugins from the
  three repos, so the existing `riley-claude-skills` marketplace keeps working as a combined hub
  (`/plugin marketplace update` to pick it up).
- 2026-08-23 — Added `third-party/obra-superpowers`. 48 skills total.
- 2026-08-23 — Added `third-party/obra-elements-of-style`, vendored from obra@05fc4f0. 34 skills total.
- 2026-08-22 — Added `personal/publish-skill-to-github`. 33 skills total.
