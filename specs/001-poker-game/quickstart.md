# Quickstart: Poker Game

**Branch**: `001-poker-game` | **Date**: 2026-02-25

## Prerequisites

- Node.js 20+
- pnpm 9+
- Xcode 16.2+ (iOS) or Android Studio (Android)
- Firebase project (Spark/free tier)

## Setup

```bash
# Clone and install
git clone <repo-url>
cd no-chip-everywhere
pnpm install

# Configure Firebase
# 1. Create a Firebase project at console.firebase.google.com
# 2. Enable Firestore and Anonymous Auth
# 3. Download google-services.json (Android) and
#    GoogleService-Info.plist (iOS) into packages/app/

# Create development build
cd packages/app
npx expo prebuild
npx expo run:ios    # or npx expo run:android
```

## Project Structure

```
no-chip-everywhere/
├── packages/
│   ├── shared/              # Shared types + game engine
│   │   └── src/
│   │       ├── types/       # Room, Player, Hand, etc.
│   │       ├── engine/      # GameEngine interface + poker
│   │       ├── settlement/  # Settlement algorithm
│   │       └── index.ts
│   └── app/                 # React Native (Expo) app
│       ├── src/
│       │   ├── screens/     # Home, Room, Game, Settlement
│       │   ├── components/  # ChipStack, ActionBar, etc.
│       │   ├── hooks/       # useRoom, useGame, useHand
│       │   └── services/    # Firebase service layer
│       ├── app.json
│       └── metro.config.js
├── firebase/
│   └── firestore.rules
├── pnpm-workspace.yaml
├── turbo.json
├── tsconfig.json
└── .npmrc
```

## Development

```bash
# From repo root:
pnpm dev              # Start Expo dev server
pnpm check-types      # Type-check all packages
pnpm lint             # Lint all packages
pnpm test             # Run all tests

# From packages/shared:
pnpm test             # Run engine + settlement tests
```

## Testing a Poker Session

1. Build and run on 2+ devices (or simulators)
2. Device 1: Tap "Create Room" → note the room code
3. Device 2: Enter room code → join room
4. Device 1 (host): Configure buy-in, blinds → "Start Game"
5. Play a hand: blinds auto-posted → players bet → host
   advances rounds → host selects winner
6. End game: Host taps "End Game" → view settlement screen

## Key Commands

| Command           | Description                        |
|-------------------|------------------------------------|
| `pnpm dev`        | Start Expo dev server              |
| `pnpm build`      | Build all packages                 |
| `pnpm check-types`| TypeScript check across monorepo   |
| `pnpm lint`       | ESLint across monorepo             |
| `pnpm test`       | Jest tests across monorepo         |

## Firebase Emulator (Local Development)

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Start emulators (Firestore + Auth)
firebase emulators:start

# Point app to emulator (in app config)
# Set FIREBASE_EMULATOR=true in .env
```
