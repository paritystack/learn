# Week 11-12: Multiplayer Turn-Based Game

## What You're Building

A multiplayer game that two people can play together using cloud variables! Options include Tic-Tac-Toe, Battleship, Connect Four, or a card game.

**Note**: Cloud variables require teacher/parent approval in Scratch!

## Game Features

- Two-player gameplay
- Turn-based system
- Cloud variables for communication
- Lobby/matchmaking
- Win/lose/draw detection
- Player names
- Move validation

## Recommended Project: Tic-Tac-Toe

Perfect for learning multiplayer concepts!

## Step-by-Step Build Guide

### Part 1: Cloud Variables Setup (30 minutes)

#### Step 1: Create Cloud Variables

**Important**: Ask your teacher/parent to enable cloud variables!

Create these cloud variables (checkbox "Cloud variable"):
- `cloud-board` (stores game state)
- `cloud-turn` (whose turn: 1 or 2)
- `cloud-player1` (player 1 connected)
- `cloud-player2` (player 2 connected)
- `cloud-winner` (who won: 0=none, 1=p1, 2=p2, 3=draw)

Create normal variables:
- `my-player-number`
- `my-symbol` (X or O)

---

### Part 2: Lobby System (45 minutes)

#### Step 2: Joining Game

```
when green flag clicked
set [my-player-number v] to [0]

// Try to join as player 1
if <(cloud-player1) = [0]> then
  set [cloud-player1 v] to [1]
  wait (0.5) seconds
  // Confirm we got the slot
  if <(cloud-player1) = [1]> then
    set [my-player-number v] to [1]
    set [my-symbol v] to [X]
    say [You are Player 1 (X)] for (2) seconds
  end
end

// If couldn't join as player 1, try player 2
if <(my-player-number) = [0]> then
  if <(cloud-player2) = [0]> then
    set [cloud-player2 v] to [1]
    wait (0.5) seconds
    if <(cloud-player2) = [1]> then
      set [my-player-number v] to [2]
      set [my-symbol v] to [O]
      say [You are Player 2 (O)] for (2) seconds
    end
  end
end

// Wait for both players
wait until <<(cloud-player1) = [1]> and <(cloud-player2) = [1]>>
say [Game starting!] for (2) seconds
broadcast [game start v]
```

---

### Part 3: Game Board (60 minutes)

#### Step 3: Create Board (9 squares)

Create 9 Square sprites (or clone one):

```
// Square sprite
when green flag clicked
set [my-position v] to [1]  // This square's position (1-9)
set [square-value v] to [0]  // 0=empty, 1=X, 2=O

// Position squares in 3x3 grid
if <(my-position) = [1]> then go to x: [-100] y: [100] end
if <(my-position) = [2]> then go to x: [0] y: [100] end
if <(my-position) = [3]> then go to x: [100] y: [100] end
if <(my-position) = [4]> then go to x: [-100] y: [0] end
if <(my-position) = [5]> then go to x: [0] y: [0] end
if <(my-position) = [6]> then go to x: [100] y: [0] end
if <(my-position) = [7]> then go to x: [-100] y: [-100] end
if <(my-position) = [8]> then go to x: [0] y: [-100] end
if <(my-position) = [9]> then go to x: [100] y: [-100] end
```

#### Step 4: Board State Encoding

The board has 9 squares. We'll encode it as a 9-digit number:

```
000000000 = all empty
100000000 = player 1 at position 1
210000000 = player 2 at pos 1, player 1 at pos 2
```

---

### Part 4: Making Moves (60 minutes)

#### Step 5: Click to Place Symbol

```
when this sprite clicked
// Check if it's my turn
if <(cloud-turn) = (my-player-number)> then
  // Check if square is empty
  if <(square-value) = [0]> then
    // Update local square
    set [square-value v] to (my-player-number)
    switch costume to (my-symbol)

    // Update cloud board
    broadcast [update board v]

    // Switch turn
    if <(cloud-turn) = [1]> then
      set [cloud-turn v] to [2]
    else
      set [cloud-turn v] to [1]
    end
  else
    say [Square taken!] for (1) seconds
  end
else
  say [Not your turn!] for (1) seconds
end
```

#### Step 6: Sync Board State

```
when I receive [update board v]
// Read board from cloud
set [board-string v] to (cloud-board)

// Extract this square's value (position 1-9)
set [digit v] to (letter (my-position) of (board-string))
set [square-value v] to (digit)

// Display correct symbol
if <(square-value) = [0]> then switch costume to [empty v] end
if <(square-value) = [1]> then switch costume to [X v] end
if <(square-value) = [2]> then switch costume to [O v] end
```

---

### Part 5: Win Detection (60 minutes)

#### Step 7: Check Win Conditions

```
// GameController sprite
when I receive [check win v]
set [board v] to (cloud-board)

// Get all positions
set [p1 v] to (letter 1 of (board))
set [p2 v] to (letter 2 of (board))
// ... through p9

// Check rows
if <<<(p1) = (p2)> and <(p2) = (p3)>> and <(p1) > [0]>> then
  set [cloud-winner v] to (p1)
end

// Check columns
if <<<(p1) = (p4)> and <(p4) = (p7)>> and <(p1) > [0]>> then
  set [cloud-winner v] to (p1)
end

// Check diagonals
if <<<(p1) = (p5)> and <(p5) = (p9)>> and <(p1) > [0]>> then
  set [cloud-winner v] to (p1)
end
if <<<(p3) = (p5)> and <(p5) = (p7)>> and <(p3) > [0]>> then
  set [cloud-winner v] to (p3)
end

// Check draw (all filled, no winner)
if <(cloud-winner) = [0]> then
  if <not <(board) contains [0]?>> then
    set [cloud-winner v] to [3]  // Draw
  end
end
```

#### Step 8: Display Winner

```
when I receive [game end v]
if <(cloud-winner) = (my-player-number)> then
  say [You Won!] for (3) seconds
end
if <<(cloud-winner) > [0]> and <not <(cloud-winner) = (my-player-number)>>> then
  say [You Lost!] for (3) seconds
end
if <(cloud-winner) = [3]> then
  say [Draw!] for (3) seconds
end

wait (3) seconds
broadcast [reset game v]
```

---

### Part 6: Reset & Replay (45 minutes)

#### Step 9: Reset Game

```
when I receive [reset game v]
// Only one player resets cloud variables
if <(my-player-number) = [1]> then
  set [cloud-board v] to [000000000]
  set [cloud-turn v] to [1]
  set [cloud-winner v] to [0]
end

// Both players reset local state
set [square-value v] to [0]
switch costume to [empty v]

say [New Game!] for (2) seconds
```

---

## Cloud Variables Explained

### What Are Cloud Variables?

Cloud variables are stored on Scratch servers and synchronized across all players!

**Normal Variable**:
- Only exists in your game
- Other players can't see it

**Cloud Variable**:
- Stored on server
- All players see the same value
- Changes sync automatically

### Limitations

- **Numbers only**: Can't store text (but you can encode text as numbers!)
- **Max length**: Can store very large numbers
- **Update delay**: ~0.1-0.5 seconds to sync
- **Rate limit**: Don't update too quickly or Scratch will block

### Best Practices

```
// GOOD - Update once per move
set [cloud-board v] to [123456789]

// BAD - Updating too fast!
forever
  set [cloud-board v] to (board)
end
```

---

## Advanced: Encoding Text

You can encode letters as numbers:

```
A=01, B=02, C=03... Z=26

"CAT" = 030120
```

Decode:

```
set [encoded v] to [030120]
set [letter1 v] to (letters 1 to 2 of (encoded))  // 03 = C
set [letter2 v] to (letters 3 to 4 of (encoded))  // 01 = A
set [letter3 v] to (letters 5 to 6 of (encoded))  // 20 = T
```

---

## Alternative Game Ideas

### Connect Four

- 7 columns × 6 rows = 42 positions
- Encode as 42-digit number
- Gravity: pieces fall to lowest empty row

### Battleship

- Each player has hidden board
- Use two cloud variables: `cloud-p1-ships`, `cloud-p2-ships`
- Don't show opponent's ships!
- Encode hits/misses separately

### Card Game (War)

- Shuffle deck (numbers 1-52)
- Each turn, players draw card
- Compare values
- Use cloud variable for deck state

---

## Testing Checklist

- [ ] Two browsers can connect
- [ ] Players take turns correctly
- [ ] Moves sync between players
- [ ] Win detection works
- [ ] Draw detection works
- [ ] Game can reset
- [ ] Can't play on opponent's turn
- [ ] Can't overwrite filled squares

## Common Problems

**Cloud variables don't work**: Need teacher approval
**Moves don't sync**: Wait 0.5 seconds after updating
**Both players can move**: Check turn validation
**Board gets corrupted**: Validate moves before updating cloud

---

## You Did It!

You've created a multiplayer game! This is advanced programming - cloud variables, synchronization, and turn-based logic!

## Next Steps

1. Add player names
2. Add chat system (encode messages)
3. Add rematch button
4. Track wins/losses
5. Add animations for moves
6. Create tournament mode
