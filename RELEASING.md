# Releasing

The public npm package remains `belgian-utils`. GitHub Actions uses npm trusted publishing (OIDC); no long-lived npm publish token should be stored in this repository.

## Verification and release

1. Run **Release to npm** (`release-npm.yml`) with the current package.json version and select **dry-run**. This runs the full tests, clean tarball installation and npm publish dry run, without granting OIDC or publishing a version.
2. For a legitimate new release only, bump package.json and package-lock.json on a branch and merge after CI passes.
3. Dispatch **Release to npm** from `main` with that exact new version and explicitly select **publish**. The workflow rejects existing versions, aborts if the registry cannot be queried, uses the committed lockfile, and publishes with OIDC and automatic provenance. It never uses an npm token.

The dry run verifies contents but does not establish npm authentication. To verify the actual trust relationship without a release, dispatch the same workflow from `main` with `mode=verify-auth` and the current version. It exchanges a GitHub OIDC identity against npm’s documented package-specific endpoint, checks HTTP 201 and a nonempty OIDC credential, then discards the credential without printing or persisting it. No package is published. Do not publish a test version just to verify the transfer. The approved 0.7.2 metadata maintenance release updates the immutable npm repository links without changing the public API.

## npm Trusted Publisher

Open https://www.npmjs.com/package/belgian-utils/access (or package Settings → Trusted publishing) using an authorized npm maintainer account. Add the following exact GitHub Actions identity if absent:

| Field | Value |
|---|---|
| Organization/user | `vecture-be` |
| Repository | `belgian-utils` |
| Workflow filename | `release-npm.yml` |
| Environment | `npm` |
| Permission | Allow npm publish |

Existing connections cannot be edited in place; add the replacement before retiring the old `mhatipog/belgian-utils` connection. Check the configured identities with `npm trust list belgian-utils` using a supported npm CLI and authenticated maintainer session. Verify the GitHub npm environment is restricted to main and configure appropriate approval if available. Use a standard GitHub-hosted runner; self-hosted runners do not support npm trusted publishing. After successful publication through the replacement and confirmation that npm marks it Valid, remove the obsolete trust. New trust expires after 48 hours without successful publication; an authentication-only exchange is not permanent validation. Revoke any legacy publish token only after confirming it is no longer needed elsewhere; restrict token-based publishing. Verify signed provenance on the next legitimate release. Do not add a new long-lived token.

## Package compatibility

Existing consumers keep `npm install belgian-utils`. Moving GitHub ownership does not rename npm packages, transfer their npm maintainers, or mutate already-published tarballs. Do not create `@vecture/belgian-utils` simply to match the GitHub org. Use a verified company-owned scope for future packages only if useful. Keep the upstream JSVAT-Next fork reference and pinned licence intact.

What ships: `src/`, `README.md`, `LICENSE` (including the JSVAT-Next licence under `src/vendor/`). Tests, samples and CI files stay out; `npm run test:pack` fails if that changes.

## Migration handover — 2026-12-11

- GitHub repository ID 1391052316 is now under `vecture-be/belgian-utils`; repository, homepage and bugs metadata on main are already canonical. Current manifest and lockfile version: 0.7.1.
- Historical publication: https://github.com/vecture-be/belgian-utils/actions/runs/44050243273 — 2026-11-17, full tests and package smoke passed, 47 files, 121.0 kB, signed provenance at https://search.sigstore.dev/?logIndex=3944621767. The release commit 3460e566124c64f95e2cea7ace4c927cd39eea1a still used the personal repository URL. This is not post-transfer authentication evidence.
- Post-transfer minimal CI: https://github.com/vecture-be/belgian-utils/actions/runs/47884087688 — 2026-12-07, critical tests and consumer tarball install passed; full suite skipped by design.
- Merged PR #16 (https://github.com/vecture-be/belgian-utils/pull/16), main commit 38352beb0de9a358933eeddd5b0fc57feb365f95: dry-run default; authentication-only verification on canonical main; publish requires explicit selection and canonical main; fail-closed registry check; lockfile install; preserve workflow filename and environment.
- Verification: PR CI run 48747586144 and post-merge push CI run 48747746414 passed the critical tests and consumer tarball install. The authentication-only step is present, but a recorded live exchange or independently reproducible mock-test result was not available at handover.
- Open gates: current npm maintainers, full account package inventory, scope ownership and trust records require authenticated npm access. Registry was inaccessible from this execution environment. Organization Actions policy, environment protection and runner settings require administrator UI review. No package version was bumped, no release triggered, no existing trust or deployment removed. The workflow is active on main. Run the manual dry-run and verify-auth operations; actual new-identity authentication remains pending until the verify-auth dispatch succeeds; provenance remains pending until the next legitimate release.

## Approved 0.7.2 migration release

2026-12-11: Maintainer explicitly authorized publication of the metadata-only patch. The new npm publisher is pending validation until 2026-12-13 09:37 UTC. A one-shot push trigger is restricted to the exact previous main SHA and merge title; it retains full tests, consumer pack verification, duplicate-version guard, dry run and OIDC publication in the existing npm environment. It cannot trigger on subsequent unrelated pushes. Manual-only workflow restored by PR #19 once the authorized release run had started. Keep old trust until npm marks the new trust Valid.

Release execution: PR #17 bumped package and lock to 0.7.2; critical CI and clean consumer installation passed. First trigger run 48756273111 failed YAML parsing before any job executed. PR #18 corrected and rebound the one-time trigger, and main commit 2ab6d14f1f1f54fe8db58c3b8aa4d9db33040f9e started https://github.com/vecture-be/belgian-utils/actions/runs/48756454681. Full npm test, consumer pack check, registry duplicate guard, npm CLI upgrade and publish dry run all passed. Actual npm publish was in progress at the last verified observation. PR #19 restored manual-only release behavior (main commit bc56c755381c054a8b59818d0decb46473f2970f). Do not remove the prior publisher until actual publication and new publisher Valid status are confirmed.

Publication attempts 1 and 2 failed at Sigstore transparency-log creation with HTTP 500 (`TLOG_CREATE_ENTRY_ERROR`), despite 66/66 tests and pack verification passing; actual publication is not confirmed. Attempt 3 was requested via GitHub's rerun-job endpoint, preserving OIDC/provenance and duplicate-version checks. Run 48756454681, attempt-3 job 149890274889. Do not remove old trust until npm confirms new publisher Valid. If failures persist, investigate external signing service and retry only when appropriate; do not bypass provenance.

Final release result: attempt 3 succeeded on 2026-12-11 at 09:51:28 UTC. Actual npm publish returned + belgian-utils@0.7.2, 66/66 tests passed and signed GitHub Actions provenance was published at https://search.sigstore.dev/?logIndex=4344885146. https://github.com/vecture-be/belgian-utils/actions/runs/48756454681/attempts/3 . No token introduced; manual-only workflow already restored. Remaining manual task: verify new publisher shows Valid in npm package access settings, then remove obsolete mhatipog publisher only. Broader account inventory and scope ownership remain unverified.
