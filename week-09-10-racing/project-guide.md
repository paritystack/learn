# Week 9-10: Endless Runner Game

## What You're Building

An infinite runner like Subway Surfers or Temple Run! The player runs endlessly while dodging obstacles, collecting coins, and trying to survive as long as possible.

## Game Features

- Endless scrolling environment
- Parallax background layers (creates depth)
- Procedurally generated obstacles
- Lane-based movement (left/right/center)
- Progressive difficulty
- Power-ups
- Score and distance tracking

## Step-by-Step Build Guide

### Part 1: Scrolling Environment (45 minutes)

#### Step 1: Create Player (Fixed Position)

```
when green flag clicked
go to x: (-150) y: (-50)
set [game-speed v] to [5]

// Player doesn't move forward - world moves toward player!
forever
  // Jump
  if <<key [space v] pressed?> and <(on-ground) = [1]>> then
    set [y-velocity v] to [15]
  end

  // Gravity
  change [y-velocity v] by (-1)
  change y by (y-velocity)

  // Ground check
  if <(y position) < [-50]> then
    set y to [-50]
    set [y-velocity v] to [0]
    set [on-ground v] to [1]
  else
    set [on-ground v] to [0]
  end
end
```

#### Step 2: Scrolling Ground

Create Ground sprite (long platform):

```
when green flag clicked
go to x: (0) y: (-100)

forever
  change x by ((game-speed) * (-1))

  // Loop when off screen
  if <(x position) < [-240]> then
    change x by (480)
  end
end
```

**Tip**: Create 2 ground sprites to seamlessly loop!

---

### Part 2: Parallax Scrolling (60 minutes)

#### Step 3: Background Layers

Create 3 backdrop sprites:
- **Far background** (mountains/clouds)
- **Mid background** (trees/buildings)
- **Near background** (bushes/posts)

```
// Far background (slowest)
when green flag clicked
forever
  change x by ((game-speed) * (-0.3))
  if <(x position) < [-240]> then
    change x by (480)
  end
end

// Mid background (medium speed)
when green flag clicked
forever
  change x by ((game-speed) * (-0.6))
  if <(x position) < [-240]> then
    change x by (480)
  end
end

// Near background (fast)
when green flag clicked
forever
  change x by ((game-speed) * (-0.9))
  if <(x position) < [-240]> then
    change x by (480)
  end
end
```

**Result**: Layers move at different speeds = depth illusion!

---

### Part 3: Obstacles (60 minutes)

#### Step 4: Obstacle Spawning

Create Obstacle sprite:

```
when green flag clicked
hide

when I receive [start game v]
forever
  wait (pick random (1) to (3)) seconds
  create clone of [myself v]
end

when I start as a clone
set x to (250)
set y to (-50)
set [obstacle-type v] to (pick random (1) to (3))

// Different obstacle types
if <(obstacle-type) = [1]> then
  switch costume to [rock v]
end
if <(obstacle-type) = [2]> then
  switch costume to [log v]
end
if <(obstacle-type) = [3]> then
  switch costume to [bird v]
  set y to (0)  // Birds fly higher
end

show

forever
  change x by ((game-speed) * (-1))

  // Check collision
  if <touching [Player v]?> then
    broadcast [hit obstacle v]
    delete this clone
  end

  // Delete when off screen
  if <(x position) < [-250]> then
    delete this clone
  end
end
```

---

### Part 4: Lane Movement (45 minutes)

#### Step 5: Three-Lane System

Update Player:

```
when green flag clicked
set [lane v] to [2]  // Start in middle lane (1=left, 2=center, 3=right)

forever
  // Move to lane position
  if <(lane) = [1]> then
    set x to [-150]
  end
  if <(lane) = [2]> then
    set x to [0]
  end
  if <(lane) = [3]> then
    set x to [150]
  end
end

// Lane switching
when [left arrow v] key pressed
if <(lane) > [1]> then
  change [lane v] by (-1)
end

when [right arrow v] key pressed
if <(lane) < [3]> then
  change [lane v] by (1)
end
```

#### Step 6: Obstacles in Lanes

Update Obstacle spawning:

```
when I start as a clone
set [spawn-lane v] to (pick random (1) to (3))

if <(spawn-lane) = [1]> then set x to [-150] end
if <(spawn-lane) = [2]> then set x to [0] end
if <(spawn-lane) = [3]> then set x to [150] end

set y to (-50)
// Rest of code...
```

---

### Part 5: Progressive Difficulty (45 minutes)

#### Step 7: Speed Increase

```
when I receive [start game v]
set [game-speed v] to [5]
set [distance v] to [0]

forever
  wait (1) second
  change [distance v] by (game-speed)

  // Increase speed every 100 distance
  if <((distance) mod (100)) = [0]> then
    change [game-speed v] by (0.5)
  end

  // Cap maximum speed
  if <(game-speed) > [15]> then
    set [game-speed v] to [15]
  end
end
```

#### Step 8: Spawn Rate Increase

```
when I receive [start game v]
set [spawn-delay v] to [3]

forever
  wait (spawn-delay) seconds
  create clone of [Obstacle v]

  // Decrease delay (spawn faster)
  if <(distance) > [200]> then
    set [spawn-delay v] to [2]
  end
  if <(distance) > [500]> then
    set [spawn-delay v] to [1.5]
  end
end
```

---

### Part 6: Collectibles & Power-Ups (60 minutes)

#### Step 9: Coins

Create Coin sprite:

```
when green flag clicked
hide

when I receive [start game v]
forever
  wait (2) seconds
  create clone of [myself v]
end

when I start as a clone
set x to (250)
set y to (pick random (-40) to (40))
show

forever
  change x by ((game-speed) * (-1))

  if <touching [Player v]?> then
    change [score v] by (10)
    play sound [coin v]
    delete this clone
  end

  if <(x position) < [-250]> then
    delete this clone
  end
end
```

#### Step 10: Power-Up (Shield/Magnet)

```
when I start as a clone
set [powerup-type v] to (pick random (1) to (2))

if <(powerup-type) = [1]> then
  switch costume to [shield v]
end
if <(powerup-type) = [2]> then
  switch costume to [magnet v]
end

// Collection
if <touching [Player v]?> then
  if <(powerup-type) = [1]> then
    set [shield-active v] to [1]
    set [shield-timer v] to [10]
  end
  if <(powerup-type) = [2]> then
    set [magnet-active v] to [1]
    set [magnet-timer v] to [8]
  end
  delete this clone
end
```

---

### Part 7: Polish (45 minutes)

#### Step 11: Smooth Lane Transitions

```
// Instead of instant teleport:
when [left arrow v] key pressed
if <(lane) > [1]> then
  change [lane v] by (-1)
end

forever
  set [target-x v] to ((-150) + ((lane) * (150)))

  // Smooth movement
  change x by (((target-x) - (x position)) * (0.3))
end
```

#### Step 12: Particle Effects

```
// Dust clouds when landing
when I receive [player landed v]
create clone of [Dust v]

when I start as a clone
go to [Player v]
repeat (10)
  change size by (-5)
  change [ghost v] effect by (10)
end
delete this clone
```

---

## Parallax Scrolling Explained

### What is Parallax?

Objects farther away move slower than closer objects - creates depth!

**Example**:
- Far mountains: move 30% of game speed
- Mid trees: move 60% of game speed
- Near bushes: move 90% of game speed
- Obstacles: move 100% of game speed

### Implementation Pattern

```
change x by ((game-speed) * (layer-multiplier))

// Far layer:  multiplier = -0.3
// Mid layer:   multiplier = -0.6
// Near layer:  multiplier = -0.9
// Game layer:  multiplier = -1.0
```

---

## Testing Checklist

- [ ] Player can jump and land
- [ ] Lane switching works
- [ ] Obstacles spawn and move
- [ ] Collision detection works
- [ ] Background layers scroll
- [ ] Parallax effect visible
- [ ] Game speed increases
- [ ] Coins collectible
- [ ] Power-ups work
- [ ] Score tracks correctly

## Common Problems

**Obstacles don't spawn**: Check that `game-speed` variable exists and is positive

**Parallax doesn't look right**: Ensure far layers move slower than near layers

**Game too hard/easy**: Adjust spawn rate and speed increase rate

---

## You Did It!

You've created an endless runner with parallax scrolling and procedural generation!

## Next Steps

1. Add more obstacle types
2. Create multiple characters
3. Add daily challenges
4. Implement combo system
5. Add music and sound effects
