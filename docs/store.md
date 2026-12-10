# Store: search, accounts and downloads

Product spec of IPA: search App Store apps in any storefront, sign in with Apple IDs, list old versions, get a license for free apps and download the `.ipa` to share or install. The architecture is in [architecture.md](architecture.md); the decisions that led to this shape, in [decisions.md](decisions.md); what is missing, in [backlog.md](backlog.md).

IPA is the rebuild of [DLiPA](https://github.com/AhmedBafkir/DLiPA) (the fork only had a README and captures, which stay in the DLiPA repository and in the inherited `main`, in `images/`) on top of the [ipatool](https://github.com/majd/ipatool) protocol.

## Principles

- **Search works without an account and without the engine.** Storefronts, search and app details use the public iTunes API (`itunes.apple.com/search` and `/lookup`) in Swift, on all platforms.
- **Login, versions, license and download go through the ipatool engine.** Since 2026-08-28 (ipatool 2.4.0) Apple requires a SAP signature on login and `kbsync` on download; ipatool emulates the macOS `storeagent` with Unicorn. IPA embeds ipatool as a library (`IPAToolCore.xcframework`, Go `c-archive`) and talks to it through JSON.
- **The engine needs JIT.** On the Mac it works with the `com.apple.security.cs.allow-jit` entitlement. On iPhone, iPad and visionOS without jailbreak, only with JIT turned on from outside (StikDebug or similar); without it the app says the reason and shows the guide, it never freezes.
- **Free apps only.** The license is obtained only for zero-price apps, as in ipatool; a paid app shows the price and the reason, without a button that fails later.
- **Each account has its own downloads.** The file stays in `Documents/Downloads/<conta>/`, visible in the Files app; the record (app, version, size, date) stays in local SwiftData.
- **Secrets only in the Keychain.** The account's password, token and cookies never go to `UserDefaults`, SwiftData or the log.
- **Distribution by sideload**, without StoreKit or App Store Connect (the user's decision on 2026-10-15).

## Where it lives

| Piece | Target |
| --- | --- |
| `Storefront`, `StoreApp`, `AppQuery`, `Account`, `AppVersion`, `DownloadRecord`, `DownloadProgress`, `DeviceIdentity`, `StoreError`; protocols `StoreCatalog`, `StoreEngine`, `AccountVault`, `DownloadRepository` | `IPADomain` |
| `ITunesCatalog` (search and lookup), `KeychainAccountVault`, `DownloadEntity` and `SwiftDataDownloadRepository`, `DownloadFolder` | `IPAData` |
| `IPAToolEngine` (Swift ↔ Go bridge), `JITStatus` | `IPAEngine` (depends on the `IPAToolCore` binary only on iOS and macOS) |
| Go bridge (`bridge/`), ipatool patches, `scripts/ipatool.sh` | repo root |
| `AccountsModel` (active account), `DownloadCenter` (queue, progress, cancellation), display texts | `FeatureCore` |
| Search, storefronts, app detail and versions | `FeatureSearch` |
| Downloads (library) | `FeatureLibrary` |
| Accounts and sign-in | `FeatureAccounts` |
| Settings (search, device identity, engine, erase everything) | `FeatureSettings` |
| Simulated engine for the simulator and the previews | `IPAMock` |

## Tabs and screens

Four tabs (`TabView` `.sidebarAdaptable`), as in DLiPA: **Search**, **Downloads**, **Accounts**, **Settings**.

### Search (`SearchScreen`)

- Native search bar (`.searchable`), placeholder "Name, bundle ID, link or app ID". `AppQuery` decides: text becomes a search; `com.exemplo.app` becomes a lookup by bundle; a number becomes a lookup by ID; a link `apps.apple.com/.../id123` becomes a lookup by the ID.
- Current storefront in the toolbar: flag and name ("🇧🇷 Brazil"); a tap opens the storefront list (`StorefrontScreen`, search by name, the current one marked). Default: the active account's storefront; without an account, the device's region.
- Results: app icon, name, row "v20.22.1 · iOS 16.0 · 330.5 MB" and a price chip when it is not free. Footer: how many results and in which storefront.
- Empty before searching: `EmptyStateView` with an example of two real result rows and the text saying what can be typed.

### App (`AppScreen`, route `.app(id:)`)

- Hero: large icon, name, developer, chips (current version, minimum system, size, price or "Free").
- Main action (`primaryButton()`): "Download v20.22.1". Without an account: "Sign In to Download" opens Accounts. Paid app: chip with the price and a footer explaining that only free apps can be obtained. Engine unavailable: the button opens the JIT guide.
- **Versions** section: loads the version IDs through the engine; each row shows the readable version when the metadata has already arrived (fetched on demand, in batches, only for the visible rows) and the external ID in `.secondary`. Tapping a version opens the confirmation (a one-page `GuideSheet`) with version, date and size, and the "Download vX" button.
- **Identifiers** section: bundle ID, app ID and link, each one copyable (a tap copies and vibrates) and `ShareLink` for the link.
- "Download by Version ID" field at the end, for whoever already has the ID.

### Downloads (`LibraryScreen`)

- **In Progress** section at the top when there is a download: icon, name and version, a bar that fills (linear `ProgressView`), "82.2 MB of 206.5 MB" and a cancel button. Phases: "Preparing the store engine" (first time, downloads the macOS components), "Getting license", "Downloading", "Signing package".
- One section per account (title: account name, footer with the e-mail and the total used), rows with icon, name, "v20.19.2 · 205.8 MB" and relative date.
- Local search by name or bundle ID. Actions per row: Share (`ShareLink` of the `.ipa`), Show in Finder (Mac), Delete (with confirmation). Install is left for later (see backlog).
- Empty: a filled-in example with two rows and the "Search Apps" button.

### Accounts (`AccountsScreen`)

- Hero with the active account: name, e-mail and a chip with the flag and the account's storefront.
- List of the other accounts (tap switches the active one; swipe removes, with confirmation). Toolbar `person.badge.plus` opens the sign-in.
- Sign-in (`SignInScreen`, sheet): e-mail and password; when Apple asks for the code, the same sheet switches to the 6-digit field ("Enter the code sent to your devices"). Footer: the password stays only in this device's Keychain.
- **Store Engine** section: engine state ("Ready", "Needs JIT", "Not available on this device") with the JIT guide.

### Settings

- **Store › Search**: "Results per Search" with choices 25, 50, 100, 200 (default 50; iTunes accepts up to 200). Replaces DLiPA's "Search Limit 0".
- **Store › Device Identity**: hero with the identifier that Apple sees (locally generated "MAC") and "Generate New Identity", with a confirmation (`GuideSheet`) explaining that the accounts need to sign in again; on confirming, the accounts leave the Keychain.
- **Store › Store Engine**: engine state ("Ready", "Needs JIT", "Not Available") in a chip, "How to Turn On JIT" (`.jit` guide) and "Check Again" when JIT is missing.
- **Data › Storage**: space used by the downloads in the hero and "Erase Everything" (erases accounts, downloads, preferences and the identity), with a two-page confirmation.
- Appearance, Language, Guides and About from the template; About credits ipatool (Majd Alfhaily) and DLiPA (Ahmed Bafkir) and has the source code (`byescaleira/ipa`). The store rows only exist in the window (the Mac `Settings` scene has no session).

### Guides

- **Meet IPA**: search, sign in, download (three pages).
- **Turn On JIT**: why the engine needs JIT, how to turn it on with StikDebug (steps and link) and what works without JIT.
- **Install an IPA**: AltStore/SideStore (steps and link), AirDrop to another device, Sideloadly on the computer (steps and link).
- **Privacy**: where accounts, identity and packages are kept; the app only talks to Apple.

## Engine (`IPAEngine`)

- The Go bridge exports C functions that receive and return JSON (`ipa_login`, `ipa_list_versions`, `ipa_version_metadata`, `ipa_purchase`, `ipa_download_start`, `ipa_task_status`, `ipa_task_cancel`, `ipa_free`). Long downloads return an identifier; Swift queries the progress.
- Swift keeps the account (the ipatool account JSON, with token and password) in the Keychain, one item per e-mail, and hands it to the bridge on each call. When Apple expires the token, the bridge signs in again with the saved password and returns the updated account.
- The device identity (6 bytes, locally administered MAC) is generated once and kept in the Keychain; the GUID sent to Apple is its hexadecimal.
- The SAP components (the `storeagent` extracted from the macOS IPSW by partial reading) and the cookies stay in `Application Support/Engine/`.
- `JITStatus` decides before calling the bridge: on the Mac always ready; on iOS ready only with `CS_DEBUGGED`; on visionOS, unavailable in this version (Go does not produce a binary for visionOS).

## Links

| Link | Opens |
| --- | --- |
| `ipa://search?q=<texto>` | Search with the text |
| `ipa://apps/<id>` | App detail |
| `ipa://downloads` | Downloads |
| `ipa://accounts` | Accounts |
| `ipa://accounts/new` | Account sign-in |
| `ipa://settings` | Settings |

## Stages

| Stage | Delivery |
| --- | --- |
| 1 | Domain and data (`Storefront`, `StoreApp`, `AppQuery`, `Account`, `DownloadRecord`, protocols), `ITunesCatalog`, `KeychainAccountVault`, downloads in SwiftData, `AccountsModel` and `DownloadCenter`, simulated engine, four tabs with minimal screens; removal of the `Item` example |
| 2.1 | Engine: Go bridge, `scripts/ipatool.sh`, `IPAToolCore.xcframework` (iOS, simulator, macOS), `IPAToolEngine`, `JITStatus` |
| 2.2 | Search, storefronts, app detail and versions — done |
| 2.3 | Downloads and accounts — done |
| 2.4 | Settings and guides — done |
| 3 | Integration, whole suite, verification in the simulator and on the Mac, README and build for sideload |
