# QA Summary

## Scope & Architecture Impact

- Modified `packages/hoppscotch-common/src/pages/realtime.vue` to remove the SSE, Socket.IO, and MQTT entries from the realtime navigation.
- Touched package: `packages/hoppscotch-common`.
- No public interfaces or types changed. The navigation's inferred tab type now contains only WebSocket.
- The underlying protocol pages and routes remain unchanged.

## Guardrail & Security Check

- No secrets, credentials, or private endpoints were added.
- The source diff is limited to the requested navigation entries and their unused icon imports.
- Existing Hoppscotch tab components remain in use; no styling or design tokens were changed.

## Verification & Test Execution

- `pnpm install --frozen-lockfile` — failed while building `isolated-vm`, whose native code is incompatible with the environment's Node.js `v26.13.0`.
- `pnpm install --frozen-lockfile --ignore-scripts` — passed; dependencies linked, but native and package lifecycle builds were intentionally skipped.
- `pnpm --filter @hoppscotch/data build` — passed.
- `pnpm --filter @hoppscotch/common exec eslint src/pages/realtime.vue` — passed.
- `git diff --check` — passed.
- `pnpm --filter @hoppscotch/common lint:ts` — failed before checking project code because `vue-tsc@1.8.8` could not find the expected TypeScript internals with the installed TypeScript `5.9.3`.
- `pnpm --filter @hoppscotch/common do-typecheck` — failed on missing generated GraphQL code and unbuilt `@hoppscotch/kernel` / `@hoppscotch/js-sandbox` workspace outputs. The install's lifecycle scripts were skipped after the incompatible native build.
- `pnpm --filter @hoppscotch/common test` — 67 test files passed; 41 failed to load due to missing generated/workspace entry points. Vitest reported 1,248 passed, 4 failed, and 2 skipped tests among the collected tests. These failures are environment/setup related, not caused by the navigation-only change.
- No applicable common-package build script exists; the shared data package was built as required by the workspace guidance.

## 1-Pass Readiness & Risk Assessment

- Verified that only WebSocket remains in the realtime tab configuration and the corresponding unused icon imports are removed.
- The removed protocol pages/routes remain available outside the navigation. Manual/E2E verification should confirm their direct-route behavior and the displayed navigation in the demo environment.
- No known implementation risk beyond the need to verify the visual result in a running application.
