# ArboDine Crew: POS & Staff (`arbodineemployeeapp`)

Restaurant staff and POS mobile application for **ArboDine** (Cashier, Head Chef/KDS, Chef, Waiter, Host, Delivery Driver, Attendance & Payslips), built with React Native and Expo (`expo ~58`).

## App Identifiers
- **Display Name:** `ArboDine Crew: POS & Staff`
- **Package Name:** `arbodineemployeeapp` (`v1.0.0`)
- **Expo Slug:** `arbodine-crew`
- **Expo Owner:** `arbordy-business-solutions-llp`
- **Android Package / iOS Bundle ID:** `com.arbodine.crew`
- **Firebase Project:** `arbordy-business-solutions` (`google-services.json`)

## Prerequisites
- Node.js 20 LTS & npm
- Expo CLI / EAS CLI (`npm install -g eas-cli`)
- Local Android upload keystore & `credentials.json` (for local credentials EAS builds)

## Installation
```bash
npm install
```

## Configuration (`app.json`)
- `expo.extra.BACKEND_URL` — Currently set to `https://backend.arbodine.com` (change only if pointing to a local dev API)
- `expo.extra.eas.projectId` — Linked EAS project ID (`327327e5-b216-4e49-ba04-b7ab86ad3ecc`)

## Scripts & Builds
- `npm start` — Start Expo Metro bundler
- `npm run android` / `npm run ios` / `npm run web` — Launch target platform
- `npm run lint` — Run ESLint (`--max-warnings=-1`)
- `eas build -p android --profile preview` — Build internal APK (`eas.json`)
- `eas build -p android --profile production` — Build Play Store AAB (`app-bundle`)
