# Tasks: Poker Game

**Input**: Design documents from `/specs/001-poker-game/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Not explicitly requested in spec. Test files are listed in the project structure (plan.md) but test tasks are omitted per template rules. Add test phases if desired.

**Organization**: Tasks are grouped by user story (P1–P5 from spec.md) to enable independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2)
- All paths are relative to repository root (`no-chip-everywhere/`)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize pnpm monorepo, Turborepo, TypeScript, Expo app, and Firebase scaffolding per research decisions R1/R3.

- [ ] T001 Create root package.json with pnpm workspace config, .npmrc (`node-linker=hoisted`), and pnpm-workspace.yaml listing `packages/*`
- [ ] T002 Configure Turborepo pipeline (lint, check-types, test, build) in turbo.json
- [ ] T003 [P] Create root tsconfig.json with strict mode, project references to packages/shared and packages/app
- [ ] T004 [P] Initialize packages/shared with package.json, tsconfig.json, and empty src/index.ts barrel export
- [ ] T005 [P] Initialize packages/app as Expo project with app.json, package.json, tsconfig.json, and metro.config.js (monorepo-aware Metro config)
- [ ] T006 [P] Configure ESLint with TypeScript support at root level (shared config for both packages)
- [ ] T007 [P] Create firebase/ directory with placeholder firestore.rules and empty firestore.indexes.json

**Checkpoint**: `pnpm install` succeeds, `pnpm check-types` passes on empty project, Expo dev server starts.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Define all shared types, GameEngine interface, Firebase service init, navigation shell, and app constants. MUST complete before any user story.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T008 [P] Define Room and PlayerData types (matching firestore-schema.md RoomDoc/PlayerData) in packages/shared/src/types/room.ts
- [ ] T009 [P] Define GameDoc, HandDoc, PotData, and PlayerStateData types (matching firestore-schema.md) in packages/shared/src/types/game.ts
- [ ] T010 [P] Define PlayerAction, ValidAction, and ActionType types (matching game-engine-interface.md) in packages/shared/src/types/actions.ts
- [ ] T011 [P] Define SettlementDoc, TransferData types (matching firestore-schema.md) in packages/shared/src/types/settlement.ts
- [ ] T012 [P] Define GameEngine interface and supporting types (GameConfigField, ValidationResult, PlayerSeat, HandState, PotState, PlayerHandState) in packages/shared/src/engine/interface.ts
- [ ] T013 [P] Implement room code generator (4-6 alphanumeric, no ambiguous chars O/0/I/l) in packages/shared/src/utils/room-code.ts
- [ ] T014 Update packages/shared/src/index.ts barrel export to re-export all types, engine interface, and utils
- [ ] T015 [P] Configure Firebase initialization and anonymous auth in packages/app/src/services/firebase.ts
- [ ] T016 [P] Define app constants (defaults for buy-in, blinds, timer, max players, heartbeat interval, reconnect window) in packages/app/src/config/constants.ts
- [ ] T017 Set up AppNavigator with screen stubs (Home, Lobby, Game, Ledger, Settlement) in packages/app/src/navigation/AppNavigator.tsx

**Checkpoint**: All shared types compile, `pnpm check-types` passes, app launches with navigation between stub screens, Firebase connects.

---

## Phase 3: User Story 1 — Room Creation & Player Join (Priority: P1) 🎯 MVP

**Goal**: A host creates a room with a join code, other players join via code, all see each other in a lobby, host configures and starts the game. Disconnected players can rejoin within 60 seconds.

**Independent Test**: Open app on 2+ devices. Device 1 creates a room, Device 2 joins via code. Both see each other in the lobby. Host configures buy-in/blinds and taps "Start Game" — both devices transition to game screen.

### Implementation for User Story 1

- [ ] T018 [US1] Implement room-service (createRoom with code lookup doc, joinRoom, leaveRoom, updateConfig, transferHost) in packages/app/src/services/room-service.ts
- [ ] T019 [US1] Implement useRoom hook (room CRUD, onSnapshot listener for real-time sync, player list state) in packages/app/src/hooks/useRoom.ts
- [ ] T020 [US1] Implement usePresence hook (heartbeat every 10s updating lastSeen, detect disconnected players >30s, 60s reconnect window) in packages/app/src/hooks/usePresence.ts
- [ ] T021 [P] [US1] Implement PlayerCard component (display name, chip stack, connection status indicator, host badge) in packages/app/src/components/PlayerCard.tsx
- [ ] T022 [P] [US1] Implement ChipStack component (formatted chip count display with currency symbol) in packages/app/src/components/ChipStack.tsx
- [ ] T023 [US1] Implement HomeScreen (create room button, join room with code input, display name entry) in packages/app/src/screens/HomeScreen.tsx
- [ ] T024 [US1] Implement LobbyScreen (player list using PlayerCard, game config form for host: buy-in, blinds, timer, chip-to-currency ratio, currency symbol, max players; "Start Game" button for host only) in packages/app/src/screens/LobbyScreen.tsx
- [ ] T025 [US1] Write Firestore security rules for `codes` and `rooms` collections (any auth user can create/join, host-only config updates, own-player field updates, host transfer) in firebase/firestore.rules

**Checkpoint**: Full room lifecycle works — create, join via code, see all players, configure game, start game. Disconnect/reconnect within 60s preserves seat. Host transfer works when host leaves.

---

## Phase 4: User Story 2 — Core Poker Hand (Priority: P2)

**Goal**: Play a complete Texas Hold'em hand using digital chip tracking. Blinds auto-post, players bet/fold/call/raise on their turn, pots and side pots calculate in real time, host advances rounds and selects winner(s) at showdown, dealer button rotates.

**Independent Test**: Start a game with 3+ players. Verify: blinds post correctly, each player sees only valid actions on their turn, pot updates in real time on all devices, host advances through all 4 rounds, host selects winner, chips transfer, dealer rotates, next hand begins.

**Dependencies**: Requires US1 complete (room must exist to play hands).

### Implementation for User Story 2

- [ ] T026 [P] [US2] Implement chip-math utilities (pot splitting with remainder to left of dealer, odd chip distribution) in packages/shared/src/utils/chip-math.ts
- [ ] T027 [P] [US2] Implement betting rules engine (calculateMinRaise, calculateCallAmount, getValidActionsForPlayer, isRoundComplete) in packages/shared/src/engine/betting.ts
- [ ] T028 [US2] Implement Texas Hold'em poker engine implementing GameEngine interface (createHand with auto-blinds, getValidActions, applyAction, advancePhase through preflop→flop→turn→river→showdown, awardPot with split support, checkAutoWin, isHandComplete) in packages/shared/src/engine/poker.ts
- [ ] T029 [US2] Update packages/shared/src/index.ts to export poker engine, betting, and chip-math modules
- [ ] T030 [US2] Implement game-service (startGame, createHand, writeHandState after engine calls, endGame, undoPotAward using undoSnapshot) in packages/app/src/services/game-service.ts
- [ ] T031 [US2] Implement useGame hook (game lifecycle: start game creates Game doc, track currentHandId, dealer rotation, hand count, end game trigger) in packages/app/src/hooks/useGame.ts
- [ ] T032 [US2] Implement useHand hook (onSnapshot listener for hand doc, call engine.getValidActions for current player, dispatch actions via engine.applyAction + game-service write, turn timer countdown with auto-fold) in packages/app/src/hooks/useHand.ts
- [ ] T033 [P] [US2] Implement ActionBar component (fold/check/call/raise/all-in buttons, disabled states based on ValidAction[], call amount display) in packages/app/src/components/ActionBar.tsx
- [ ] T034 [P] [US2] Implement BetSlider component (raise amount selector with min/max from ValidAction, preset buttons for 1/2 pot, pot, all-in) in packages/app/src/components/BetSlider.tsx
- [ ] T035 [P] [US2] Implement PotDisplay component (main pot amount, side pot list with eligible player names) in packages/app/src/components/PotDisplay.tsx
- [ ] T036 [P] [US2] Implement TimerBar component (countdown progress bar, seconds remaining, visual urgency at <5s) in packages/app/src/components/TimerBar.tsx
- [ ] T037 [P] [US2] Implement HostControls component (Next Round button per phase, Showdown button, Undo Last Award button, disabled states based on hand phase) in packages/app/src/components/HostControls.tsx
- [ ] T038 [P] [US2] Implement WinnerSelector component (list of active players with multi-select checkboxes, confirm award button, pot index selector for side pots) in packages/app/src/components/WinnerSelector.tsx
- [ ] T039 [US2] Implement GameScreen (table layout: PlayerCard ring around PotDisplay, current player's ActionBar + BetSlider at bottom, HostControls for host, TimerBar for active turn, WinnerSelector modal at showdown, last action display) in packages/app/src/screens/GameScreen.tsx
- [ ] T040 [US2] Add Firestore security rules for `games` and `hands` subcollections (host-only phase advance/award, current-turn-player-only action writes, read access for room members) in firebase/firestore.rules

**Checkpoint**: Complete hand plays through all phases. Blinds auto-post, betting enforced, side pots created on all-in, host advances rounds, host selects winner, chips distribute, dealer rotates, new hand starts after pause. Undo award works before next hand.

---

## Phase 5: User Story 3 — Session Ledger & Settlement (Priority: P3)

**Goal**: Players view a live ledger showing net profit/loss at any time. When the host ends the game, the app calculates optimized settlement transfers in real currency showing who owes whom with minimum transactions.

**Independent Test**: After playing several hands with known chip movements, verify ledger shows correct totals. End game and confirm settlement matches manual calculation with minimum transfers. Mark payments as settled and verify status updates across devices.

**Dependencies**: Requires US2 complete (needs game/hand data to calculate ledger).

### Implementation for User Story 3

- [ ] T041 [US3] Implement settlement calculator (greedy min cash flow: net balances × chip-to-currency ratio, match largest debtor/creditor, at most N-1 transfers) in packages/shared/src/settlement/calculator.ts
- [ ] T042 [US3] Update packages/shared/src/index.ts to export settlement calculator
- [ ] T043 [US3] Implement useLedger hook (compute per-player: chipStack, totalBuyIn, net P/L, currency amounts from chip-to-currency ratio; real-time recalculation on room snapshot changes) in packages/app/src/hooks/useLedger.ts
- [ ] T044 [US3] Implement LedgerScreen (table of all players with chip count, total buy-in, net profit/loss in chips and currency; accessible from game screen) in packages/app/src/screens/LedgerScreen.tsx
- [ ] T045 [US3] Implement SettlementScreen (list of optimized transfers: "Player A owes Player B $X.00", mark-as-paid toggle per transfer, settlement status for all players) in packages/app/src/screens/SettlementScreen.tsx
- [ ] T046 [US3] Add Firestore security rules for `settlements` subcollection (host-only status update, involved-player paidMap update, room-member read) in firebase/firestore.rules

**Checkpoint**: Ledger shows accurate real-time data during game. End-game settlement calculates correct, minimal transfers in real currency. Mark-as-paid syncs across devices.

---

## Phase 6: User Story 4 — Rebuy & Table Management (Priority: P4)

**Goal**: Players can rebuy or add-on chips between hands. Players can sit out temporarily. Host can change blind levels between hands, remove players, and end the game session.

**Independent Test**: Player rebuys after busting out — verify chip stack and ledger totalBuyIn update. Player sits out — verify they are skipped in action order but blinds still rotate through them. Host removes a player — verify removal message and ledger accuracy.

**Dependencies**: Requires US2 complete (rebuy/sit-out happen during active game).

### Implementation for User Story 4

- [ ] T047 [P] [US4] Add rebuy and add-on functions (queue rebuy during active hand, process at hand boundary, update chipStack and totalBuyIn) to packages/app/src/services/game-service.ts
- [ ] T048 [US4] Add sit-out, rejoin, and remove-player functions (sitting_out status skips turn, auto-fold blinds, host-only remove with chip ledger snapshot) to packages/app/src/services/room-service.ts
- [ ] T049 [US4] Add rebuy/add-on button, sit-out toggle, and host table management UI (remove player, change blinds between hands) to GameScreen and HostControls in packages/app/src/screens/GameScreen.tsx and packages/app/src/components/HostControls.tsx
- [ ] T050 [US4] Update Firestore security rules for rebuy (own player, between hands), sit-out (own player), blind change (host, between hands), remove (host only) in firebase/firestore.rules

**Checkpoint**: Rebuy updates chip stack and ledger. Sit-out skips player correctly. Host can change blinds (effective next hand) and remove players. Removed player sees message, ledger remains accurate.

---

## Phase 7: User Story 5 — Ad Monetization (Priority: P5)

**Goal**: Non-intrusive ads appear only during natural gameplay breaks — between hands (banner) and at session end (interstitial). Never during active hands.

**Independent Test**: Play through multiple hands and verify: no ads during active play, banner ad appears in the 3-5s pause between hands, interstitial ad appears before settlement screen after ending game. Ads do not block UI interaction.

**Dependencies**: Requires US2 complete (ad timing depends on hand lifecycle). Can develop ad-service in parallel with US3/US4.

### Implementation for User Story 5

- [ ] T051 [US5] Configure AdMob app ID in packages/app/app.json and add `expo-build-properties` plugin with `useFrameworks: "static"` for iOS in packages/app/app.json
- [ ] T052 [US5] Implement ad-service (initialize AdMob, load banner + interstitial ads, show interstitial, ad availability state) in packages/app/src/services/ad-service.ts
- [ ] T053 [US5] Implement AdBanner component (banner ad at screen edge, hidden during active hand, visible between hands and on loading screens) in packages/app/src/components/AdBanner.tsx
- [ ] T054 [US5] Integrate ads into game flow: AdBanner in GameScreen visible only between hands, interstitial trigger before SettlementScreen navigation in packages/app/src/screens/GameScreen.tsx and packages/app/src/navigation/AppNavigator.tsx

**Checkpoint**: Banner ads show between hands only. Interstitial shows before settlement. Zero ads during active gameplay on any device.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Security hardening, performance optimization, and end-to-end validation.

- [ ] T055 Define Firestore composite indexes (if any needed beyond single-field) in firebase/firestore.indexes.json
- [ ] T056 [P] Optimize Firestore listener lifecycle (unsubscribe on unmount, avoid redundant listeners, memo expensive computations) across all hooks in packages/app/src/hooks/
- [ ] T057 [P] Add accessibility basics (touch target sizes ≥44pt, sufficient color contrast, screen reader labels on action buttons) across all components in packages/app/src/components/
- [ ] T058 Run end-to-end quickstart.md validation scenario (create room → join → configure → play hand → view ledger → end game → settle) on 2+ devices
- [ ] T059 Final Firestore security rules audit — verify all rules match firestore-schema.md contract and test with emulator in firebase/firestore.rules

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Phase 1 completion — BLOCKS all user stories
- **US1 (Phase 3)**: Depends on Phase 2 — can start immediately after foundational
- **US2 (Phase 4)**: Depends on US1 (needs room infrastructure for game)
- **US3 (Phase 5)**: Depends on US2 (needs game/hand data for ledger)
- **US4 (Phase 6)**: Depends on US2 (rebuy/management happen during game)
- **US5 (Phase 7)**: Depends on US2 for integration; ad-service (T052) can start after Phase 2
- **Polish (Phase 8)**: Depends on all desired user stories being complete

### User Story Dependencies

```
Phase 1 (Setup)
    ↓
Phase 2 (Foundational)
    ↓
US1 (Room & Join) ← MVP stop point
    ↓
US2 (Core Hand)
    ↓
  ┌─┴──────┐
US3        US4        US5 (ad-service can start earlier)
(Ledger)   (Rebuy)   (Ads)
  └──┬─────┘
     ↓
Phase 8 (Polish)
```

### Within Each User Story

- Shared-package logic before app services
- Services before hooks
- Hooks before screens
- Components (marked [P]) can be built in parallel with hooks
- Screens integrate everything last

### Parallel Opportunities

**Phase 1**: T003, T004, T005, T006, T007 can all run in parallel after T001+T002.

**Phase 2**: T008–T013 (all shared types + interface + room code) can all run in parallel. T015, T016 can run in parallel with shared types.

**US1**: T021 (PlayerCard) and T022 (ChipStack) in parallel. T023 (HomeScreen) and T024 (LobbyScreen) sequential (navigation depends on both).

**US2**: T026 (chip-math) and T027 (betting) in parallel. T033–T038 (all 6 UI components) in parallel. T028 (poker engine) after T026+T027.

**US3**: T041 (settlement calc) independent from US2 UI — can start as soon as types exist.

**US4**: T047 (rebuy service) in parallel with T048 (sit-out/remove service) — different functions in different files.

**US5**: T051 (config) and T052 (ad-service) can start as soon as Phase 2 is done.

---

## Parallel Example: User Story 2

```bash
# Step 1: Launch shared-package logic in parallel:
Task: "Implement chip-math utilities in packages/shared/src/utils/chip-math.ts"
Task: "Implement betting rules engine in packages/shared/src/engine/betting.ts"

# Step 2: After Step 1, build poker engine (depends on both):
Task: "Implement poker engine in packages/shared/src/engine/poker.ts"

# Step 3: Launch all UI components in parallel:
Task: "Implement ActionBar in packages/app/src/components/ActionBar.tsx"
Task: "Implement BetSlider in packages/app/src/components/BetSlider.tsx"
Task: "Implement PotDisplay in packages/app/src/components/PotDisplay.tsx"
Task: "Implement TimerBar in packages/app/src/components/TimerBar.tsx"
Task: "Implement HostControls in packages/app/src/components/HostControls.tsx"
Task: "Implement WinnerSelector in packages/app/src/components/WinnerSelector.tsx"

# Step 4: After engine + services + components, build GameScreen:
Task: "Implement GameScreen in packages/app/src/screens/GameScreen.tsx"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: User Story 1 (Room & Join)
4. **STOP and VALIDATE**: Create room, join from 2+ devices, verify lobby, start game
5. Demo: "Room infrastructure works, players can gather"

### Incremental Delivery

1. Setup + Foundational → Foundation ready
2. Add US1 → Test independently → **MVP: Room & Lobby**
3. Add US2 → Test independently → **Core: Play poker hands**
4. Add US3 → Test independently → **Settlement: Who owes whom**
5. Add US4 → Test independently → **Complete: Rebuy & management**
6. Add US5 → Test independently → **Monetized: Ads between hands**
7. Polish → Final validation → **Ship-ready**

---

## Notes

- [P] tasks = different files, no dependencies on incomplete tasks
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- All paths match plan.md project structure
- Shared package is pure TypeScript (no Firebase imports, no async, no I/O)
- App package owns all Firebase/Firestore interaction
- Security rules evolve with each user story — each phase extends them
