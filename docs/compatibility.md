# DSH compatibility

Which DeepSeek Harness releases run this plugin, how that was checked, and what
is still unverified.

## Supported releases

| | |
|---|---|
| Declared range | `>=0.2.2-rc.1 <0.3.0-0 \|\| >=0.3.0-rc.2 <0.4.0-0` |
| Verified on | 0.2.2-rc.1 (2026-11-06), 0.3.0-rc.2 (2026-12-15) |
| Platform | Windows x64 only — the vendored `onnxruntime.dll` is `win32/x64` |
| Node | the one DSH ships (24.21.0 on 0.2.2-rc.1, 24.22.3 on 0.3.0-rc.2) |

Both lines run the **same artifact**: the release carries no version-specific
branch at runtime.

## Why the range has two branches

Prereleases take part in `engines.dsh` matching, but a version with a pre­release
suffix only matches a comparator that names the same `major.minor.patch` tuple.
The obvious widening therefore does **not** work:

| Range | 0.2.2-rc.1 | 0.2.2 | 0.3.0-rc.1 | 0.3.0-rc.2 | 0.3.0 | 0.4.0-rc.1 |
|---|---|---|---|---|---|---|
| `>=0.2.2-rc.1 <0.3.0-0` (0.1.x) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `>=0.2.2-rc.1 <0.4.0-0` (tempting, wrong) | ✅ | ✅ | ❌ | **❌** | ✅ | ❌ |
| `>=0.2.2-rc.1 <0.3.0-0 \|\| >=0.3.0-rc.2 <0.4.0-0` (0.2.0) | ✅ | ✅ | ❌ | **✅** | ✅ | ❌ |

`0.3.0-rc.1` is excluded on purpose: it was never tested and 0.3.0-rc.2 is the
release this range is verified against.

DSH enforces the range twice — at install and at activation. A bundle that fails
it is skipped without an error dialog: the plugin's rows never appear under
*Settings → Plugins*, its tools never register, and the only trace is the
`incompatible-version` entry next to the bundle in the plugin manager.

## What was verified on 0.3.0-rc.2

The plugin uses five Host services. Their contracts were read from the **running
Host** (`cordis_inspect` → `Service.listService`) rather than from 0.2.2
documentation, and every signature the plugin calls is unchanged:

| Service | Call the plugin makes | 0.3.0-rc.2 |
|---|---|---|
| `tools` | `register(ToolDefinition)` → disposer | unchanged; `guidance` added, `register(tool, {when})` removed (unused here) |
| `fs` | `resolve(path, {cwd, signal})`, `stat`, `readBytes(target, signal, max)`, `processPath` | unchanged |
| `workingDirectory` | `ensure(agent, signal)` | unchanged |
| `subprocess` | `spawn({argv, cwd, stdio, graceMs, env})` → `stdin/stdout/done/terminate/waitForExit` | unchanged |
| `systemPrompt` | `section({name, order, text})` | unchanged; numeric `order` still accepted |

The `ToolDefinition` shape the plugin builds (`name`, `description`, `parameters`,
`output.schema`, `output.render`, `output.presentationMeta`, `timeoutMs`,
`isConcurrencySafe`, `execute(args, exec)`, `presentCall`) is still exact.

### The one behavioural change

0.3 recommends moving a prompt section that is gated by
`ctx.tools.get(name, scope)` into `ToolDefinition.guidance`. This release keeps
the plain `systemPrompt.section()` registration so one artifact serves 0.2.2 and
0.3, and hardens the gate instead: `ctx.tools.get()` raises
`TOOL_REGISTRY_UNAVAILABLE` for a scope whose root is not selected yet, and a
throw inside a section provider would fail prompt assembly. The provider now
swallows that case and renders no hint. `bench/host-harness.mjs` covers all three
states (tool callable → hint, tool not callable → empty, registry throws → empty
without an exception).

### Upgrade-guide review

The installed 0.3.0-rc.2 upgrade index was read for every release between
0.2.2-rc.1 and 0.3.0-rc.2. Two items touch surfaces this plugin uses, and neither
requires a code change:

- *Tool executors become root tool registries* (v0.2.3-alpha.2): `ctx.tools`
  routes registrations to per-scope roots. Registering on the plugin context
  still reaches every root, which is what the plugin does.
- *Current working directory moves to `dsh-working-directory-context`*
  (v0.2.3-alpha.4): only the model-facing prompt line moved; the
  `workingDirectory` service and `ensure()` are unchanged.

## Verified in a live Host

Desktop 0.3.0-rc.2, profile `desktop`, 2026-12-15 — after the range changed:

1. **Composition.** Toggling the bundle off and on in the plugin manager
   (`set_bundle`) recomposed the profile. `list_bundles` reports
   `@local/dsh-rapidocr` `0.2.0` with no `error`, and the loader lists its entry
   as `include:rapidocr` with a Config schema — the `incompatible-version`
   verdict is gone.
2. **Tool call.** The agent called `ocr_image` on
   `bench/samples/screenshot_1280x720.png` and received the six reference lines
   through `output.render`, on a warm sidecar.
3. **Prompt hint.** The `tool:ocr_image` section rendered into the system prompt
   while the tool was callable, confirming the gated section and its placement.

Still open: platforms other than Windows x64, which need their own
`onnxruntime` binary, and the published market entry — it keeps advertising
`0.1.1` and the old range until `0.2.0` is released.

## Downgrading

DSH 0.2.x users can stay on `0.1.1`, which declared
`>=0.2.2-rc.1 <0.3.0-0`. The tool contract and configuration are identical
between `0.1.1` and `0.2.0`.
