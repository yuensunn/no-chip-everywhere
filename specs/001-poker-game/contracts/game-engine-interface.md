# Game Engine Interface Contract

**Branch**: `001-poker-game` | **Date**: 2026-02-25

This defines the shared game engine interface that all card
game modules must implement. Poker (Texas Hold'em) is the
first implementation. Future games (Blackjack, etc.) plug
into this same interface.

## Interface Definition

```typescript
/**
 * A game module that plugs into the shared room/ledger
 * infrastructure. Each card game implements this interface.
 */
interface GameEngine {
  /** Unique identifier for this game type */
  readonly gameType: string;

  /** Human-readable display name */
  readonly displayName: string;

  /** Min/max players supported */
  readonly minPlayers: number;
  readonly maxPlayers: number;

  /** Configuration schema for host setup */
  getConfigSchema(): GameConfigField[];

  /** Validate a game configuration object */
  validateConfig(config: GameConfig): ValidationResult;

  /** Create initial hand state from game + player state */
  createHand(
    players: PlayerSeat[],
    config: GameConfig,
    dealerSeatIndex: number
  ): HandState;

  /** Get valid actions for the current player */
  getValidActions(hand: HandState): ValidAction[];

  /** Apply a player action and return new hand state */
  applyAction(
    hand: HandState,
    action: PlayerAction
  ): HandState;

  /** Advance to next phase (host-triggered) */
  advancePhase(hand: HandState): HandState;

  /** Award pot(s) to selected winner(s) */
  awardPot(
    hand: HandState,
    winnerIds: string[],
    potIndex: number
  ): HandState;

  /** Check if hand is complete */
  isHandComplete(hand: HandState): boolean;

  /** Check if only one player remains (auto-win) */
  checkAutoWin(hand: HandState): string | null;
}
```

## Supporting Types

```typescript
interface GameConfigField {
  key: string;
  label: string;
  type: "number" | "boolean" | "select";
  default: unknown;
  options?: { label: string; value: unknown }[];
  min?: number;
  max?: number;
}

interface GameConfig {
  [key: string]: unknown;
}

interface ValidationResult {
  valid: boolean;
  errors: string[];
}

interface PlayerSeat {
  playerId: string;
  seatIndex: number;
  chipStack: number;
}

interface HandState {
  phase: string;
  currentTurnSeat: number | null;
  pots: PotState[];
  playerStates: Record<string, PlayerHandState>;
  lastAction: PlayerAction | null;
  metadata: Record<string, unknown>;
}

interface PotState {
  amount: number;
  eligiblePlayers: string[];
  type: "main" | "side";
  awardedTo: string[] | null;
}

interface PlayerHandState {
  status: "active" | "folded" | "all_in";
  amountWagered: number;
  lastAction: string | null;
}

interface ValidAction {
  type: "fold" | "check" | "call" | "raise" | "all_in";
  minAmount?: number;
  maxAmount?: number;
}

interface PlayerAction {
  playerId: string;
  type: string;
  amount: number;
}
```

## Poker Implementation Notes

The Texas Hold'em module implements `GameEngine` with:
- `gameType`: "texas_holdem"
- `phases`: preflop → flop → turn → river → showdown
- Config fields: buyIn, smallBlind, bigBlind, turnTimer,
  chipToCurrency, currencySymbol
- `getValidActions`: Enforces betting rules (min raise =
  previous raise amount, call = current bet - player's
  wagered, etc.)
- `applyAction`: Updates player state, recalculates pot,
  creates side pots on all-in, advances turn
- `advancePhase`: Resets turn to first active player after
  dealer, validates all players have acted
- `awardPot`: Host selects winner(s), distributes chips
- `checkAutoWin`: Returns winner ID if all others folded

## Contract Rules

- All game state mutations MUST go through `applyAction` or
  `advancePhase` — no direct Firestore writes for game logic.
- The engine is a pure function library with no side effects
  (no Firebase imports, no async, no I/O).
- The app layer is responsible for persisting HandState to
  Firestore after each engine call.
- Adding a new game MUST NOT require changes to the room,
  ledger, or settlement modules.
