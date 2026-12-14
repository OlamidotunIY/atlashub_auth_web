# Auth Web — proposed folder structure and import rules

**Blueprint only; app not created.** Standalone React + Vite + TypeScript project, **no monorepo or Turborepo/Nx**.

```text
atlashub_auth_web/
├── docs/
│   ├── architecture/
│   ├── modules/
│   └── guidelines/
├── src/
│   ├── app/
│   │   ├── bootstrap/               # providers, entry point
│   │   ├── router/                  # central login/recovery/consent routes
│   │   ├── composition/             # inject gateway implementations
│   │   └── styles/
│   ├── shared/
│   │   ├── ports/                   # cross-module read-only interfaces
│   │   ├── contracts/               # neutral IDs/results/event envelope
│   │   ├── events/                  # typed, process-local event bus
│   │   └── presentation/            # buttons, input, layouts, a11y primitives
│   └── modules/
│       └── <feature>/
│           ├── domain/
│           ├── application/
│           │   ├── commands/
│           │   └── queries/
│           ├── infrastructure/
│           └── presentation/
├── tests/
│   ├── contract/
│   ├── e2e/
│   └── security/
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Import direction
- Domain imports no React, router, network, browser APIs or application code. Pure typed policies/value objects.
- Application imports domain and module-private ports; never JSX or fetch implementation. Cross-module read ports live in `shared/ports`.
- Infrastructure imports inward interfaces and implements adapters. Presentation calls application use cases/view-model hooks.
- `app/composition` instantiates actual adapters. Modules never import another module's source. Cross-module reads use shared read-only ports; state-change coordination uses typed local events.
- Keep React components lean, pages compose flows, state machines/use cases decide navigation conditions; server always determines real auth success.
- No duplicate `LoginService` in Atlas Web or Storefront Portal; those frontends need guards/SSO redirect handling only.

## Suggested routes
`/login`, `/register`, `/verify-email`, `/forgot-password`, `/reset-password`, `/mfa`, `/passkeys`, `/sessions`, optional `/consent`. Precise routes and callback scheme require IdP integration decision.
