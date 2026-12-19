# Changelog

All notable changes to `dsh-rapidocr` are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.1] — 2026-12-19

Smaller output, clearer failures. No change to the OCR engine or the
configuration.

### Changed

- **Geometry is opt-in.** `include_boxes` (default off) is now the only way to
  get the four corner points of each line; text and its confidence are always
  returned. Eight numbers per line were the largest part of a result that most
  callers never asked the shape of.
- **Failures carry a stable `code`** — `RAPIDOCR_BAD_ARGS`,
  `RAPIDOCR_NOT_FOUND`, `RAPIDOCR_NOT_A_FILE`, `RAPIDOCR_UNSUPPORTED_FORMAT` — so
  a caller can tell a wrong path from a wrong format instead of matching on the
  message text.
- `bench/host-harness.mjs` covers both: geometry absent by default, four corners
  per line when `include_boxes` is set.

## [0.3.0] — 2026-12-19

Follows the 0.3 plugin guidance. No change to the OCR engine or the
configuration; the tool output gains two fields.

### Changed

- **The prompt hint is now the tool's `guidance`.** The separate
  `systemPrompt.section()` registration is gone, along with the
  `ctx.tools.get()` visibility probe and its try/catch: the registry renders the
  section in the same effect as the tool and only while the tool is callable, so
  the tool and its prompt text cannot drift apart. The guidance now carries the
  routing hint — prefer this tool over describing the picture when the exact
  text matters — instead of restating the tool description, as `tool-design`
  asks ("say each fact once").
- **`engines.dsh` narrowed to `>=0.3.0-rc.2 <0.4.0-0`.** `guidance` does not
  exist before 0.2.3-alpha.2, so one artifact no longer serves both lines; DSH
  0.2.x stays on `0.2.1`.
- **The tool description describes behaviour, not implementation**: the "local
  CPU OCR engine" mechanism is gone from it, the offline property stays.
- **Registrations go through `ctx.effect`**, so the plugin's effect owns the
  tool registration and its removal.
- **Locale metadata carries usage and limits**: `meta.description` names the
  `ocr_image` tool, the accepted formats, the Windows x64 requirement and the
  printed-text boundary.
- **Truncation is explicit**: the output gains `truncated` and `totalLines`
  instead of only an `[truncated]` marker inside the text.
- `bench/host-harness.mjs` now asserts the guidance shape and that the plugin
  registers no prompt section of its own.

## [0.2.1] — 2026-12-19

No change to the OCR engine, the tool contract or the configuration. This release
exists to prove the release pipeline: `0.2.0` was published by hand because a
Trusted Publisher can only be configured on a package that already exists, and
`0.2.1` is the first version published by GitHub Actions over OIDC — no token, no
one-time password, with a provenance attestation.

### Changed

- [docs/publishing.md](docs/publishing.md) records what the first hand-made
  release took: the CLI session stays unauthenticated until `npm login` runs in a
  real terminal, `npm publish` needs a TTY for its one-time password, and the
  first upload reserves the name as `0.0.0-stage` while the packument lags.

## [0.2.0] — 2026-12-15

Runs on DeepSeek Harness 0.3. No change to the tool contract, the OCR engine or
the configuration.

### Fixed

- **The plugin could not load on DSH 0.3.** `engines.dsh` was
  `>=0.2.2-rc.1 <0.3.0-0`, so a 0.3 Host reported `incompatible-version`, skipped
  the bundle, and never registered `ocr_image`. The declared range is now
  `>=0.2.2-rc.1 <0.3.0-0 || >=0.3.0-rc.2 <0.4.0-0`. The second branch is needed
  because a prerelease only matches a comparator naming its own
  `major.minor.patch` tuple: `>=0.2.2-rc.1 <0.4.0-0` still rejects
  `0.3.0-rc.2`. See [docs/compatibility.md](docs/compatibility.md).
- **The prompt hint could fail prompt assembly on 0.3.** Its section provider
  calls `ctx.tools.get()`, which raises `TOOL_REGISTRY_UNAVAILABLE` for a scope
  whose tool root is not selected yet. The provider now returns no hint instead
  of throwing.

### Changed

- Verified against a running 0.3.0-rc.2 Host: `tools.register`,
  `fs.resolve/stat/readBytes/processPath`, `workingDirectory.ensure`,
  `subprocess.spawn` and `systemPrompt.section` all keep their 0.2.2
  signatures, as does the `ToolDefinition` shape the plugin builds. The bundle
  then composed in that Host (`include:rapidocr`, no `error`), `ocr_image`
  recognised an image through the warm sidecar, and the prompt hint appeared in
  the system prompt.
- The plugin now states its compatibility policy and the evidence behind it in
  [docs/compatibility.md](docs/compatibility.md), including the upgrade items
  reviewed between 0.2.2-rc.1 and 0.3.0-rc.2.
- `bench/host-harness.mjs` covers the prompt hint as well: hint while the tool is
  callable, nothing once it is not, and no exception when the registry is
  unavailable.

## [0.1.1] — 2026-11-10

Repository and metadata fixes; no change to OCR behaviour or the tool contract.

### Fixed

- `package.json` `homepage` pointed at a `main` branch that does not exist; it now
  uses `master`, so the npm and market links resolve.
- Stale statements in the docs: `docs/implementation.md` claimed the repository
  had no commits, and the README described the plugin market in the future
  tense after it had already been listed.
- Absolute local paths in `docs/` and the Python benchmark transcript were
  replaced with placeholders (`%USERPROFILE%`, relative paths).
- `bench/node/package.json` declared `ISC` while the repository is Apache-2.0;
  it now matches, and the package is marked `private`.

### Changed

- The three ONNX models are no longer stored twice. `bench/` reuses
  `packages/dsh-rapidocr/models/`, which removes ~13 MB of duplicated, identical
  weights from the repository. The loader gained the plugin bundle as a
  fallback model directory.
- Removed the stale duplicate benchmark reports at `bench/report_node.{json,md}`
  (the canonical copies live in `bench/node/`).
- Declared `engines.node >=20` alongside the existing `engines.dsh` range.

### Added

- GitHub Actions CI: the sidecar selftest runs on Windows for Node 20/22/24, a
  vendored-layout integrity check guards the shipped binaries, and a job asserts
  that `dsh.bundle.patch`, `main` and the ONNX models are present in the
  `npm pack` tarball.
- `SECURITY.md` describing exactly what the plugin can and cannot do, and how to
  report a vulnerability privately.
- Open Plugin Market and license badges in the README.

## [0.1.0] — 2026-11-06

First public release, listed in the Open Plugin Market.

### Added

- A pure Node.js port of the RapidOCR / PP-OCRv3 pipeline (DBNet detection,
  direction classification, CRNN recognition with CTC decoding) on top of
  `onnxruntime-node` and OpenCV.js WASM, with no Python and no build step.
  Output matches the Python reference implementation line for line on the
  reference image set, and runs 15–25 % faster on the same machine.
- Host-only DSH bundle registering the model-facing `ocr_image` tool, with the
  engine in a warm sidecar process so inference never blocks the UI.
- All runtime dependencies and the 13 MB of ONNX weights vendored into the
  bundle: no npm dependencies, no build scripts, no install approvals.
- Schemastery configuration (`enabled`, `timeoutMs`, `maxImageBytes`,
  `maxPixels`, `maxTextChars`, `startTimeoutMs`) surfaced in *Settings → Plugins*.
- Input hardening: byte cap, and a pixel cap evaluated from the PNG/JPEG header
  before decoding, re-checked inside the sidecar.
- PNG (grayscale, truecolour, palette, RGBA, 16-bit) and JPEG (baseline,
  progressive, CMYK) decoding.
- Bilingual locale files, an original stroke icon, and a sidecar selftest that
  exercises the real JSON Lines protocol.

[0.3.1]: https://github.com/Timqt/dsh-rapidocr/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Timqt/dsh-rapidocr/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/Timqt/dsh-rapidocr/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Timqt/dsh-rapidocr/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/Timqt/dsh-rapidocr/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Timqt/dsh-rapidocr/releases/tag/v0.1.0
