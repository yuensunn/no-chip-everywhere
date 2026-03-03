# Firestore Schema Contract

**Branch**: `001-poker-game` | **Date**: 2026-02-25

This defines the Firestore document structure that the app
reads and writes. Changes to this contract require updating
both the shared types package and Firestore security rules.

## Collections

### `codes/{code}` — Room Code Lookup

```typescript
interface CodeDoc {
  roomId: string;
  createdAt: Timestamp;
}
```

**Read**: Any authenticated user (join flow)
**Write**: System only (on room creation)
**Delete**: System only (on room cleanup)

### `rooms/{roomId}` — Room

```typescript
interface RoomDoc {
  code: string;
  hostId: string;
  status: "lobby" | "playing" | "ended";
  config: {
    buyIn: number;
    smallBlind: number;
    bigBlind: number;
    turnTimer: number;       // seconds, 0 = untimed
    chipToCurrency: number;
    currencySymbol: string;
    maxPlayers: number;      // 2-10
  };
  players: Record<string, PlayerData>;
  activeGameId: string | null;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

interface PlayerData {
  displayName: string;
  seatIndex: number;
  chipStack: number;
  totalBuyIn: number;
  status: "active" | "sitting_out" | "disconnected" | "removed";
  isHost: boolean;
  lastSeen: Timestamp;
  joinedAt: Timestamp;
}
```

**Read**: Any player in the room
**Write (config)**: Host only
**Write (own player data)**: Own player (limited fields)
**Write (other player status)**: Host only (remove/restore)

### `rooms/{roomId}/games/{gameId}` — Game

```typescript
interface GameDoc {
  status: "active" | "ended";
  dealerSeatIndex: number;
  handCount: number;
  currentHandId: string | null;
  startedAt: Timestamp;
  endedAt: Timestamp | null;
}
```

**Read**: Any player in the room
**Write**: Host only

### `rooms/{roomId}/games/{gameId}/hands/{handId}` — Hand

```typescript
interface HandDoc {
  handNumber: number;
  phase: "preflop" | "flop" | "turn" | "river"
       | "showdown" | "complete";
  dealerSeatIndex: number;
  currentTurnSeat: number | null;
  turnStartedAt: Timestamp | null;
  pots: PotData[];
  playerStates: Record<string, PlayerStateData>;
  lastAction: {
    playerId: string;
    action: ActionType;
    amount: number;
  } | null;
  undoSnapshot: HandDoc | null;
  createdAt: Timestamp;
}

interface PotData {
  amount: number;
  eligiblePlayers: string[];
  type: "main" | "side";
  awardedTo: string[] | null;
}

interface PlayerStateData {
  status: "active" | "folded" | "all_in";
  amountWagered: number;
  lastAction: ActionType | null;
}

type ActionType = "fold" | "check" | "call"
               | "raise" | "all_in";
```

**Read**: Any player in the room
**Write (playerStates.{uid})**: Own player, only when
  `currentTurnSeat == own seat`
**Write (phase, pots, currentTurnSeat, awardedTo)**: Host only

### `rooms/{roomId}/settlements/{gameId}` — Settlement

```typescript
interface SettlementDoc {
  transfers: TransferData[];
  status: "pending" | "settled";
  paidMap: Record<number, boolean>;
  createdAt: Timestamp;
}

interface TransferData {
  from: string;      // playerId
  to: string;        // playerId
  amount: number;    // in real currency
  fromName: string;
  toName: string;
}
```

**Read**: Any player in the room
**Write (paidMap)**: Players involved in transfer
**Write (status)**: Host only

## Security Rules Summary

| Action                  | Who                        |
|-------------------------|----------------------------|
| Create room             | Any authenticated user     |
| Join room               | Any authenticated user     |
| Update room config      | Host only                  |
| Start/end game          | Host only                  |
| Advance hand phase      | Host only                  |
| Select winner           | Host only                  |
| Undo pot award          | Host only                  |
| Bet/fold/check/raise    | Current-turn player only   |
| Rebuy/add-on            | Own player, between hands  |
| Sit out/rejoin          | Own player                 |
| Mark settlement paid    | Involved player            |
| Remove player           | Host only                  |
