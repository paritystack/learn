# Understanding Clones in Scratch

## What Are Clones?

Clones are copies of sprites that you create while your program runs. They're perfect for:
- Bullets (create many from one sprite)
- Enemies (spawn multiple enemies)
- Particles (create explosion effects)
- Collectibles (coins, power-ups)

## Why Use Clones?

**Without clones**, you'd need:
- 100 bullet sprites for 100 bullets
- Manual management of each one
- Slow, complicated code

**With clones**:
- 1 bullet sprite can create unlimited bullets
- Automatic creation and deletion
- Clean, efficient code

---

## The Clone Pattern

### Basic Structure

```
when green flag clicked
hide  // Original sprite stays hidden

when [triggering event]
create clone of [myself v]

when I start as a clone
show
// Do clone behavior
delete this clone  // Clean up when done
```

### The Three Scripts

1. **Setup Script**: Hides original, sets defaults
2. **Creation Script**: Creates clone when needed
3. **Clone Script**: What the clone does

---

## Pattern 1: Bullets

### The Pattern

```
// Setup
when green flag clicked
hide
set size to [30]

// Create
when [space v] key pressed
create clone of [myself v]

// Behavior
when I start as a clone
go to [Player v]
point in direction ((direction of [Player v]))
show
repeat until <touching [edge v]?>
  move (15) steps
  if <touching [Enemy v]?> then
    broadcast [hit v]
    delete this clone
  end
end
delete this clone
```

### Why It Works

- Original sprite hidden, so you don't see it
- Each space press creates ONE clone
- Clone moves independently
- Deletes itself when done (no memory leak!)

---

## Pattern 2: Continuous Spawning

### The Pattern

```
// Setup
when green flag clicked
hide

// Continuous creation
when I receive [start game v]
forever
  wait (2) seconds
  create clone of [myself v]
end

// Clone behavior
when I start as a clone
set x to (pick random (-200) to (200))
set y to (180)
show
forever
  move (3) steps
  if <(y position) < [-180]> then
    delete this clone
  end
end
```

### Usage

Perfect for:
- Enemy waves
- Falling objects
- Spawning items

---

## Pattern 3: Limited Lifetime

### The Pattern

```
when I start as a clone
show
wait (5) seconds  // Live for 5 seconds
delete this clone
```

### Better Version with Timer

```
when I start as a clone
set [lifetime v] to [150]  // 5 seconds at 30 fps
show
repeat until <(lifetime) < [1]>
  change [lifetime v] by (-1)
  // Do behavior
end
delete this clone
```

---

## Pattern 4: Particle Effects

### Explosion Effect

```
when I receive [explosion v]
repeat (20)  // Create 20 particles
  create clone of [myself v]
  wait (0.02) seconds  // Slight delay
end

when I start as a clone
go to [explosion point v]
point in direction (pick random (0) to (360))
set [speed v] to (pick random (5) to (15))
show

repeat (20)
  move (speed) steps
  change [ghost v] effect by (5)
  change [speed v] by (-0.5)  // Slow down
end

delete this clone
```

### Result

Beautiful explosion with particles flying outward!

---

## Clone Management

### Problem: Too Many Clones

**Symptom**: Game slows down, becomes laggy

**Causes**:
- Clones not deleting
- Creating too many too fast
- Infinite loops in clones

### Solution 1: Always Delete

```
when I start as a clone
forever
  // Behavior

  // Safety deletions
  if <touching [edge v]?> then delete this clone end
  if <(health) < [1]> then delete this clone end
  if <(distance to [Player v]) > [300]> then delete this clone end
end
```

### Solution 2: Limit Creation

```
when green flag clicked
set [max-bullets v] to [20]
set [bullet-count v] to [0]

when [space v] key pressed
if <(bullet-count) < (max-bullets)> then
  create clone of [Bullet v]
  change [bullet-count v] by (1)
end

// In bullet clone:
when I start as a clone
// ... behavior ...
change [bullet-count v] by (-1)
delete this clone
```

### Solution 3: Pooling (Advanced)

Instead of creating/deleting, reuse clones:

```
when I start as a clone
forever
  // Wait until needed
  wait until <(active) = [1]>

  // Do behavior
  // ...

  // Return to pool
  set [active v] to [0]
  hide
end
```

---

## Advanced Clone Patterns

### Pattern 5: Clone Communication

**Problem**: How do clones know about each other?

**Solution**: Use broadcasts and variables

```
// Enemy clone damaged
when I receive [damage-all-enemies v]
change [clone-health v] by (-10)
if <(clone-health) < [1]> then
  delete this clone
end
```

### Pattern 6: Clone Data Storage

Each clone can have its own variables:

```
when I start as a clone
// Set unique properties
set [my-health v] to (pick random (50) to (100))
set [my-speed v] to (pick random (1) to (3))
set [my-type v] to (pick random (1) to (3))

forever
  if <(my-type) = [1]> then
    // Behavior for type 1
  end
  if <(my-type) = [2]> then
    // Behavior for type 2
  end
end
```

### Pattern 7: Sequential IDs

Track individual clones:

```
when green flag clicked
set [next-clone-id v] to [1]

when [space v] key pressed
create clone of [myself v]
change [next-clone-id v] by (1)

when I start as a clone
set [my-id v] to (next-clone-id)
// Now each clone has unique ID!
```

---

## Common Clone Mistakes

### Mistake 1: Not Hiding Original

```
// WRONG
when green flag clicked
// Original is visible!

when I start as a clone
show
```

**Fix**: Hide the original

```
when green flag clicked
hide

when I start as a clone
show
```

### Mistake 2: Forgetting to Delete

```
// WRONG - Memory leak!
when I start as a clone
forever
  move (5) steps
end
// Never deletes!
```

**Fix**: Always have deletion condition

```
when I start as a clone
forever
  move (5) steps
  if <touching [edge v]?> then
    delete this clone
  end
end
```

### Mistake 3: Creating in Forever Loop

```
// WRONG - Creates thousands per second!
forever
  create clone of [myself v]
end
```

**Fix**: Add wait or condition

```
forever
  wait (1) second
  create clone of [myself v]
end
```

---

## Clone Limits

Scratch has limits:
- **Maximum 300 clones** per project
- Creating more stops creating (no error)

### How to Stay Under Limit

1. Delete clones promptly
2. Use sprite pooling for reuse
3. Limit spawn rates
4. Delete off-screen clones

---

## Performance Tips

### Tip 1: Simplify Clone Scripts

Simpler scripts = faster clones

```
// Slow (complex conditions every frame)
if <<<(x) > (100)> and <(y) < (50)>> or <(type) = [3]>> then
  // complex math
end

// Fast (simple movement)
move (speed) steps
```

### Tip 2: Use Broadcasts Sparingly

```
// Slow (every clone broadcasts every frame)
forever
  broadcast [update v]
end

// Fast (only broadcast when needed)
if <touching [Player v]?> then
  broadcast [player-hit v]
end
```

### Tip 3: Delete Far Clones

```
// Delete clones player can't see
if <(distance to [Player v]) > [300]> then
  delete this clone
end
```

---

## Real Examples

### Bullet Hell Pattern

Create beautiful bullet patterns:

```
when I receive [shoot-circle v]
repeat (36)  // 360/36 = 10 degree spacing
  create clone of [Bullet v]
  wait (0.01) seconds
end

when I start as a clone
go to [Boss v]
point in direction ((clone-number) * (10))
show
forever
  move (5) steps
  if <touching [edge v]?> then delete this clone end
end
```

Result: Perfect circle of bullets!

### Enemy Wave

```
when I receive [spawn-wave v]
repeat (10)
  set x to ((-220) + ((clone-number) * (44)))
  set y to (180)
  create clone of [myself v]
  wait (0.2) seconds
end

when I start as a clone
show
forever
  change y by (-2)
  // Wave motion
  change x by ((sin of ((timer) * (100))) * (2))
end
```

Result: Enemies in formation with wave motion!

---

## Summary

### Clone Workflow

1. Hide original sprite
2. Create clone when needed
3. Clone does its job
4. Clone deletes itself
5. Repeat!

### Key Rules

- Always hide original
- Always delete clones
- Limit spawn rate
- Simple clone scripts
- Test performance

### When to Use Clones

**Good**:
- Bullets, projectiles
- Enemies in waves
- Particles, effects
- Collectibles

**Bad**:
- Platforms (use backdrops)
- UI elements (use sprites)
- Single objects (just use sprite)

Master clones, and you can create amazing dynamic games!
