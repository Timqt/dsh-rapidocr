# DSH compatibility

Which DeepSeek Harness releases run this plugin, how that was checked, and what
is still unverified.

## Supported releases

| | |
|---|---|
| Declared range | `>=0.3.0-rc.2 <0.4.0-0` |
| Verified on | 0.3.0-rc.2 (2026-12-15 for the API surface, 2026-12-19 for the guidance refactor) |
| Platform | Windows x64 only — the vendored `onnxruntime.dll` is `win32/x64` |
| Node | the one DSH ships (24.22.3 on 0.3.0-rc.2) |

**DSH 0.2.x users stay on `dsh-rapidocr@0.2.1`**, which declares
`>=0.2.2-rc.1 <0.3.0-0 || >=0.3.0-rc.2 <0.4.0-0` and behaves the same; it just
predates the guidance refactor below.

## Why the range narrowed

`0.3.0` replaced the plugin's hand-written prompt section with
`ToolDefinition.guidance`, the mechanism the 0.3 tool registry documents ("A
tool's `guidance` registers its system prompt section in the same effect; the
section renders while the viewing scope's registrations resolve the tool"). That
field does not exist before 0.2.3-alpha.2, so one artifact can no longer serve
both lines, and the 0.2 branch was dropped rather than shipping two prompt paths.

## The SemVer trap, kept for the record

Prereleases take part in `engines.dsh` matching, but a version with a prerelease
suffix only matches a comparator that names the same `major.minor.patch` tuple.
So a range must always name the prerelease it accepts:

| Range | 0.2.2-rc.1 | 0.3.0-rc.1 | 0.3.0-rc.2 | 0.3.0 | 0.3.7 | 0.4.0-rc.1 |
|---|---|---|---|---|---|---|
| `>=0.2.2-rc.1 <0.3.0-0` (0.1.x) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `>=0.2.2-rc.1 <0.4.0-0` (tempting, wrong) | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| `>=0.3.0-rc.2 <0.4.0-0` (0.3.0) | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ |

DSH enforces the range twice — at install and at activation. A bundle that fails
it is skipped without an error dialog: the plugin's rows never appear, its tools
never register, and the only trace is the `incompatible-version` entry next to
the bundle in the plugin manager.

## What was verified on 0.3.0-rc.2

The plugin uses four Host services. Their contracts were read from the **running
Host** (`cordis_inspect` → `Service.listService`) rather than from 0.2.2
documentation, and every signature the plugin calls is unchanged:

| Service | Call the plugin makes | 0.3.0-rc.2 |
|---|---|---|
| `tools` | `register(ToolDefinition)` → disposer | unchanged; `guidance` added (now used), `register(tool, {when})` removed |
| `fs` | `resolve(path, {cwd, signal})`, `stat`, `readBytes(target, signal, max)`, `processPath` | unchanged |
| `workingDirectory` | `ensure(agent, signal)` | unchanged |
| `subprocess` | `spawn({argv, cwd, stdio, graceMs, env})` → `stdin/stdout/done/terminate/waitForExit` | unchanged |

`ToolDefinition` keeps the shape the plugin builds (`name`, `description`,
`parameters`, `output.schema`, `output.render`, `output.presentationMeta`,
`timeoutMs`, `isConcurrencySafe`, `execute`, `presentCall`).

### Upgrade-guide review

The 0.3.0-rc.2 upgrade index was read for every release between 0.2.2-rc.1 and
0.3.0-rc.2. Two items touch surfaces this plugin uses, neither needed a call
change:

- *Tool executors become root tool registries* (v0.2.3-alpha.2): `ctx.tools`
  routes registrations to per-scope roots. Registering on the plugin context
  still reaches every root.
- *Current working directory moves to `dsh-working-directory-context`*
  (v0.2.3-alpha.4): only the model-facing prompt line moved; the
  `workingDirectory` service is unchanged.

The same release introduced `ToolDefinition.guidance`, which this plugin adopted
in 0.3.0.

## Verified live

Desktop 0.3.0-rc.2, profile `desktop`:

1. **Composition.** The bundle composes (`include:rapidocr`, no `error`) with a
   Config schema.
2. **Tool call.** `ocr_image` recognised `bench/samples/screenshot_1280x720.png`
   through a warm sidecar and returned the six reference lines.
3. **Guidance.** After the 0.3.0 refactor the runtime retired the old
   `tool:ocr_image` section and rendered the tool's own guidance instead
   ("This replaces the earlier instructions from tool:ocr_image"), which proves
   both that the new field is honoured and that no second section is registered.

## Not verified

Platforms other than Windows x64 need their own `onnxruntime` binary. The
published market entry lags the repository until the index re-crawls.
