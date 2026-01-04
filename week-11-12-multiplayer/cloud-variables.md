# Cloud Variables Deep Dive

## What Are Cloud Variables?

Cloud variables are special variables that sync across all instances of your Scratch project. They're stored on Scratch's servers, not just your computer!

---

## How They Work

### Normal Variable

```
Player A sees: score = 100
Player B sees: score = 50

They're independent!
```

### Cloud Variable

```
Player A sets: cloud-score = 100
Player B sees: cloud-score = 100

Everyone sees the same value!
```

---

## Creating Cloud Variables

1. Make a Variable (check "Cloud variable")
2. Name must start with "cloud-"
3. Only numbers allowed!

### Limitations

- **Numbers only** (no text or decimals)
- **Max value**: 256 characters worth of digits
- **Update limit**: Don't change too fast
- **Project must be shared**: Only works on shared projects
- **Scratcher requirement**: Need to be a Scratcher (not New Scratcher)

---

## Use Cases

### 1. Multiplayer Games

Share game state between players:

```
cloud-player1-x: Player 1's position
cloud-player2-x: Player 2's position
cloud-ball-x: Shared ball position
```

### 2. High Score Boards

```
cloud-high-score: Best score ever

when green flag clicked
if <(score) > (cloud-high-score)> then
  set [cloud-high-score v] to (score)
  say [New high score!]
end
```

### 3. Global Counters

Track total across all players:

```
cloud-total-clicks: How many times clicked by everyone

when green flag clicked
change [cloud-total-clicks v] by (1)
say (join [Total clicks worldwide: ] (cloud-total-clicks))
```

### 4. Chat Systems

(Requires encoding - see below!)

---

## Encoding Text

Since cloud variables only store numbers, we encode text:

### Simple Letter Encoding

```
A=01, B=02, C=03... Z=26
Space=00

"HI" = 0809
"CAT" = 030120
```

### Encoding Function

```
// Custom block: encode [text]
set [encoded v] to []
set [i v] to [1]
repeat (length of (text))
  set [letter v] to (letter (i) of (text))

  if <(letter) = [A]> then set [code v] to [01] end
  if <(letter) = [B]> then set [code v] to [02] end
  // ... etc for all letters

  set [encoded v] to (join (encoded) (code))
  change [i v] by (1)
end

// Return: encoded
```

### Decoding Function

```
// Custom block: decode [encoded-text]
set [decoded v] to []
set [i v] to [1]

repeat ((length of (encoded-text)) / (2))
  set [code v] to (letters (i) to ((i) + (1)) of (encoded-text))

  if <(code) = [01]> then set [letter v] to [A] end
  if <(code) = [02]> then set [letter v] to [B] end
  // ... etc

  set [decoded v] to (join (decoded) (letter))
  change [i v] by (2)
end

// Return: decoded
```

---

## Multiplayer Patterns

### Pattern 1: Turn-Based

```
cloud-turn: 1 or 2 (whose turn)

// Player 1's code
when this sprite clicked
if <(cloud-turn) = [1]> then
  // Make move
  set [cloud-board v] to [new-state]
  set [cloud-turn v] to [2]
end

// Player 2's code (same logic with 2/1 swapped)
```

### Pattern 2: Continuous Sync

```
// Each player updates their position
forever
  set [cloud-my-x v] to (x position)
  set [cloud-my-y v] to (y position)
  wait (0.1) seconds  // Don't update too fast!
end

// Read opponent's position
forever
  go to x: (cloud-opponent-x) y: (cloud-opponent-y)
end
```

### Pattern 3: Handshake/Lobby

```
cloud-player1-ready: 0 or 1
cloud-player2-ready: 0 or 1

// Joining as player 1
when green flag clicked
if <(cloud-player1-ready) = [0]> then
  set [cloud-player1-ready v] to [1]
  wait (0.5) seconds
  if <(cloud-player1-ready) = [1]> then
    set [i-am-player v] to [1]
  end
end

// Wait for both players
wait until <<(cloud-player1-ready) = [1]> and <(cloud-player2-ready) = [1]>>
broadcast [game start v]
```

---

## Data Structures with Cloud Variables

### Storing Arrays

Store multiple values in one variable:

```
// Array: [5, 12, 8, 3]
// Store as: 05120803 (2 digits each)

// Reading element 2:
set [start v] to (((position) - (1)) * (2) + (1))
set [value v] to (letters (start) to ((start) + (1)) of (cloud-array))
```

### Storing Game Boards

Tic-tac-toe (9 squares, 3 values: 0/1/2):

```
cloud-board: 012001220
Position 1 = 0 (empty)
Position 2 = 1 (player 1)
Position 3 = 2 (player 2)
etc.
```

### Storing Multiple Stats

```
cloud-player-stats: <health><attack><defense>

Encode: Health=100, Attack=15, Defense=8
Result: 10015008 (fixed width: 3 digits each)

Decode:
set [health v] to (letters 1 to 3 of (cloud-player-stats))
set [attack v] to (letters 4 to 6 of (cloud-player-stats))
set [defense v] to (letters 7 to 9 of (cloud-player-stats))
```

---

## Avoiding Conflicts

### Problem: Race Conditions

Two players update at the same time:

```
Player A reads: cloud-score = 100
Player B reads: cloud-score = 100

Player A sets: cloud-score = 105
Player B sets: cloud-score = 110

Final value: 110 (Player A's update lost!)
```

### Solution 1: Turn-Based

Only one player can update at a time:

```
if <(cloud-turn) = (my-player-number)> then
  // Safe to update
  set [cloud-score v] to (new-score)
  set [cloud-turn v] to (other-player)
end
```

### Solution 2: Separate Variables

Each player has their own:

```
cloud-player1-score
cloud-player2-score

// No conflicts!
```

### Solution 3: Timestamps

Include timestamp to detect conflicts:

```
set [cloud-update-time v] to (timer)
set [cloud-board v] to (new-board)
```

---

## Performance Tips

### Don't Update Too Fast

```
// BAD - Updates 30x per second!
forever
  set [cloud-x v] to (x position)
end

// GOOD - Updates 2x per second
forever
  set [cloud-x v] to (x position)
  wait (0.5) seconds
end
```

### Only Update When Changed

```
// BAD - Always updating
forever
  set [cloud-state v] to (state)
end

// GOOD - Only when changed
set [last-state v] to (state)
forever
  if <not <(state) = (last-state)>> then
    set [cloud-state v] to (state)
    set [last-state v] to (state)
  end
  wait (0.1) seconds
end
```

---

## Security Considerations

### Anyone Can Change Cloud Variables!

**Problem**: Cheaters can manipulate values

```
// Cheater could set their health to 9999999!
set [cloud-my-health v] to [9999999]
```

### Mitigation Strategies

1. **Validation**: Check if values are reasonable
2. **Turn system**: Only allow changes during player's turn
3. **Server-side (not possible in Scratch)**: Need external server for true security

### Example Validation

```
// Check if opponent's move is legal
if <(cloud-opponent-move) > [9]> then
  // Invalid move!
  say [Opponent cheating!]
  broadcast [invalid move v]
end
```

---

## Debugging Cloud Variables

### Viewing Current Values

Show cloud variables on screen:
- Check the box next to cloud variable
- It displays current value

### Testing Locally

Open two browser windows:
1. Window 1: Your project
2. Window 2: Same project

Make changes in window 1, see sync in window 2!

### Common Issues

**Values don't sync**:
- Project must be shared
- Account must be Scratcher status
- Check internet connection

**Updates slow**:
- Normal! Can take 0.1-0.5 seconds
- Build delays into your game logic

**Variables reset**:
- Scratch servers sometimes reset
- Don't rely on persistence
- Add reset button

---

## Advanced: Chat System

### Basic Chat (2 messages)

```
cloud-message1: Encoded message from player 1
cloud-message2: Encoded message from player 2
cloud-message-timestamp: When last message sent

// Sending
when [enter v] key pressed
set [encoded-msg v] to [encode (my-message)]
if <(my-player-number) = [1]> then
  set [cloud-message1 v] to (encoded-msg)
else
  set [cloud-message2 v] to (encoded-msg)
end
set [cloud-message-timestamp v] to (timer)

// Receiving
when [cloud-message-timestamp v] changes
if <(my-player-number) = [1]> then
  set [opponent-message v] to [decode (cloud-message2)]
else
  set [opponent-message v] to [decode (cloud-message1)]
end
say (opponent-message) for (3) seconds
```

---

## Summary

### Cloud Variable Checklist

- [ ] Name starts with "cloud-"
- [ ] Only storing numbers
- [ ] Update rate limited (0.1s+ between updates)
- [ ] Project is shared
- [ ] Account is Scratcher status
- [ ] Handling sync delays
- [ ] Validating opponent data

### Best Use Cases

✅ Turn-based multiplayer
✅ Global high scores
✅ Simple data sharing
✅ Persistent counters

❌ Fast-paced action (too slow)
❌ Storing sensitive data (not secure)
❌ Complex text (hard to encode)
❌ Large datasets (limited size)

Cloud variables are powerful, but use them wisely!
