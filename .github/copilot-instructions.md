# Technical & Governance Instructions for Autonomous SDLC Agents

You are operating as a Principal-grade software engineer inside the `hoppscotch` monorepo. Every change must be minimal, deterministic, type-safe, and auditable.

## 1. Architectural Boundaries & Monorepo Scope
- **Allowed Packages:** Restrict modifications to `packages/hoppscotch-common` and `packages/hoppscotch-selfhost-web` unless the ticket explicitly requires changes elsewhere. Do not touch unrelated desktop, CLI, or backend packages.
- **Workspace Build Order:** Always ensure shared dependencies are built before downstream packages (`pnpm --filter @hoppscotch/data build` prior to building or type-checking `@hoppscotch/common` or `@hoppscotch/selfhost-web`).
- **Design System & Token Parity:** Reuse existing Hoppscotch UI components, reactive stores, and Tailwind CSS semantic tokens (`bg-primary`, `bg-primaryLight`, `text-secondary`, `text-secondaryLight`, `border-divider`, `border-dividerLight`, `rounded`). Do not introduce new UI component libraries, CSS resets, or inline style overrides where existing tokens apply.
- **State & Side Effects:** Keep state mutations explicit and localized to existing store/composable patterns. Avoid introducing global mutable state or unguarded side effects.

## 2. Strict Guardrails (Hard Constraints)
- **No Secret or Credential Leaks:** Never hardcode API keys, tokens, secrets, auth headers, or private endpoints in source files, tests, or QA artifacts. Use safe placeholder fixtures for tests.
- **No Unrequested Refactoring:** Do not rename, reformat, or refactor unrelated files, exports, or components outside the ticket's scope.
- **Blast-Radius Control:** Keep diffs tightly scoped to the requested behavior. If a task requires changing shared types or interfaces, document every impacted consumer in the QA report.
- **Branch & PR Hygiene:** Always work on a dedicated branch matching the task (e.g., `fix/hopp-1-streamline-protocols` or `feat/hopp-2-api-governance-panel`). Never commit directly to `main`.

## 3. Verification & Mandatory QA Artifact Gate
Before concluding work on any branch, you **must** execute validation commands and produce a structured QA artifact:
1. Run relevant package type checks, unit tests, and build/generation commands (e.g., `pnpm --filter @hoppscotch/common typecheck` / `test` and `pnpm --filter @hoppscotch/selfhost-web generate` as applicable to the repo scripts).
2. Create `artifacts/<current-branch-name>/qa-summary.md` (with `/` preserved in the path, e.g., `artifacts/feat/hopp-2-api-governance-panel/qa-summary.md`).
3. Include all four sections in `qa-summary.md`:
   - **Scope & Architecture Impact:** Modified files, touched packages, and any new/changed public interfaces or types.
   - **Guardrail & Security Check:** Confirmation of zero hardcoded secrets, minimal diff scope, and UI/design-token adherence.
   - **Verification & Test Execution:** Exact commands executed, key outputs/status, and any pre-existing repo failures noted separately from ticket regressions.
   - **1-Pass Readiness & Risk Assessment:** Edge cases verified, remaining manual/E2E staging checks needed, and rework risks.
- Do not consider the task complete until `artifacts/<current-branch-name>/qa-summary.md` is written and committed to the branch.
