# SC-40720: Library gateway deprecation inventory

**Repository:** CLARK-Gateway

**Branch:** `chore/sc-40720/deprecate-library-across-the-clark-ecosystem-gateway`
**Inventory date:** 2026-12-09

## Scope and inspection

This change retires only the saved-item Library API routes exposed by the gateway. It does not change shared gateway infrastructure or supported APIs.

No `AGENTS.md` repository-instruction file was present in or above this worktree. The client companion inventory at `../clark-client/library-deprecation-inventory.json` was reviewed; it records that the client removed saved-item Library exposure while retaining authenticated Download History and download behavior. The gateway worktree was clean before this ticket's changes.

## Retired Library API

Before this work, these authenticated routes were defined in `src/modules/clark/library-module/library.routes.ts`:

| Method   | Retired path                   | Previous route file                                  |
| -------- | ------------------------------ | ---------------------------------------------------- |
| `GET`    | `/users/:username/library`     | `src/modules/clark/library-module/library.routes.ts` |
| `POST`   | `/users/:username/library`     | `src/modules/clark/library-module/library.routes.ts` |
| `DELETE` | `/users/:username/library/:id` | `src/modules/clark/library-module/library.routes.ts` |

### Completed removal

| Classification | Files                                                                                                                                               | Completed action                                                                      | Reason                                                                                                             |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Remove         | `src/modules/clark/library-module/library.routes.ts`<br>`src/modules/clark/library-module/library.router.ts`<br>`src/modules/clark/clark.router.ts` | Removed the Library route array, proxy handler, and CLARK router import/registration. | The three routes served only the retired saved-item Library API, and no supported in-repository consumer remained. |

The planned action was to remove those isolated route definitions and registration only after confirming no other source imported them. That dependency check was completed before removal.

There are no `replace` classifications in this inventory: no replacement Library endpoint was introduced.

## Callers and dependencies

Known callers before removal were the registration in `src/modules/clark/clark.router.ts` and possible external legacy callers. No in-repository application consumer was found. A source audit found the Library route symbols and exact retired paths only in the removed module and that registration.

The reviewed client inventory identifies no remaining saved-item Library API helper. It retains Download History separately.

## Supported routes and shared gateway infrastructure retained

The following files and responsibilities were intentionally retained. They are not saved-item Library functionality.

| Classification | Files                                                                                                                                                                                                             | Supported callers or behavior                                                                                 | Completed action |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------- |
| Retain         | `src/modules/clark/user-module/users.routes.ts`                                                                                                                                                                   | Download History: `GET /users/download-history` and `GET /users/:username/download-history`                   | No change        |
| Retain         | `src/modules/clark/file-module/file.routes.ts`<br>`src/modules/clark/learning-object-module/bundling.routes.ts`                                                                                                   | File download and learning-object bundle routes                                                               | No change        |
| Retain         | `src/modules/clark/learning-object-module/learning-objects.routes.ts`<br>`src/modules/clark/learning-object-module/search.routes.ts`                                                                              | Browse and learning-object details; authenticated creation, update, and builder routes                        | No change        |
| Retain         | `src/modules/clark/collection-module/collections.routes.ts`<br>`src/modules/clark/playlist-module/playlist.routes.ts`                                                                                             | Collections and playlists                                                                                     | No change        |
| Retain         | `src/shared/functions/build-proxy-router.ts`<br>`src/middlewares/authenticate-request.ts`<br>`src/config/express/express.config.ts`<br>`src/middlewares/error-parser.ts`<br>`src/config/sentry/logging.driver.ts` | Shared proxying, authentication, Express setup, logging, and error handling used by all retained proxy routes | No change        |

## Approval-required items and data status

| Classification    | Scope                                                     | Planned action                                                                                           | Completed action                           | Reason                                                                                                              |
| ----------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Approval-required | CLARK service data stores and external legacy API callers | Do not delete service endpoints, database collections, indexes, or saved records in this gateway ticket. | No database or user-data changes occurred. | The gateway has no database implementation. Service/data lifecycle changes require separate service-owner approval. |

**Recorded data status:** no database collections, indexes, saved records, or user data were deleted or modified.

## Transitional API behavior and deployment order

No transitional response is required and no compatibility proxy, redirect, or replacement endpoint was added. Once deployed, requests from old callers to the three retired paths fall through to Express's normal unmatched-route `404` behavior and do not reach the CLARK service. Keeping a compatibility handler would continue exposing the retired API.

Deployment requirements:

1. Deploy the client version that no longer calls saved-item Library routes.
2. Deploy this gateway change to stop exposing the three retired proxy routes.
3. Monitor gateway `404` responses for the retired paths and coordinate separately with any external caller identified through telemetry.

The third item is follow-up operational work, not a completed gateway code change.

## Files inspected

The inventory records inspection of:

-   `package.json`
-   `tsconfig.json`
-   `src/config/express/express.config.ts`
-   `src/shared/functions/build-proxy-router.ts`
-   All `src/modules/clark` route modules
-   `../clark-client/library-deprecation-inventory.json`

## Verification results

Completed checks:

-   `npm run build` passed; TypeScript compilation completed successfully.
-   `npm run lint` completed with no errors. It reported one existing `no-console` warning in unchanged `src/config/sentry/logging.driver.ts`.
-   `JSON.parse` validated `library-deprecation-inventory.json`.
-   A post-change source search found no Library route symbols or retired paths under `src`; retired paths are documented only in the inventory.
-   Route-definition inspection confirmed Download History, downloads, browse/details, builder, playlists, and collections remain in independently registered modules.
-   `git diff --check` passed.

### Limitations and remaining work

-   This repository has no test files or test script, so there were no route tests to update or run.
-   No live authenticated gateway check or downstream CLARK-service check was performed as part of this repository-only change.
-   Deployment must follow the stated order, and production `404` telemetry should be reviewed for external legacy callers.
