# DB Connect: Integration definitions

Use local SQLite or disposable credentials. Keep secrets out of URLs and diagnostics; explicitly review the selected connection and SQL before applying any write.

## Capability evidence

These are declarations, not proof of provisioning, runtime success, App Review approval or production availability.

- [DB Connect Widgets.entitlements](../DB%20Connect%20Widgets/DB%20Connect%20Widgets.entitlements)
- [DB Connect.entitlements](../DB%20Connect/DB%20Connect.entitlements)

Observed entitlement keys include `com.apple.security.application-groups`, `com.apple.developer.icloud-services`, `com.apple.security.network.client`.

## Existing integration contracts

- [app-intents.md](integration/app-intents.md)
- [content-sharing.md](integration/content-sharing.md)
- [deep-linking.md](integration/deep-linking.md)
- [files.md](integration/files.md)
- [handoff.md](integration/handoff.md)
- [notifications.md](integration/notifications.md)
- [spotlight.md](integration/spotlight.md)
- [widgets.md](integration/widgets.md)
- [privacy.md](privacy.md)

## Definition required for a new integration

Record the user entry point; supported target and build type; input/output and data owner; permissions, secrets and retention; whether the action reads or writes; denial, offline and cancellation behavior; and an automated and real-device or service validation step as applicable. Never place secrets or personal fixture data in documentation. Treat App Intents, Shortcuts, MCP, widgets, Handoff and deep links as opt-in work, not requirements or enabled features.
