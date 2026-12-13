# DB Connect: Validation guide

## First checks

Use local SQLite or a disposable service for browse/read-only/staged edit and cancelled operations; require explicit review before any write.

- Discover schemes with `xcodebuild -list -project 'DB Connect.xcodeproj'` on macOS, then build/test the actual affected scheme and destination. Treat a generic compile as different from a device test.
- Checked-in schemes: [DB Connect Widgets](../DB%20Connect.xcodeproj/xcshareddata/xcschemes/DB%20Connect%20Widgets.xcscheme), [DB Connect](../DB%20Connect.xcodeproj/xcshareddata/xcschemes/DB%20Connect.xcscheme).

## Record results

For app or host changes, record the commit, toolchain, scheme/configuration, OS/device, the path tested and whether it passed. Test a representative permission/denial or offline path when the change crosses that boundary. Consider compact width, resizing, VoiceOver, keyboard and localization as appropriate to the surface. Mark simulator-only, unsigned and synthetic checks separately; do not report real hardware, paid transactions or production services as verified unless tested.
