# TapFontKit-iOS
TapFontKit

## Bundled fonts and licences

| Font | Version | Licence | Licence file (shipped with the fonts) |
|---|---|---|---|
| Lato | 1.104 | SIL Open Font License 1.1 | `Sources/TapFontKit-iOS/TapFontKitResources/OFL-Lato.txt` |
| Tajawal | 1.700 | SIL Open Font License 1.1 | `Sources/TapFontKit-iOS/TapFontKitResources/OFL-Tajawal.txt` |

The licence files are copied into the app together with the fonts, by both CocoaPods and Swift Package Manager.

If an app leaves the fonts out, `FontProvider` returns `nil` and the text uses the system font. Nothing crashes.
