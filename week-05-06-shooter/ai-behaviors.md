# Enemy AI Behaviors

## What is AI in Games?

AI (Artificial Intelligence) makes enemies seem smart and alive. Good AI:
- Challenges the player
- Feels fair, not cheap
- Creates interesting situations
- Has variety and personality

---

## Basic AI Patterns

### Pattern 1: Follow Player

**Simplest enemy behavior**:

```
forever
  point towards [Player v]
  move (2) steps
end
```

**Pros**: Simple, always threatening
**Cons**: Can be boring, predictable

---

### Pattern 2: Random Movement

```
when I start as a clone
set [direction-timer v] to [0]

forever
  move (3) steps

  // Change direction randomly
  change [direction-timer v] by (-1)
  if <(direction-timer) < [1]> then
    turn (pick random (-90) to (90)) degrees
    set [direction-timer v] to (pick random (20) to (60))
  end

  // Bounce off edges
  if on edge, bounce
end
```

**Pros**: Unpredictable, works in any space
**Cons**: Can seem aimless

---

### Pattern 3: Patrol

**Back and forth movement**:

```
when I start as a clone
set [patrol-direction v] to [1]

forever
  change x by ((patrol-direction) * (3))

  // Reverse at boundaries
  if <<(x position) > [200]> or <(x position) < [-200]>> then
    set [patrol-direction v] to ((patrol-direction) * (-1))
  end
end
```

**Pros**: Predictable, good for planning
**Cons**: Easy to avoid

---

## Intermediate AI Patterns

### Pattern 4: Keep Distance

**Stay away from player, but not too far**:

```
forever
  // Too close? Back up
  if <(distance to [Player v]) < [80]> then
    point towards [Player v]
    turn (180) degrees
    move (3) steps
  end

  // Too far? Approach
  if <(distance to [Player v]) > [150]> then
    point towards [Player v]
    move (2) steps
  end

  // Just right distance - circle around
  if <<(distance to [Player v]) > [80]> and <(distance to [Player v]) < [150]>> then
    point towards [Player v]
    turn (90) degrees
    move (2) steps
  end
end
```

**Result**: Enemy maintains optimal distance, circles player

**Pros**: More challenging, feels smart
**Cons**: More complex code

---

### Pattern 5: Attack Patterns

**Alternate between states**:

```
when I start as a clone
set [ai-state v] to [approach]

forever
  if <(ai-state) = [approach]> then
    // Get close to player
    point towards [Player v]
    move (2) steps

    if <(distance to [Player v]) < [100]> then
      set [ai-state v] to [attack]
    end
  end

  if <(ai-state) = [attack]> then
    // Shoot or charge
    create clone of [EnemyBullet v]
    wait (1) second
    set [ai-state v] to [retreat]
  end

  if <(ai-state) = [retreat]> then
    // Back away
    point towards [Player v]
    turn (180) degrees
    move (3) steps

    if <(distance to [Player v]) > [150]> then
      set [ai-state v] to [approach]
    end
  end
end
```

**Result**: Enemy has tactics - approach, attack, retreat

---

### Pattern 6: Predict Player Movement

**Aim where player is going**:

```
// Save player's last position
set [last-player-x v] to (x position of [Player v])
set [last-player-y v] to (y position of [Player v])

wait (0.1) seconds

// Calculate player velocity
set [player-vx v] to ((x position of [Player v]) - (last-player-x))
set [player-vy v] to ((y position of [Player v]) - (last-player-y))

// Predict future position
set [predict-x v] to ((x position of [Player v]) + ((player-vx) * (20)))
set [predict-y v] to ((y position of [Player v]) + ((player-vy) * (20)))

// Aim at predicted position
point towards x: (predict-x) y: (predict-y)
```

**Result**: Enemy shoots where you're going, not where you are!

---

## Advanced AI Patterns

### Pattern 7: State Machine

**Complex behavior with multiple states**:

```
when I start as a clone
set [state v] to [idle]
set [state-timer v] to [0]

forever
  // Idle: Wait and watch
  if <(state) = [idle]> then
    change [state-timer v] by (1)
    if <(state-timer) > [60]> then  // After 2 seconds
      set [state v] to (item (pick random (1) to (3)) of [behavior-list v])
      set [state-timer v] to [0]
    end
  end

  // Chase: Follow player
  if <(state) = [chase]> then
    point towards [Player v]
    move (4) steps
    change [state-timer v] by (1)
    if <(state-timer) > [90]> then  // After 3 seconds
      set [state v] to [idle]
      set [state-timer v] to [0]
    end
  end

  // Shoot: Fire at player
  if <(state) = [shoot]> then
    point towards [Player v]
    create clone of [Bullet v]
    wait (0.5) seconds
    change [state-timer v] by (1)
    if <(state-timer) > [6]> then  // After 3 shots
      set [state v] to [idle]
      set [state-timer v] to [0]
    end
  end

  // Circle: Orbit player
  if <(state) = [circle]> then
    point towards [Player v]
    turn (90) degrees
    move (3) steps
    change [state-timer v] by (1)
    if <(state-timer) > [120]> then  // After 4 seconds
      set [state v] to [idle]
      set [state-timer v] to [0]
    end
  end
end
```

**Result**: Enemy constantly changes tactics

---

### Pattern 8: Flocking

**Group behavior** (enemies work together):

```
forever
  // Three forces combine:

  // 1. Separation - avoid crowding
  set [avoid-x v] to [0]
  set [avoid-y v] to [0]
  if <(distance to [Enemy v]) < [50]> then
    point towards [Enemy v]
    turn (180) degrees
    change [avoid-x v] by ((sin of (direction)) * (2))
    change [avoid-y v] by ((cos of (direction)) * (2))
  end

  // 2. Alignment - match nearby enemy directions
  set [align-direction v] to (direction of [Enemy v])

  // 3. Cohesion - move toward player
  point towards [Player v]
  set [cohesion-x v] to ((sin of (direction)) * (1))
  set [cohesion-y v] to ((cos of (direction)) * (1))

  // Apply all forces
  change x by ((avoid-x) + (cohesion-x))
  change y by ((avoid-y) + (cohesion-y))
  point in direction (align-direction)
end
```

**Result**: Enemies move as a coordinated group!

---

### Pattern 9: Cover Seeking

**Hide behind obstacles**:

```
forever
  // Check if exposed to player
  point towards [Player v]
  if <touching [Player v]?> then
    // Find cover!
    set [best-cover-score v] to [-999]

    // Check multiple positions
    repeat (8)
      turn (45) degrees
      move (100) steps
      if <<not <touching [Player v]?>> and <touching [Cover v]?>> then
        set [cover-score v] to (distance to [Player v])
        if <(cover-score) > (best-cover-score)> then
          set [best-cover-x v] to (x position)
          set [best-cover-y v] to (y position)
          set [best-cover-score v] to (cover-score)
        end
      end
      // Return to original position
      go to x: (my-x) y: (my-y)
    end

    // Move to best cover
    glide (1) secs to x: (best-cover-x) y: (best-cover-y)
  end
end
```

---

## Difficulty Scaling

### Make AI Harder Over Time

```
// In enemy clone:
set [ai-difficulty v] to ((wave-number) / (5))

// Adjust behavior based on difficulty
set [enemy-speed v] to (2 + (ai-difficulty))
set [reaction-time v] to (30 - (ai-difficulty * 5))

if <(ai-difficulty) > [2]> then
  // Unlock advanced moves
  set [can-predict v] to [1]
end

if <(ai-difficulty) > [4]> then
  // Maximum aggression
  set [attack-frequency v] to [0.5]
end
```

---

## Personality Through AI

### Different Enemy Types

**Aggressive (Berserker)**:
```
// Always charging, high speed, low health
forever
  point towards [Player v]
  move (5) steps
end
```

**Cautious (Sniper)**:
```
// Keep distance, accurate shots
if <(distance to [Player v]) > [150]> then
  // Aim carefully
  point towards [Player v]
  create clone of [Bullet v]
  wait (2) seconds
else
  // Too close, retreat!
  point towards [Player v]
  turn (180) degrees
  move (4) steps
end
```

**Tank (Heavy)**:
```
// Slow, tough, lots of health
set [health v] to [50]
forever
  point towards [Player v]
  move (1) step  // Slow
end
```

---

## Making AI Feel Fair

### Good AI

- **Telegraphs attacks**: Shows what it's about to do
- **Has weakness**: Player can exploit patterns
- **Proportional difficulty**: Not too hard too fast
- **Consistent**: Same situation = same behavior

### Bad AI

- **No telegraph**: Instant attacks with no warning
- **Perfect accuracy**: Never misses
- **Unfair advantages**: Can see through walls
- **Random difficulty**: Sometimes easy, sometimes impossible

---

## AI Testing Checklist

- [ ] Can player predict AI behavior?
- [ ] Does AI challenge but not frustrate?
- [ ] Are there multiple strategies to defeat it?
- [ ] Does AI have personality/variety?
- [ ] Does difficulty increase smoothly?
- [ ] Can player learn and improve?

---

## Summary

### Key Principles

1. **Simple is often best**: Complex != fun
2. **Predictability allows strategy**: Players learn patterns
3. **Variety prevents boredom**: Multiple AI types
4. **Fair challenge**: Tough but beatable

### AI Progression

1. Start: Simple following
2. Add: Random variation
3. Add: Multiple states
4. Add: Group behavior
5. Master: Adaptive difficulty

Start simple, add complexity as needed!
