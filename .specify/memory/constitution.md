<!--
Sync Impact Report
==================
Version change: 1.0.1 → 1.1.0 (MINOR)
Modified principles:
  - I. Mobile-First UX: Added simplicity mandate, softened
    haptic feedback from MUST to SHOULD
Added sections:
  - Project identity statement (tracking tool, not game
    replacement)
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md        ✅ no update needed
  - .specify/templates/spec-template.md        ✅ no update needed
  - .specify/templates/tasks-template.md       ✅ no update needed
  - .specify/templates/checklist-template.md   ✅ no update needed
  - .specify/templates/agent-file-template.md  ✅ no update needed
Follow-up TODOs: None
-->

# No-Chip Everywhere Constitution

No-Chip Everywhere is a **scoring and in-game currency tracker**
for real-life card games. It does NOT replace the physical game
itself — players still use real cards and sit at a real table.
The app replaces only the chips, score sheets, and mental math.
It MUST be simple but polished.

## Core Principles

### I. Mobile-First UX

The app MUST feel equal to or better than using physical poker
chips. Every interaction — buying in, betting, splitting pots,
settling up — MUST be completable in fewer taps than the
physical equivalent.

- UI elements MUST be large enough for one-handed use and
  usable in low-light environments (typical card game setting).
- Score/stake/ledger state MUST be visible at a glance without
  scrolling or navigating away from the game screen.
- The app MUST be simple but polished: minimal screens,
  zero configuration friction, and intuitive enough that
  90% of users can play without instructions.
- Haptic and audio feedback SHOULD accompany chip movements
  to replicate the tactile satisfaction of physical chips.
- Latency between a user action and its on-screen result MUST
  be under 200ms on a stable connection.

### II. Real-Time Rooms

All players are physically co-located. The app provides a
digital overlay for score tracking, not a remote play platform.

- A host MUST be able to create a room and share a join code
  within 10 seconds of opening the app.
- Players MUST be able to join a room with the code in under 3
  taps.
- There MUST NOT be a discovery lobby or matchmaking system.
  Room codes are shared in person.
- Room state (scores, ledger, turn order) MUST sync across all
  connected devices within 500ms.
- The app MUST handle temporary disconnections gracefully;
  a player reconnecting within 60 seconds MUST see current
  state without data loss.

### III. Game Extensibility

The architecture MUST support adding new card games without
modifying the core room/ledger/scoring infrastructure.

- Each game type MUST be implemented as a self-contained module
  that plugs into a shared game engine interface.
- The shared interface MUST cover: player actions, scoring/
  betting rules, round lifecycle, and stake/pot management.
- Adding a new game MUST NOT require changes to room
  management, ledger, or user-facing shell components.
- Initial launch targets Poker. Blackjack MUST be the first
  extension to validate the plugin architecture.

### IV. Monorepo TypeScript

All code — frontend, backend, and shared logic — lives in a
single TypeScript monorepo.

- The monorepo MUST use a workspace manager (e.g., npm/yarn/
  pnpm workspaces or Turborepo) for dependency management.
- Shared types and game logic MUST live in dedicated packages
  importable by both frontend and backend.
- Frontend MUST use React Native for cross-platform mobile
  delivery (iOS + Android from a single codebase).
- Backend/real-time layer MUST use Firebase (free tier) or an
  equivalent serverless real-time database.
- Strict TypeScript (`strict: true`) MUST be enforced across
  all packages. No `any` types except with explicit
  justification.

### V. Cost-Conscious

The app MUST be viable on free-tier infrastructure for early
users and monetize through ads.

- Firebase usage MUST stay within free-tier limits for the
  first 1,000 monthly active users.
- Ad integration MUST be non-intrusive: ads MUST NOT appear
  during active gameplay. Interstitial ads are permitted only
  between games or during natural pauses.
- No paid features are planned for v1. All functionality MUST
  be available to all users.
- Third-party dependencies MUST be evaluated for bundle size
  impact; the app install size SHOULD stay under 50 MB.

## Technology Constraints

- **Language**: TypeScript (strict mode) across all packages.
- **Frontend**: React Native (Expo or bare workflow).
- **Backend**: Firebase Realtime Database or Firestore for
  real-time sync; Firebase Auth for anonymous or simple sign-in.
- **Monorepo**: Single repository with workspace-based package
  management.
- **CI/CD**: Builds MUST pass lint, type-check, and tests
  before merge.
- **Platforms**: iOS and Android. Web is not a v1 target.
- **Ads SDK**: A lightweight, React Native-compatible ads SDK
  (e.g., Google AdMob via react-native-google-mobile-ads).

## Development Workflow

- Feature specs, plans, and task lists MUST live in the repo
  under `specs/[###-feature-name]/` and be version-controlled
  alongside the code they describe.
- All features MUST begin with a spec (`/speckit.specify`)
  before implementation.
- Game modules MUST include at least unit tests for scoring
  rules and round lifecycle.
- PRs MUST pass lint (`eslint`), type-check (`tsc --noEmit`),
  and all tests before merge.
- Commits MUST follow Conventional Commits format.
- Feature branches MUST be short-lived (< 1 week) and target
  `main`.
- The ledger/scoring engine MUST have integration tests
  verifying multi-device state consistency.

## Governance

This constitution is the highest-authority document for the
No-Chip Everywhere project. All design decisions, code reviews,
and architectural choices MUST comply with the principles above.

- **Amendments** require: (1) a written proposal describing the
  change and rationale, (2) an updated constitution version
  following semver, and (3) a propagation check across all
  `.specify/templates/` files.
- **Version policy**: MAJOR for principle removals or
  redefinitions, MINOR for new principles or material
  expansions, PATCH for clarifications and wording fixes.
- **Compliance**: Every PR review MUST include a constitution
  compliance check. Violations MUST be flagged and resolved
  before merge.

**Version**: 1.1.0 | **Ratified**: 2026-02-25 | **Last Amended**: 2026-02-25
