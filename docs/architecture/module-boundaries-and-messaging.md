# Module boundaries, shared ports, commands, queries, and events

**Status:** Normative for future source.

Every feature owns `domain`, `application`, `infrastructure`, and `presentation` layers. Application separates commands from queries.

```text
src/
├── modules/
│   └── <feature>/
│       ├── domain/
│       ├── application/
│       │   ├── commands/
│       │   └── queries/
│       ├── infrastructure/
│       └── presentation/
├── shared/
│   ├── ports/          # cross-module read-only interfaces
│   ├── contracts/      # neutral IDs/results/event envelope
│   ├── events/         # typed local event bus
│   └── testing/
└── composition/
```

## Rules

1. A feature never imports another feature's source.
2. Synchronous cross-module communication is read-only through `shared/ports`.
3. Cross-module state changes are typed events handled by the owning module.
4. Repository-external mutations use the authoritative service's public command API; they are not shared ports.
5. Frontend/SDK local events are non-durable and cannot be the sole mechanism for a business transaction. Durable outbox/inbox belongs in a backend with transactional storage.
6. Shared contains neutral contracts and read ports only: no feature entities, repositories, command handlers, vendor SDKs, React components, or mutable global stores.
7. Every module document records purpose, commands, queries, ports, events, adapters, security boundaries, and tests.

A command changes state or requests a state change. A query has no externally observable mutation. Framework callbacks and transient form state do not require artificial CQRS handlers.
