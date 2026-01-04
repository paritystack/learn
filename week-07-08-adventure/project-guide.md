# Week 7-8: Quest Adventure RPG

## What You're Building

A top-down adventure game with exploration, NPCs, dialogue, inventory, and quests! Think Legend of Zelda or Pokemon.

## Game Features

- Top-down movement (4 directions)
- Multiple rooms/areas
- NPC dialogue with choices
- Inventory system with items
- Quest system (collect, deliver, defeat)
- Character stats (health, attack, defense)
- Combat system
- Save/load progress

## Step-by-Step Build Guide

### Part 1: Movement & Rooms (45 minutes)

#### Step 1: Create Player with 4-Direction Movement

```
when green flag clicked
forever
  set [moving v] to [0]

  if <key [up arrow v] pressed?> then
    change y by (3)
    set [direction v] to [up]
    set [moving v] to [1]
  end
  if <key [down arrow v] pressed?> then
    change y by (-3)
    set [direction v] to [down]
    set [moving v] to [1]
  end
  if <key [left arrow v] pressed?> then
    change x by (-3)
    set [direction v] to [left]
    set [moving v] to [1]
  end
  if <key [right arrow v] pressed?> then
    change x by (3)
    set [direction v] to [right]
    set [moving v] to [1]
  end

  // Wall collision
  if <touching [Wall v]?> then
    if <(direction) = [up]> then change y by (-3) end
    if <(direction) = [down]> then change y by (3) end
    if <(direction) = [left]> then change x by (3) end
    if <(direction) = [right]> then change x by (-3) end
  end
end
```

#### Step 2: Room Transitions

Create "Door" sprites at room edges:

```
// In Player sprite
if <touching [Door v]?> then
  broadcast [change room v] and wait
end

// In Door sprite
when I receive [change room v]
if <touching [Player v]?> then
  switch backdrop to [next room v]
  change [current-room v] by (1)
  // Move player to opposite side
  if <(door-direction) = [right]> then
    set [x v] of [Player v] to [-200]
  end
end
```

---

### Part 2: Inventory System (60 minutes)

#### Step 3: Create Inventory with Lists

Make a list: `inventory`

```
// Collecting items
when this sprite clicked  // Item sprite
if <touching [Player v]?> then
  add [sword] to [inventory v]
  say [Found a Sword!] for (2) seconds
  play sound [collect v]
  hide
end
```

#### Step 4: Display Inventory

Create UI sprite:

```
when green flag clicked
forever
  set [inv-display v] to []
  set [i v] to [1]
  repeat (length of [inventory v])
    set [inv-display v] to (join (inv-display) (join (item (i) of [inventory v]) [ | ]))
    change [i v] by (1)
  end
  say (inv-display)
end
```

#### Step 5: Check for Items

```
// In quest/door/NPC code
if <[inventory v] contains [key]?> then
  // Can open door or complete quest
else
  say [You need a key!]
end
```

---

### Part 3: Dialogue System (60 minutes)

#### Step 6: Basic NPC Dialogue

Create NPC sprite:

```
when this sprite clicked
if <(distance to [Player v]) < [50]> then
  broadcast [start dialogue v]
  set [npc-name v] to [Elder]
  set [dialogue-line v] to [1]
end

when I receive [start dialogue v]
if <(dialogue-line) = [1]> then
  say [Hello, young adventurer!] for (3) seconds
  set [dialogue-line v] to [2]
  broadcast [next line v]
end
if <(dialogue-line) = [2]> then
  say [Can you help me find my lost cat?] for (3) seconds
  set [dialogue-line v] to [3]
  broadcast [dialogue choice v]
end
```

#### Step 7: Dialogue Choices

Create DialogueChoice sprites (Yes/No buttons):

```
when I receive [dialogue choice v]
show

when this sprite clicked
if <(choice) = [yes]> then
  broadcast [accept quest v]
  hide
else
  broadcast [decline quest v]
  hide
end
```

---

### Part 4: Quest System (60 minutes)

#### Step 8: Quest Tracking

Create variables:
- `current-quest`
- `quest-progress`
- `quest-complete`

```
when I receive [accept quest v]
set [current-quest v] to [find cat]
set [quest-progress v] to [0/1]
set [quest-complete v] to [0]

// NPC says:
say [Please find my cat in the forest!] for (3) seconds
```

#### Step 9: Quest Completion

```
// Cat sprite in forest
when this sprite clicked
if <<(current-quest) = [find cat]> and <(quest-complete) = [0]>> then
  say [Meow! Let's go home!] for (2) seconds
  set [quest-progress v] to [1/1]
  follow [Player v]  // Custom block
  broadcast [cat found v]
end

// Return to Elder
when [Elder v] clicked
if <(quest-progress) = [1/1]> then
  say [Thank you! Here's a reward!] for (2) seconds
  add [gold sword] to [inventory v]
  change [score v] by (100)
  set [quest-complete v] to [1]
  set [current-quest v] to [none]
end
```

---

### Part 5: Combat System (60 minutes)

#### Step 10: Player Stats

Create variables:
- `health` (start: 100)
- `attack` (start: 10)
- `defense` (start: 5)

#### Step 11: Enemy Combat

Create Enemy sprite:

```
when I start as a clone
set [enemy-health v] to [30]
forever
  if <touching [Player v]?> then
    broadcast [battle start v]
    stop [other scripts in sprite v]
  end
end

when I receive [battle start v]
repeat until <<(enemy-health) < [1]> or <(health) < [1]>>
  // Enemy attacks
  wait (2) seconds
  set [damage v] to ((enemy-attack) - (defense))
  if <(damage) < [1]> then set [damage v] to [1] end
  change [health v] by ((damage) * (-1))
  say (join [Enemy hits for ] (damage)) for (1) seconds

  // Player attacks (press space)
  if <key [space v] pressed?> then
    set [damage v] to ((attack) - (enemy-defense))
    if <(damage) < [1]> then set [damage v] to [1] end
    change [enemy-health v] by ((damage) * (-1))
    say (join [You hit for ] (damage)) for (1) seconds
    wait (1) second
  end
end

if <(enemy-health) < [1]> then
  say [Victory!] for (2) seconds
  change [score v] by (50)
  delete this clone
end

if <(health) < [1]> then
  broadcast [game over v]
end
```

---

### Part 6: Polish (45 minutes)

#### Step 12: Animated Walking

Create 4 costumes (up, down, left, right):

```
when green flag clicked
forever
  if <(moving) = [1]> then
    switch costume to (direction)
    next costume
    wait (0.1) seconds
  else
    switch costume to (join (direction) [ idle])
  end
end
```

#### Step 13: Quest Log UI

```
when green flag clicked
forever
  if <key [q v] pressed?> then
    say (join (join [Quest: ] (current-quest)) (join [ Progress: ] (quest-progress))) for (3) seconds
  end
  if <key [i v] pressed?> then
    // Show inventory
  end
end
```

---

## Lists Tutorial

### What Are Lists?

Lists store multiple items (like an array):

```
inventory: [sword, potion, key]
```

### List Operations

```
add [item] to [list v]           // Add to end
delete (1) of [list v]           // Remove first item
insert [item] at (1) of [list v] // Add to beginning
replace item (1) of [list v] with [new item]
set [var v] to (item (1) of [list v])  // Get item
if <[list v] contains [sword]?> then   // Check contains
```

### Use Cases

- Inventory items
- Quest log
- Dialogue lines
- High scores
- Multiple rooms/levels

---

## Dialogue System Tips

### Professional Dialogue Format

Use lists to store full conversations:

```
dialogue-npc1:
[Hello there!]
[I need your help.]
[Will you help me?]

// Then loop through:
set [line v] to (item (current-line) of [dialogue-npc1 v])
say (line) for (3) seconds
```

### Branching Dialogue

```
if <(choice) = [yes]> then
  switch to [dialogue-yes v] list
else
  switch to [dialogue-no v] list
end
```

---

## Testing Checklist

- [ ] Player moves in 4 directions
- [ ] Walls block movement
- [ ] Can transition between rooms
- [ ] Items can be collected
- [ ] Inventory displays correctly
- [ ] NPCs have dialogue
- [ ] Dialogue choices work
- [ ] Quests can be accepted
- [ ] Quests can be completed
- [ ] Combat works both ways
- [ ] Stats affect combat
- [ ] Game over on death

## You Did It!

You've created a full RPG with inventory, quests, and combat! This is one of the most complex game types.

## Next Steps

1. Add more quests
2. Create more items with different effects
3. Add equipment system
4. Design a larger world with many rooms
5. Add shops where you can buy/sell items
