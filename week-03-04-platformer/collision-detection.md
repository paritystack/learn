# Collision Detection Explained

## What is Collision Detection?

Collision detection is how games know when objects touch each other. Without it:
- You'd fall through platforms
- You could walk through walls
- Coins would never be collected
- Enemies couldn't hurt you

It's one of the most important parts of game programming!

---

## Basic Collision in Scratch

### The Simple Way

```
if <touching [Platform v]?> then
  // Do something
end
```

Scratch checks if sprites overlap. Easy!

But this has problems:
- You might get stuck in platforms
- Movement can be jerky
- Direction matters (falling vs jumping)

---

## Advanced Collision: Move and Check

### The Strategy

1. **Save** your current position
2. **Move** by velocity
3. **Check** if you're touching something
4. **If yes**, fix your position
5. **If no**, keep moving

### The Code Pattern

```
// Save position
set [old-x v] to (x position)
set [old-y v] to (y position)

// Try to move
change x by (x-velocity)
change y by (y-velocity)

// Check collision
if <touching [Platform v]?> then
  // Undo the move
  set x to (old-x)
  set y to (old-y)
  // Handle collision
end
```

This prevents getting stuck inside platforms!

---

## Vertical Collision (Platforms)

### The Problem

When you land on a platform:
- You move down into it (touching)
- Need to push yourself back up
- Stop falling (y-velocity = 0)
- Set on-ground flag

### The Solution

```
// Save position
set [temp-y v] to (y position)

// Apply gravity and move
change [y-velocity v] by (-1)
change y by (y-velocity)

// Check platform collision
if <touching [Platform v]?> then
  // Are we falling (moving down)?
  if <(y-velocity) < [0]> then
    // Push up until not touching
    repeat until <not <touching [Platform v]?>>
      change y by (1)
    end
    set [y-velocity v] to [0]
    set [on-ground v] to [1]
  else
    // We're moving up (hit ceiling)
    repeat until <not <touching [Platform v]?>>
      change y by (-1)
    end
    set [y-velocity v] to [0]
  end
end
```

### Why Check Velocity Direction?

- **Velocity < 0**: Moving down (falling) → land on top
- **Velocity > 0**: Moving up (jumping) → hit from below

Same platform, different responses based on direction!

---

## Horizontal Collision (Walls)

### The Problem

Walking into walls:
- You move into the wall (touching)
- Need to push yourself back
- Stop horizontal movement

### The Solution

```
// Move horizontally
change x by (x-velocity)

// Check wall collision
if <touching [Wall v]?> then
  // Push back until not touching
  if <(x-velocity) > [0]> then
    // Moving right
    repeat until <not <touching [Wall v]?>>
      change x by (-1)
    end
  else
    // Moving left
    repeat until <not <touching [Wall v]?>>
      change x by (1)
    end
  end
  set [x-velocity v] to [0]
end
```

---

## Color-Based Collision

### The Technique

Instead of sprite names, check colors!

```
if <touching color [#00FF00]?> then
  // Touching green color
end
```

### Advantages

- Don't need separate platform sprites
- Can draw platforms directly on backdrop
- Faster for complex levels

### Setup

1. Paint your backdrop
2. Use one specific color for platforms (e.g., pure green #00FF00)
3. Check for that color

### Example

```
// Move down
change y by (y-velocity)

// Check if touching platform color
if <touching color [#00FF00]?> then
  repeat until <not <touching color [#00FF00]?>>
    change y by (1)
  end
  set [y-velocity v] to [0]
  set [on-ground v] to [1]
end
```

### Pro Tip

Use unusual colors that won't appear elsewhere:
- Platform: Bright green (#00FF00)
- Spikes: Bright red (#FF0000)
- Water: Bright blue (#0000FF)

---

## Sensor-Based Collision

### What Are Sensors?

Small, invisible points that check for collision instead of your whole sprite.

### Why Use Them?

- More precise control
- Can check different parts of your player
- Prevent getting stuck in corners

### How to Create Sensors

**Method 1: Costume Approach**
1. Edit your player costume
2. Add small colored dots at feet, head, sides
3. Check if those colors touch platforms

**Method 2: Math Approach**

```
// Check if bottom of player touches platform
set y to ((y position) - 20)  // Move to feet position
if <touching [Platform v]?> then
  set [on-ground v] to [1]
end
set y to ((y position) + 20)  // Move back
```

### Four-Point Collision

Professional technique using sensors at:
- Bottom left foot
- Bottom right foot
- Top left
- Top right

```
// Create custom block: check-ground

set [sensor-offset v] to [15]  // Half your sprite width

// Check left foot
go to x: ((x position) - (sensor-offset)) y: ((y position) - 20)
if <touching [Platform v]?> then
  set [on-ground v] to [1]
end

// Check right foot
go to x: ((x position) + (sensor-offset)) y: ((y position) - 20)
if <touching [Platform v]?> then
  set [on-ground v] to [1]
end

// Return to center
go to x: (x position) y: (y position)
```

---

## One-Way Platforms

### The Goal

Platforms you can jump through from below, but land on from above!

### The Solution

```
// Only collide when moving down AND above platform

if <<touching [Platform v]?> and <(y-velocity) < [0]>> then
  // Also check if we're above the platform
  if <(y position) > ((platform-y) + 10)> then
    repeat until <not <touching [Platform v]?>>
      change y by (1)
    end
    set [y-velocity v] to [0]
    set [on-ground v] to [1]
  end
end
```

You only collide when:
1. Falling (y-velocity < 0)
2. Above the platform (y > platform-y)

---

## Slopes and Angles

### The Challenge

Sloped platforms are much harder than flat ones!

### Simple Slope Solution

Use very small platforms arranged in a slope:

```
████
 ███
  ██
   █
```

Each small platform is flat, but together they look like a slope!

### Advanced: Pixel-Perfect Slopes

1. Draw slope on backdrop
2. Use color detection
3. When touching slope color, move up until not touching
4. Moves you along the slope surface

```
// If touching slope
if <touching color [slope-color]?> then
  repeat (5)
    change y by (1)
    if <not <touching color [slope-color]?>> then
      stop this script
    end
  end
  // If still touching after 5 pixels, must be a wall
  // Treat as wall collision
end
```

---

## Common Collision Problems

### Problem 1: Getting Stuck in Platforms

**Cause**: Your collision check doesn't push you out enough

**Solution**: Use repeat-until loop
```
repeat until <not <touching [Platform v]?>>
  change y by (1)
end
```

### Problem 2: Falling Through Fast-Moving Platforms

**Cause**: Moving too fast, you skip over the platform in one frame

**Solution**: Limit velocity or use smaller movement steps
```
if <(y-velocity) < [-15]> then
  set [y-velocity v] to [-15]  // Terminal velocity
end
```

### Problem 3: Jittery Movement on Platforms

**Cause**: Constantly setting on-ground to true and false

**Solution**: Check collision more carefully
```
// Only set on-ground if actually touching
set [on-ground v] to [0]
if <touching [Platform v]?> then
  if <(y-velocity) < [1]> then
    set [on-ground v] to [1]
  end
end
```

### Problem 4: Can't Jump From Platform Edge

**Cause**: When moving off platform, on-ground immediately becomes false

**Solution**: Add "coyote time" - grace period for jumping
```
// When leaving ground
if <(on-ground) = [1]> and <not <touching [Platform v]?>> then
  set [coyote-timer v] to [5]  // 5 frames grace period
  set [on-ground v] to [0]
end

// Decrease timer
if <(coyote-timer) > [0]> then
  change [coyote-timer v] by (-1)
end

// Can jump if on ground OR coyote timer active
if <<key [space v] pressed?> and <(coyote-timer) > [0]>> then
  set [y-velocity v] to [15]
  set [coyote-timer v] to [0]
end
```

---

## Collision Resolution Order

### The Best Order

1. **Apply forces** (gravity, input)
2. **Move horizontally**
3. **Check horizontal collisions** (walls)
4. **Fix horizontal position** if needed
5. **Move vertically**
6. **Check vertical collisions** (platforms)
7. **Fix vertical position** if needed

### Why This Order?

- Horizontal and vertical separate = less conflict
- Check immediately after moving = accurate
- Fix before next frame = no stuck sprites

### Code Structure

```
when green flag clicked
forever
  // 1. Forces
  change [y-velocity v] by [gravity]
  if <key pressed?> then
    change [x-velocity v] by [acceleration]
  end
  set [x-velocity v] to ((x-velocity) * (friction))

  // 2-4. Horizontal
  change x by (x-velocity)
  if <touching [Wall v]?> then
    // Fix x position
  end

  // 5-7. Vertical
  change y by (y-velocity)
  if <touching [Platform v]?> then
    // Fix y position
  end
end
```

---

## Performance Tips

### Use Broadcasting for Collectibles

Instead of every coin checking collision:

**Player checks once:**
```
when green flag clicked
forever
  broadcast [check collision v]
end
```

**Each coin responds:**
```
when I receive [check collision v]
if <touching [Player v]?> then
  hide
end
```

### Use Clones Wisely

Too many sprites = slow collision checking

**Good**: 20 platform sprites
**Bad**: 200 platform sprites
**Better**: Draw platforms on backdrop, use color detection

---

## Advanced Techniques

### Hitbox Reduction

Make your player's collision box smaller than the sprite:

```
// Before collision check
change size by (-20)

// Check collision
if <touching [Platform v]?> then
  // Handle
end

// After collision check
change size by (20)
```

Makes collision feel more forgiving!

### Continuous Collision Detection

For very fast movement, check multiple points along the path:

```
// Instead of one big move
change x by (x-velocity)

// Do small moves
repeat (abs of (x-velocity))
  change x by ((x-velocity) / (abs of (x-velocity)))  // Move by 1 or -1
  if <touching [Wall v]?> then
    // Collision detected!
    stop this script
  end
end
```

---

## Debugging Collision

### Visual Debugging

Show your sensors and hitboxes:

```
// Draw a line to show ground sensor
pen down
set pen color to [red]
set pen size to [2]
go to x: (x position) y: ((y position) - 20)
pen up
go to x: (x position) y: (y position)
```

### Variable Watching

Show these variables while testing:
- x-velocity, y-velocity
- on-ground
- touching [Platform v]?

Watch how they change to understand problems!

### Test Cases

Create test levels for:
- Flat platforms
- Platform edges
- Tight gaps
- Ceilings
- Corners
- Slopes

Test each scenario!

---

## Summary

### Key Principles

1. **Move, then check** - Don't check before moving
2. **Push out if stuck** - Use repeat-until loops
3. **Check direction** - Velocity tells you how to respond
4. **Separate X and Y** - Handle horizontal and vertical independently
5. **Use sensors** - More precise than full sprite collision

### Common Patterns

```
// Basic pattern
change [position v] by (velocity)
if <touching [obstacle v]?> then
  repeat until <not <touching [obstacle v]?>>
    change [position v] by [push-direction]
  end
  set [velocity v] to [0]
end
```

Master this pattern, and you can handle any collision!

---

## Practice Challenges

1. Add wall collision to your platformer
2. Create a one-way platform
3. Make a moving platform that carries the player
4. Add slopes using small platform pieces
5. Create a spike that damages the player (different from wall)

Each challenge teaches new collision techniques!
