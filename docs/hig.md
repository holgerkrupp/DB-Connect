# DB Connect: Human interface guidance

Distinguish browsing, staged SQL, and applied mutations; never represent a preview as executed. Redact credentials and avoid real databases in QA.

Use the native controls and system presentation appropriate to the target. Prefer semantic colors and labels; verify keyboard/focus, VoiceOver, contrast, large text where supported, and reduced motion. Do not add a custom interaction or require a new platform API when the existing native behavior meets the need.

Reference: [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).

Use the [platform scope](platforms.md) and [validation guide](validation.md) when changing a user-facing flow.
