# Trivy vulnerability issues

Call the [reusable workflow](../workflows/trivy.yml) from a Maven project on
GitHub.com. The caller owns the triggers, reports and issues. Enable Issues
and allow the shared workflow and its actions in the caller's repository settings.
The built-in `GITHUB_TOKEN` is sufficient. No additional secrets are needed.

## Example caller

Save this as `.github/workflows/trivy.yml` in the project to scan. Replace
`master` with the project's default branch name if it differs.

```yaml
---
name: Trivy vulnerability issues

on:
  push:
    branches:
      - "master"
  schedule:
    # Twice daily on the default branch, in UTC.
    - cron: "17 6,18 * * *"

permissions:
  contents: read
  issues: write

jobs:
  trivy:
    uses: jQAssistant/jqassistant-github-actions/.github/workflows/trivy.yml@main
```

The example scans the full dependency inventory on pushes to `master`,
including merged pull requests. It also scans the default branch daily at
06:17 and 18:17 UTC, even without new commits. Scheduled runs start once
the caller workflow is on the default branch. Each run can create issues.
For a preview, set `jobs.trivy.with.dry_run` to `true` before pushing.
This optional boolean defaults to `false`. A preview still checks existing
issues and publishes scan artifacts.

## Maven scan

The caller needs a root Maven POM with the CycloneDX Maven plugin available
and the jQAssistant `IT` profile for integration-test dependencies. After the
shared Node.js tests pass, the scan checks out the caller's commit, sets up
Temurin 17, restores the Maven cache and runs the aggregate goal directly.

```bash
mvn --batch-mode --no-transfer-progress -PIT cyclonedx:makeAggregateBom -DincludeTestScope=true
```

This includes test dependencies in the scan without changing the project's
package-phase SBOM. The goal does not run Maven unit or integration tests.
Only the active reactor and profiles contribute to the inventory.

Trivy scans the generated `target/bom.json` for HIGH and CRITICAL vulnerabilities,
including those without a published fix. The caller's `trivy-report` artifact
retains the input as `dependency-sbom.json` and the findings as `trivy-report.json`
for 14 days. See the [workflow design](trivy-scan-lld.md) for checkout,
permissions and failure handling.

## Issue identity and lifecycle

Each issue in the calling repository has a hidden body marker.

```text
<!-- trivy:v4:SHA256_OF_JSON_ARRAY_TYPE_PACKAGE_ADVISORY -->
```

The hash is SHA-256 of `JSON.stringify([type, PkgName, VulnerabilityID])`.
Trivy's Java `jar` type (SBOM scanning) is normalized to `pom` (source
scanning), grouping the same package and advisory across scan modes.
Versions, severity, module paths and branches are excluded. The same finding in
multiple modules becomes one issue with affected locations, installed/fixed
versions, severity, commit, ref and a link to its scan run.

Only `trivy:v4` markers are recognized. Older `trivy:v1`, `trivy:v2` and `trivy:v3`
issues are ignored so the next scan can create fresh tickets for the current
SBOM findings included by the workflow's severity filter. Existing older issues
are left unchanged. Once a `v4` issue exists, subsequent scans skip that finding.

For nonempty reports the script checks markers across all pages of open and
closed issues in the caller. Renaming an issue, changing its labels or closing
it does not create a replacement. The script leaves issues unchanged when a
finding repeats or disappears. Manually created issues are
recognized only if their body contains the matching marker. Keep markers intact.

The issue job is serialized across all branches of each caller with `trivy-issue-sync`.
Scans remain independent, and up to 100 issue jobs can wait in the concurrency
queue. This prevents two workflow runs from creating the same issue concurrently.
Any other workflow that creates these issues must use the same concurrency group.
New issues are created serially with a one-second pause between writes to reduce
secondary rate limiting. API errors fail the run. Rerunning lists existing issues
again before attempting any remaining creations.

## Local tests

With Node.js 24 installed, run this from the shared repository root.

```bash
node --test .github/scripts/trivy-issues.test.cjs
```

Tests mock the GitHub API and use fixed Trivy reports. They need no token, network,
Trivy installation or Java build. They cover repeated findings, grouping modules,
closed/renamed issues, identity stability, large issue lists, dry runs, API errors,
malformed/empty reports and report truncation. The workflow runs them before every
scan.

## Testing on GitHub

1. In a sandbox caller, set the `uses` ref to the shared feature branch or
   commit and set `dry_run: true`. Push to the configured branch and check
   that a push to a different branch skips Trivy. Inspect the caller's
   run summary. Check for both JSON files and a known test dependency.
2. In a sandbox caller with Issues enabled, set `dry_run: false`. Check that
   new findings appear there and link to that caller's run. Repeat with
   unchanged findings and check that no duplicates appear, even after
   renaming or closing an issue. Overlapping scans should serialize issue writes.
3. Merge the shared workflow before referencing `@main` in the caller.
   Remove the dry-run override when ready for automatic issue creation.
