# Research: Poker Game

**Branch**: `001-poker-game` | **Date**: 2026-02-25

## R1: Expo Managed vs Bare React Native

**Decision**: Expo (managed/prebuild workflow) with SDK 53+

**Rationale**:
- Expo SDK 52+ has first-class monorepo support with auto-
  configured Metro — no manual bundler setup needed.
- React Native Firebase works with Expo via config plugins
  and development builds (not Expo Go).
- Single codebase deploys to both iOS and Android via EAS
  Build.
- Simpler DX for a small team: OTA updates, managed native
  config via app.json.

**Alternatives considered**:
- Bare React Native CLI: More native control but heavier
  setup burden, manual linking, no OTA updates. Rejected
  because the app has no unusual native requirements.

**Gotchas**:
- Must use development builds, not Expo Go (Firebase and ads
  require native modules).
- `react-native-google-mobile-ads` has known iOS issues with
  SDK 53 (GitHub #742). Use latest v16.x and test on both
  platforms early.
- Firebase Auth has a known Swift AppDelegate issue with SDK
  53 — monitor invertase/react-native-firebase#8487.

## R2: Firestore vs Realtime Database

**Decision**: Cloud Firestore for game state

**Rationale**:
- Document/subcollection model maps naturally to
  Room → Game → Hand hierarchy.
- Security Rules support field-level validation — can enforce
  "only host can advance rounds" and "players can only act
  on their turn" server-side.
- Better offline support with automatic local persistence.
- Firestore free tier: 50K reads/day, 20K writes/day, 1 GiB
  storage. A 10-player poker session generates ~50
  writes/hand × ~30 hands/session = ~1,500 writes/session.
  Well within limits for dozens of daily sessions.

**Alternatives considered**:
- Realtime Database: Lower latency, native presence via
  onDisconnect, but limited to 100 simultaneous connections
  on free tier (only 10 rooms of 10 players). JSON tree
  model is harder to secure at field level. Rejected for
  primary storage.
- Hybrid (Firestore + RTDB for presence): Firebase-
  recommended pattern but adds complexity. Deferred to v2
  if presence detection via Firestore heartbeats proves
  insufficient.

**Data structure sketch**:
```
rooms/{roomId}                    # Room config, player list
rooms/{roomId}/games/{gameId}     # Dealer position, blinds
rooms/{roomId}/games/{gameId}/hands/{handId}  # Phase, pots
```

**Gotchas**:
- Firestore has no native presence detection. Use a
  lastSeen timestamp with periodic heartbeats (every 10s)
  and treat >30s stale as disconnected.
- Firestore charges per read — use onSnapshot listeners
  (counts as 1 read per document initially, then only
  deltas) rather than polling.
- Document size limit is 1 MiB. A single hand with 10
  players is well under this (~2 KiB).

## R3: Monorepo Tooling

**Decision**: pnpm workspaces + Turborepo

**Rationale**:
- pnpm is the community-recommended package manager for Expo
  monorepos. Disk-efficient, strict dependency isolation by
  default, workspace:* protocol for local package linking.
- Turborepo caches lint/typecheck/test task results — speeds
  up CI for incremental changes.
- Expo SDK 52+ auto-detects pnpm monorepos and configures
  Metro automatically.
- Reference implementation: byCedric/expo-monorepo-example.

**Alternatives considered**:
- npm workspaces: No workspace:* protocol, hoisting issues
  more common, slower installs. Rejected.
- Yarn Berry: Viable but PnP mode has React Native
  compatibility issues. Rejected.
- Plain pnpm (no Turborepo): Works for small projects but
  Turborepo adds near-zero config overhead and pays off
  quickly with cached builds. Included.

**Minimal config**:
- `pnpm-workspace.yaml`: list packages/* and apps/*
- `turbo.json`: lint, typecheck, test, build pipelines
- `.npmrc`: `node-linker=hoisted` (for React Native compat)
- Root `tsconfig.json` with project references

**Gotchas**:
- Use `node-linker=hoisted` in .npmrc for React Native
  library compatibility with pnpm.
- EAS Build supports pnpm natively.
- Ensure single React/React Native version across all
  packages via pnpm overrides in root package.json.

## R4: Ads SDK

**Decision**: react-native-google-mobile-ads (AdMob) v16.x

**Rationale**:
- Most popular React Native ads SDK, maintained by Invertase.
- Expo config plugin for easy native setup.
- Supports banner, interstitial, and rewarded ads.

**Gotchas**:
- Known iOS issues with Expo SDK 52/53 (GitHub #742).
  Monitor for fixes in v16.x releases.
- Requires `useFrameworks: "static"` in expo-build-
  properties for iOS.
- Cannot test in Expo Go — requires development builds.
- Ads should be one of the last features integrated to avoid
  blocking core development.

## R5: Settlement Algorithm

**Decision**: Greedy minimum cash flow algorithm

**Rationale**:
- Classic "minimum cash flow" problem. For N players:
  1. Calculate net balance per player (chips - total buy-in)
     multiplied by chip-to-currency ratio.
  2. Separate into creditors (positive) and debtors
     (negative).
  3. Greedily match largest debtor with largest creditor.
  4. Repeat until all balances are zero.
- Produces at most N-1 transfers, which is optimal.
- O(N log N) time complexity — trivial for 2-10 players.
- Pure function with no external dependencies — ideal for
  the shared package.

**Alternatives considered**:
- Exact minimum matching (NP-hard for general case): Not
  needed — greedy approach is already optimal for this
  problem structure.
- Pairwise settlement: N*(N-1)/2 transfers in worst case.
  Rejected as unnecessarily complex for users.
