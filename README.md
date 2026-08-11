<p align="center">
  <img src="docs/media/premier-cricket-go-icon.webp" alt="Premier Cricket GO icon featuring a stylized cricketer" width="180">
</p>

<h1 align="center">Premier Cricket GO — Engineering Case Study</h1>

<p align="center">
  A shipped mobile-game case study covering the metagame, player-data, live-configuration, monetization, content-delivery, and analytics systems I built for Premier Cricket GO.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-6000.4.9f1-000000?logo=unity&logoColor=white" alt="Unity 6000.4.9f1">
  <img src="https://img.shields.io/badge/C%23-Game_Systems-512BD4?logo=csharp&logoColor=white" alt="C# game systems">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Firebase-13.6.0-FFCA28?logo=firebase&logoColor=black" alt="Firebase 13.6.0">
  <a href="https://play.google.com/store/apps/details?id=com.playingHumanGames.premierCricketGO1"><img src="https://img.shields.io/badge/Google_Play-5K%2B_downloads-414141?logo=googleplay&logoColor=white" alt="5K+ downloads on Google Play"></a>
</p>

## Overview

[Premier Cricket GO](https://play.google.com/store/apps/details?id=com.playingHumanGames.premierCricketGO1) is a tactical, card-driven mobile cricket game by [Playing Human Studio](https://playinghuman.studio). Players build a squad, collect and combine Jokers, develop their team, and progress through short strategic matches.

The public beta currently presents 60+ Jokers, 45+ collectible players, five player rarities, layered progression, and offline play. Google Play displays 5K+ downloads as of August 2026.

> This is a documentation-only engineering case study. The production source, Unity project, configuration, internal documentation, and private metrics are intentionally not included.

| | |
| --- | --- |
| **Studio** | Playing Human Studio |
| **My role** | Dev Patel — Unity Game Systems Developer |
| **Platform** | Android |
| **Public status** | Google Play beta |
| **Contribution scope** | Metagame systems and platform integrations |

## Product preview

<table>
  <tr>
    <td width="50%"><img src="docs/media/gameplay.png" alt="Premier Cricket GO match screen with outcome cards and Jokers"></td>
    <td width="50%"><img src="docs/media/squad-editing.png" alt="Premier Cricket GO squad editing screen"></td>
  </tr>
  <tr>
    <td align="center"><sub>Card-driven cricket outcomes and Joker combinations</sub></td>
    <td align="center"><sub>Multi-deck squad editing and player swapping</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/media/team-collection.png" alt="Premier Cricket GO player collection and team screen"></td>
    <td width="50%"><img src="docs/media/pack-opening.png" alt="Premier Cricket GO player pack opening screen"></td>
  </tr>
  <tr>
    <td align="center"><sub>Collectible players, rarities, levels, and team composition</sub></td>
    <td align="center"><sub>Player acquisition through configurable pack banners</sub></td>
  </tr>
</table>

All images above are official Google Play media used with permission.

## What I owned

I designed and implemented the game's metagame and platform-integration layer. My work connected progression, persistence, live configuration, monetization, content delivery, and analytics into a consistent player journey.

| Area | Contribution |
| --- | --- |
| **Progression and economy** | Resource flows, energy, player and slot upgrades, daily login, missions, achievements, AFK rewards, collection progression, and configurable pack systems |
| **Player data** | In-memory runtime state, Firebase-backed synchronization, and event-driven UI refreshes |
| **Identity and startup** | Firebase initialization, device identity, optional Google sign-in, dependency sequencing, and recoverable startup failures |
| **Live configuration** | Remotely delivered game catalogs with validation, immutable runtime snapshots, retry behavior, and explicit failure states |
| **Monetization** | Rewarded-ad lifecycle and reward safety, Unity IAP initialization and fulfillment flow, and monetization analytics |
| **Content delivery** | Addressables-based loading and remote-content delivery for Android |
| **Analytics** | A unified event layer routing consistent gameplay and economy events to multiple analytics providers |

The core match engine and work owned by other team members are outside my claimed contribution scope.

## System architecture

The diagram below is intentionally high level. It communicates system boundaries without exposing proprietary schemas, identifiers, or service configuration.

```mermaid
flowchart LR
    Player["Player actions"] --> Client["Unity client"]

    subgraph Runtime["Metagame runtime"]
        Systems["Progression, economy, missions, rewards"]
        State["In-memory player state"]
        Events["Domain and UI events"]
    end

    Client --> Systems
    Systems --> State
    State --> Events
    Events --> Client

    State <--> Firebase["Firebase Auth and Firestore"]

    RemoteConfig["Firebase Remote Config"] --> Validation["Catalog validation"]
    Validation --> Snapshots["Immutable runtime snapshots"]
    Snapshots --> Systems

    Addressables["Addressables content delivery"] --> Client
    Client --> Ads["Rewarded ads"]
    Client --> IAP["Unity IAP"]

    Systems --> Analytics["Unified analytics layer"]
    Analytics --> Providers["Firebase Analytics, ByteBrew, Tenjin, Meta"]
```

### Progression and economy

The metagame uses a centralized resource layer so spending, rewards, persistence, mission progress, and UI updates follow the same rules. Daily rewards, achievements, player development, slot upgrades, energy, collection systems, and AFK rewards build on that shared foundation instead of maintaining isolated balances.

This approach made economy changes easier to reason about and reduced the risk of one feature granting or spending resources differently from another.

### Player data and authentication

Player actions update an in-memory model, notify the interface through domain events, and persist through Firestore-backed operations. This keeps UI behavior responsive without coupling individual screens directly to cloud APIs. Google sign-in is an optional account path layered over the Firebase startup flow.

Startup dependencies are sequenced deliberately: the game does not enter the main experience until required player data and live catalogs are ready. Recoverable failures return the player to an explicit retry path rather than silently starting with incomplete state.

### Remote configuration and live content

Progression catalogs and other live game data are delivered outside the application build. Incoming documents are parsed and validated before they can become immutable runtime snapshots. Invalid or incomplete data is rejected, keeping a malformed live update from partially changing the active session.

Addressables provide a separate delivery path for remotely hosted content. Runtime loading, dependency downloads, progress reporting, and address resolution remain isolated from the systems that consume the content.

### Ads and in-app purchases

Rewarded-ad flows distinguish an SDK reward callback from close, timeout, no-fill, and failure events. Progression advances only after confirmed reward delivery, and one-time guards prevent duplicate grants when multiple callbacks arrive during a single ad lifecycle.

The purchase layer uses Unity IAP for initialization, product handling, fulfillment, and analytics integration. Purchase concerns remain separated from the resource layer that applies the resulting entitlement or currency change.

### Analytics pipeline

A single analytics facade normalizes event names and parameters before dispatching them to Firebase Analytics, ByteBrew, Tenjin, and Meta. Gameplay systems emit one semantic event instead of knowing the requirements of every analytics SDK.

This reduced integration duplication and kept economy, progression, popup, tutorial, advertising, and purchase telemetry consistent.

## Selected engineering decisions

| Problem | Decision | Result |
| --- | --- | --- |
| Ad networks can emit close and reward callbacks in different orders | Treat only the reward callback as success and make fulfillment one-time | Failed, skipped, or closed ads cannot advance rewarded progression |
| Live game data can be incomplete or malformed | Validate complete documents before publishing immutable session snapshots | Runtime systems never consume partially accepted catalogs |
| Many features modify the same player resources | Route changes through a shared resource and persistence layer | Consistent balance updates, mission progress, saves, and UI events |
| Multiple analytics SDKs expect different calls | Dispatch normalized events through one integration boundary | Gameplay code stays independent from provider-specific APIs |
| Player-facing screens should not call cloud APIs directly | Keep runtime state and UI events behind the player-data layer | Interface code reacts to domain changes while persistence stays centralized |

## Reliability and testing

The production project includes targeted Unity tests around high-risk metagame behavior, including rewarded-ad lifecycle handling, resource spending, daily login, AFK reward claims, league safety, progression, and team management.

Additional reliability measures include:

- Explicit success and failure results for asynchronous monetization flows.
- Catalog validation before remote data reaches runtime consumers.
- One-time guards around rewards, claims, and event registration.
- Separation between authoring data, validated runtime data, and persisted player data.
- Centralized analytics and resource boundaries to reduce integration drift.

## Technology

| Layer | Technology |
| --- | --- |
| **Engine** | Unity 6000.4.9f1, C# |
| **Rendering** | Universal Render Pipeline 17.4.0 |
| **Backend** | Firebase Unity SDK 13.6.0 — Authentication, Firestore, Remote Config, Analytics |
| **Authentication** | Firebase Authentication and Google Sign-In |
| **Purchases** | Unity In-App Purchasing 5.4.1 |
| **Advertising** | Google Mobile Ads rewarded-ad integration |
| **Content delivery** | Addressables for Android 1.0.10 |
| **Analytics** | Firebase Analytics, ByteBrew, Tenjin, Meta SDK |
| **Target platform** | Android |

## Repository boundaries

This repository contains only this case study and official public-facing media. It does **not** contain:

- Game source code, assemblies, scenes, prefabs, ScriptableObjects, or project settings.
- Firebase configuration, credentials, service identifiers, or database schemas.
- Internal design documents, private analytics, revenue, retention, or performance data.
- Git history copied or rewritten from the production repository.

The repository is therefore not a playable build and has no setup or installation instructions. Its purpose is to document shipped engineering work while preserving the studio's proprietary implementation.

## Attribution

Premier Cricket GO, its characters, screenshots, branding, and all associated game intellectual property belong to [Playing Human Studio](https://playinghuman.studio). This case study is published with company permission. No open-source license or right to reuse the game media is granted.

Engineering case study by [Dev Patel](https://github.com/Dev0910), Unity Game Systems Developer.

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.playingHumanGames.premierCricketGO1"><strong>View Premier Cricket GO on Google Play</strong></a>
</p>
