# OVspot for Android

OVspot helps people travelling in the Netherlands check when to leave, where to board and how their journey is progressing. It brings bus, tram, metro and train departures from different operators into one Android app. The interface is available in Dutch and English, with light and dark themes.

[Live map](https://ovspot.nl) · [Android test build](https://ovspot.nl/static/ovspot-app-test.html) · [Contact](https://ovspot.nl/contact)

## Following a journey

1. **Find a stop.** Open *Dichtbij* to see upcoming departures near you, or search for a stop or line. Save frequent stops and lines under *Favorieten*.
2. **Check the departure board.** See which departures have live updates and which follow the timetable. Check delays, cancellations and platform information before boarding.
3. **Follow the trip.** Tap a departure to open an automatically refreshed stop-by-stop timeline. Where position data is available, follow the vehicle on the map.
4. **Watch for disruptions.** Save a regular journey under *Mijn ritten* to narrow disruption notices to that trip. *Storingen* also shows relevant P2000 emergency reports and major rail incidents reported by ProRail.

## How the app gets its data

The Android client uses the OVspot API, which combines public transport data from multiple Dutch operators. Live coverage varies by service. A scheduled time on the board is a timetable entry, not confirmation of a vehicle's current position.

This repository contains the Expo and React Native client, written in TypeScript. The backend runs separately. Full functionality requires access to the OVspot API. The client uses per-device encryption for protected requests and Expo Updates for over-the-air updates.

## Run locally

Use Git, npm and a Node.js release with TypeScript stripping support. For Android testing, use a physical device or an emulator with a compatible Expo development build.

```sh
git clone https://github.com/nickdenboer7-dev/ovspot-android.git
cd ovspot-android
npm ci
npx expo start
```

The last command starts the development server. To compile and install a local Android build with the Android SDK configured, run `npm run android` instead.

For native maps, provide your own Android Maps SDK key through `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` or `GOOGLE_MAPS_API_KEY` before building. The EAS build configuration requires a key. See [app.config.js](app.config.js) for how the build reads it. Keep local credentials out of commits.

## Check a change

Run the TypeScript compiler and the Node test suite from the repository root.

```sh
npm run typecheck
node --experimental-strip-types --test tests/*.mjs
```

For a focused check of how the app generates unique URLs for departure board refreshes, run `node --experimental-strip-types --test tests/fresh-request.test.mjs`.

## Where to start in the code

| Area | Files |
| --- | --- |
| Screens and navigation | [Expo Router routes](app/) and [shared app state](context/AppProvider.tsx) |
| Nearby stops | [Stop clustering](lib/dichtbijClusters.ts) and [station groups](lib/stationGroups.ts) |
| Departures and journeys | [Departure row](components/VertrekRegel.tsx) and [trip timeline](components/RitverloopV2Screen.tsx) |
| Data access | [API client](lib/api.ts) and [device-specific requests](lib/deviceSecureApi.ts) |
| Language and accessibility | [Translations](lib/i18n.ts) and [accessibility helpers](lib/toegankelijkheid.ts) |
| Regression tests | [Tests and fixtures](tests/) |

## Feedback and contributions

Report a problem through the in-app feedback button or [the contact page](https://ovspot.nl/contact). For an incorrect departure, include the stop, line, direction, local date and scheduled time. Describe what you saw and what you expected. Remove personal details from screenshots.

For code changes, explain the user-visible effect, include a regression test where practical and list the checks you ran. For layout changes, screenshots in both Dutch and English help reviewers spot truncated labels.

OVspot is an independent personal project. I use AI tools to help write parts of the code and make the design decisions and test the app myself.
