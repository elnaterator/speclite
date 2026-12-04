# Roadmap

speclite dogfoods itself. Items below track speclite's own development.

Status suffix: _(none)_=backlog, ` - PLANNED`, ` - WIP`, ` - BUILT`, ` - SHIPPED`.

Conventions: deeper research lives in `research/` (one article per topic); items link to it
and stay concise. Every item updates docs (README, `docs/INSTALL.md`, `CLAUDE.md`) as part of
its own scope.

| Suffix | Meaning |
|--------|---------|
| _(none)_ | backlog — not started |
| ` - PLANNED` | a plan exists in `specs/lite/` |
| ` - WIP` | implementation started (branch checked out) |
| ` - BUILT` | code complete, ready to commit |
| ` - SHIPPED` | committed, pushed, PR open |

## 001 init skill - SHIPPED

Create `specs/lite/` with roadmap + plan template. Idempotent.

## 002 plan skill - SHIPPED

Pick next backlog item, branch, write plan from template, mark PLANNED.

## 003 build skill - SHIPPED

Build the current branch's plan; mark WIP then BUILT.

## 004 ship skill - SHIPPED

Plan-completeness check, commit (reuse git-helper/caveman-commit), push, open PR via gh/bkt.

## 005 Add rules template and always follow rules - SHIPPED

Should have a markdown file next to roadmap.md and plan-template.md, it is always read when doing speclite prompts, it overrides any speclite instructions, could have things like always use caveman ultra skill, or always use spec driven development, etc. Should be created on init with standard, very simple template, but customizable per project. All skills must read this file first and prioritize instructions there.

## 006 loop modes — speclite-run dispatcher + auto-loop hook - SHIPPED

`speclite-run` skill = state-machine dispatcher: read roadmap status (single source of
truth), pick next step (init/plan/build/ship), invoke that skill. A Stop hook (bash)
re-triggers `speclite-run` while a loop mode is set, until the roadmap is all
`SHIPPED` or a pause-gate is hit. Mode set via `.mode` file (`/speclite-mode default|semi-auto|full-auto`). No binary —
bash + markdown only. Must respect existing pause gates and STOP before commit/PR
(irreversible, outward-facing).

## 007 Add cursor plugin scaffolding - SHIPPED

Should have needed manifests, adjustments to work as a cursor plugin. Research <https://cursor.com/docs/plugins#creating-plugins>, and <https://github.com/cursor/plugin-template>, base your updates on docs and latest instructions.

## 008 Make easy to install with good instructions - SHIPPED

I want to ensure the all claude or cursor users who find my repo can easy get this plugin installed and up and running. Readme should focus on the user quickly getting up and running, packaging and manifests should be updated properly, focused on any user, it should be ready for distrubution.  Readme should clearly and concisely catch attention, explain capabilities, then give install instructions, then usage instructions. After that can come deeper dives. Also add separate contributing.md focused on developers contributing. Readme is focused on user.

## 009 Add github copilot / vscode scaffolding - SHIPPED

Should have needed plugin manifests, instructions and scripts to support easy install in vscode for github copilot. Research what is needed for github copilot plugins, compatibility of all features, and bring up any conflicts or issues such as hooks and skills compatibility, etc.

## 010 Support semi-auto and full-auto mode - SHIPPED

Instead of speclite-auto on/off, I want to set speclite-mode default/semi-auto/full-auto. Semi auto should be the equivalent of the loop functionality today: plan + build, halt before commit. Full auto should plan, build, commit including raising PR automatically, halt after PR. Warn the user of risks when setting full auto. Use a `.mode` file, content will be default, semi-auto, full-auto.

## 011 speclite-review skill - SHIPPED

Add a `speclite-review` skill that runs after `speclite-build` and before the commit gate. It reviews the branch diff against the plan's acceptance criteria and the rules, flags drift (missing criteria, scope creep, unverified claims), and writes findings the user can act on. Manual invocation always runs a full review.

When run under a loop mode (`speclite-run` dispatch), review is **conditional, not mandatory** — the dispatcher decides whether a review is needed and **skips it when not**. Decision criteria (review IS needed when any hold): diff touches many files or many lines (configurable threshold); plan has explicit acceptance criteria that aren't all obviously satisfied; changes touch security-sensitive, irreversible, or outward-facing surfaces (auth, secrets, hooks, install/CI, deletes); plan marked high-risk/complex; or rules opt into always-review. Review SKIPPED when: trivial/small diff, docs-only or single-file low-risk change, no acceptance criteria to check. Record the skip decision + reason (transparency, same spirit as `.halt`). By default review reports rather than fixes. Mode-specific handling of a **failed** review: in default/manual it reports to the user; in semi-auto it surfaces to the human (halt before commit); in **full-auto** it proceeds to auto-fix all flagged issues using the review's recommendations, then re-reviews — loop until clean or a bounded retry cap is hit, at which point halt (`.halt`) rather than commit broken work. Keep defensive posture: when review can't determine pass/fail, or fixes don't converge, halt rather than rubber-stamp.

## 012 speclite-status skill - SHIPPED

Add a read-only `speclite-status` skill that prints the current pipeline state at a glance: roadmap items by status (backlog/PLANNED/WIP/BUILT/SHIPPED), current branch + its roadmap item, mode (`.mode`) and any active `.halt`, open PR (via gh) for the branch, and what `speclite-run` would do next (dry-run of the dispatcher — compute the next step without executing it). No writes, no side effects, safe to run anytime. Reads `rules.md` first per convention. Useful as a daily check and to preview the loop before committing to a loop mode.

## 013 usability refactor — clearer names, statuses, vocabulary - SHIPPED

Reduce cognitive load with consistent, obvious naming across speclite. No backwards-compat required (early, single-user). Mechanical renames:

- `system-prompt.md` → `rules.md`
- Status `DONE` → `BUILT`, add terminal `SHIPPED`: backlog → `PLANNED` → `WIP` → `BUILT` → `SHIPPED`
- "autopilot" → "mode" everywhere (hook, halt marker, prose)
- Drop the `R` prefix from the item id — bare number everywhere (roadmap, branch, commit scope)
- `speclite-next` → `speclite-run`, `speclite-implement` → `speclite-build`, `speclite-commit` → `speclite-ship`
Keep `specs/lite/` (no folder move). Rationale, full touch list, and acceptance criteria in the plan.

## 014 Improve agent/skill support for the bkt CLI (Bitbucket) - SHIPPED

Some repos live on Bitbucket Data Center, not GitHub, so PR and repo operations use the `bkt` CLI, not `gh`. Make the relevant skills (e.g. `speclite-status`, `speclite-ship`) bkt-aware so they reliably pick and drive the right tool.

- **Detect when to use bkt vs gh**: prefer `bkt` whenever the remote is Bitbucket (e.g. `git remote -v` shows `bitbucket`) or something in the project docs indicates bitbucket is used, otherwise `gh`. Skills should check the remote rather than assuming GitHub.
- **Know how to use bkt**: cover the common flows — `bkt pr list --mine`, `bkt pr view <id>`, `bkt pr create`, `bkt pr edit <id> --body`, `bkt pr comment`. Note that `bkt pr edit --body` replaces the whole description, and that `--jq` returns JSON-encoded strings (decode before writing back, or the body gets double-escaped).
- **Instruct on basic config issues** (keep guidance very short and concise but clear):
  - `no such host` for DNS or TLS trust wall issues due to running commands in sandbox: add `bkt` to `sandbox.excludedCommands` (claude code) to run it unsandboxed.
  - Auth: `bkt auth status` to check, `bkt auth login https://my.company.local` to (re)authenticate.
- Check more at <https://github.com/avivsinai/bitbucket-cli>

## 015 speclite-roadmap skill - SHIPPED

Skill for shaping the roadmap itself: investigate an idea (research, clarifying questions, overlaps, scope splits), add well-formed items, refine the backlog. Writes findings to `research/`. No ceremony by default — commits straight to trunk, with defensive checks and a `rules.md` opt-out. Never run by the loop. Notes: `research/roadmap-skill.md`.

## 016 CI — installer dry-run + markdown lint - SHIPPED

GitHub Actions on push + PR: `bin/install.js` dry-run for all targets, markdown lint. README badge. Cheap safety net before the installer grows. Background: `research/opensource.md`.

## 017 loop mode everywhere — one brain, native loops on Codex + OpenCode - SHIPPED

Extract the continue/stop decision into one brain script and make every loop driver a thin adapter over it: the Claude-format Stop hook, a Codex-dialect Stop hook, an OpenCode `session.idle` plugin, and a headless driver loop for anything else. Ship Codex as a real plugin (skills + Stop hook, CLI and desktop app) and OpenCode as skills dir + loop plugin. Research + live findings: `research/platforms.md`.

## 018 Kiro support - SHIPPED

Add a `kiro` target on the 017 helper plus Kiro's native Stop-hook loop (CLI 3.0, v3 engine). Verify live. Research, installer layout, and known gaps: `research/kiro.md`.

## 019 Add specs/lite/README.md on init - SHIPPED

`speclite-init` should create a `specs/lite/README.md` with a brief overview of what
speclite is and a link to the repo (<https://github.com/elnaterator/speclite>). Gives any
contributor who browses `specs/lite/` immediate context on the tooling. `rules.md` and
`.mode` are unchanged.

## 020 Version discipline — single version source, bump policy, release tags - SHIPPED

One canonical version (`package.json`) stamped into every plugin manifest, CI check for
drift, `vX.Y.Z` tags. Bump policy for this repo lives in `specs/lite/rules.md`, not in
`speclite-ship`. Notes: `research/version-management.md`.

## 021 Installer install-manifest + version / doctor / update - SHIPPED

Record what each install put where, then add `version`, `doctor [--fix]` (stale or
conflicting copies), and `update` (reinstall what's installed). `speclite-status` shows the
plugin version. Notes: `research/version-management.md`.

## 022 Publish to npm — `npx speclite@latest <cmd>` - SHIPPED

Ship the installer as an npm package so users without the repo run one always-current
command. Release workflow on tag. Add basic update instructions to the `specs/lite/README.md`
that `speclite-init` writes. Notes: `research/version-management.md`.

## 023 Roadmap edits go through a branch + PR by default - SHIPPED

`speclite-roadmap` commits and pushes roadmap edits straight to trunk by default. Roadmap
changes deserve review like any other change: default to a `chore/roadmap-<slug>` branch +
PR, return to trunk afterwards, and make direct-to-trunk the `rules.md` opt-in instead.
Notes: `research/roadmap-skill.md`.

## 024 Installer refreshes stale marketplace registrations - SHIPPED

Reinstalling Codex reused a frozen git marketplace snapshot (stuck at 0.3.0), so `doctor`'s
"reinstall with `--only codex`" fix never worked. Codex now re-registers the marketplace on
every install; Claude re-registers when the registered source differs from the current one.

## 025 Grok Build support

Support xAI's Grok Build (`grok` CLI). It reads Claude-format plugin manifests, skills, and
Stop hooks almost verbatim, so the work is mostly a `grok` installer target (marketplace add +
install with trust + enable, `~/.grok/plugins` fallback), a live check of the loop's Stop
hook, and docs/CI. Notes: `research/grok-build.md`.
