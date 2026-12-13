# DB Connect: Platform support

**Repository type:** Native app.

The checked-in target/project is the source of truth. Verify the selected scheme and destination for the affected flow.

## Build settings observed in source

These are values found in checked-in configurations, not a release matrix. They can differ by target/configuration. Use the actual build settings for the app, extension, package or test under change.

- [project.pbxproj](../DB%20Connect.xcodeproj/project.pbxproj): `SDKROOT = macosx`, `SUPPORTED_PLATFORMS = "iphoneos iphonesimulator macosx"`, `TARGETED_DEVICE_FAMILY = "1,2"`, `MACOSX_DEPLOYMENT_TARGET = 26.5`, `IPHONEOS_DEPLOYMENT_TARGET = 26.0`, `MACOSX_DEPLOYMENT_TARGET = 26.0`.

## Platform-specific notes

- [iphone-ipad.md](platforms/iphone-ipad.md)
- [mac.md](platforms/mac.md)
- [watch.md](platforms/watch.md)

## Source of truth

- [project.pbxproj](../DB%20Connect.xcodeproj/project.pbxproj)
- [DB Connect (No Paywall).xcscheme](../DB%20Connect.xcodeproj/xcshareddata/xcschemes/DB%20Connect%20(No%20Paywall).xcscheme)
- [DB Connect Widgets.xcscheme](../DB%20Connect.xcodeproj/xcshareddata/xcschemes/DB%20Connect%20Widgets.xcscheme)
- [DB Connect.xcscheme](../DB%20Connect.xcodeproj/xcshareddata/xcschemes/DB%20Connect.xcscheme)
- [README.md](../README.md)

Do not raise or lower minimum versions, add device families, or imply shipping support as part of a documentation-only change. Gate newer APIs by availability when needed and test a fallback on the oldest supported destination. Only mark an integration supported after checking the relevant target and runtime.
