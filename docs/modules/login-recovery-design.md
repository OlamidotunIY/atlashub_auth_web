# Login and Recovery Design (`login-recovery`)

**Status:** Proposed; no implementation is claimed.

## Role and boundary

This module owns credential challenge UI, password recovery/reset, MFA/passkey challenge presentation, safe generic errors, and return to the authorization flow.

It owns its domain vocabulary, use cases, view models, ports, adapters, routes/commands, and tests. It never imports another feature module's source.

## Source layout

```text
src/modules/login-recovery/
├── domain/
├── application/
│   ├── commands/
│   ├── queries/
│   └── ports/              # private framework/external ports
├── infrastructure/
└── presentation/
```

## Domain and application models

### `LoginChallengeView`

```text
LoginChallengeView
├── challengeHandle
├── allowedMethods: PASSWORD | PASSKEY | FEDERATED
├── maskedIdentifier?
├── expiresAt
└── riskStepUpRequired
```

- No password/token stored in model.

### `FactorChallengeView`

```text
FactorChallengeView
├── handle
├── type: TOTP | EMAIL_OTP | WEBAUTHN | RECOVERY_CODE
├── expiresAt
├── attemptsRemaining?
└── webAuthnOptions?
```

- WebAuthn options are origin/request bound.

### `RecoveryFlowView`

```text
RecoveryFlowView
├── handle
├── status: REQUESTED | CHALLENGE | RESET_ALLOWED | COMPLETE | EXPIRED
├── maskedDestination?
└── expiresAt
```

- Request response is generic.

## Commands

| Command | Input | Result/event | Ordered behavior |
|---|---|---|---|
| SubmitLogin | challenge, identifier, credential | LoginSubmitted | Submit over secure BFF; clear credential; follow next challenge/result. |
| RequestPasswordRecovery | identifier | RecoveryRequested | Always render generic accepted state. |
| ResetPassword | recovery handle, proof, new password | PasswordResetSubmitted | Validate shape; submit; clear password/proof; invalidate flow. |
| SubmitFactorChallenge | handle, factor response | FactorChallengeSubmitted | Use proper adapter; prevent duplicate submit; follow server result. |
| StartPasskeyAuthentication | challenge handle | PasskeyAuthenticationStarted | Invoke WebAuthn with server options and exact origin. |

Commands that request durable business changes call the authoritative backend API. A successful HTTP response is mapped to a result; another local feature reacts only through a typed local event.

## Queries

| Query | Input | Result/cache policy |
|---|---|---|
| GetLoginChallenge | authorization request | LoginChallengeView |
| GetRecoveryStatus | handle | RecoveryFlowView |
| GetFactorChallenge | handle | FactorChallengeView |
| GetAvailableLoginMethods | client/context | Login method view |

Queries are read-only. Cache keys include every identity, workspace, storefront, locale, and filter dimension that changes the result. Logout or workspace changes clear protected projections.

## Shared read ports

- `AuthSessionQueryPort.getSessionView()`
- `LoginFlowQueryPort.getChallenge(handle)`
- `RecoveryFlowQueryPort.getStatus(handle)`

Cross-module interfaces live in `src/shared/ports` and expose reads only. Module-private HTTP, filesystem, credential, browser, build, and telemetry ports stay in this module.

## Local events

- `LoginSubmitted(method)`
- `LoginCompleted(sessionHint)`
- `LoginFailed(safeCode)`
- `RecoveryRequested()`
- `PasswordResetCompleted()`
- `FactorChallengeRequired(type)`
- `FactorChallengeCompleted(type)`

Local events coordinate process/UI state only. They are not durable and never serve as proof that a purchase, publication, identity change, or provider connection committed on the backend.

## Presentation surface

- `/login`
- `/forgot-password`
- `/reset-password`
- `/mfa`
- `/passkeys`
- `recovery and challenge expiry pages`

Presentation parses user input, invokes a use case, renders typed states, and maps stable error codes to accessible copy. Business authorization remains server-side.

## External adapters

- BFF identity adapter uses secure cookies and stable safe errors.
- WebAuthn adapter wraps navigator.credentials with cancellation mapping.
- Rate-limit UI respects Retry-After but server is authority.
- Navigation adapter resumes opaque authorization request.

Generated transport DTOs are mapped into module models. Provider SDKs, fetch implementations, React Router, Vite, Node APIs, and browser storage do not enter domain code.

## Validation and errors

- `LOGIN_FAILED_GENERIC`
- `ACCOUNT_TEMPORARILY_LOCKED`
- `LOGIN_CHALLENGE_EXPIRED`
- `RECOVERY_REQUEST_ACCEPTED`
- `RECOVERY_FLOW_EXPIRED`
- `PASSWORD_POLICY_FAILED`
- `FACTOR_INVALID`
- `FACTOR_EXPIRED`
- `PASSKEY_CANCELLED`
- `WEBAUTHN_UNAVAILABLE`

Errors have stable code, safe message, retryability, field issues when applicable, and correlation ID. Secret/token values never enter analytics or user-visible diagnostics.

## Security and accessibility

- Validate redirect destinations, resource ownership context, and untrusted manifest/configuration data.
- Keep access/refresh tokens out of URLs, logs, source archives, and theme bundles.
- Keyboard, focus, labels, status announcements, reduced motion, contrast, and error summaries are acceptance requirements for UI modules.
- Loading, empty, partial, stale, forbidden, offline, and retry states are explicitly rendered.

## Required tests

1. Domain policies and application state transitions.
2. Every command/query through fake ports, including error mapping and cancellation.
3. Import-boundary tests preventing cross-feature and framework leakage.
4. Adapter contract tests against versioned fixtures.
5. Presentation keyboard, screen-reader, loading, error, and responsive behavior.
6. End-to-end primary flow, expired session, wrong workspace, replay, and dependency failure.

## Detailed implementation specification

### Public module API

The module exports through `src/modules/login-recovery/index.ts` only. Consumers cannot deep-import its infrastructure, presentation state, or vendor/generated client.

```ts
export type LoginRecoveryModule = Readonly<{


}>;
```

Every Result is a discriminated union: `{ ok: true; value; correlationId }` or `{ ok: false; error: AppError }`. Exceptions from fetch, Router, filesystem, WebAuthn, or provider SDKs are mapped in infrastructure and do not escape the application boundary.

### Concrete use-case inventory

| Use case | Files | State and cancellation behavior |
|---|---|---|

### Command execution sequence

1. Presentation collects input without placing secrets in URL, analytics, or durable UI state.
2. The command validates domain/value objects before I/O.
3. Resolve current session/workspace/runtime/project through a read-only shared port.
4. Invoke the module-private adapter with an AbortSignal and correlation ID.
5. Map transport/framework failures into one of the stable module errors.
6. Update module-owned state only after the authoritative response.
7. Publish a typed local event for another module's presentation/cache reaction.
8. Clear credentials, password values, write-only settings, or temporary archives at the documented terminal state.

### Query and cache contract

| Query | Cache identity | Invalidation |
|---|---|---|

Protected and customer-session queries never use shared public caches or persistent browser storage. Public immutable release/artifact data may use content-digest caching. A stale cache may render with a visible refresh state but cannot authorize an operation.

### Shared port definitions

```ts
export interface LoginRecoveryReadPort {

}

export interface ModuleEventPublisher {
  publish<T extends ModuleEvent>(event: Readonly<T>): void;
}
```

The shared read port has no `create`, `update`, `delete`, `publish`, `approve`, `login`, or `connect` method. External durable writes remain commands against the authoritative backend.

### Local event payloads and subscribers

| Event | Required payload metadata | Typical subscriber |
|---|---|---|
| `LoginSubmitted` | `eventId, occurredAt, correlationId` plus the identifiers/status already documented | Owning route/view model and explicitly registered cache invalidator; never an implicit global listener. |
| `LoginCompleted` | `eventId, occurredAt, correlationId` plus the identifiers/status already documented | Owning route/view model and explicitly registered cache invalidator; never an implicit global listener. |
| `LoginFailed` | `eventId, occurredAt, correlationId` plus the identifiers/status already documented | Owning route/view model and explicitly registered cache invalidator; never an implicit global listener. |
| `RecoveryRequested` | `eventId, occurredAt, correlationId` plus the identifiers/status already documented | Owning route/view model and explicitly registered cache invalidator; never an implicit global listener. |
| `PasswordResetCompleted` | `eventId, occurredAt, correlationId` plus the identifiers/status already documented | Owning route/view model and explicitly registered cache invalidator; never an implicit global listener. |
| `FactorChallengeRequired` | `eventId, occurredAt, correlationId` plus the identifiers/status already documented | Owning route/view model and explicitly registered cache invalidator; never an implicit global listener. |
| `FactorChallengeCompleted` | `eventId, occurredAt, correlationId` plus the identifiers/status already documented | Owning route/view model and explicitly registered cache invalidator; never an implicit global listener. |

Local events are synchronous or queued process notifications and are lost on reload. A route must re-query authoritative state after navigation, reload, reconnect, or callback return.

### Presentation/access matrix

| Surface | Actor | Authority | Operation group |
|---|---|---|---|
| `/login` | anonymous/challenged user | Java IdP/BFF/WebAuthn | login/recovery/factor |
| `/forgot-password` | anonymous/challenged user | Java IdP/BFF/WebAuthn | login/recovery/factor |
| `/reset-password` | anonymous/challenged user | Java IdP/BFF/WebAuthn | login/recovery/factor |
| `/mfa` | anonymous/challenged user | Java IdP/BFF/WebAuthn | login/recovery/factor |
| `/passkeys` | anonymous/challenged user | Java IdP/BFF/WebAuthn | login/recovery/factor |
| `recovery and challenge expiry pages` | anonymous/challenged user | Java IdP/BFF/WebAuthn | login/recovery/factor |

Every surface specifies loading, empty, stale, offline, forbidden, expired, partial-success, validation-error, retrying, and terminal-failure rendering. Destructive actions require a named confirmation and show the resource being changed.

### Adapter contracts

- Generated API clients are wrapped by a module adapter and cannot be imported by domain or presentation.
- Every network call has timeout, AbortSignal, correlation ID, safe retry classification, and stable error mapping.
- A command retry requires an idempotency key; non-idempotent calls are never automatically repeated blindly.
- Browser storage adapters expose typed methods and prohibit tokens/secrets unless the documented security design explicitly permits an opaque reference.
- Filesystem/build adapters normalize paths, reject traversal/symlink escape, and write atomically.
- Telemetry uses allowlisted event fields; request bodies, tokens, credentials, source content, and customer PII are excluded.

### Stable error presentation table

| Error | User presentation | Retry/action |
|---|---|---|
| `LOGIN_FAILED_GENERIC` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `ACCOUNT_TEMPORARILY_LOCKED` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `LOGIN_CHALLENGE_EXPIRED` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `RECOVERY_REQUEST_ACCEPTED` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `RECOVERY_FLOW_EXPIRED` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `PASSWORD_POLICY_FAILED` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `FACTOR_INVALID` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `FACTOR_EXPIRED` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `PASSKEY_CANCELLED` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |
| `WEBAUTHN_UNAVAILABLE` | Localized safe copy selected by code; field-level issue or error summary as appropriate | Retry only when error metadata marks retryable; otherwise show the corrective action. |

Unknown error codes map to a generic safe state and preserve the correlation ID. They are never displayed through raw `error.message` from an external SDK.

### Complete proposed file list

```text
src/modules/login-recovery/
├── domain/
│   ├── models/
│   ├── value-objects/
│   ├── policies/
│   └── errors/
├── application/
│   ├── commands/
│   ├── queries/
│   ├── ports/
│   └── events/
├── infrastructure/
│   ├── api/
│   ├── storage/
│   ├── framework/
│   └── telemetry/
├── presentation/
│   ├── routes-or-cli/
│   ├── components/
│   ├── hooks-or-view-models/
│   └── error-mapping/
└── index.ts
```

### Detailed test inventory

| Test area | Required cases |
|---|---|
| Domain | Value normalization; invalid/valid state transitions; immutable model behavior; boundary input. |
| Commands | Success; validation; cancellation; duplicate submit; authoritative rejection; timeout; retryable/permanent error; cleanup of sensitive/transient input. |
| Queries | Loading; success; empty; stale; offline; forbidden; cache-key isolation; cancellation race; session/workspace invalidation. |
| Ports/adapters | Golden contract fixture; unknown enum/field; malformed response; timeout; abort; error mapping; correlation/idempotency propagation. |
| Presentation | Keyboard order; focus restoration; labels; live status; error summary; reduced motion; responsive layouts; localization expansion. |
| Security | Unsafe redirect; token in URL/log; cross-workspace cache; XSS payload; untrusted manifest/schema; storage leakage; tab/session invalidation. |
| End to end | Primary journey; refresh mid-flow; expired session; wrong actor/workspace; backend conflict; dependency outage; successful recovery. |

### Proposed implementation acceptance

The module is complete only when its public entrypoint, models, every command/query, port adapter, presentation surface, error mapping, telemetry allowlist, accessibility tests, contract fixtures, and end-to-end recovery paths exist and match this document.

## Per-use-case UX and telemetry specification

### Command interaction matrix

| Command | Disable/duplicate policy | Success UI | Failure and recovery UI | Safe telemetry |
|---|---|---|---|---|

### Query rendering matrix

| Query | Loading | Empty/stale | Error | Refresh |
|---|---|---|---|---|

### Event subscriber registry

| Local event | Permitted subscribers | Forbidden use |
|---|---|---|
| `LoginSubmitted` | Owning view model, explicit cache invalidator, navigation coordinator, and allowlisted telemetry mapper. | Claiming durable backend success; storing secrets; bypassing command handler; unregistered global side effect. |
| `LoginCompleted` | Owning view model, explicit cache invalidator, navigation coordinator, and allowlisted telemetry mapper. | Claiming durable backend success; storing secrets; bypassing command handler; unregistered global side effect. |
| `LoginFailed` | Owning view model, explicit cache invalidator, navigation coordinator, and allowlisted telemetry mapper. | Claiming durable backend success; storing secrets; bypassing command handler; unregistered global side effect. |
| `RecoveryRequested` | Owning view model, explicit cache invalidator, navigation coordinator, and allowlisted telemetry mapper. | Claiming durable backend success; storing secrets; bypassing command handler; unregistered global side effect. |
| `PasswordResetCompleted` | Owning view model, explicit cache invalidator, navigation coordinator, and allowlisted telemetry mapper. | Claiming durable backend success; storing secrets; bypassing command handler; unregistered global side effect. |
| `FactorChallengeRequired` | Owning view model, explicit cache invalidator, navigation coordinator, and allowlisted telemetry mapper. | Claiming durable backend success; storing secrets; bypassing command handler; unregistered global side effect. |
| `FactorChallengeCompleted` | Owning view model, explicit cache invalidator, navigation coordinator, and allowlisted telemetry mapper. | Claiming durable backend success; storing secrets; bypassing command handler; unregistered global side effect. |

Every subscription is created and disposed by the composition root or owning route lifecycle. Development tests fail on duplicate registration during hot reload/Strict Mode where it would cause duplicate commands.

## Data-flow sequence

```text
User/CLI action
  → presentation validation
  → application command/query
  → read-only context/session/project port
  → module-private infrastructure adapter
  → authoritative backend/filesystem/framework
  → mapped Result
  → module-owned state/view model
  → typed local event
  → explicit cache/navigation/telemetry subscriber
```

No presentation component imports a generated network client, provider SDK, filesystem API, credential store, or another feature's state. The composition root supplies adapters through constructors/factories/context at the application boundary.

## Runtime state ownership

| State | Owner | Persistence | Clear/invalidation |
|---|---|---|---|
| Form/transient command input | Owning presentation route/component | Memory only; secrets never persisted | Success, cancel, expiry, logout, unmount according to flow |
| Server read projection | Query adapter/cache owned by module | Memory by default; public immutable data may use approved cache | Command event, workspace/session/store/version change, server stale signal |
| Session/workspace/runtime context | Dedicated session/runtime module | Opaque secure mechanism; no raw token in feature store | Logout, expiry, switch, revocation |
| Durable business state | Authoritative backend | Backend database/outbox | Never mutated directly by this repository |
| Developer project/source | Filesystem module | Explicit files/archive policy | Command-specific cleanup; exclude secrets/build temp |
| Diagnostics/telemetry | Observability adapter | Allowlisted fields and retention | Retention policy and user privacy controls |

## Accessibility specification

- Initial focus targets the page heading; validation failure moves focus to the error summary and links to invalid fields.
- Modal/dialog focus is trapped, labelled, escapable when safe, and restored to the invoking control.
- Async status uses appropriate polite/assertive live regions without repeated announcements.
- Every control has programmatic name, description where needed, keyboard operation, visible focus, and disabled explanation.
- Color is never the only indicator. Contrast, zoom/reflow, reduced motion, touch target, and high-contrast modes are tested.
- Tables expose captions/headers and responsive alternative where horizontal data would become unusable.
- CLI output has plain-text and `--json` forms; color is optional and disabled for non-TTY/NO_COLOR.

## Security abuse cases

| Abuse case | Required behavior |
|---|---|
| Cross-workspace/storefront/creator cached response | Cache key includes scope; switch aborts requests and clears protected cache; server still denies. |
| Open redirect/callback substitution | Only exact server-approved destination; preserve opaque request handle; never forward arbitrary URI. |
| XSS through name, diagnostics, schema, or provider message | Render as text; sanitize the few reviewed rich-content fields; never use raw HTML by default. |
| Token/credential in URL, logs, analytics, localStorage, source archive | Reject/redact; credential adapter stores only approved opaque reference/secure cookie. |
| Double click/reload/network retry | Idempotency key survives the intended operation; UI re-queries authoritative status after uncertain outcome. |
| Stale optimistic edit | Display conflict/current version and deliberate merge/reload; never overwrite silently. |
| Malicious extension/theme/provider configuration | Validate versioned schema, allowlisted field/component types, URL origins, size and content restrictions. |
| Dependency outage | Bounded retry for safe operations, offline/retry UI, no fabricated success. |

## Performance budgets and observability

- Route/module code is split by workflow; public SDK entrypoints remain tree-shakeable and browser/Node exports are separate.
- Query waterfalls are removed through declared data dependencies and batched server contracts, not cross-module deep imports.
- Large lists use cursor pagination and virtualization only when accessibility remains correct.
- Telemetry records Web Vitals for UI, command/query latency, stable errors, cancellations, retry count, cache hit/stale state, and contract version.
- Labels avoid user, organization, storefront, theme, email, URL, or arbitrary error text as metric dimensions.
- Source maps and diagnostics follow release privacy policy; secrets/source/private PII are excluded.

## Release and compatibility checklist

- [ ] Public module exports reviewed; no infrastructure deep import.
- [ ] Generated contract version pinned and fixture tests pass.
- [ ] Every command/query state renders loading/success/empty/stale/error/cancel where applicable.
- [ ] Session/workspace/runtime invalidation tests pass.
- [ ] Keyboard, screen reader, zoom/reflow, reduced motion, and contrast tests pass.
- [ ] Production bundle contains no server-only module, credential, test fixture with secrets, or private service descriptor.
- [ ] Unknown backend error/enum/field has safe forward-compatible behavior.
- [ ] Primary and recovery E2E journeys pass against the supported backend contract.

## Presentation component contract

Each route, hook, or CLI entrypoint has a view-model boundary rather than embedding application orchestration in JSX or argument parsing.

| Artifact | Responsibility | Prohibited responsibility |
|---|---|---|
| Page/CLI command | Parse route/arguments, construct command/query, render result states | Calling generated clients directly; deciding server authorization; storing secrets |
| View model/hook | Compose module use cases, expose discriminated state and cancel/retry actions | Importing another feature's state or mutating backend cache directly |
| Form/schema adapter | Map typed fields, synchronous validation and accessible errors | Reimplementing backend invariants or persisting password/credential fields |
| Result component/formatter | Render typed success/empty/error content | Inspecting raw provider/network exception |
| Error boundary | Catch rendering failures, preserve correlation/context and offer safe reset | Treating a backend command failure as a render exception |
| Composition factory | Instantiate ports/adapters and event subscriptions | Containing business transition rules |

### View-model state union

```ts
type ViewState<T> =
  | { status: "idle" }
  | { status: "loading"; previous?: T }
  | { status: "ready"; value: T; stale: boolean }
  | { status: "empty" }
  | { status: "forbidden"; correlationId?: string }
  | { status: "offline"; previous?: T }
  | { status: "error"; error: AppError }
  | { status: "submitting"; previous?: T };
```

Impossible combinations such as simultaneous success and error flags are excluded. A command state separately records operation ID/idempotency key, allowing reload/callback flows to query authoritative status.

### Fixture and story inventory

- Minimum valid result and fully populated result.
- Empty collection/no configured capability/no active session state.
- Slow loading with and without previous data.
- Stale cached data awaiting refresh.
- Validation errors on first, middle, and last field.
- Forbidden, expired session, wrong workspace, and revoked resource.
- Offline, timeout, rate limit with retry time, and dependency outage.
- Optimistic conflict with current server version and deliberate recovery.
- Unknown forward-compatible enum/error code.
- Long localized text, RTL where supported, 200% zoom, narrow mobile, keyboard-only, reduced motion, and high contrast.
- Redaction fixture proving tokens, credentials, raw provider errors, source secrets, and PII do not render or enter telemetry.

### Review evidence

A pull request implementing the module includes screenshots or automated snapshots for the state inventory, accessibility scan results, bundle/export report, contract fixture results, and an updated design document when a public type, command, query, event, adapter, error, or route changes.
