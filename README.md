<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.playingHumanGames.premierCricketGO1">
    <img src="https://play-lh.googleusercontent.com/Ek-229uFe7jAFv4yfjV6JrlD7k2nKXahOtvjtbvW8RN-u2B1lVWwiSFQ91bJlazkgaKeKmmkDbjm-g_MJiSnGy8=w240-h480" width="128" alt="Official Premier Cricket GO! app icon">
  </a>
</p>

<h1 align="center">Premier Cricket GO! — Engineering Case Study</h1>

<p align="center">Unity engineering behind squad progression, Challenge Mode, onboarding, and live content for a tactical mobile cricket game.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Unity_6-000000?logo=unity&logoColor=white" alt="Unity 6">
  <img src="https://img.shields.io/badge/Language-C%23-512BD4" alt="C#">
  <img src="https://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <a href="https://play.google.com/store/apps/details?id=com.playingHumanGames.premierCricketGO1"><img src="https://img.shields.io/badge/Google_Play-Android_Beta-3DDC84?logo=googleplay&logoColor=white" alt="Android beta on Google Play"></a>
</p>

## The game

Premier Cricket GO! is an Android cricket strategy game from Playing Human Studio. You scout batters, set your squad, and combine Jokers to change the outcome of an over. Between matches you train the squad, upgrade players and batting slots, and earn rewards that open more of the game.

The Android beta reached **10K+ downloads** on Google Play by December 2026. [Play the beta and view the official trailer](https://play.google.com/store/apps/details?id=com.playingHumanGames.premierCricketGO1).

<p align="center">
  <img src="https://play-lh.googleusercontent.com/bdPJXiiovLu9UevyrohwjTrQEn8HhpW0-praGYc8TPBVJTZyLXeyLixdr0_ryYZ-Dh4fXr8wHDy_mjwJ8rBLBg=w2560-h1440-rw" width="200" alt="Premier Cricket GO! roster with active squad and reserve batters">
  <img src="https://play-lh.googleusercontent.com/Zsqd7qGRwBS_A2WHPx4VIuJJbMSnkGMAD0gaRpjUqHyuadLg6DKZJ-qGIgVtEniRbvaakVjzsyp2ygr8N8YH7w=w2560-h1440-rw" width="200" alt="Premier Cricket GO! batting screen showing the cricket pitch, score, and cards">
</p>

Official promotional previews from the [Google Play listing](https://play.google.com/store/apps/details?id=com.playingHumanGames.premierCricketGO1).

## My role

As a **Unity Game Systems Developer** at Playing Human Studio, I built metagame and platform systems and implemented player-facing flows for the redesign. The engineering details below describe work in the Unity project through December 2026.

| Area | My contribution |
| --- | --- |
| **Home, My Team, and My Base** | Implemented native Unity screens for Home, squad editing, Squad Training, and Media Days. Connected navigation and actionable badges to the underlying game state. |
| **Onboarding and progression** | Built the guided path through the first matches, scouting, squad setup, and a batting-slot upgrade. Connected Journey Missions, star rewards, and feature unlocks. |
| **Challenge Mode** | Implemented the redesigned hub and ladder screens, including squad preparation, reward presentation, and Blitz availability. Integrated Journey Mission unlocks and moved ladder loading to first open. |
| **Player data and live content** | Built Firebase-backed player data and sign-in flows, versioned catalog delivery, and tooling for publishing validated content. |
| **Live operations** | Implemented in-game Mail and reward presentation, push notification and player-support tooling, rewarded ads, Unity IAP, and analytics integrations. |

## Engineering decisions

### Resume onboarding from saved progress

A guided action can spend Energy, start a match, or grant a reward. I tied tutorial steps to saved checkpoints and action results so a returning player can resume the flow with their progress and prior transactions intact. The opening connects the first matches to scouting and squad upgrades through the same screens players use later.

### Load Challenge ladders on demand

The Challenge hub loads with Home, while each ladder loads the first time the player opens it. The ladder mounts visible rows as needed and reuses their visuals as the player navigates. I also overlapped independent startup requests and kept Home activation gated on required player data and catalogs.

### Validate live catalogs before use

I built a publishing and loading flow for versioned catalog bundles. A build can load compatible content from Firebase Storage, validate it, and use a stable snapshot for the session. Stable identifiers preserve earned match stars and reward claims when content is reordered. Older clients continue to receive the catalog format they support.

### Keep reward fulfillment consistent

I built rewarded-ad and purchase integrations around confirmed outcomes, with one-time guards for fulfillment. Progression, balances, and reward UI use the same player-data layer. A shared analytics interface sends game and economy events to the integrated providers.

The Unity project includes regression coverage for feature unlocks, Challenge ladder behavior, and live catalog validation.

## Technology

| Layer | Technology |
| --- | --- |
| **Client** | Unity 6, C#, Universal Render Pipeline, Unity UI (uGUI) |
| **Player data and live services** | Firebase Authentication, Cloud Firestore, Remote Config, Cloud Storage, Cloud Messaging |
| **Content delivery** | Unity Addressables |
| **Monetization** | Unity In-App Purchasing, Google Mobile Ads |
| **Analytics** | Firebase Analytics, ByteBrew, Tenjin, Meta SDK |

## About this repository

This is a public engineering case study. The playable Android beta is available on [Google Play](https://play.google.com/store/apps/details?id=com.playingHumanGames.premierCricketGO1).

Premier Cricket GO!, its artwork, and the official promotional previews belong to Playing Human Studio. The studio granted permission to publish this case study and retains all rights to the game and its artwork. [Playing Human Studio](https://playinghuman.studio)

Case study by [Dev Patel](https://github.com/Dev0910), Unity Game Systems Developer.
