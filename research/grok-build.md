# Grok Build support research

Backs roadmap item 025. Researched Dec 2026 against the official source tree
[xai-org/grok-build](https://github.com/xai-org/grok-build) (`SOURCE_REV`
`559751fdcec02d413e4c57c8832ab275e4f44980`) and its shipped user guide
(`crates/codegen/xai-grok-pager/docs/user-guide/`, mirrored at docs.x.ai/build). Not yet
live-verified against a `grok` binary.

## What Grok Build is

xAI's terminal coding agent (`grok` CLI/TUI, Rust, Apache-2.0). Interactive TUI, headless
(`grok -p`), and ACP for editors. Installed via `curl -fsSL https://x.ai/cli/install.sh | bash`.

## Compatibility findings — Grok is largely Claude-plugin compatible

### Skills

- `SKILL.md` dirs with YAML frontmatter (`name`, `description`, plus `allowed-tools`,
  `argument-hint`, `user-invocable`, `disable-model-invocation`). Same shape as speclite's.
- Discovery: `./.grok/skills/`, `<repo>/.grok/skills/`, `~/.grok/skills/`, plus
  `.agents/skills/` at each tier, plus Claude (`~/.claude/skills/`, `./.claude/skills/`) and
  Cursor compat dirs. Dedup by name, higher priority wins.
- Plugin skills appear in the slash menu; ambiguous names qualify as `/<plugin>:<skill>`.

### Plugins + marketplace

- `grok plugin marketplace add <owner/repo | git-url | ./path>` then
  `grok plugin install <name> --trust`. Without `--trust` it prints a warning and stops.
- Marketplace index: reads `.grok-plugin/marketplace.json`, **and accepts
  `.claude-plugin/marketplace.json` / `.claude-plugin/plugin.json` equivalents** — speclite's
  existing manifests should be read verbatim (as with Copilot CLI).
- Plugin layout: `skills/`, `commands/`, `agents/`, `hooks/hooks.json`, `.mcp.json`;
  optional `plugin.json`. Matches speclite's repo layout.
- **Plugins stay off until enabled** (`[plugins].enabled` in `~/.grok/config.toml`, or
  Space in the Plugins tab). Hooks/MCP stay inactive until trusted.
- Plugin locations: `~/.grok/plugins/` (user, **auto-trusted**), `.grok/plugins/` (project,
  needs trust), `[plugins].paths`. `.claude/plugins/` equivalents also work.
- Other CLI: `grok plugin list [--json]`, `grok plugin uninstall <name> [--confirm]`,
  `grok plugin update`, `grok plugin marketplace update|remove`, `grok plugin validate`.
- Session-start plugin auto-update exists (unlike Claude's version-bump gate).

### Hooks — Stop

- Plugin `hooks/hooks.json` uses the Claude schema. Env: `GROK_PLUGIN_ROOT`,
  `GROK_PLUGIN_DATA`, and the **`CLAUDE_PLUGIN_ROOT` / `CLAUDE_PLUGIN_DATA` aliases are set** —
  so `"${CLAUDE_PLUGIN_ROOT}"/hooks/mode-stop.sh` should resolve unchanged.
- Stop decision control is documented as Claude Code-compatible:
  `{"decision":"block","reason":…}` keeps the agent working (reason fed as user message);
  `hookSpecificOutput.additionalContext` also continues. `mode-stop.sh` emits both — needs a
  live check that Grok does not double-feed or reject the combined reply (Kiro rejected it).
- Stdin carries `cwd` (plus `workspaceRoot`, `stopHookActive`, `lastAssistantMessage`,
  `reason`). `mode-stop.sh` already parses `cwd`.
- Matcher on `Stop` ignored with a warning — speclite's hooks.json sets none. Good.
- Stop timeout default 600 s. Failures fail open (agent stops) — safe.
- **Per-turn cap: 8 continuations**, then the turn is force-ended with no hook consulted.
  A long full-auto run (plan → build → review → ship, plus review fix attempts) can hit it.
  `.halt` is not written in that case, so the loop simply idles until the next user prompt;
  no corruption, but document it (LOOP.md) and consider whether `speclite-run` needs anything.
- A session-end `Stop` also fires (`reason` `channel_closed`/`shutdown`); its decision is
  ignored. Harmless for speclite.
- Project hooks need folder trust (`/hooks-trust` or `--trust`); plugin hooks need plugin
  trust. Installing under `~/.grok/plugins/` or with `--trust` covers it.

### Headless

- `grok -p "<prompt>"` (headless), `--yolo` / `--permission-mode bypassPermissions`,
  `--max-turns N`. `bin/loop.sh --agent "grok -p"` should work as the fallback driver.

## Gaps in speclite today

1. **No `grok` installer target** in `bin/install.js` `TARGETS` — no detect, install,
   uninstall, `installedPath()`, dry-run behaviour, or install-manifest entry.
2. **Enable + trust step**: a plain marketplace install leaves the plugin disabled and its
   Stop hook untrusted. Installer must pass `--trust` and enable the plugin (or copy into
   auto-trusted `~/.grok/plugins/speclite` as fallback when no `grok` CLI).
3. **Double-load risk**: Grok also scans Claude compat sources (`~/.claude/skills`,
   `.claude/plugins/`). A user with both Claude and Grok installs may see skills twice or the
   Stop hook fire twice. Verify; the loop brain is idempotent but a double block wastes a
   continuation.
4. **Docs**: README platform list, `docs/INSTALL.md`, `docs/LOOP.md` (8-continuation cap,
   trust), CLAUDE.md "What this is", `hooks/hooks.json` description, `bin/loop.sh` examples.
5. **CI**: add `--only grok --dry-run` and `--uninstall --dry-run` to the installer job
   (missing `grok` CLI must be a `warn`, not a `fail`, in dry-run).

## Open questions (resolve in the plan / live test)

- Exact plugin id after install (`speclite` vs `speclite@speclite`) and the enable command
  (`grok plugin enable`? config edit?) — check `grok plugin --help` on a real binary.
- Does Grok accept `mode-stop.sh`'s combined `reason` + `hookSpecificOutput` reply, or is the
  `reason`-only Codex adapter needed (as on Kiro)?
- Is the 8-continuation cap reachable in practice for one roadmap item in full-auto?

## Sources

- <https://github.com/xai-org/grok-build> — README, `docs/user-guide/08-skills.md`,
  `09-plugins.md`, `10-hooks.md`, `14-headless-mode.md`, `05-configuration.md`
- <https://docs.x.ai/build/overview>
