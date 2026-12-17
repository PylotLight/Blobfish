# Releasing

Releases are tag-driven: one local command cuts the release, one GitHub
Actions workflow does the rest.

```bash
bun run release            # let git-cliff pick the next version from commits
bun run release minor      # or force a bump: patch | minor | major | 1.2.3
bun run release --dry-run  # preview version + changelog, change nothing
git push --follow-tags     # or pass --push to do it in one go
```

What happens, end to end:

1. **`scripts/release.ts`** bumps `package.json`, regenerates `CHANGELOG.md`
   with [git-cliff](https://git-cliff.org) (conventional commits → Keep a
   Changelog sections, compare links included), commits
   `chore(release): vX.Y.Z` and creates the annotated tag `vX.Y.Z`.
2. **`.github/workflows/release.yml`** (triggered by the tag push):
   - builds macOS artifacts (`zip` + `dmg`, arm64 only — no x64/Intel) on `macos-26` —
     Linux is disabled for now; the workflow has a commented pointer for
     re-adding it, and `bun run dist:linux` still works locally
   - generates release notes with git-cliff and publishes the GitHub release
   - renders the Homebrew cask (version + arm64 sha256) and commits it to
     `Casks/blobfish.rb` on main — see below

Prerequisites locally: `git-cliff` on PATH (`brew install git-cliff` or
`cargo install git-cliff`).

Changelog grouping lives in `cliff.toml`: `feat` → Added, `fix` → Fixed,
`perf` → Performance, `refactor`/`style` → Changed, `docs` → Documentation,
`revert` → Reverted; `chore`/`ci`/`build`/`test` are skipped and anything
else lands in Other. Commits with a `!` (`feat!: ...`) get a **breaking**
marker and make the suggested bump major.

## Homebrew tap (shared `PylotLight/homebrew-tap`)

The cask lives in the shared tap repo, `PylotLight/homebrew-tap` (tapped as
`pylotlight/tap`, also home to other apps). The release workflow renders
`Casks/blobfish.rb` from `Casks/blobfish.rb.tmpl` (via
`scripts/render-cask.ts`) and pushes it to the tap with
`scripts/update-tap.ts`, which uses the `HOMEBREW_TAP_TOKEN` repo secret
(scoped to the tap repo); without the token it only reports the would-be
update. This repo no longer carries `Casks/blobfish.rb` — only its template.

Users install with:

```bash
brew tap pylotlight/tap
brew install --cask blobfish
```

## Code signing

Artifacts are signed with a stable, self-signed identity ("Fish Apps Release
Signing") supplied via the `CSC_LINK` / `CSC_KEY_PASSWORD` secrets, which
electron-builder picks up automatically (the `mac` target already sets
`hardenedRuntime` + entitlements in `package.json` /
`build/entitlements.mac.plist`). The stable identity is the point: keychain
items (e.g. Electron `safeStorage`) stay valid across updates instead of
re-prompting on every rebuild.

It is not notarized and carries no Apple trust, so Gatekeeper still
quarantines downloads: on recent macOS (26/Tahoe especially) the first open
of a quarantined copy can show "“Blobfish” is damaged and can't be opened"
instead of the usual warning. It means untrusted + quarantined, not a
corrupt build. Workaround: click Cancel, then `xattr -cr
/Applications/Blobfish.app` and open again (right-click → Open on first
launch). Homebrew deprecated and then removed its `--no-quarantine` flag
(v5/v6), so manual `xattr` is the only path for quarantined copies; brew
installs themselves are not quarantined.

To move to a paid Developer ID cert later, replace the `CSC_*` secret values
(base64 `.p12` + password) and add the notarization secrets `APPLE_ID`,
`APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID` — no workflow changes needed.
Until then, don't submit the cask to the core `homebrew-cask` repo; the
personal tap is the right home for these builds.
