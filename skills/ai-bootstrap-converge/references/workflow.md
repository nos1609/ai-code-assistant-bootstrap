# Review and reporting

## Audit

Inspect the target without changing it. Compare the scaffold with the selected template.
Report missing or changed managed files, including bundled skills, and required patches to protected files.
Check instruction links, skill discovery links, runtime exclusions, tracked local state and legacy credential residue.
Distinguish incorrect links from platform restrictions.

## Plan

Do not write to the target. Group operations by outcome:

- Safe changes: show the affected paths and proposed operations.
- `CONFLICT` or `BLOCKED`: explain what prevents the change. Preserve the affected files.
- `NEEDS_DECISION`: list tracked local paths and legacy credential residue separately from safe changes.
- `SKIP`: explain why the operation does not apply, such as a target below the Git root.

## Apply

Apply only safe operations allowed by the [file policy](file-policy.md).
Do not bypass a conflict with a manual copy or a force flag.
Exit code 2 indicates a conflict or blocked operation. Some safe changes may already have succeeded.
Review the affected paths before retrying.

## Verify

Verify the same target against the same template and ref, even after a partial apply.
Report the exact paths for `MISSING`, `DRIFT`, `CONFLICT`, `BLOCKED` and `NEEDS_DECISION`.
Any such result fails verification. A successful Apply alone does not establish readiness.
