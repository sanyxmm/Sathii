<div align="center">

# 🚗 Saathi

**Drive together, apart.**

A group-driving app: friends heading to the same place see each other's cars live on one map.
Everyone drives their own best route, and nobody has to call *"kahan ho?"*

`Expo` · `React Native` · `Firebase` · `Google Maps`

</div>

---

## ✨ What it does

Going to the same dinner, on a road trip or in a convoy? Saathi puts the whole group on one live map.

- 🗺️ **Live map**: everyone's car, route and ETA in one place
- 📍 **Quick messages**: one tap for "📍 Stopped here", "☕ Tea break" and more
- 🎙️ **Voice notes**: talk to the group without typing while you drive
- 📸 **Photos**: share the view from the road
- 👥 **Invite friends**: create a trip to a destination and share the invite
- 🛋️ **Lobby**: see who has joined before everyone sets off
- 🎉 **Trip end**: "Everyone made it 🎉" when the last car arrives
- 🕘 **Trip history**: past trips, stored on your phone only

## 📱 Screenshots

<!-- TODO: add screenshots -->
| Home | Lobby | Live map | Trip end |
|:---:|:---:|:---:|:---:|
| _soon_ | _soon_ | _soon_ | _soon_ |

## 🏗️ Architecture

```
┌──────────────── Phone (Expo / React Native) ────────────────┐
│  Sign-in → Home → Create trip → Lobby → Live map → Trip end │
│                                                             │
│  Backend interface, chosen at build time by APP_ENV         │
│     ├── test        → Mock backend                          │
│     └── production  → Firebase backend                     │
└──────────┬──────────────────────────────────┬───────────────┘
           ▼                                  ▼
   Mock server (Node)                 Firebase
   • trips in memory                  • Auth
   • fake "test drivers"              • Realtime data: trips, locations, messages
     who drive to the destination     • Storage: voice notes and photos
                                      • Cloud Messaging: notifications

   Both builds use Google Maps Platform for map display, routes and ETAs.
```

**Live location flow**

```
GPS → throttle (about every 5 s) → publish own position
    → other members receive it → markers move → ETAs refresh periodically
```

## 🧪 Two builds: Test and Production

One codebase produces two apps, switched by `APP_ENV`:

| | `APP_ENV=test` | `APP_ENV=production` |
|---|---|---|
| App name | **Saathi Test** | **Saathi** |
| Backend | Mock server | Firebase |
| Test drivers | ✅ Fake friends who drive to the destination | ❌ |
| "Test mode" banner | ✅ | ❌ |

Test-only code is left out of the production build.

## 🚀 Getting started

### Prerequisites

- Node.js (LTS) and npm
- Java JDK 17 and the Android SDK (for local APK builds)
- A Google Maps API key with **Maps SDK for Android** and **Routes API** enabled
- A Firebase project (production build only)

### Install

```bash
git clone https://github.com/sanyxmm/Sathii.git
cd Sathii
npm install
```

### Configure

Create a `.env` file (never commit it):

```bash
# Google Maps
GOOGLE_MAPS_API_KEY=your-key-here

# Test build: address of the mock server
MOCK_SERVER_URL=https://your-mock-server.example.com

# Production build: Firebase config
FIREBASE_API_KEY=...
FIREBASE_PROJECT_ID=...
FIREBASE_APP_ID=...
```

<!-- TODO: match these variable names to app.config.js -->

> 🔐 Restrict your Maps API key to the app's package name and signing SHA-1 in the Google Cloud console, and set daily quotas.

### Run the mock server

```bash
# TODO: confirm the mock server's folder and start command
cd server
npm install
npm start
```

### Run the app

```bash
npx expo start
```

### Build an APK

```bash
npm run apk:test         # Saathi Test: mock server and test drivers
npm run apk:production   # Saathi: Firebase
```

## 🔥 Firebase setup (production)

1. Create a Firebase project and add an Android app with your package name.
2. Enable **Authentication** (Google sign-in recommended).
3. Create a **Realtime Database** and deploy security rules that:
   - allow only trip members to read a trip
   - allow each user to write only their own location
4. Enable **Cloud Storage** for voice notes and photos.
5. Put the config values in `.env` and build with `npm run apk:production`.

## 🗺️ Roadmap

- [x] Android test APK with mock server and test drivers
- [x] Test and production build switch
- [ ] Host the mock server online (Render)
- [ ] Firebase production setup
- [ ] Release signing and Play Store (closed testing → production)
- [ ] Google Maps companion mode: navigate in Google Maps while Saathi shares in the background
- [ ] iPhone version
- [ ] CI/CD and over-the-air updates
- [ ] Cuter avatars, better invite text, camera (tap for a photo, hold for a video)

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| App | Expo, React Native |
| Maps | react-native-maps (Google), Google Routes API |
| Backend (prod) | Firebase Auth, Realtime Database, Storage, Cloud Messaging |
| Backend (test) | Node.js mock server with simulated drivers |
| Builds | Gradle (local), EAS (planned) |

## 🔒 Privacy

- Location is shared **only with members of your current trip, and only while the trip is active**.
- Trip history is stored **on your device**, not on our servers.

## 📄 License

<!-- TODO: choose a license, e.g. MIT, or "All rights reserved" if the code is private -->

---

<div align="center">
Made with ❤️ for every group that's ever asked <i>"kahan ho?"</i>
</div>
