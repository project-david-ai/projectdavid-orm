# Project David - ORM Engineering Instructions

## Canonical Governance

Before commencing work, retrieve, read and adhere to the
following organisation-wide policies.

### Agent Governance

gh api repos/project-david-ai/.github-private/contents/AGENTS.md --jq '.content | @base64d'

### Engineering and Design Philosophy

gh api repos/project-david-ai/.github-private/contents/docs/DESIGN_PHILOSOPHY.md --jq '.content | @base64d'

### Engineering Workflow

gh api repos/project-david-ai/.github-private/contents/docs/ENGINEERING_WORKFLOW.md --jq '.content | @base64d'

These documents are authoritative.

If any required policy cannot be accessed, notify the
maintainer before commencing implementation.

## Project Board

https://github.com/orgs/project-david-ai/projects/1

Retrieve current project state:

gh project item-list 1 --owner project-david-ai --limit 100 --format json

- Consult the board before commencing implementation.
- Respect work item ownership and dependencies.
- Work only on authorised objectives.
- Contribute justified proposals to the Backlog.
- Do not independently authorise additional work.
- Record implementation and verification evidence.

## Pull Request Governance

- Follow the canonical engineering workflow.
- Inspect the working tree before changing branches.
- Preserve existing uncommitted work.
- Use isolated worktrees when necessary.
- Create appropriately named feature branches from dev.
- Keep each branch and pull request scoped to its objective.
- Verify branch ancestry before opening a pull request.
- Stage only explicitly intended files.
- Run applicable regression tests before submission.
- Open implementation pull requests against dev.
- Request the appropriate human reviewer.
- Respect required CI checks and branch protection rules.
- Never approve your own contribution.
- Never bypass required peer review.
- Never merge without explicit authorisation.
- Never force-push protected branches.
- Never dismiss legitimate CI failures to obtain a merge.
- Follow established release automation.
- Never circumvent production deployment governance.

Inspect actual repository rulesets and required checks
rather than assuming that all repositories are identical.

## ORM Architecture

- Maintain explicit and predictable persistence contracts.
- Keep persistence concerns separate from orchestration
  and application business logic.
- Preserve established model and relationship conventions.
- Avoid unnecessary abstractions and dependencies.
- Maintain compatibility with Core and Services.
- Treat UX, DX and AX as equally important engineering concerns.

## Schema and Data Integrity

- Preserve canonical resource identifiers.
- Maintain referential integrity.
- Define relationship cardinality explicitly.
- Define deletion and cascade behaviour deliberately.
- Enforce appropriate uniqueness and nullability constraints.
- Introduce indexes based on demonstrated access patterns.
- Preserve tenant and ownership boundaries.
- Never weaken database constraints merely to pass tests.
- Avoid redundant representations of authoritative data.

## Transaction Discipline

- Preserve established transaction ownership.
- Do not introduce hidden commits or rollbacks.
- Maintain atomicity across related persistence operations.
- Handle concurrent modifications safely.
- Avoid unnecessary database queries.
- Prevent partial persistence and orphaned records.
- Verify failure and rollback behaviour.
- Never silently swallow persistence errors.

## Migration Safety

- Coordinate schema changes with the established migration
  ownership and release workflow.
- Verify compatibility between ORM models and Core migrations.
- Preserve compatibility with existing deployed schemas
  wherever practical.
- Never modify previously applied migration history.
- Never introduce destructive schema changes without approval.
- Never bypass migration execution using revision stamps.
- Verify upgrade behaviour against representative data.
- Document material migration and compatibility risks.
- Never execute production migrations without authorisation.

## Security

- Preserve tenant isolation and resource ownership boundaries.
- Never assume that possession of a resource identifier
  establishes authorisation.
- Use parameterised database operations.
- Never expose database credentials or connection secrets.
- Never log sensitive persisted data unnecessarily.
- Never modify production data during development testing.

## ORM Verification

For implementation changes, run applicable lint, static
analysis and regression tests.

- Verify model relationships and constraints.
- Verify transaction and rollback behaviour.
- Verify deletion and cascade semantics.
- Verify concurrency and isolation where affected.
- Verify compatibility with supported database engines.
- Verify integration with affected downstream consumers.
- Do not confuse successful model imports with successful
  persistence operations.
- Never introduce test suppressions to obtain passing checks.

## Package and Release Discipline

- Follow established semantic versioning conventions.
- Preserve public model and package contracts.
- Coordinate breaking changes with downstream consumers.
- Verify published dependency availability before changing pins.
- Respect automated package publication workflows.
- Never manually publish packages to circumvent governance.
- Never expose PyPI publication credentials.
- Do not modify package metadata outside the authorised scope.

## Scope Discipline

Mission stated.
Mission met.
Report to the maintainer.
