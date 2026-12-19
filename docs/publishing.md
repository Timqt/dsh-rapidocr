# Publishing `dsh-rapidocr` to npm

The package is not on npm yet. `npm publish` currently fails with:

```
npm error 403 403 Forbidden - PUT https://registry.npmjs.org/dsh-rapidocr
npm error Two-factor authentication or granular access token with bypass 2fa enabled is required to publish packages.
```

This is npm's account-level policy, not a problem with the package. npm now
requires **either** two-factor authentication on the account **or** a granular
access token with "Bypass 2FA" enabled for creating and publishing any package.

## Why it fails today

| Fact | Value |
|---|---|
| npm account | `timq` (`fly9318@qq.com`, email verified) |
| Account 2FA | **disabled** |
| Token in `~/.npmrc` | **expired** — `GET /-/whoami` returns `401` |
| Default profile registry | `https://registry.npmmirror.com` — a **read-only mirror**; publishing must target `registry.npmjs.org` |
| Package name `dsh-rapidocr` | free on npmjs.org |

Re-checked 2026-12-19: `npm whoami --registry=https://registry.npmjs.org` still
returns `401`, the default registry is still the mirror, and no `Publish to npm`
workflow run has ever started (the `v0.1.0`/`v0.1.1` tags predate
`publish.yml`). Nothing has been published to npm, so the first release is
still free to shape.

## Recommended path: enable 2FA once, publish from CI without tokens

1. **Enable 2FA on the account.** Without this, neither interactive publishing
   nor a bypass token will be accepted.

   npm offers two second factors; pick one when the settings page asks:

   | Method | What you use | Good for |
   |---|---|---|
   | **Authenticator app (TOTP)** | a 6-digit code from 1Password / Authy / Google Authenticator / Microsoft Authenticator | CLI publishing, because `--otp` accepts the code directly |
   | **Security key (WebAuthn)** | Windows Hello (PIN / fingerprint / face), Touch ID, or a YubiKey | no shared secret to leak; the CLI opens a browser and you confirm there |

   Website flow: <https://www.npmjs.com/settings/timq/profile> →
   *Two-Factor Authentication* → **Enable 2FA** → confirm your password → choose
   the method → *Authorization and Writes* (not "authorization only": writes are
   what publishing needs).

   **Save the recovery codes** somewhere other than the 2FA device — they are the
   only way back in if the device is lost, and each works once. Be aware that
   *using* a recovery code to log in triggers a **72-hour security hold** during
   which publishing, token creation and settings changes are blocked, so keep the
   device reachable for the release you are about to do.

   The CLI can also do it (`npm profile enable-2fa auth-and-writes`), but it
   still needs a working login token first, and the token in `~/.npmrc` has
   expired, so the website is the shorter path here.

2. **Publish the current version by hand** so the package exists on npmjs.com. A
   Trusted Publisher can only be configured on a package that already exists.
   `packages/dsh-rapidocr/package.json` is at `0.2.0` — nothing has ever been
   published to npm, so `0.2.0` is the first npm release and the name is still
   free to use:

   ```powershell
   cd D:\feiniukexinhome\Code\DSH-rapidocr\packages\dsh-rapidocr
   npm publish --registry=https://registry.npmjs.org --access public
   ```

   With TOTP configured, append `--otp=<6-digit code>` (or let npm prompt you).
   With a security key, npm opens a browser tab where you confirm with Windows
   Hello — the `auth-type` in this profile is already `web`, which is what drives
   that flow.

3. **Add a Trusted Publisher** so later releases need no token at all:
   <https://www.npmjs.com/package/dsh-rapidocr/access> → *Trusted Publisher* →
   *GitHub Actions*, with:

   | Field | Value |
   |---|---|
   | Organization or user | `Timqt` |
   | Repository | `dsh-rapidocr` |
   | Workflow filename | `publish.yml` |
   | Allowed actions | allow `npm publish` (not just `npm stage publish`) |

4. **Release with a tag.** [`.github/workflows/publish.yml`](../.github/workflows/publish.yml)
   then publishes on any `v*` tag push, signed with OIDC and accompanied by a
   provenance attestation. Because `0.2.0` is the first npm release and is
   published by hand, the first CI-published release is `0.2.1`; tagging
   `v0.2.0` is still fine — the workflow skips a version that is already on npm
   instead of failing:

   ```powershell
   # bump packages/dsh-rapidocr/package.json to 0.2.1 first
   cd D:\feiniukexinhome\Code\DSH-rapidocr
   git tag -a v0.2.1 -m "dsh-rapidocr 0.2.1"
   git push origin v0.2.1
   ```

## Alternative: granular access token with bypass 2FA

Use this instead of step 2 if you would rather not do an interactive publish.
By the npm docs, the bypass checkbox is only meaningful once account 2FA exists,
so step 1 is still required.

1. <https://www.npmjs.com/settings/timq/tokens> → *Generate New Token* →
   **Granular Access Token**.
2. Name it e.g. `dsh-rapidocr-publish`.
3. **Check "Bypass two-factor authentication"** — this is the flag that makes
   non-interactive publishing possible.
4. *Packages and scopes*: **Read and write**, scoped to `dsh-rapidocr` (or all
   packages).
5. Set an expiration (90 days is a reasonable default).
6. Copy the token once — npm never shows it again.
7. Store it, then publish. Keep it out of shell history and out of this repo:

   ```powershell
   # writes the token to ~/.npmrc; do not paste tokens into chat or commit them
   npm config set //registry.npmjs.org/:_authToken=<token>
   npm publish --registry=https://registry.npmjs.org --access public
   ```

   For CI, put it in a GitHub secret named `NPM_TOKEN` instead and add
   `NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}` to the publish step. The checked-in
   `publish.yml` deliberately uses OIDC and needs no secret.

## Things to watch out for

* **Always pass `--registry=https://registry.npmjs.org`.** The profile's default
  registry is the npmmirror mirror, which cannot accept publishes; a plain
  `npm publish` would fail with a confusing error.
* **`npm login` also needs `--registry`.** Logging in against the mirror mints a
  token that npmjs.org rejects.
* **Local npm tokens expire.** The one stored in `~/.npmrc` died within days;
  re-run `npm login` when `npm whoami` starts returning 401.
* **The tag must equal `package.json`'s version.** `publish.yml` fails the job
  when they disagree, so bump the version before tagging.
* **Never republish a version.** npm rejects a version that already exists, so
  every release needs a fresh `version` in `packages/dsh-rapidocr/package.json`
  plus a matching `vX.Y.Z` tag. Git tags and npm versions are separate
  namespaces: the first npm release can be `0.1.1` even though `0.1.0` already
  exists as a git tag.

## After the first npm release

Reply on the market listing issue
(<https://github.com/polang233/dsh-plugin-index/issues/286>) saying the npm
package is live. The index follows npm's `latest` tag for npm-sourced plugins,
which means future releases no longer need a maintainer to re-check a pinned
commit.

## Release log: `0.2.0`, 2026-12-19

What the first real release actually took, for the next person who has to do it.

1. **2FA on the website is only half of it.** The CLI session was still `401`;
   `npm login --auth-type=web --registry=https://registry.npmjs.org` fixes that
   from an interactive terminal. Two traps in a non-interactive shell: passing an
   empty `--scope=` makes npm fall back to the username prompt and die on EOF,
   and it needs a real TTY to poll for the browser approval.
2. **`npm publish` needs a TTY of its own.** Every publish asks for a one-time
   password. Without a TTY the CLI prints `EOTP` with an authorisation URL whose
   `authId` is redacted (`***`) and exits, so neither the browser flow nor
   `--otp` can be driven from a script: the publishing command has to run in the
   user's own terminal.
3. **The first publish creates a placeholder package.** npm reserves the name as
   `0.0.0-stage` ("Temporary package placeholder for staged publishing") before
   the tarball lands. The registry packument lags that upload by a minute or two,
   which makes a just-published version look missing and makes
   `npm stage publish` answer `409 Conflict - Cannot stage previously published
   version` until the metadata catches up. Do not "fix" that conflict by bumping
   the version: re-read `https://registry.npmjs.org/dsh-rapidocr` first.
4. **Then release with a tag.** `v0.2.0` was pushed after the manual publish; the
   workflow took 13 s and skipped, because the version was already on npm.

| Artefact | Value |
|---|---|
| npm | `dsh-rapidocr@0.2.0`, `latest` |
| tarball shasum | `2de4e72e368f4107799f7860f596d8221a397bd0` (identical to the local pack) |
| files / unpacked | 564 files, 62.4 MB |
| git tag | `v0.2.0` → commit `c7bed10` |
| CI | `Publish to npm` run 50478558010, success (skip path) |

5. **Then the Trusted Publisher took over.** With the entry configured (`Timqt` /
   `dsh-rapidocr` / `publish.yml`, `npm publish` allowed), `0.2.1` needed nothing
   but a tag: run 50479004647 took 25 s, the log shows
   `Signed provenance statement` and `+ dsh-rapidocr@0.2.1`, and the registry
   publishes `dist.attestations` with an SLSA provenance predicate. No token, no
   one-time password.

Two things that look like failures but are not, in the minutes after a publish:
the packument can list the new version while its tarball URL still answers `404`,
and a raw `Invoke-WebRequest` for that URL kept failing while
`npm pack <name>@<version>` succeeded. Trust `npm pack`, not a bare GET.

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
