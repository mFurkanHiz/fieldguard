# Release checklist

Publishing is done by the manual [Release workflow](../.github/workflows/release.yml). It runs
only when dispatched by hand from `main`, publishes exactly one existing tag, checks that the
tag matches `VersionPrefix` and lies on `main`, re-runs the tests on that tag, and needs the
`nuget-release` environment's approval before it can reach a credential.

## Credentials

Preferred: **NuGet Trusted Publishing** (no long-lived secret). On nuget.org, signed in as the
package owner, create a trusted publishing policy with:

| Field | Value |
|---|---|
| Repository owner | `mFurkanHiz` |
| Repository | `fieldguard` |
| Workflow file | `release.yml` |
| Environment | `nuget-release` |

Then in the repository settings set the **variable** `NUGET_TRUSTED_PUBLISHING` = `true` and
the **secret** `NUGET_USER` = the nuget.org profile username (not an e-mail address).

Fallback: a push-only API key scoped to `FieldGuard*` with a short expiry, stored as the
`NUGET_API_KEY` secret. Never put a key in a file, a log or a conversation.

## Before tagging

- [ ] CI is green on the commit to be tagged.
- [ ] `CHANGELOG.md` has a dated section for the version.
- [ ] `VersionPrefix` in `Directory.Build.props` equals the version.
- [ ] The README's install section matches what will be on NuGet.

## Publishing

1. Create the tag on `main`: `git tag v1.0.0 && git push origin v1.0.0`.
2. Actions → Release → Run workflow, "Use workflow from: main", tag `v1.0.0`.
3. Approve the `nuget-release` deployment.
4. Check both packages on nuget.org (indexing can take a few minutes), then create the GitHub
   release from the tag with the changelog section as notes.

## If a published package is wrong

NuGet packages cannot be deleted, only unlisted. Unlist the bad version on nuget.org, fix,
bump the patch version and publish again.
