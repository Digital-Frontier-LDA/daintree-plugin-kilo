# Kilo — Daintree agent plugin

Registers the **Kilo Code CLI** (`kilo`) as a named, launchable agent in
Daintree.

Kilo is the standalone terminal agent published by [Kilo-Org](https://github.com/Kilo-Org/kilocode)
as `@kilocode/cli`. It is **built on OpenCode** but is **not** the built-in
`opencode` Daintree agent — it is its own package and CLI, so it gets its own
agent id (`kilo`).

## What it does

Adds one agent to Daintree's app-wide roster:

- **id / name:** `kilo` / `Kilo`
- **command:** `kilo` (no-prompt launch = the full interactive TUI)
- **install:** `npm install -g @kilocode/cli` (the plugin records this as
  metadata; it does not install it)
- **icon:** `icons/kilo.svg` (an original "K", tinted by the host),
  color `#FAF74F` (Kilo's brand yellow)

### Prompt forms

Daintree appends the prompt form after the agent's own args/settings, so the
`run` subcommand is placed with an explicit
`subcommand { name: "run", replaces: "run" }`. The prompt is always a whole
`{prompt}` token placed **after `--`** (never `--prompt={prompt}`), so Kilo reads
it as a literal, not an option.

| launch | effective argv | caveat |
|---|---|---|
| no prompt | `kilo` | full interactive TUI (TuiThreadCommand) |
| interactive | `kilo run --interactive -- <prompt>` | _(none — held: split-footer queues `initialInput`; see EVIDENCE A4)_ |
| headless | `kilo run -- <prompt>` | `exits-after-reply` (one-shot) |

Kilo's CLI shape is pinned from `Kilo-Org/kilocode@7.8.40 @ c0b44ac0`:
`packages/opencode/src/cli/cmd/run.ts` (plain run, `--interactive` split-footer,
literal tokens after `--`) and `cli/cmd/tui.ts` (`TuiThreadCommand` = default
full TUI). See `EVIDENCE.md` for the exact line pins.

**Caller flags:** Daintree 0.54.0 appends `agent.launch`-caller flags *after* the
prompt form, i.e. behind the `--`, so they reach `kilo` as positionals. This
manifest declares **no** `launchMcp`, so the `--` is legal. The interactive route
is intended as a flags-only ready-TUI followed by a separate prompt; the headless
controlled route is held (see `EVIDENCE.md`, "corrected initialPromptForm").

## Scope

**User scope (app-wide).** `contributes.agents` mirrors into the shared pty-host
across every project, so Daintree only accepts it at user scope
(`electron/schemas/plugin/validation/scope.ts:27-29,65-72`). The manifest omits
`scope` (defaults to `"user"`), so this installs to `~/.daintree/plugins/` and
Kilo appears in the agent list for **all** projects.

**Reviewed floor:** `engines.daintree >=0.54.0`, matching the `65dbea3a` schema
the manifest's `$schema` pins (see `EVIDENCE.md`, "Manifest pinning and
reviewed floor").

## Surface

- **Package surface** (packaged): `plugin.json`, `icons/kilo.svg`, `README.md`.
- **Authoring surface** (`.dntrignore`d, not packaged): `EVIDENCE.md`,
  `fixtures/v1/*.json`.

The plugin is fully **declarative** — one `contributes.agents` entry and one
capability (`agent:register`). No `main`, no `dist/`, no runtime code, no
`launchMcp`, no `permissionBypassArgs`, no provider config, no `detection`/`resume`
(unproven, so omitted), no cancellation hook (cancellation belongs to the owned
PTY).

## State: static and held (no live verification here)

This candidate has **not** been installed, activated, or run. The Kilo CLI
install (`npm install -g @kilocode/cli` → `kilo`, expect 7.8.40) and the
Daintree activation (user-scope package into `~/.daintree/plugins/`, reload,
`kilo` appears in the app-wide agent list) are **held** steps for a
pre-provisioned host; see `EVIDENCE.md` acceptance matrix A1–A8 for what each
must prove. No SDK, CLI, runtime, or interpreter was run in authoring this
package.

## Verification: pre-provisioned digest-verified SDK dry-run

From the **package cwd** (the package root, where the manifest, SVG, and README
live), run the pre-provisioned, digest-verified Daintree SDK CLI:

```bash
"$VERIFIED_SDK_CLI" package --skip-build --dry-run --verbose
```

- `--skip-build` — the plugin is fully declarative; nothing is built, and no
  `npx` package is fetched, moved, or installed.
- `--dry-run` — the pack is planned and validated only; no ZIP is produced or
  published.
- `--verbose` — the package surface is listed so the expectation can be
  checked: exactly `plugin.json` (manifest), `icons/kilo.svg` (SVG), and
  `README.md`; `fixtures/` and `EVIDENCE.md` are excluded by `.dntrignore`.

## What this is not yet proven (see EVIDENCE.md)

- Live `kilo` behaviors (A1–A6) need a real Linux host with Node + `kilo` on
  `PATH` — none were verified here.
- `detection` and `resume` (A7, A8) are omitted until Kilo has a pinned, proven
  probe / session-resume command.
- The interactive "ready-TUI then separate prompt" and the held headless route
  (caller flags after `--`) are recorded as held, not live-verified.
