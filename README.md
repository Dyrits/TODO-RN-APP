# TODO-RN-APP

A to-do mobile application built with React Native and Expo.

## About The Project

A React Native to-do app (Expo SDK 58).

### Built With

- React Native
- Expo

## Getting Started

### Prerequisites

- Node.js
- Expo

### Installation

```sh
npm install
npm start          # expo start (also: npm run android / ios / web)
```

## License

No license file is present in this repository.

## Contact

Dyrits - https://github.com/Dyrits

## Current toolchain

Use Node.js 26.13.0 LTS (`.nvmrc`) and `npm ci`. The app uses Expo SDK 58 and its matching React/React Native packages. Check package compatibility with `npx expo install --check` and `npx expo-doctor`.

Android, iOS and web JavaScript exports pass; native device builds and execution have not been tested. Splash configuration now uses the supported expo-splash-screen plugin with the original image, contain sizing and white background. Its appearance still needs verification on a release device build. Web checks cover seeded items, add and tap-to-delete. Remaining npm advisories are moderate Expo CLI glob/minimatch tooling advisories.
