# Packaging and platforms

[Back to Adventure](ReadMe.md)

Research on Avalonia licensing and packaging, checked against avaloniaui.net in late 2026. Store fees are from memory and should be confirmed before paying.

## Avalonia tiers
| Tier | Price | Notes |
|---|---|---|
| Framework (MIT) | Free | Windows, macOS, Linux, Android, iOS, WebAssembly. 70+ controls. |
| Community tooling | Free, non-commercial, individuals only | An "essential" subset of the tooling. One-year licence, renewed manually. |
| Plus | 299 EUR per seat per year | DevTools, Hot Reload, IDE extensions, Parcel Plus. |
| Pro | 899 EUR per seat per year | Plus, plus premium controls such as charts, PDF viewer and rich text editor. |
| Enterprise | From 21,000 EUR per year | Source, SLA, long-term support, indemnity. |
| XPF | About 29,500 EUR per application | Runs existing WPF apps on macOS and Linux. Not relevant here. |

The framework itself is free for commercial use. Paid tiers add tooling and premium controls.

## Packaging
* **Parcel** produces NSIS and MSIX on Windows, DMG and PKG on macOS, DEB and RPM on Linux. It does not produce Android or iOS packages.
* **Parcel Community** is free and non-commercial. It packages only for the OS it runs on, is unsigned, and is limited to 200 MB.
* **Parcel Plus** (paid) adds code signing, macOS notarization, cross-platform packaging from one machine and a CLI for CI.
* **Free alternatives**: `dotnet publish` with Velopack, Inno Setup, WiX or MSIX tooling; `create-dmg` and `notarytool` on a Mac.

## Fit for Adventure, in priority order
1. **Windows desktop** - fully free. Publish with `dotnet publish` plus Velopack or Parcel Community. Unsigned installers raise a SmartScreen warning, so signing or the Microsoft Store is worth considering before sharing.
2. **Android phone** - free tooling with the .NET 10 Android workload, buildable on Windows. Publishing to Google Play has a one-time registration fee of about 25 USD. Parcel does not help.
3. **Mac desktop** - the app can be cross-built from Windows, but packaging with Parcel Community needs a Mac. Avoiding Gatekeeper warnings needs the 99 USD per year Apple Developer account and notarization. Parcel Plus could do this from Windows.
4. **iPhone** - needs Mac hardware with Xcode to run on a device, and the Apple Developer account for TestFlight or the App Store. This is the most fragile path.

## Recommendation
Start with Windows and Android on the free tiers. Add Mac desktop when a Mac is available. Consider Plus only if Hot Reload, DevTools or cross-platform signing becomes worth 299 EUR a year.
