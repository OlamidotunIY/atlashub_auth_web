# Auth Web implementation modules (frontend only)

**Status:** Planned. No live application code created here yet. Independent repo with React+Vite+TypeScript. No Turborepo/Nx.

| Feature module | Design | Scope |
|---|---|---|
| Identity Shell | [Design](./identity-shell-design.md) | Authorization UI, allowlisted handoff and shared secure presentation |
| Registration and Verification | [Design](./registration-verification-design.md) | Individual registration and email verification |
| Login and Recovery | [Design](./login-recovery-design.md) | Login, password recovery, MFA/passkey challenges |
| Sessions and Devices | [Design](./session-devices-design.md) | Session/device views and revocation |

All modules follow [the shared-port, command/query, and event rules](../architecture/module-boundaries-and-messaging.md).

## Phase order
1. Specify IdP/Java server authority, client registration and token/session scheme.
2. Build standalone screens with mocks, shared UI and SDK contracts.
3. Implement independent user signup with null organization; server migrations/events and email verification.
4. Implement real centralized OIDC/BFF and secure redirects for two browser clients.
5. Convert Atlas Web and Storefront Portal login entry points to central auth.
6. Add MFA/passkeys, revocation, session/device/account recovery and exhaustive threat tests.

No independent business legal/KYC flow, provider setup or organization creation forms belong in this repo; those live in the business app and specific provider integrations.


## Architectural enforcement

Every new Auth Web feature must follow [pure domain and inward ports](../architecture/clean-hexagonal.md), the [feature-based folder blueprint](../architecture/folder-structure.md), the [security/engineering rules](../guidelines/engineering-rules.md), and the [testing/release gates](../guidelines/testing-release.md). This is frontend UI only: the Java/IdP remains token/credential authority. Avoid mechanical command handlers for trivial React form state.
