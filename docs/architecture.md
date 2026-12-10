# Architecture

IPA follows the standard architecture of Rafael's apps (skill `apple-sdd`, `references/architecture.md`): a thin Xcode project that opens the database and hands the window to the `IPAKit` package, with one target per feature. Features do not import each other; they navigate by asking `AppShell` for a `Route`. `@MainActor @Observable` models reach the screens through the `Environment`.

## Repository

```text
ipa/
├── IPA.xcworkspace          projeto + pacote; scheme compartilhado IPAKitTests
├── IPA/
│   ├── IPA.xcodeproj        target IPA (pasta sincronizada); scheme Production
│   └── IPA/                 IPAApp.swift, Info.plist, entitlements, Assets, IPAIcon.icon, Localizable.xcstrings
├── IPAKit/                  Package.swift, Sources/<Target>, Tests/<Target>Tests
├── scripts/                     build, lint, format, test, strings, icons, animations, simulator
├── ci_scripts/                  Xcode Cloud
└── docs/                        este arquivo, design-system, decisions, backlog, roadmap
```

## Targets

| Target | Responsibility | Depends on |
| --- | --- | --- |
| `IPADomain` | Entities (`StoreApp`, `Account`, `AppVersion`, `DownloadRecord`), values (`Storefront` and the table of the 134 storefronts, `DeviceIdentity`, `DownloadProgress`, `EngineAvailability`), rules (`AppQuery`, `PackageName`), protocols (`StoreCatalog`, `StoreEngine`, `AccountVault`, `DownloadRepository`), `StoreServices`, `DownloadFolder`, `IPAError`, `AppLanguage`/`String(appLocalized:)`, `RemoteFlag` | nothing |
| `IPAData` | `ITunesCatalog` (search and lookup on the public iTunes API), `KeychainAccountVault` (accounts and device identity in the Keychain), `IPADatabase` (local SwiftData, no CloudKit), `IPAStore` (`@ModelActor`), `DownloadEntity`, versioned schema, `SwiftDataDownloadRepository` | Domain |
| `IPAMock` | `SimulatedStoreEngine` (engine without network: two-factor code for e-mails with `2fa`, fake versions and download), `InMemoryAccountVault`, `SampleCatalog`, `SampleApps` | Domain |
| `IPADesignSystem` | Tokens, styles, modifiers, layouts and components without business rules | nothing |
| `IPAResource` | Icon preview and embedded Lottie animations (`IPAResourceAnimation`) | nothing |
| `FeatureCore` | `AppArtwork` (`Icons/`), store display texts (`Display/`), `AccountAvatar` and `AccountMenu` (`Accounts/`), `SessionModel` (repositories, `StoreServices`, engine state), `StorePreferences` (storefront and results per search), `AccountsModel` (accounts and the active one), `DownloadCenter` (queue, progress, free app license, records and files), navigation (`Route`, `AppSection`, `IPANavigation`, `\.open`, `\.close`), `FeatureFlag`/`FeatureFlags`, guides (`Guide*`), `EmptyStateView`, `errorAlert`, retro colors, `IPAAnimationView` | Domain, DesignSystem, Resource, Lottie |
| `FeatureSearch` | Search, storefronts (`StorefrontScreen`), app detail and versions (`AppModel`, `AppScreen`) | Domain, DesignSystem, FeatureCore |
| `FeatureLibrary` | Downloads: in progress and per account (`LibraryModel`, `LibraryScreen`) | Domain, DesignSystem, FeatureCore |
| `FeatureAccounts` | Accounts and sign-in with a two-factor code (`SignInModel`, `AccountsScreen`, `SignInScreen`) | Domain, DesignSystem, FeatureCore |
| `FeatureGuides` | `GuideScreen` and the tutorial pages | Domain, DesignSystem, FeatureCore |
| `FeatureSettings` | Settings: search, device identity, data, Appearance, Language, Guides, About, Developer (flags) | Domain, DesignSystem, Resource, FeatureCore |
| `AppShell` | `IPAWindow` (creates the window's models), `MainScreen` (four tabs), `SectionStack`, `SectionScreen`, `RouteScreen`, `InspectorScreen`, `SplashScreen`/`LaunchProgress`, `DeepLinks`, `IPAServices` (database and `StoreServices` of the process) | all features, Data, Mock |

The product spec (screens, engine, stages) is in [store.md](store.md).

## Links

| Link | Opens |
| --- | --- |
| `ipa://search?q=<texto>` | Search with the text |
| `ipa://apps/<id>` | App detail |
| `ipa://downloads` | Downloads |
| `ipa://accounts` | Accounts |
| `ipa://accounts/new` | Account sign-in |
| `ipa://settings` | Settings |

## Recipe: new feature

Follow `references/architecture.md › Receita: adicionar uma feature` from the `apple-sdd` skill: domain, data, `Feature<Nome>` target with model and screens, `Package.swift`, `Route`/`AppSection`, a flag if it is not ready, tests and `TestableReference` in the `IPAKitTests` scheme, texts in the 10 languages, `docs/decisions.md`.
