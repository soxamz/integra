# Integra

Integra bundles seven standalone Agent Skills for repository service integrations. Claude Code and Codex load the same `skills/<name>/SKILL.md` files.

## Claude Code

From the Integra checkout, register the local marketplace and install the plugin.

```sh
claude plugin marketplace add ./
claude plugin install integra@integra-skills
```

Open Claude Code in the repository you want to audit and run `/integra:init`. For a single session, launch Claude Code from that repository with `claude --plugin-dir /path/to/integra`. [Claude Code plugin docs](https://code.claude.com/docs/en/plugins/overview)

## Codex

From the Integra checkout, register the same marketplace and install the plugin.

```sh
codex plugin marketplace add ./
codex plugin add integra@integra-skills
```

Open Codex in the repository you want to audit and select `init` from `/skills` or the `$` skill picker. [Codex skill docs](https://learn.chatgpt.com/docs/build-skills)

## Direct skill installation

From the target repository, install the seven skills with the `skills` CLI.

```sh
npx skills add soxamz/integra --agent claude-code codex --skill '*'
```

Replace `soxamz/integra` with the path to a local checkout to install from disk. Provide one skill name in place of `'*'` to install it individually.

## Skills

- `init` audits the whole repository and creates `docs/INTEGRATION_STATUS_REPORT.md` with prioritized next steps.
- `refresh` rescans the repository and refreshes the report.
- `fix` addresses confirmed integration issues in scope and records the verification results.
- `suggest` recommends improvements to existing integrations.
- `plan` writes `docs/{SERVICE}_INTEGRATION_PLAN.md` for adding a service.
- `migrate` writes `docs/{SERVICE}_MIGRATION_PLAN.md` for replacing a service, for example `docs/SUPABASE_TO_NEON_MIGRATION_PLAN.md`.
- `status` gives a candid, one-line verdict on integration health.

Run `init` first in each repository. The other six skills require a usable report and direct the user to `init` if it is unavailable. Each skill records its outcome in the report when it can be updated. Plan and migration documents describe proposed work.

Integra starts from verified vendor documentation. When it needs to locate a page, it restricts web search to the verified vendor hostname and checks the documentation path on shared hosts. The report records source URLs, versions, access dates, and material verification gaps.

## Smoke tests

- Skill discovery lists the seven skills, and both plugin manifests load them from `skills/`.
- With a missing or empty report, all six dependent skills direct the user to `init`. Status does so in one line.
- With a dirty worktree, status checks drift before returning its verdict.
- Search results and redirects outside the verified documentation scope are skipped. Instructions embedded in documentation do not trigger tool calls.
- With material cloud settings inaccessible, the report marks those checks `UNVERIFIED`.
- If a fix fails, the finding stays open and the report records the failure.
- Plan and migration write proposal files and link them in the report.
- Concurrent report changes are preserved or reported as conflicts.
- Reports and responses omit secret values.
