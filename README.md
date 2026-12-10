<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/header-dark.svg">
  <img src="docs/readme/header-light.svg" alt="IPA" width="100%">
</picture>

[![Version](https://img.shields.io/github/v/tag/byescaleira/ipa?label=version&color=62626a&labelColor=232227)](https://github.com/byescaleira/ipa/tags)
![Platforms](https://img.shields.io/badge/platforms-iOS%20%7C%20iPadOS%20%7C%20macOS%20%7C%20visionOS-62626a?labelColor=232227)
![Swift](https://img.shields.io/badge/swift-6-F05138?labelColor=232227&logo=swift&logoColor=white)
![Go](https://img.shields.io/badge/go-1.26-00ADD8?labelColor=232227&logo=go&logoColor=white)
![License](https://img.shields.io/badge/license-GPL--2.0--or--later-62626a?labelColor=232227)

**IPA searches any App Store country and downloads the .ipa of free apps with your own Apple ID.** An unofficial personal project, built on ipatool and not affiliated with Apple.

## Status

Under construction. Not on the App Store: the app uses private App Store interfaces and is meant for sideloading.

| | |
| --- | --- |
| Version | 1.0 (build 2) in the project. One GitHub release, [v1.0-1](https://github.com/byescaleira/ipa/releases/tag/v1.0-1) from 2026-10-16, is an unsigned build with search and app details only |
| Platforms | iOS, iPadOS, macOS and visionOS 27 |
| Built with | Swift 6, SwiftUI, SwiftData, Lottie, and a Go store engine that wraps ipatool |
| Store engine | Sign-in, versions and downloads go through ipatool. A build with a server configured uses that server. Without one, the iPhone and iPad run the engine inside the app, which needs JIT; the Mac and Apple Vision have no engine yet |
| Made for | Developers and testers who want an app's details, identifiers and older versions |

## Screenshots

<p align="center">
<img src="docs/store/captures/en-US/app.png" alt="App details for Pages, with version, minimum iOS, size, price and identifiers" width="220">
<img src="docs/store/captures/en-US/storefront.png" alt="The storefront list, with the account's store at the top" width="220">
<img src="docs/store/captures/en-US/guides.png" alt="The guides: Meet IPA, Turn On JIT, Install an IPA and Privacy" width="220">
</p>

## Features

- **Search any store.** Search by name, bundle ID, App Store link or app ID, in any of 134 storefronts. Search and details use Apple's public iTunes Search API and work without an account.
- **Details you can copy.** Version, minimum OS, size and price, plus the bundle ID, app ID and link, each one copied with a tap.
- **Older versions.** The app lists an app's version IDs with the readable version and date, and downloads by version ID.
- **Free apps only.** IPA gets a license only for free apps. A paid app shows its price, with no download button.
- **Downloads per account.** Packages go to `Downloads/<account>` in the app's Documents folder, visible in the Files app, ready to share. Passwords and tokens stay in the Keychain.
- **Ten languages.** English, Brazilian Portuguese, Spanish, German, French, Italian, Japanese, Korean, Simplified Chinese and Russian.

## Getting started

1. Open `IPA.xcworkspace` in Xcode 27.
2. Run the `Production` scheme for the app, or `IPAKitTests` for the package tests.
3. Before a commit, run the checks:

```sh
scripts/format.sh
scripts/lint.sh
scripts/build.sh Debug
scripts/strings.sh
scripts/test.sh
```

To use the server engine, build it with `scripts/server.sh` (or `scripts/server.sh --docker`), then copy `IPA/Server.xcconfig.example` to `IPA/Server.xcconfig` with your server's address and token. The Apple ID e-mail, password and code travel to that server, so use only a server of your own, over HTTPS. Details in [docs/server.md](docs/server.md).

## Documentation

| Document | What it holds |
| --- | --- |
| [Product](docs/store.md) | Search, accounts, downloads, the screens and the stages |
| [Architecture](docs/architecture.md) | The targets and how they depend on each other |
| [Server engine](docs/server.md) | The HTTP engine, its API, settings and deploy |
| [Decisions](docs/decisions.md) | What was decided and why, in order |
| [Backlog](docs/backlog.md) | What is left, by priority |
| [Roadmap](docs/roadmap.md) | The phases |
| [All documents](docs/README.md) | The full index |

## License

IPA is free software, under the [GNU General Public License, version 2](LICENSE) or, at your option, any later version.

- **Unofficial.** IPA is a personal project. It is not affiliated with, endorsed by or sponsored by Apple. Apple, App Store and Apple ID are trademarks of Apple Inc.
- **ipatool.** The store engine wraps [ipatool](https://github.com/majd/ipatool) by Majd Alfhaily, under the MIT license.
- **Unicorn.** The engine links the [Unicorn](https://github.com/unicorn-engine/unicorn) emulator, under the GPLv2. A build that includes it is distributed under the GPLv2, with its source in this repository.
- **DLiPA.** IPA is a rebuild of [DLiPA](https://github.com/AhmedBafkir/DLiPA) by Ahmed Bafkir, and this repository is a GitHub fork of it. DLiPA has no license, so its README and images on `main` stay Ahmed Bafkir's and are not covered by this license.

---

<sub>Part of <a href="https://byescaleira.com">byescaleira</a></sub>
