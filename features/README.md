# Ethora SDK Feature Matrix

> **Version:** 26.12  ·  **Last reviewed:** 2026-12-21  ·  Legend: ✅ Present  ·  🟡 Partial  ·  🛠 Roadmap  ·  — Absent

High-level capability coverage across all Ethora SDKs. Source of truth is [`features.yaml`](features.yaml). Detailed view by category, with evidence paths: [views/by-category.md](views/by-category.md).

## Coverage summary

| SDK | Present | Partial | Roadmap | Absent | Coverage |
|---|---:|---:|---:|---:|---:|
| **React.js (Web)** | 43 | 0 | 0 | 2 | 96% |
| **React Native** | 43 | 0 | 1 | 1 | 96% |
| **Android (Kotlin)** | 43 | 0 | 0 | 2 | 96% |
| **iOS (Swift)** | 43 | 0 | 0 | 2 | 96% |
| **Flutter** | 43 | 0 | 0 | 2 | 96% |
| **WordPress** | 3 | 6 | 0 | 36 | 13% |

_Coverage = (present + partial × 0.5) / 45 features._

## SDK overview

- **[React.js (Web)](https://github.com/dappros/ethora-chat-component)** — Web SDK for React.js and any JavaScript app (npm @ethora/chat-component).
- **[React Native](https://github.com/dappros/ethora-chat-component-rn)** — React Native and Expo SDK for iOS and Android (npm @ethora/chat-component-rn).
- **[Android (Kotlin)](https://github.com/dappros/ethora-sdk-android)** — Native Kotlin + Jetpack Compose. JitPack-distributed.
- **[iOS (Swift)](https://github.com/dappros/ethora-sdk-swift)** — Native iOS SDK, Swift and SwiftUI, distributed via Swift Package Manager.
- **[Flutter](https://github.com/dappros/ethora-sdk-flutter)** — Flutter SDK for iOS and Android.
- **[WordPress](https://github.com/dappros/ethora-wp-plugin)** — Bot-widget plugin, not a full chat SDK. Embeds a single bot-to-user widget.

## Full matrix

| Feature | React.js (Web) | React Native | Android (Kotlin) | iOS (Swift) | Flutter | WordPress |
|---|---|---|---|---|---|---|
| **Authentication** |  |  |  |  |  |  |
| Email/password signup | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Email/password login | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| JWT login (bring your own token) | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| OAuth / social login | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 |
| Anonymous / guest login | — | 🛠 | — | — | — | — |
| Logout | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 |
| Token refresh | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **Messaging** |  |  |  |  |  |  |
| Send text message | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 |
| Edit message | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Delete message | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Reply to message | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Message reactions | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| @mentions | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Typing indicator | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Delivery status indicators | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Message history (MAM pagination) | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **Media** |  |  |  |  |  |  |
| Send/receive images | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Send/receive video | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Send/receive files | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Audio messages | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Inline media preview | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **Rooms** |  |  |  |  |  |  |
| 1:1 direct messaging | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 |
| Group chat (MUC) | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Single-room mode | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Create room | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Invite users to room | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Leave room | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Room metadata | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **Presence & Unread** |  |  |  |  |  |  |
| Online/offline presence | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Last-seen timestamp | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Unread message counter | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **Notifications** |  |  |  |  |  |  |
| Push notifications (FCM/APNS/Web Push) | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| In-app notifications | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **AI / Bots** |  |  |  |  |  |  |
| RAG bot integration | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| AI auto-response triggers | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 |
| Message translation | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **UI** |  |  |  |  |  |  |
| Prebuilt chat component | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Theme customization | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Dark mode | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| Custom component overrides | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| i18n / localization | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 |
| **Platform** |  |  |  |  |  |  |
| Self-hosted server support | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Provision new app via SDK | — | — | — | — | — | — |
| Offline message cache | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **Voice & Video Calls** |  |  |  |  |  |  |
| Voice and video calls | ✅ | ✅ | ✅ | ✅ | ✅ | — |

## Methodology

All Ethora chat SDKs (React.js, React Native, Android, iOS, Flutter) ship the same feature set, confirmed by the Ethora team in December 2026. Evidence paths from the April 2026 code audit are kept where they exist. Public feature list with platform availability: https://ethora.com/chat-sdk/features/

Next scheduled review: 2027-01 (with the next release line)

## Updating this matrix

1. Edit `features.yaml` — the single source of truth.
2. Run `cd features/scripts && npm install && npm run render` to regenerate `README.md` and `views/by-category.md`.
3. Commit both the YAML and rendered output so diffs are visible in PRs.

