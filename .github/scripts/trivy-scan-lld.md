# Trivy workflow design

The [reusable workflow](../workflows/trivy.yml) runs in the caller's GitHub
Actions run. The caller chooses its events and can pass a boolean `dry_run`.
The [example caller](README.md#example-caller) scans and reports issues on
pushes to `master`, including pull request merges, and twice daily on the
default branch.

## Job boundaries

| Job | Source checked out | Token permissions | Result |
| --- | --- | --- | --- |
| `test-issue-script` | Shared workflow commit | `contents: read` | Tests the report consumer with Node.js 24 and a mock GitHub API. |
| `scan` | Caller at the triggering revision | `contents: read` | Generates a Maven SBOM and uploads it with the Trivy report. |
| `sync-issues` | Shared workflow commit | `contents: read`, `issues: write` | Previews or creates issues in the calling repository. |

Each job runs on its own Ubuntu runner. The caller grants the maximum
permissions required by these jobs. The shared workflow restricts access to
read-only by default and grants issue writes only to the last job. All
checkouts disable credential persistence.

The two jobs that execute the shared script use
[`job.workflow_repository` and `job.workflow_sha`](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#job-context).
These identify the same shared commit even if the workflow branch moves
during a run. The scan uses the default checkout, which resolves to the
caller. The issue job never checks out or executes the caller's source code.
It loads the downloaded report as JSON data.

## Scan and artifacts

1. Set up Temurin 17 and cache Maven dependencies using the caller's
   `**/pom.xml` files. A cache hit still runs the aggregate goal.
2. Run `mvn --batch-mode --no-transfer-progress -PIT cyclonedx:makeAggregateBom -DincludeTestScope=true`.
   The [direct Maven goal](https://maven.apache.org/guides/mini/guide-default-execution-ids.html)
   has its own execution configuration. The explicit test scope includes test
   dependencies without modifying package-phase settings. Activating the
   `IT` profile makes its dependencies available without invoking `install`
   or running Maven tests. Inactive profiles and separate fixture builds are
   outside the inventory.
3. Check that the root `target/bom.json` is nonempty and copy it to
   `$RUNNER_TEMP/trivy-reports/dependency-sbom.json`. This file is the only
   input to the [Trivy SBOM scan](https://trivy.dev/docs/latest/target/sbom/).
   Detection depends on the package identities and versions in the inventory.
4. Scan for HIGH and CRITICAL vulnerabilities, including unfixed findings.
   Enable development dependencies. Keep the vulnerability database cache
   separate from the report directory. The scanner timeout is 20 minutes
   within the scan job's 120-minute limit.
5. Upload `dependency-sbom.json` and `trivy-report.json` together as
   `trivy-report` for 14 days. The issue job downloads this run's artifact
   to `$RUNNER_TEMP/trivy-report` and reads `trivy-report.json`.

## Issue synchronization

The [issue script](trivy-issues.cjs) uses `context.repo` for both listing and
creating issues. The run URL, commit and ref also come from the caller.
Each project has its own issue history. The same advisory in two callers can
therefore have one issue in each.

The repository-wide [concurrency group](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idconcurrency)
`trivy-issue-sync` serializes lookup and creation across branches. Scans can
overlap. With `queue: max` up to 100 issue jobs can wait. The script checks
open and closed issues for [v4 markers](README.md#issue-identity-and-lifecycle)
before creating new ones. A dry run performs the same lookup and reports
planned creations in the log and job summary without writing issues.

## Failure handling

- A failed script test skips the scan. Maven failures, an empty SBOM, scanner
  errors or an upload failure skip issue synchronization. Findings alone
  leave the scan successful so the report reaches the issue job.
- A missing report, invalid JSON, unsupported schema or malformed finding
  fails the issue job before any writes. A valid empty report needs no API calls.
- A failed lookup stops creation. If a create request fails partway through,
  rerun the workflow to check existing markers before creating any remaining
  issues. The script leaves existing tickets unchanged.
