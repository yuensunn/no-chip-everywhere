# Implementation Plan: Poker Game

**Branch**: `001-poker-game` | **Date**: 2026-02-25 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-poker-game/spec.md`

## Summary

Build a real-time poker chip tracker app that replaces physical
poker chips for in-person Texas Hold'em games. Players use
physical cards; the app handles blind posting, betting action
tracking, pot/side pot calculation, and end-of-session
settlement with real currency amounts. Host controls all game
flow. Built as a TypeScript monorepo with React Native (Expo)
frontend and Firestore backend.

## Technical Context

**Language/Version**: TypeScript 5.x (strict mode)
**Primary Dependencies**: Expo SDK 53, React Native,
@react-native-firebase/firestore, react-native-google-mobile-
ads v16.x
**Storage**: Cloud Firestore (free tier)
**Testing**: Jest + React Native Testing Library (unit),
Firestore emulator (integration)
**Target Platform**: iOS + Android (via Expo)
**Project Type**: Mobile app (monorepo)
**Performance Goals**: <200ms action latency, <2s cross-device
sync
**Constraints**: Firebase Spark (free) tier, <50 MB app size
**Scale/Scope**: 2-10 players/room, 1000 MAU on free tier

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after
Phase 1 design.*

| Principle | Status | Evidence |
|-----------|--------|----------|
| I. Mobile-First UX | PASS | Chip tracker designed for one-handed use, <200ms latency target, minimal screens |
| II. Real-Time Rooms | PASS | Firestore onSnapshot provides <2s sync. Room codes shared in person. No lobby. 60s reconnection window. |
| III. Game Extensibility | PASS | GameEngine interface in shared package. Poker is first module. Adding Blackjack requires no room/ledger changes. |
| IV. Monorepo TypeScript | PASS | pnpm workspaces + Turborepo. packages/shared + packages/app. Strict TS enforced. Expo for cross-platform. Firestore for real-time. |
| V. Cost-Conscious | PASS | Firestore free tier supports ~1000 MAU. Ads only between hands. No paid features. AdMob via react-native-google-mobile-ads. |

**Post-design re-check**: All gates still pass. The game
engine interface (Principle III) is defined as a pure function
library in the shared package, ensuring extensibility. Firestore
free tier math confirms viability (R2 in research.md).

## Project Structure

### Documentation (this feature)

```text
specs/001-poker-game/
├── plan.md              # This file
├── spec.md              # Feature specification
├── research.md          # Phase 0 research decisions
├── data-model.md        # Firestore document structure
├── quickstart.md        # Dev setup guide
├── contracts/
│   ├── firestore-schema.md    # Firestore schema contract
│   └── game-engine-interface.md  # Game engine interface
├── checklists/
│   └── requirements.md  # Spec quality checklist
└── tasks.md             # Phase 2 output (/speckit.tasks)
```

### Source Code (repository root)

```text
no-chip-everywhere/
├── packages/
│   ├── shared/                    # Shared types + game logic
│   │   ├── src/
│   │   │   ├── types/
│   │   │   │   ├── room.ts        # Room, Player types
│   │   │   │   ├── game.ts        # Game, Hand, Pot types
│   │   │   │   ├── actions.ts     # PlayerAction, ValidAction
│   │   │   │   └── settlement.ts  # Settlement, Transfer types
│   │   │   ├── engine/
│   │   │   │   ├── interface.ts   # GameEngine interface
│   │   │   │   ├── poker.ts       # Texas Hold'em implementation
│   │   │   │   └── betting.ts     # Betting rules (min raise, etc.)
│   │   │   ├── settlement/
│   │   │   │   └── calculator.ts  # Min cash flow algorithm
│   │   │   ├── utils/
│   │   │   │   ├── room-code.ts   # Code generation (no ambiguous chars)
│   │   │   │   └── chip-math.ts   # Pot splitting, odd chip rules
│   │   │   └── index.ts
│   │   ├── __tests__/
│   │   │   ├── engine/
│   │   │   │   ├── poker.test.ts
│   │   │   │   └── betting.test.ts
│   │   │   ├── settlement/
│   │   │   │   └── calculator.test.ts
│   │   │   └── utils/
│   │   │       └── chip-math.test.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── app/                       # React Native (Expo) app
│       ├── src/
│       │   ├── screens/
│       │   │   ├── HomeScreen.tsx        # Create/Join room
│       │   │   ├── LobbyScreen.tsx       # Player list, config
│       │   │   ├── GameScreen.tsx        # Main game table
│       │   │   ├── SettlementScreen.tsx  # Who owes whom
│       │   │   └── LedgerScreen.tsx      # Running totals
│       │   ├── components/
│       │   │   ├── ChipStack.tsx         # Chip count display
│       │   │   ├── PlayerCard.tsx        # Player at table
│       │   │   ├── ActionBar.tsx         # Fold/Check/Call/Raise
│       │   │   ├── PotDisplay.tsx        # Main + side pots
│       │   │   ├── BetSlider.tsx         # Raise amount selector
│       │   │   ├── TimerBar.tsx          # Turn countdown
│       │   │   ├── HostControls.tsx      # Next Round, Showdown
│       │   │   ├── WinnerSelector.tsx    # Pick winner at showdown
│       │   │   └── AdBanner.tsx          # Non-intrusive ad
│       │   ├── hooks/
│       │   │   ├── useRoom.ts            # Room CRUD + listeners
│       │   │   ├── useGame.ts            # Game lifecycle
│       │   │   ├── useHand.ts            # Hand state + actions
│       │   │   ├── useLedger.ts          # Real-time ledger calc
│       │   │   └── usePresence.ts        # Heartbeat + disconnect
│       │   ├── services/
│       │   │   ├── firebase.ts           # Firebase init + config
│       │   │   ├── room-service.ts       # Room Firestore ops
│       │   │   ├── game-service.ts       # Game Firestore ops
│       │   │   └── ad-service.ts         # AdMob integration
│       │   ├── navigation/
│       │   │   └── AppNavigator.tsx      # Screen navigation
│       │   └── config/
│       │       └── constants.ts          # Defaults, limits
│       ├── app.json
│       ├── metro.config.js
│       ├── package.json
│       └── tsconfig.json
├── firebase/
│   ├── firestore.rules               # Security rules
│   └── firestore.indexes.json        # Index definitions
├── pnpm-workspace.yaml
├── turbo.json
├── tsconfig.json                      # Root TS config
├── .npmrc                             # node-linker=hoisted
└── package.json                       # Root workspace config
```

**Structure Decision**: Monorepo with two packages — `shared`
(pure TypeScript library) and `app` (Expo React Native). No
separate backend package because Firestore is serverless;
security rules live in `firebase/`. This matches Constitution
Principle IV (Monorepo TypeScript) while keeping the structure
minimal per the "simple but polished" mandate.

## Complexity Tracking

No constitution violations. Structure is minimal:
- 2 packages (shared + app) — well within reason
- No abstractions beyond the GameEngine interface (required
  by Principle III for extensibility)
- No Cloud Functions for v1 (presence via client heartbeats)
