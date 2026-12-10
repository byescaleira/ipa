# Distribution through AltStore PAL

Walkthrough to publish the notarized IPA on AltStore PAL (EU, Japan and Brazil). The decision is in [decisions.md](decisions.md); the unsigned sideload (AltStore Classic and SideStore) continues in the `source.json` of [byescaleira/apps](https://github.com/byescaleira/apps).

References: [Distribute with AltStore PAL](https://faq.altstore.io/developers/distribute-with-altstore-pal), [AltStore REST API](https://faq.altstore.io/developers/rest-api), [Submit for notarization (Apple)](https://developer.apple.com/help/app-store-connect/distributing-apps-in-the-european-union/submit-for-notarization).

## Steps

| # | Step | Who | Status |
| --- | --- | --- | --- |
| 1 | Accept the *Alternative Terms Addendum* in App Store Connect › Business › Agreements | user (Account Holder) | — |
| 2 | Get the **Developer ID** in App Store Connect › name in the corner › Edit Profile (it is a UUID, not the Team ID) | user | done |
| 3 | `POST https://api.altstore.io/register` with the Developer ID and the e-mail; returns a token | Claude, with the Developer ID | done on 2026-10-16 (token valid for 24 h) |
| 4 | App Store Connect › Users and Access › Integrations › Marketplace › `+`: paste the token, choose IPA, "Yes, send notifications" | user | done |
| 5 | Create the app in App Store Connect › Apps › `+` › New App (data below) | user | done |
| 6 | Xcode Cloud, workflow with iOS Archive (scheme **Production**, App Store Connect) on `feature/pal-notarization`, "Latest Release" environment (the local upload with the Xcode beta fails with error 90534) | user | build 1.0 (2) on TestFlight on 2026-10-16 (1.0 (1), with the cut Lottie and without Airbnb's signature, came back as Invalid Binary) |
| 7 | On the app page: fill in the metadata (below), App Review › Review Type › **Notarization**, choose build 1.0 (2) and submit | user | resubmitted on 2026-10-16 with build 2 (Waiting for Review), with the artwork from `docs/store` |
| 8 | After approval (the article mentioned about 30 h): get the build's **ADP ID** and the app's **Apple ID** (App Information) | user | — |
| 9 | Create the Patreon campaign in **BRL** with a tier of **R$ 24.90/month** for IPA; pass on the campaign URL and the tier ID | user | — |
| 10 | `POST https://api.altstore.io/adps` with the ADP ID, `GET …/adps/<id>` until the package is ready, and download it without altering any file (`manifest.json`, `signature` and the `.ipa` files) | Claude | — |
| 11 | Attach the package files to a Patreon post visible only to the IPA tier and publish it; the post URL becomes the `downloadURL` | user | — |
| 12 | Create `pal.json` (a source separate from `source.json`) with `marketplaceID`, `patreonURL` and, in the app, `patreon: { pledge: 24.90, currency: "BRL", tiers: [<ID>] }` | Claude | — |
| 13 | Add `https://byescaleira.github.io/apps/pal.json` in AltStore PAL | user | — |

## App data (step 5)

| Field | Value |
| --- | --- |
| Platforms | iOS |
| Name | IPA byescaleira |
| Primary Language | English (U.S.) |
| Bundle ID | `com.byescaleira.ipa` (created by Xcode on the first signing, or in Certificates, Identifiers & Profiles) |
| SKU | `com.byescaleira.ipa` |
| User Access | Full Access |

## Metadata (step 7)

**Subtitle** (up to 30 characters)

```text
Search apps in any App Store
```

**Promotional Text**

```text
Search any App Store country and see every app detail and identifier: version, minimum iOS, size, price, bundle ID and app ID.
```

**Description**

```text
IPA searches apps in any App Store country and shows the details developers and testers look for: version, minimum iOS, size, price, seller, bundle ID, app ID and link, each one ready to copy or share.

• Search by name, bundle ID, App Store link or app ID.
• Switch the store country from the toolbar and compare local prices and availability.
• Copy identifiers with a tap, or share the App Store link.
• Guides explain sideloading and installing a package on a device.

Privacy first: IPA has no servers, no analytics and no ads, and it talks only to Apple's public search service.

IPA is a rebuild of DLiPA by Ahmed Bafkir, built on the ideas of ipatool by Majd Alfhaily.
```

**Keywords**

```text
ipa,app store,bundle id,app id,storefront,versions,sideload,altstore,developer,search
```

| Field | Value |
| --- | --- |
| Support URL | `https://github.com/byescaleira/ipa/issues` |
| Marketing URL | `https://byescaleira.github.io/apps/` |
| Privacy Policy URL | `https://byescaleira.github.io/apps/privacy/` |
| Category | Utilities (secondary: Developer Tools) |
| Copyright | `2026 Rafael Escaleira` |
| Age Rating | all answers "None" / "No" |
| App Privacy | Data Not Collected |
| Price | Free |
| Review Type | Notarization |

**Screenshots:** if App Store Connect asks for them, I generate the 6.9" set in the iPhone 17 Pro Max simulator (1320 × 2868). The captures in `docs/screenshots/` are 6.3".

## Notes

- The notarized build uses `UnavailableStoreEngine` (Release): search and details work; login and download say that the engine is not available yet. The description above talks only about what the build does (AltStore PAL rule 2: the metadata must reflect the app); when the engine arrives, the description gains accounts and downloads.
- The PAL source is separate (`pal.json`): AltStore refuses to mix notarized and sideload apps in the same source.
- Each new version: bump `CURRENT_PROJECT_VERSION` (and `MARKETING_VERSION` when it changes), submit, notarize, process the ADP and add the version to `pal.json`.
- Billing: on AltStore PAL there is no one-off price; the app is unlocked for Patreon supporters and the minimum amount appears as a monthly price. AltStore charges no commission; Patreon charges its own and Apple charges the Core Technology Commission of 5% on digital sales. The price in App Store Connect stays free, because it only applies to the App Store.
- Whoever stops supporting loses updates and the app expires in 7 days.
- The unsigned sideload (`source.json`) stays free.
- Digital Services Act: App Store Connect marks the account as "non-trader". Selling to the EU tends to require trader status (public name, address, phone and e-mail); this stays pending, by the user's decision.
