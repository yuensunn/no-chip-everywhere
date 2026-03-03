# Data Model: Poker Game

**Branch**: `001-poker-game` | **Date**: 2026-02-25

## Firestore Document Structure

```
rooms/{roomId}
├── games/{gameId}
│   └── hands/{handId}
```

## Entities

### Room

**Collection**: `rooms`
**Document ID**: Auto-generated (used as join code display
via a separate `codes` lookup collection)

| Field              | Type     | Description                        |
|--------------------|----------|------------------------------------|
| code               | string   | 4-6 char join code (unique)        |
| hostId             | string   | Player ID of current host          |
| status             | string   | "lobby" | "playing" | "ended"      |
| buyIn              | number   | Default buy-in amount (chips)      |
| smallBlind         | number   | Small blind amount (chips)         |
| bigBlind           | number   | Big blind amount (chips)           |
| turnTimer          | number   | Seconds per turn (0 = untimed)     |
| chipToCurrency     | number   | Currency per chip (e.g., 0.10)     |
| currencySymbol     | string   | e.g., "$", "€", "RM"              |
| maxPlayers         | number   | Max seats (default 10)             |
| players            | map      | See Player sub-structure below     |
| createdAt          | timestamp| Room creation time                 |
| updatedAt          | timestamp| Last state change                  |

**Validation rules**:
- `code` must be unique across all rooms
- `buyIn`, `smallBlind`, `bigBlind` must be > 0
- `bigBlind` must be 2× `smallBlind`
- `chipToCurrency` must be > 0
- `maxPlayers` must be 2-10
- Only host can update config fields

### Player (embedded map in Room)

**Path**: `rooms/{roomId}.players.{playerId}`

| Field         | Type      | Description                       |
|---------------|-----------|-----------------------------------|
| displayName   | string    | Player-chosen name                |
| seatIndex     | number    | Position at table (0-9)           |
| chipStack     | number    | Current chip count                |
| totalBuyIn    | number    | Total chips purchased (buy-in +   |
|               |           | rebuys + add-ons)                 |
| status        | string    | "active" | "sitting_out" |         |
|               |           | "disconnected" | "removed"        |
| isHost        | boolean   | Whether this player is host       |
| lastSeen      | timestamp | Heartbeat for presence detection  |
| joinedAt      | timestamp | When player joined room           |

**Validation rules**:
- `displayName` must be 1-20 characters
- `chipStack` must be >= 0
- `totalBuyIn` must be >= `buyIn` (initial buy-in minimum)
- `seatIndex` must be unique within room

### Game

**Collection**: `rooms/{roomId}/games`
**Document ID**: Auto-generated

| Field            | Type     | Description                      |
|------------------|----------|----------------------------------|
| status           | string   | "active" | "ended"               |
| dealerSeatIndex  | number   | Current dealer button position   |
| handCount        | number   | Total hands played in this game  |
| currentHandId    | string   | Reference to active hand         |
| startedAt        | timestamp| Game start time                  |
| endedAt          | timestamp| Game end time (null if active)   |

**Validation rules**:
- Only one game with status "active" per room
- `dealerSeatIndex` must reference an active player's seat

### Hand

**Collection**: `rooms/{roomId}/games/{gameId}/hands`
**Document ID**: Auto-generated

| Field            | Type     | Description                      |
|------------------|----------|----------------------------------|
| handNumber       | number   | Sequential hand number           |
| phase            | string   | "preflop" | "flop" | "turn" |    |
|                  |          | "river" | "showdown" | "complete" |
| dealerSeatIndex  | number   | Dealer for this hand             |
| currentTurnSeat  | number   | Seat of player who must act      |
| turnStartedAt    | timestamp| When current turn began          |
| pots             | array    | See Pot sub-structure below      |
| playerStates     | map      | See PlayerState below            |
| lastAction       | map      | {playerId, action, amount}       |
| undoSnapshot     | map      | Pre-award state for undo (null   |
|                  |          | until pot awarded)               |
| createdAt        | timestamp| Hand start time                  |

**State transitions**:
```
preflop → flop → turn → river → showdown → complete
                                    ↑
              (all fold except one) ─┘ (auto-complete)
```

**Validation rules**:
- Phase transitions must follow the defined order
- Only host can advance phase
- `currentTurnSeat` must reference an active (not folded/
  all-in) player
- Turn timer: if now - turnStartedAt > room.turnTimer,
  auto-fold is permitted

### Pot (embedded array in Hand)

| Field           | Type     | Description                     |
|-----------------|----------|---------------------------------|
| amount          | number   | Total chips in this pot         |
| eligiblePlayers | array    | Player IDs eligible to win      |
| type            | string   | "main" | "side"                 |
| awardedTo       | array    | Player IDs who won (null until  |
|                 |          | showdown)                       |

**Validation rules**:
- Main pot always exists; side pots created when all-in
- `eligiblePlayers` must be subset of active players
- `amount` must equal sum of contributions from eligible
  players

### PlayerState (embedded map in Hand)

**Path**: `hands/{handId}.playerStates.{playerId}`

| Field          | Type     | Description                      |
|----------------|----------|----------------------------------|
| status         | string   | "active" | "folded" | "all_in"  |
| amountWagered  | number   | Total chips bet this hand        |
| lastAction     | string   | "fold"|"check"|"call"|"raise"|   |
|                |          | "all_in" | null                  |

**Validation rules**:
- Only the player whose `seatIndex == currentTurnSeat` can
  change their own `lastAction`
- `amountWagered` can only increase (no taking chips back)
- Status transitions: active → folded (irreversible),
  active → all_in (irreversible)

### Room Code Lookup

**Collection**: `codes`
**Document ID**: The join code string itself

| Field    | Type     | Description                         |
|----------|----------|-------------------------------------|
| roomId   | string   | Reference to room document          |
| createdAt| timestamp| When code was generated             |

**Purpose**: Enables O(1) lookup of room by join code.

### Settlement (computed, not persisted until game end)

**Path**: `rooms/{roomId}/settlements/{gameId}`

| Field      | Type     | Description                        |
|------------|----------|------------------------------------|
| transfers  | array    | [{from, to, amount}] in currency   |
| status     | string   | "pending" | "settled"              |
| paidMap    | map      | {transferIndex: boolean}           |
| createdAt  | timestamp| When settlement was calculated     |

## Indexes Required

- `codes` collection: document ID is the code (built-in)
- `rooms` collection: query by status for cleanup
- No complex compound indexes needed for v1 (all queries
  are by document ID or within a single room)
