# Backlog

What is missing, by priority. Completed items leave this list; the reason for the decisions stays in [decisions.md](decisions.md). The staged plan is in [store.md](store.md).

## Before distributing

- **[P1] Own icon.** Replace `IPAIcon.icon` with the app's icon and run `scripts/icons.sh`.
- **[P2] Mac app for distribution.** The Mac `.app` signed with Developer ID and `allow-jit`, when the engine exists.
- **[P2] Automatic release.** Run `scripts/release.sh` in a GitHub Actions workflow per tag, when there is a runner with Xcode 27.

## Product

- **[P1] Install on the device.** DLiPA installed through `itms-services`, which requires a local HTTPS server with a valid certificate; study it before promising.
- **[P2] Engine on visionOS.** Go does not produce a binary for visionOS; evaluate relabeling the objects of the iOS slice or using the Mac as a remote engine.
- **[P2] Mac as the iPhone's engine.** Without JIT, the iPhone could ask the Mac to sign in and download and receive the `.ipa` over the local network.
- **[P2] Background download.** Today the download runs in a `Task` of `DownloadCenter` and stops when the system suspends the app; the In Progress footer asks to keep IPA open. With the real engine (2.1), evaluate a background `URLSession` for the file and a Live Activity with the bar.
- **[P3] Theme thumbnail equal to the Downloads hero.** The hero became "ON THIS DEVICE" · "5 packages" · "412.5 MB used"; the `ThemePreview` (stage 2.4) still shows "Packages on this device" and "5".

- **[P2] Progress in the guides hub.** The Cashly recipe has the "x of y guides done" and "Next for you" card, which depend on recording the completion of each guide; IPA does not save this yet (no events or XP), so the hub shows only the categories.

- **[P2] Size of old versions.** `AppVersion` does not carry a size; the confirmation of a version shows version, date and ID. When the real engine returns the size (metadata from `ipa_version_metadata`), add the "Size" row.
- **[P2] Order and batches with the real engine.** Search sorts the version IDs from largest to smallest and requests the metadata in batches of 10 of the visible rows; check with `IPAToolEngine` (2.1) whether Apple's request limit accepts this pace.
- **[P3] Account purchases.** ipatool lists the apps already obtained (`list-purchases`); this gives a "Purchased" section per account.

## Engine and review

- **[P1] Real ipatool engine (stage 2.1).** The front stopped at a block from the security classifier; by the user's decision, the screens continue with `SimulatedStoreEngine` and the engine is resumed in the main session, with him following along.
- **[P1] Design review of everything.** Turn the `ui` list of `.apple-sdd.json` back on and run `apple-sdd:design-reviewer` over the integrated stage 2.

## Engine and JIT

- **[P1] get-task-allow for JIT.** The engine only runs with JIT, and JIT (StikDebug) requires `get-task-allow`. Distribution builds (TestFlight, notarized PAL) do not have this entitlement; only sideload builds do (AltStore/SideStore, which re-sign). To test the engine on the device, install the `.ipa` by sideload, not through TestFlight.
- **[P2] Embedded StikDebug.** For now JIT comes from the separate StikDebug app; the embedded StikJIT (helper extension + XPC, AGPL) is left for later. `StikJIT.xcframework` 1.9.0 is already downloaded in `IPAKit/Frameworks/` (ignored). Spec in docs/jit.md.
- **[P2] Fixed platform in the engine.** The bridge uses a fixed `PlatformIPhone`; iPad-only apps or apps for other platforms may fail. Pass the app's platform through the bridge.
- **[P2] Review and licenses.** The design gate is paused (`ui: []`) on feature/engine; turn it back on and review at integration. Declare the licenses: ipatool (MIT) and Unicorn (GPLv2) embedded.
- **[P3] Engine on Mac and visionOS.** Today the `binaryTarget` only covers iOS; the Mac has native JIT and could run the engine with a `macos-arm64` slice.
