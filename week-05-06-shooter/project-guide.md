# Week 5-6: Space Defender Game

## What You're Building

An exciting top-down shooter where you defend against waves of enemies! Shoot projectiles, dodge attacks, collect power-ups, and survive as long as possible.

## Game Features

- Player spaceship with smooth movement
- Shooting system with clones
- Waves of enemies with AI
- Health and damage system
- Score and combo multipliers
- Power-ups (shields, rapid fire, etc.)
- Game states (menu, playing, game over)
- Screen shake and particle effects

## Step-by-Step Build Guide

### Part 1: Player and Shooting (45 minutes)

#### Step 1: Set Up Project

1. Create new project: "Space Defender"
2. Create/choose a spaceship sprite for Player
3. Create a small bullet sprite
4. Create backdrop (space theme)

#### Step 2: Player Movement

Add to Player:

```
when green flag clicked
set [health v] to [100]
forever
  if <key [up arrow v] pressed?> then
    change y by (5)
  end
  if <key [down arrow v] pressed?> then
    change y by (-5)
  end
  if <key [left arrow v] pressed?> then
    change x by (-5)
  end
  if <key [right arrow v] pressed?> then
    change x by (5)
  end

  // Point toward mouse
  point towards [mouse-pointer v]

  // Stay on screen
  if <(x position) > [230]> then set x to [230] end
  if <(x position) < [-230]> then set x to [-230] end
  if <(y position) > [170]> then set y to [170] end
  if <(y position) < [-170]> then set y to [-170] end
end
```

#### Step 3: Shooting with Clones

Add to Bullet sprite:

```
when green flag clicked
hide
set size to [30]

when [space v] key pressed
create clone of [myself v]

when I start as a clone
go to [Player v]
point in direction ((direction of [Player v]))
show
repeat until <touching [edge v]?>
  move (15) steps
  if <touching [Enemy v]?> then
    broadcast [enemy hit v]
    delete this clone
  end
end
delete this clone
```

**Test it!** Press space to shoot bullets!

---

### Part 2: Enemies (60 minutes)

#### Step 4: Create Enemy Sprite

1. Create Enemy sprite (monster/alien)
2. Make it different color from player

#### Step 5: Enemy Spawning System

Add to Enemy sprite:

```
when green flag clicked
hide

when I receive [start game v]
forever
  wait (2) seconds
  create clone of [myself v]
end

when I start as a clone
// Spawn at random position at top
set x to (pick random (-220) to (220))
set y to (180)
show
set [enemy-speed v] to [2]

forever
  // Move toward player
  point towards [Player v]
  move (enemy-speed) steps

  // Check collision with player
  if <touching [Player v]?> then
    broadcast [player hit v]
    delete this clone
  end

  // Check if off screen
  if <(y position) < [-180]> then
    delete this clone
  end
end

when I receive [enemy hit v]
if <touching [Bullet v]?> then
  change [score v] by (10)
  delete this clone
end
```

---

### Part 3: Health and Game States (45 minutes)

#### Step 6: Health System

Add to Player:

```
when I receive [player hit v]
change [health v] by (-10)
broadcast [screen shake v]

// Visual feedback
repeat (3)
  change [brightness v] effect by (20)
  wait (0.1) seconds
  change [brightness v] effect by (-20)
  wait (0.1) seconds
end

if <(health) < [1]> then
  broadcast [game over v]
end
```

#### Step 7: Game States

Create a "GameController" sprite (can be invisible):

```
when green flag clicked
set [game-state v] to [menu]
set [score v] to [0]

when [start button clicked v]  // Or key press
set [game-state v] to [playing]
broadcast [start game v]

when I receive [game over v]
set [game-state v] to [game over]
stop [other scripts in sprite v]
```

---

### Part 4: Wave System (45 minutes)

#### Step 8: Progressive Difficulty

Update Enemy spawning:

```
when I receive [start game v]
set [wave v] to [1]
set [enemies-per-wave v] to [5]

forever
  // Spawn wave
  repeat (enemies-per-wave)
    create clone of [myself v]
    wait (1) second
  end

  // Wait for wave to clear
  wait until <(enemy-count) = [0]>

  // Next wave
  wait (2) seconds
  change [wave v] by (1)
  set [enemies-per-wave v] to ((wave) + 4)
  change [enemy-speed v] by (0.2)

  // Wave announcement
  say (join [Wave ] (wave)) for (2) seconds
end
```

Track enemy count:

```
when I start as a clone
change [enemy-count v] by (1)

when I receive [enemy hit v]
if <touching [Bullet v]?> then
  change [enemy-count v] by (-1)
  delete this clone
end
```

---

### Part 5: Power-Ups (45 minutes)

#### Step 9: Create Power-Up Sprite

1. Create PowerUp sprite (star/gem)
2. Add spawning system:

```
when I receive [start game v]
forever
  wait (pick random (10) to (20)) seconds
  create clone of [myself v]
end

when I start as a clone
set x to (pick random (-200) to (200))
set y to (pick random (-150) to (150))
show
set [power-up-type v] to (pick random (1) to (3))

// Different colors for types
if <(power-up-type) = [1]> then
  set [color v] effect to [0]  // Health
end
if <(power-up-type) = [2]> then
  set [color v] effect to [100]  // Rapid fire
end
if <(power-up-type) = [3]> then
  set [color v] effect to [50]  // Shield
end

wait until <touching [Player v]?>

// Apply power-up
if <(power-up-type) = [1]> then
  change [health v] by (25)
  if <(health) > [100]> then set [health v] to [100] end
end
if <(power-up-type) = [2]> then
  set [rapid-fire-timer v] to [10]  // 10 seconds
end
if <(power-up-type) = [3]> then
  set [shield-active v] to [1]
  set [shield-timer v] to [8]
end

play sound [powerup v]
delete this clone
```

---

### Part 6: Polish & Effects (45 minutes)

#### Step 10: Screen Shake

Create ScreenShake sprite:

```
when I receive [screen shake v]
repeat (5)
  change x by (pick random (-5) to (5))
  change y by (pick random (-5) to (5))
  wait (0.05) seconds
end
go to x: (0) y: (0)
```

#### Step 11: Particle Effects

Create Particle sprite:

```
when I receive [enemy hit v]
create clone of [myself v]

when I start as a clone
go to [Enemy v]
set [color v] effect to (pick random (0) to (200))
show
repeat (10)
  move (pick random (5) to (15)) steps
  turn (pick random (-30) to (30)) degrees
  change [ghost v] effect by (10)
end
delete this clone
```

#### Step 12: UI Display

Create UI elements:
- Health bar
- Score display
- Wave counter

```
when green flag clicked
forever
  // Draw health bar
  go to x: (-180) y: (160)
  pen down
  set pen color to [green]
  set pen size to [10]
  pen down
  change x by ((health) * (2))
  pen up
end
```

---

### Part 7: Enemy AI Variations (Optional)

#### Step 13: Different Enemy Types

**Chaser** - Follows player:
```
forever
  point towards [Player v]
  move (2) steps
end
```

**Shooter** - Keeps distance and shoots:
```
forever
  if <(distance to [Player v]) > [100]> then
    point towards [Player v]
    move (2) steps
  else
    // Shoot at player
    create clone of [EnemyBullet v]
    wait (2) seconds
  end
end
```

**Zigzag** - Random movement:
```
forever
  move (3) steps
  if <(pick random (1) to (10)) = [1]> then
    turn (pick random (-90) to (90)) degrees
  end
end
```

---

## Testing Checklist

- [ ] Player moves smoothly in all directions
- [ ] Player points toward mouse
- [ ] Bullets fire when space pressed
- [ ] Bullets destroy enemies
- [ ] Enemies spawn and move toward player
- [ ] Taking damage reduces health
- [ ] Game over when health reaches 0
- [ ] Waves get progressively harder
- [ ] Power-ups spawn and work correctly
- [ ] Score increases when defeating enemies
- [ ] Visual effects work (shake, particles)

## Common Problems & Solutions

**Problem**: Too many bullets lag the game
- **Solution**: Limit fire rate with cooldown timer

**Problem**: Enemies pile up on player
- **Solution**: Add enemy-to-enemy collision to spread them out

**Problem**: Game gets too hard too fast
- **Solution**: Adjust wave difficulty curve

**Problem**: Clones don't delete, game slows down
- **Solution**: Always delete clones when they leave screen

## Difficulty Balancing Tips

Adjust these values to tune difficulty:
- Starting health: 100
- Damage per hit: 10
- Enemy speed: 2 (increases by 0.2 per wave)
- Enemies per wave: 5 + wave number
- Spawn rate: 2 seconds

## You Did It!

You've created a full shooter game with cloning, AI, and polish! Check `clone-patterns.md` and `ai-behaviors.md` for deeper understanding.

## Next Steps

1. Add more enemy types
2. Create boss battles
3. Add weapon upgrades
4. Design your own power-ups
5. Add sound effects and music
