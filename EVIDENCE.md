# Kilo Daintree plugin — evidence (v2, P8)

This file proves every non-obvious choice in `plugin.json` against pinned public
source, keeps the parts that are **not** yet proven in a Linux acceptance matrix,
and records the data-only fixture surface. It is an **authoring/review artifact,
not package surface**: `.dntrignore` keeps it and `fixtures/` out of the packaged
`.dntr`.

## Package vs. authoring surface

- **Package surface** (what a `.dntr` / the plugin registry consumes):
  `plugin.json`, `icons/kilo.svg`, `README.md`.
- **Authoring surface** (`.dntrignore`d, not packaged): `EVIDENCE.md`,
  `fixtures/v1/*.json`.
- `.dntrignore` contents: `fixtures/`, `EVIDENCE.md`.

## Pinned revisions

- Daintree source: `daintree@65dbea3a71e9cf6dc4f312cea5387f400000689e`
  (release 0.54.0). All Daintree file/line pins below are from this tree.
  Immutable manifest schema (what `plugin.json`'s `$schema` pins):
  `https://raw.githubusercontent.com/daintreehq/daintree/65dbea3a71e9cf6dc4f312cea5387f400000689e/schemas/plugin.schema.json`
  — the schema's own `$id` is the `develop`-branch URL; pinning the same path at
  the immutable commit `65dbea3a` makes the reference version-stable.
- Kilo CLI source: `Kilo-Org/kilocode@7.8.40 @ c0b44ac0b63b4c8354db3b36ac0ed19a552ccc56`.
  All Kilo source-line pins below are from this commit.
- Kilo npm tarball (read-only metadata only): `@kilocode/cli@7.8.40`,
  sha256 `d322baed5d7fa40c093a67b6693cfd946a0a6ef5f7db169a0a6ef5f7db169a0342980ab0d3c356`.

## Manifest pinning and reviewed floor

- `plugin.json` declares `"$schema"` pointing at the immutable `65dbea3a` plugin
  schema above. The pinned schema's `properties["$schema"]` is a plain
  `{"type": "string"}`, so the commit-pinned URL is valid.
- `engines.daintree` is `>=0.54.0` — the **reviewed** floor. This manifest is
  reviewed against Daintree 0.54.0 behavior (`contribution-points.md:2421-2426`:
  form args appended after agent args/preset/settings; explicit `subcommand`;
  caller flags land behind the form's `--`), so the floor is declared as
  `>=0.54.0`. The README and this file state the same floor.

## Why user scope (app-wide), not project scope

`contributes.agents` is **refused under project scope** and only accepted under
user scope:

- `electron/schemas/plugin/validation/scope.ts:27-29` — `agents` is listed in
  `PROJECT_SCOPE_UNSCOPED_CONTRIBUTIONS` ("app-wide contributions (mirror into
  the shared pty-host)").
- `electron/schemas/plugin/validation/scope.ts:65-72` — a `scope: "project"`
  manifest carrying `agents` is rejected (`UNSUPPORTED_PROJECT_SCOPE_CONTRIBUTIONS`).
- `docs/plugins/contribution-points.md:2598` — "Project-scoped plugins may not
  declare agents: `contributes.agents` mirrors into the **shared pty-host across
  every project**, so it only accepts the user scope."

Because an app-wide agent roster is exactly what we want (Kilo available in every
project's agent list) and it is *only* valid at user scope, the manifest omits
`scope` (defaults to `"user"`, `electron/schemas/plugin/manifestShape.ts:279`) and
ships to `~/.daintree/plugins/`.

## Why exactly one capability: `agent:register`

- `electron/schemas/plugin/validation/agents.ts:15-31` — declaring
  `contributes.agents` without the `agent:register` capability is
  `CAPABILITY_REQUIRED`, listing `agent:register`.
- `electron/services/plugin/PluginContributionRegistrar.ts:667-686` —
  `registerPluginAgents` is **declarative**: it runs at plugin commit time,
  registers agents into the pty-host, and the doc comment says this is the path
  used "without the plugin ever running" — no `main`, no `dist/`, no runtime code.
- `shared/types/plugin.ts:992-1062` — `BUILT_IN_PLUGIN_CAPABILITIES` is an
  all-or-nothing capability set; `agent:register` is a member (line 1000), so it
  is a legal standalone capability.

## One `contributes.agents` entry, and its exact fields

Schema: `electron/schemas/plugin/agents.ts:676-730` (`AgentContributionSchema`,
`strict: true`). Only declared fields are legal, so every field is justified here:

| field | value | evidence |
|---|---|---|
| `id` | `kilo` | `agents.ts:681` (min 2, `^[a-z0-9][a-z0-9._-]*$`). Reserved-word check `electron/schemas/plugin/validation/agents.ts:132-144` (`isBuiltinAgentId`/`isBuiltinCliName`). `kilo`/`kilocode` are not built-in: `shared/config/agentIds.ts:1-32` (no `kilo`/`kilocode`; only `opencode`), `shared/tools/pty.ts:55-79` (no `kilo`/`kilocode`), `shared/ptyProcessTools.ts:553-564` (`CLI_NAME_BY_AGENT`), and the Daintree launcher list (no `kilo`/`kilocode`). `opencode` *is* a built-in agent id (`agentIds.ts:7`), which is why Kilo must have its own distinct id and must not collide with it. |
| `name` | `Kilo` | `agents.ts:685`. Display name for the roster. |
| `command` | `kilo` | `agents.ts:689-692`. `isSafePluginAgentCommand` (`electron/schemas/plugin/agents.ts:317-331`) requires the first token to be an absolute path, bare command, or a recognized launcher with a binary at index 1. `kilo` is a bare command; the official install is `npm install -g @kilocode/cli`, which puts `kilo` on `PATH` (tarball `package.json` `"bin": { "kilo": ..., "kilocode": ... }`). |
| `packages.npm` | `@kilocode/cli` | `agents.ts:719-721`. Schema `AgentPackagesContributionSchema` (`agents.ts:592-613`) maps `npm`/`pypi` to exact packages. The real package is `@kilocode/cli` (read-only tarball `package.json`, `name: "@kilocode/cli"`, `bin.kilo`). This is metadata only; Daintree does not install it. |
| `executableNames` | `["kilo","kilocode"]` | `agents.ts:722-724`. Both bin names from the tarball `package.json` (`"bin": { "kilo": "kilo", "kilocode": "kilocode" }`). `agents.ts:167-184` enforces they are not already Daintree built-in executable names. |
| `initialPromptForm` | see next section | `agents.ts:725` (`AgentPromptFormSchema` at `agents.ts:651-674`). |
| `color` | `#FAF74F` | `agents.ts:694-698` (`^#[0-9A-Fa-f]{6}$`). This is Kilo's real brand yellow, taken from the official `Kilo-Org/kilocode` repo logo `kilo-console/public/kilo-logo.svg` (`<path fill="#FAF74F" .../>`, a yellow "K"). |
| `iconId` | `./icons/kilo.svg` | `agents.ts:701-709`. `shared/config/pluginCustomIcon.ts:21-72` (`PLUGIN_CUSTOM_ICON_ID_PATTERN` = `^/[^"']+\.svg$` after normalizing the leading `./`); the SVG is a single `<svg>` root with one `<path>` (a "K"), ≤ 64 KiB, ≤ 64 id chars. `electron/services/plugin/pluginIconAssets.ts:137-237` (`validatePluginCustomIconSvg`) requires exactly one `<svg>` root with `xmlns` and `viewBox` and at least one drawable node; `shared/utils/svgSanitizer.ts:17-264` strips scripts/styles/attributes/ids. The icon is rendered as a **CSS mask** (`pluginIconAssets.ts:224-237`, `iconSvgMaskUrl`), tinted by the host — so the solid-black `<path>` is correct (the host supplies the color), not a defect. |

Fields intentionally **omitted** (and why):

- `args` — the base command is just `kilo`. Kilo's interactive TUI is the bare
  `kilo` command (`Kilo-Org/kilocode` `cli/cmd/tui.ts:139-145,177-180`,
  `TuiThreadCommand` is the default full TUI). A no-prompt launch is therefore
  `kilo` with nothing appended.
- `detection` — unproven. Omitted rather than guessed (see matrix A7).
- `resume` — unproven. Omitted rather than guessed (see matrix A8).
- `supportsContextInjection` — defaults to `false` (`agents.ts:699`); no need to
  set it, and setting it true would assert a context-injection path we have not
  proven.
- `permissionBypassArgs`, `launchMcp` — see "Approvals, MCP, providers" below.
  Adding them would broaden surface and, for `launchMcp`, could trigger the
  prompt-form `--` terminator guard.

## The corrected `initialPromptForm` (P8)

`AgentPromptFormSchema` (`electron/schemas/plugin/agents.ts:651-674`): each form
(`interactive` | `headless`) has `args` (1-20 entries, each ≤ 256 chars, no
control chars, **exactly one** `{prompt}` as a whole entry — a `--task={prompt}`
is refused), an optional `subcommand { name, replaces }`, and an **optional**
`caveat` (`may-be-ignored` | `exits-after-reply`; the pinned schema makes it
non-required). Only `headless` asserts a caveat (`exits-after-reply`); the
interactive form asserts **none** (below).

Daintree **appends** the form's args after the agent's own `args`/preset/settings
(`docs/plugins/contribution-points.md:2421-2426`). So the `run` subcommand cannot
be placed *before* settings/preset flags by putting it in `args` — it would land
after them. The only supported way to put `run` first is the explicit
`subcommand { name: "run", replaces: "run" }` (contribution-points.md:2423).

Kilo's CLI shape (Kilo 7.8.40 @ c0b44ac0):
- `packages/opencode/src/cli/cmd/run.ts:4-12` — `run` command; `--interactive`
  selects the split-footer interactive variant; plain `run` is one-shot.
- `run.ts:250-255` — the split-footer / interactive footer handling.
- `run.ts:297-314` — tokens after `--` are treated as literal (the prompt), not
  as options.
- `run.ts:1162-1189` — the run entry wiring: one-shot `run` versus
  `run --interactive`.
- `run/runtime.queue.ts:336-340` — with `--interactive` (split-footer),
  `initialInput` is **queued** for the TUI.
- `src/kilocode/cli/cmd/run-message.ts:1-11` — the run-message entry (literal
  tokens after `--`).

Daintree requires the prompt to be a **whole** `{prompt}` token (the prompt
"replaces it, quoted as one argument"), so the prompt is placed after a `--`
terminator rather than embedded as `--prompt={prompt}`. `run --interactive`
splits the footer (a ready interactive TUI); a bare `run` is one-shot and
**exits after the reply**.

**No interactive caveat (held, not asserted).** `run.ts:1162-1189` and
`run/runtime.queue.ts:336-340` show the split-footer `--interactive` path
**queues `initialInput`** rather than consuming it as the opening message: the
interactive TUI is ready and the prompt is delivered through its queue. Whether
that queued input is applied, shown, or dropped is live-distro-dependent and is
**not** asserted here — the interactive form carries **no** `caveat`, and this
uncertainty is an evidence **hold** (acceptance matrix A4), not a manifest claim.
Only the headless form asserts `exits-after-reply`.

Resulting manifest block:

```json
"initialPromptForm": {
  "interactive": {
    "subcommand": { "name": "run", "replaces": "run" },
    "args": ["--interactive", "--", "{prompt}"]
  },
  "headless": {
    "subcommand": { "name": "run", "replaces": "run" },
    "args": ["--", "{prompt}"],
    "caveat": "exits-after-reply"
  }
}
```

Effective argv (base, no preset/settings):
- no prompt → `kilo` (TuiThreadCommand, the default full TUI).
- interactive + prompt → `kilo run --interactive -- <prompt>` (split-footer ready
  TUI; the prompt is queued via `initialInput` — no caveat asserted, held at A4).
- headless + prompt → `kilo run -- <prompt>` (one-shot; caveat
  `exits-after-reply`).

**Why `--` is not refused here.** `validateAgentPromptFormTerminator`
(`electron/schemas/plugin/validation/agents.ts:291-308`) only fires when a
prompt form contains `--` *and* the agent declares a non-`env` `launchMcp`
(`launchMcpFormatTriggersPromptFormTerminatorGuard`, `agents.ts:284-289`). This
agent declares **no** `launchMcp`, so the `--` in the form is legal. (If we
added an argv-based `launchMcp`, this form would be rejected — one more reason
to omit it.)

**Caller flags land behind the `--`.** Daintree 0.54.0 appends
`agent.launch`-caller-supplied flags *after* the prompt form, i.e. on the far
side of `--`, so they reach kilo as positional arguments, not options
(contribution-points.md:2426). That is the "conditional inline hold" noted in the
task: when interactive, the intended shape is a **flags-only ready-TUI followed by
a separate prompt** (the TUI is ready before any prompt is sent), and the
**headless controlled route is held** — so no caller flags are sent inline here,
and none are re-ordered by Daintree. This is recorded as a held behavior, not a
proven one (no live verification).

## Approvals, MCP, and providers

- **No `launchMcp`.** The task is "avoid MCP injection" and "no provider
  assumptions." `launchMcp` (`agents.ts:715`) exists but is omitted. Kilo's own
  `mcp` subcommand (`kilo mcp`) manages the user's MCP; the plugin does not
  inject any.
- **No `permissionBypassArgs`.** `agents.ts:707-711` ("never used for default
  launches"). Omitting it means normal Daintree approval flow is preserved
  (the default, per `docs/plugins/contribution-points.md` on agent contributions).
- **No `detection` / provider config / `resume`.** None proven (matrix A7/A8);
  omitted rather than fabricated.
- **No cancellation hook, no runtime code.** Cancellation belongs to the owned
  PTY. This plugin is declarative; it ships no `main`/`dist`/hook.

## Kilo vs OpenCode

- Kilo CLI is `@kilocode/cli`, bins `kilo`/`kilocode` (tarball `package.json`).
  The Daintree README for the **OpenCode** agent documents `npm i -g
  @opencode-ai/cli` — a different package.
- Kilo's landing page (`kilo.ai/cli`) says the CLI is **"built on OpenCode"** and
  **"Not a thin wrapper: it's a complete, standalone CLI."**
- Therefore Kilo is a **distinct** agent from Daintree's built-in `opencode`
  (built-in id `shared/config/agentIds.ts:7`). Registering `kilo` is correct and
  does not collide with `opencode`.

## Data-only fixtures (v1)

`fixtures/v1/*.json` (six files, `.dntrignore`d). Each carries `schemaVersion: 1`,
pins both upstream revisions, cites exact source lines, and splits assertions
into `expected` (what the pinned source dictates) vs `held` (what is not verified
here). Cases:

| file | case |
|---|---|
| `01-empty.json` | no prompt → bare `kilo` (full TUI); no form args. |
| `02-plain-quoted.json` | plain vs quoted prompt → same single argv element after `--`. |
| `03-leading-dash.json` | prompt starting with `-` stays literal behind `--`. |
| `04-subcommand-like.json` | prompt containing `run` is a literal token, not the subcommand. |
| `05-wrong-caller-flag-order.json` | 0.54.0 appends caller flags after `--`; conditional inline hold; no `launchMcp` so `--` is legal. |
| `06-cancellation-wrong-pane.json` | one canceled stub + one unrelated survivor; no false done/resume; runtime cancellation held. |

## Acceptance matrix — what still needs a real Linux host

No claim below has been verified in this session (no live CLI, no install).
Each needs a clean Linux host with Node.js and the real `kilo` on `PATH`:

- **A1.** `npm install -g @kilocode/cli` succeeds and `kilo --version` prints the
  7.8.40 version.
- **A2.** `kilo` (no args) opens the interactive full TUI (TuiThreadCommand) and
  exits cleanly on quit.
- **A3.** `kilo run "add input validation"` runs one-shot and **exits after the
  reply** (validates the headless `exits-after-reply` caveat).
- **A4.** `kilo run --interactive -- "add input validation"` opens the
  split-footer interactive TUI with the prompt **queued** as `initialInput`
  (`run.ts:1162-1189`, `run/runtime.queue.ts:336-340`); the exact live-distro
  behavior of that queued input (applied / shown / dropped) is the open
  uncertainty — no caveat is asserted in the manifest.
- **A5.** A leading-dash prompt (`kilo run -- "- fix the flaky test"`) and a
  subcommand-like prompt (`kilo run -- "run the migration suite"`) are treated as
  literal prompts, not options/subcommands (validates the `--` protection).
- **A6.** With a caller flag after the form (e.g. `agent.launch` passing
  `--model opus`), confirm the flag lands behind `--` as positional, matching the
  0.54.0 append behavior; confirm the intended interactive route is a flags-only
  ready-TUI followed by a separate prompt.
- **A7.** Does Kilo support a machine-readable "is this installed / which binary"
  probe suitable for a `detection` block? (If yes, add `detection` with real
  commands; if no, leave omitted.)
- **A8.** Does Kilo support resuming a session by id (e.g. `kilo <session-id>` or
  `kilo session resume ...`)? (If yes, add `resume`; if no, leave omitted.)

## Pack validation (clean Git export)

From a clean export of this tree (no VCS metadata), with `.dntrignore` applied:

- The package surface is exactly `plugin.json`, `icons/kilo.svg`, `README.md`.
- `fixtures/` and `EVIDENCE.md` are excluded by `.dntrignore`.
- `plugin.json` validates against the pinned `65dbea3a` Daintree plugin schema
  (user scope, `agent:register`, one `contributes.agents` entry, `command: kilo`,
  custom SVG icon, `initialPromptForm` with whole-token `{prompt}` and legal `--`
  because no non-env `launchMcp`; the headless `exits-after-reply` caveat is the
  only caveat asserted).
- `icons/kilo.svg` validates against `pluginIconAssets.ts:137-237`
  (single `<svg>` root, `xmlns`+`viewBox`, one drawable, ≤ 64 KiB).
- The same surface expectation is what the SDK dry-run below asserts.

## SDK dry-run (static, held; no SDK/CLI/runtime execution here)

The package is verified with the **pre-provisioned, digest-verified** Daintree
SDK CLI. Run it **from the package cwd** (the package root — where
`plugin.json`, `icons/`, and `README.md` live):

```bash
"$VERIFIED_SDK_CLI" package --skip-build --dry-run --verbose
```

- `--skip-build`: the plugin is fully declarative — there is no build, and no
  `npx` package is fetched, moved, or installed.
- `--dry-run`: the pack is **planned and validated, not written** — no ZIP is
  produced or published.
- `--verbose`: the manifest, SVG, and README surface is listed so the package
  expectation (`plugin.json` + `icons/kilo.svg` + `README.md`, with
  `fixtures/` and `EVIDENCE.md` excluded by `.dntrignore`) can be checked.
- `$VERIFIED_SDK_CLI` is a variable bound to the pre-provisioned, digest-verified
  SDK binary. This session **does not** download, install, run the SDK, run the
  CLI, run an interpreter, read credentials, or touch settings; the command is
  recorded here as the held verification step for a pre-provisioned environment.

## Open gaps

1. `detection` and `resume` are intentionally absent — Kilo has no proven,
   pinned probe or session-resume command yet (matrix A7/A8).
2. The interactive "flags-only ready-TUI + separate prompt" and the held headless
   controlled route (caller flags after `--`) are recorded as **held** behaviors,
   not live-verified (matrix A6).
3. The 7.8.40 Kilo source-line pins (run.ts, run-message.ts, tui.ts) are from the
   Kilo-Org/kilocode repo at `c0b44ac0`; the npm tarball only carries the built
   CLI (no `packages/opencode` source), so these pins are cited from the repo
   commit, not from the tarball.
