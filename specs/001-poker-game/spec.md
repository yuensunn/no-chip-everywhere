# Feature Specification: Poker Game

**Feature Branch**: `001-poker-game`
**Created**: 2026-02-25
**Status**: Draft
**Input**: User description: "Full-fledged poker feature with room creation, player join via code, buy-in management, chip stack tracking, betting rounds, pot calculation, side pots, all-in handling, hand resolution, and session ledger showing who owes whom"

## Clarifications

### Session 2026-02-25

- Q: Does the app replace physical cards (virtual dealing) or only track chips/betting? → A: Chip tracker only — players use physical cards. App tracks betting, chip stacks, pots, and settlement.
- Q: Do chips represent abstract points or real currency? → A: Currency-mapped — host sets a chip-to-currency ratio. Settlement shows real amounts owed.
- Q: Who controls round advancement and winner selection? → A: Host only — dealer button tracks blinds but the host always controls the app.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Room Creation & Player Join (Priority: P1)

A group of friends sitting around a table want to play poker.
One person (the host) opens the app, creates a room, and shares
a short join code with everyone else. Other players open the
app, enter the code, and appear in a shared lobby. The host
sees all connected players and starts the game when everyone
is ready.

**Why this priority**: Nothing else works without a room.
This is the foundational layer that all gameplay depends on.
Even without chips, a working room with player presence is a
demonstrable milestone.

**Independent Test**: Can be fully tested by having 2+ devices
create and join a room, verifying all players see each other
in the lobby. Delivers value as a "who's here" presence system.

**Acceptance Scenarios**:

1. **Given** the app is open, **When** a user taps "Create Room",
   **Then** a room is created with a unique short code (4-6
   characters) displayed prominently on screen.
2. **Given** a room exists, **When** a player enters the room
   code, **Then** they join the room and appear in the player
   list on all connected devices within 2 seconds.
3. **Given** a room with 2+ players, **When** the host taps
   "Start Game", **Then** all players transition to the game
   screen simultaneously.
4. **Given** a room with players, **When** a player loses
   connection, **Then** they are shown as "disconnected" (not
   removed) and can rejoin within 60 seconds without losing
   their seat.
5. **Given** a room exists, **When** the maximum player count
   (10) is reached, **Then** additional join attempts are
   rejected with a clear message.
6. **Given** a room exists, **When** the host leaves, **Then**
   host privileges transfer to the next player automatically.

---

### User Story 2 - Core Poker Hand (Priority: P2)

Players play poker using physical cards dealt at the table.
The app serves as the chip tracker: it handles blind posting,
tracks each player's betting actions (fold, check, call,
raise, all-in), calculates the pot in real time, and manages
side pots when a player is all-in. The host advances the hand
through betting rounds (pre-flop, flop, turn, river) using
the app. At showdown, players declare the winner based on
their physical cards and the host awards the pot through
the app. A new hand
begins with the dealer button moving clockwise.

**Why this priority**: This is the core product — digital chip
tracking that replaces physical poker chips. Without a working
hand flow, the app has no purpose. This story delivers the
complete "play one hand without chips" experience.

**Independent Test**: Can be tested by playing a full hand
from blind posting through pot award. Delivers the core value
of replacing physical chips with accurate digital tracking.

**Acceptance Scenarios**:

1. **Given** a started game with a configured buy-in, **When**
   chips are distributed, **Then** each player's chip stack
   is displayed on their device and visible to all other
   players.
2. **Given** a new hand, **When** blinds are posted, **Then**
   the small blind and big blind are automatically deducted
   from the correct players based on dealer button position.
3. **Given** it is a player's turn to act, **When** they view
   the game screen, **Then** they see only valid actions
   (e.g., cannot "check" when facing a raise) with the
   minimum bet/raise amounts pre-calculated.
4. **Given** a player taps "Raise", **When** they select an
   amount, **Then** their stack decreases, the pot increases,
   and all other players see the updated state within 1
   second.
5. **Given** a player goes all-in with fewer chips than
   another player's bet, **When** the hand continues,
   **Then** a side pot is created and displayed showing
   which players are eligible for each pot.
6. **Given** all players have acted in the current betting
   round, **When** the host taps "Next Round" (flop, turn,
   or river), **Then** the app advances to the next betting
   phase and resets action to the first active player.
7. **Given** the final betting round is complete, **When** the
   host taps "Showdown", **Then** the app displays all
   remaining players and the host selects the winner(s) to
   award the pot.
8. **Given** the pot needs to be split, **When** the host
   selects multiple winners, **Then** the pot is split
   equally among them (with odd chips going to the player
   closest to the dealer button's left).
9. **Given** all players except one have folded, **When** the
   last remaining player is identified, **Then** the pot is
   automatically awarded to them.
10. **Given** a hand is complete, **When** chips are awarded,
    **Then** the dealer button moves clockwise and a new hand
    begins after a brief pause (3-5 seconds).
11. **Given** a player's turn, **When** they do not act within
    the configured time limit, **Then** their hand is
    automatically folded.

---

### User Story 3 - Session Ledger & Settlement (Priority: P3)

At any point during the session and especially at the end,
players can view a ledger showing each player's net result
(profit or loss relative to their total buy-in). When the
game ends, the app shows a clear settlement summary: who owes
whom and how much, minimizing the number of transactions
needed to settle up.

**Why this priority**: This is the key differentiator over
physical chips — automatic, accurate settlement. Without it,
players still need to manually count chips and calculate debts.
This story delivers the "no-chip" promise.

**Independent Test**: Can be tested by simulating a completed
session with known chip movements and verifying the settlement
calculations are correct. Delivers clear financial settlement
value.

**Acceptance Scenarios**:

1. **Given** a game in progress, **When** a player views the
   ledger, **Then** they see each player's current chip
   count, total buy-in, and net profit/loss.
2. **Given** a game session, **When** the host ends the game,
   **Then** all players see a final settlement screen showing
   who owes whom with optimized transactions in real currency
   (e.g., "You owe Alex $5.00") using the fewest possible
   transfers to settle all debts.
3. **Given** a settlement screen, **When** a player views it,
   **Then** they see only their own obligations: who they owe
   and who owes them, with specific amounts.
4. **Given** a completed game, **When** players mark payments
   as settled, **Then** the settlement status updates in
   real time for all players.
5. **Given** multiple buy-ins during a session, **When** the
   ledger is calculated, **Then** total buy-in reflects all
   rebuys and add-ons for each player.

---

### User Story 4 - Rebuy & Table Management (Priority: P4)

During a game, players can rebuy (add more chips) when they
run out or want to increase their stack. The host can adjust
game settings (blind levels, time limits). Players can sit
out temporarily without leaving the room. The host can remove
a player if needed.

**Why this priority**: Rebuys and table management are
essential for a complete poker experience but the core game
functions without them (players just stop when chips run out).
This story adds session longevity and host control.

**Independent Test**: Can be tested by having a player rebuy
during a session and verifying chip totals and ledger update
correctly. Host controls can be tested independently.

**Acceptance Scenarios**:

1. **Given** a player has zero chips, **When** they tap
   "Rebuy", **Then** they receive additional chips at the
   configured buy-in amount and their total investment is
   updated in the ledger.
2. **Given** a player wants to add chips mid-game, **When**
   they tap "Add-on", **Then** chips are added to their
   stack between hands (not during an active hand).
3. **Given** a player needs a break, **When** they tap "Sit
   Out", **Then** they are skipped in the action order but
   remain in the room; blinds still rotate through their
   position (auto-folded).
4. **Given** the host wants to change blinds, **When** they
   update blind levels, **Then** the new blinds take effect
   at the start of the next hand and all players are notified.
5. **Given** the host wants to remove a player, **When** they
   select "Remove Player", **Then** the player is removed
   from the game, their remaining chips are noted in the
   ledger, and they see a "You have been removed" message.

---

### User Story 5 - Ad Monetization (Priority: P5)

The app displays non-intrusive advertisements to generate
revenue. Ads appear only during natural breaks in gameplay —
never during an active hand. The ad experience does not
degrade the core poker experience.

**Why this priority**: Monetization is essential for
sustainability but the app is fully functional without it.
This story is intentionally lowest priority so the gameplay
experience is perfected first.

**Independent Test**: Can be tested by verifying ads appear
only at permitted moments and never interrupt active gameplay.
Delivers business value (revenue) without affecting user
experience.

**Acceptance Scenarios**:

1. **Given** a hand has just completed, **When** the pause
   between hands occurs, **Then** a small banner ad MAY be
   displayed at the top or bottom of the screen.
2. **Given** a game session has ended, **When** the
   settlement screen is shown, **Then** an interstitial ad
   MAY be displayed before the settlement summary.
3. **Given** a hand is in progress, **When** any player is
   acting, **Then** no ads of any kind are displayed on any
   player's device.
4. **Given** the app is loading or a player is joining a
   room, **When** there is a natural wait, **Then** a banner
   ad MAY be displayed without blocking the join action.

---

### Edge Cases

- What happens when a player disconnects mid-hand during
  their turn? Their turn timer continues; if it expires,
  their hand is auto-folded. If they reconnect before the
  timer expires, they resume normally.
- What happens when the host disconnects? Host privileges
  transfer to the next player. The game continues without
  interruption.
- What happens when all players except one fold? The
  remaining player wins the pot automatically.
- What happens when a player's device runs out of battery
  mid-session? Their seat is preserved for 60 seconds. If
  they rejoin on another device or after recharging, they
  continue with their current chip stack. After 60 seconds,
  they are auto-folded each hand but remain in the session
  for ledger purposes.
- What happens when two rooms accidentally get the same
  code? Room codes are unique system-wide. The system
  prevents duplicate codes.
- What happens when a player rebuys but the hand is
  currently active? The rebuy is queued and processed at the
  start of the next hand.
- What happens when a player with zero chips is on the
  blind? They are forced all-in for whatever they can post
  (even zero), and a side pot is created from remaining
  players' bets.
- What happens when the host selects the wrong winner?
  The host can undo the last pot award before the next hand
  begins, restoring chips to the correct state.

## Requirements *(mandatory)*

### Functional Requirements

**Room Management**

- **FR-001**: System MUST allow a user to create a game room
  that generates a unique, human-readable join code (4-6
  alphanumeric characters, no ambiguous characters like O/0
  or I/l).
- **FR-002**: System MUST allow up to 10 players to join a
  room using the join code.
- **FR-003**: System MUST sync room state across all connected
  devices within 2 seconds of any state change.
- **FR-004**: System MUST preserve a disconnected player's
  seat and chip stack for at least 60 seconds.
- **FR-005**: System MUST transfer host privileges to the next
  player when the host disconnects or leaves.

**Game Configuration**

- **FR-006**: Host MUST be able to configure buy-in amount
  and a chip-to-currency ratio (e.g., "1 chip = $0.10")
  before starting the game. The chosen currency symbol is
  displayed throughout the session.
- **FR-007**: Host MUST be able to configure small blind and
  big blind amounts before starting and between hands.
- **FR-008**: Host MUST be able to configure a turn timer
  duration (or disable it for untimed play).
- **FR-009**: System MUST support Texas Hold'em betting
  structure (4 betting rounds: pre-flop, flop, turn, river)
  as the initial game mode.

**Gameplay (Chip Tracking)**

- **FR-010**: System MUST display each player's chip stack
  on all connected devices in real time.
- **FR-011**: System MUST automatically post blinds from the
  correct players based on dealer button position.
- **FR-012**: System MUST rotate the dealer button clockwise
  after each hand.
- **FR-013**: System MUST enforce correct betting rules: only
  valid actions are available to the active player (fold,
  check, call, raise, all-in) with pre-calculated minimum
  and maximum amounts.
- **FR-014**: System MUST calculate and display the current
  pot total in real time.
- **FR-015**: System MUST correctly create and manage side
  pots when one or more players are all-in.
- **FR-016**: System MUST auto-fold a player's hand when their
  turn timer expires.
- **FR-017**: The host MUST be able to advance the hand to
  the next betting round (flop, turn, river, showdown).
  The dealer button tracks blind rotation only; all game
  controls remain with the host.

**Hand Resolution (Manual Winner Selection)**

- **FR-018**: At showdown, the host MUST be able to select one
  or more winners from the remaining active players to award
  the pot.
- **FR-019**: System MUST correctly split the pot equally when
  multiple winners are selected.
- **FR-020**: System MUST distribute chips from each pot
  (main and side pots) to the selected winner(s).
- **FR-021**: System MUST automatically award the pot to the
  last remaining player when all others have folded.
- **FR-022**: Host MUST be able to undo the last pot award
  before the next hand begins (to correct mistakes).

**Ledger & Settlement**

- **FR-023**: System MUST track each player's total buy-in
  (initial + rebuys + add-ons) throughout the session.
- **FR-024**: System MUST display a real-time ledger showing
  each player's chip count, total buy-in, and net
  profit/loss.
- **FR-025**: System MUST calculate an optimized settlement
  plan (minimum number of transfers) when the game ends,
  displaying amounts in the configured real currency
  (e.g., "You owe Alex $5.00").
- **FR-026**: System MUST allow players to mark individual
  settlements as paid.

**Rebuy & Table Controls**

- **FR-027**: System MUST allow players to rebuy at the
  configured buy-in amount (processed between hands only).
- **FR-028**: System MUST allow players to sit out and rejoin
  the game without leaving the room.
- **FR-029**: Host MUST be able to remove a player from the
  game.
- **FR-030**: Host MUST be able to end the game session,
  triggering the final settlement screen for all players.

**Monetization**

- **FR-031**: System MUST display ads only during natural
  breaks (between hands, session end, loading screens).
- **FR-032**: System MUST NOT display any ads during active
  gameplay (while a hand is in progress).

### Key Entities

- **Room**: A game session container with a unique join code,
  a host, a list of connected players, and game configuration
  (buy-in, blinds, timer, chip-to-currency ratio, currency
  symbol). Has one active Game at a time.
- **Player**: A participant in a room with a display name,
  connection status, seat position, chip stack, and total
  buy-in. Belongs to one Room.
- **Game**: A series of hands within a room. Tracks the dealer
  button position, blind levels, and active players.
- **Hand**: A single round of betting within a game. Contains
  pot(s), hand phase (pre-flop, flop, turn, river, showdown),
  and the active/folded status of each player.
- **Pot**: A collection of chips wagered during a hand.
  A hand has one main pot and zero or more side pots. Each
  pot tracks eligible players and total amount.
- **PlayerAction**: A player's state for a given hand: their
  current status (active, folded, all-in, sitting out) and
  total amount wagered this hand.
- **Ledger**: A running record of each player's financial
  position in the session: total buy-in, current chips,
  net result. Used to calculate settlement.
- **Settlement**: A calculated set of transfers (payer →
  payee, amount) that resolves all debts with the minimum
  number of transactions.

## Assumptions

- **Poker variant**: Texas Hold'em betting structure is the
  only mode for this feature. Other variants will be separate
  features using the game extensibility architecture.
- **Physical cards**: Players use a physical deck of cards.
  The app does not deal, display, or evaluate cards. It
  tracks only chips, bets, pots, and settlement.
- **No real money**: The app tracks virtual chips representing
  agreed-upon stakes between friends. No actual financial
  transactions occur within the app.
- **Authentication**: Players identify themselves with a
  display name when joining a room. No account creation is
  required for v1.
- **Persistence**: Game state is persisted in real time for
  crash recovery. Historical sessions are not stored
  beyond the active session.
- **Player count**: 2-10 players per room (standard poker
  table size).
- **Winner declaration**: The host manually selects the
  winner(s) at showdown based on the physical cards on
  the table. The app trusts the host's declaration.
- **Host controls**: Only the host controls round advancement,
  winner selection, and game management. Other players can
  only perform betting actions on their own turn.
- **Turn timer default**: 30 seconds per action, configurable
  by host.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A group of 4 players can go from opening the
  app to playing their first hand in under 90 seconds.
- **SC-002**: A complete hand of poker (from blinds to pot
  award) completes in the same time or faster than manually
  counting and moving physical chips.
- **SC-003**: Pot and side pot calculations are 100% accurate
  across all tested scenarios (verified against manual
  calculation).
- **SC-004**: Settlement calculations at end of session match
  manual verification with zero discrepancy.
- **SC-005**: All player devices show consistent game state
  within 2 seconds of any action, on a standard mobile
  connection.
- **SC-006**: 90% of first-time users can join a room and
  play a hand without external instructions.
- **SC-007**: The app supports a full 10-player session
  without performance degradation or sync errors.
- **SC-008**: A player who disconnects and reconnects within
  60 seconds resumes with full state intact 100% of the
  time.
