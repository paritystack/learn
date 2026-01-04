# Physics in Your Platformer Explained

## Why We Need Physics

Real-world objects don't just teleport or move at constant speeds. They:
- Accelerate (speed up)
- Decelerate (slow down)
- Fall due to gravity
- Have momentum

Your platformer simulates these real physics to feel realistic and fun!

---

## Core Concept: Velocity

### What Is Velocity?

**Velocity** is how fast something moves, and in which direction.

In your game:
- `x-velocity` = horizontal speed (left/right)
- `y-velocity` = vertical speed (up/down)

### How It Works

```
change x by (x-velocity)
change y by (y-velocity)
```

Instead of moving a fixed amount (like `change x by 5`), we move by velocity variables. This lets speed change over time!

---

## Gravity: Pulling You Down

### The Code

```
change [y-velocity v] by (-1)
change y by (y-velocity)
```

### How It Works - Frame by Frame

Imagine you jump with y-velocity = 15:

**Frame 1:**
- y-velocity = 15
- Move up by 15 pixels
- Gravity reduces velocity: 15 - 1 = 14

**Frame 2:**
- y-velocity = 14
- Move up by 14 pixels
- Gravity reduces velocity: 14 - 1 = 13

**Frame 3:**
- y-velocity = 13
- Move up by 13 pixels
- Gravity reduces velocity: 13 - 1 = 12

...continuing...

**Frame 15:**
- y-velocity = 1
- Move up by 1 pixel
- Gravity reduces velocity: 1 - 1 = 0

**Frame 16:**
- y-velocity = 0
- Don't move (peak of jump!)
- Gravity reduces velocity: 0 - 1 = -1

**Frame 17:**
- y-velocity = -1
- Move DOWN by 1 pixel (negative means down!)
- Gravity reduces velocity: -1 - 1 = -2

**Frame 18:**
- y-velocity = -2
- Move down by 2 pixels (falling faster!)
- Gravity reduces velocity: -2 - 1 = -3

You're now falling, and falling faster and faster!

### Why This Feels Real

Real gravity works the same way:
- When you jump, you slow down as you go up
- You stop for a moment at the peak
- Then you fall back down, accelerating

This is why your jump has that nice arc!

### Adjusting Gravity

```
change [y-velocity v] by (-1)  ← The -1 is gravity strength
```

- Smaller number (like -0.5): Weak gravity, floaty jumps
- Larger number (like -2): Strong gravity, snappy jumps

Try different values to change how your game feels!

---

## Friction: Slowing Down

### The Code

```
set [x-velocity v] to ((x-velocity) * (0.8))
```

### How It Works

Every frame, your velocity is multiplied by 0.8 (80% of current speed):

**Example:**
- Start: x-velocity = 10
- Frame 1: 10 × 0.8 = 8
- Frame 2: 8 × 0.8 = 6.4
- Frame 3: 6.4 × 0.8 = 5.12
- Frame 4: 5.12 × 0.8 = 4.1
- Frame 5: 4.1 × 0.8 = 3.28
- Eventually approaches 0

### Why We Need It

Without friction:
```
if <key [right arrow v] pressed?> then
  change [x-velocity v] by (1)
end
change x by (x-velocity)
```

If you press right 10 times, you'd add 10 to velocity, and you'd move at speed 10 FOREVER! You couldn't stop!

With friction, you slow down automatically when not pressing keys.

### Adjusting Friction

```
set [x-velocity v] to ((x-velocity) * (0.8))
```

- 0.9 = Low friction (slippery ice)
- 0.8 = Normal (default)
- 0.7 = Medium friction
- 0.5 = High friction (stops quickly)
- 0.0 = Instant stop (no slide)

---

## Acceleration: Speeding Up

### The Code

```
if <key [right arrow v] pressed?> then
  change [x-velocity v] by (1)
end
```

### How It Works

Each frame you hold the key, velocity increases by 1:

**Holding right arrow:**
- Frame 1: velocity = 0 → change by 1 → velocity = 1
- Frame 2: velocity = 1 → change by 1 → velocity = 2
- Frame 3: velocity = 2 → change by 1 → velocity = 3
- Frame 4: velocity = 3 → change by 1 → velocity = 4

You accelerate! But friction limits your max speed:
- You add 1 per frame
- Friction multiplies by 0.8
- Eventually you reach a balance (terminal velocity)

### Finding Terminal Velocity

At max speed, acceleration = friction:
- Adding 1, losing 20% (×0.8)
- Balances around 5 units/frame

Want to go faster? Increase acceleration:
```
change [x-velocity v] by (2)  ← Now accelerate by 2
```

Or reduce friction:
```
set [x-velocity v] to ((x-velocity) * (0.9))  ← Keep 90% speed
```

---

## Jumping: Instant Upward Velocity

### The Code

```
if <<key [space v] pressed?> and <(on-ground) = [1]>> then
  set [y-velocity v] to [15]
end
```

### How It Works

When you jump:
- Instantly set y-velocity to 15
- This means next frame you move up 15 pixels
- Gravity immediately starts pulling you back down
- Creates the jump arc

### Jump Height Math

With y-velocity = 15 and gravity = -1:
- You go up for 15 frames before velocity reaches 0
- Total height = 15 + 14 + 13 + 12 + ... + 1 = 120 pixels

**Formula**: Height = (velocity²) ÷ (2 × gravity)
- (15 × 15) ÷ (2 × 1) = 225 ÷ 2 = 112.5 pixels

Want higher jumps? Increase jump velocity:
```
set [y-velocity v] to [18]  ← Higher jump
```

Want faster jumps? Increase gravity:
```
change [y-velocity v] by (-2)  ← Fall faster
```

---

## Momentum: Physics in Action

### What You've Created

Your player has realistic momentum:

**Running and stopping:**
- Press right → accelerate
- Release → friction slows you down (slide)
- Feels natural!

**Jumping:**
- Jump while running → keep horizontal momentum
- Can control movement in air
- Land with momentum intact

**Falling:**
- Fall faster the longer you're in the air
- Gravity accelerates you downward
- Terminal velocity prevents infinite speed

---

## Advanced Physics Concepts

### Variable Jump Height

Want short hop vs. long jump?

```
when green flag clicked
forever
  if <key [space v] pressed?> then
    set [y-velocity v] to [15]
  end

  // Release space early = short jump
  if <<not <key [space v] pressed?>> and <(y-velocity) > [0]>> then
    set [y-velocity v] to ((y-velocity) * (0.5))
  end
end
```

If you release space while going up, velocity cuts in half = shorter jump!

### Wall Slide

Slow down when touching walls:

```
if <touching [Wall v]?> then
  if <(y-velocity) < [-2]> then
    set [y-velocity v] to [-2]  ← Limit fall speed
  end
end
```

### Dash Ability

Instant burst of speed:

```
if <<key [shift v] pressed?> and <(dash-cooldown) = [0]>> then
  set [x-velocity v] to [20]
  set [dash-cooldown v] to [60]
end

// Countdown
if <(dash-cooldown) > [0]> then
  change [dash-cooldown v] by (-1)
end
```

---

## Physics Tweaking Guide

### How to Make Your Game Feel Different

**Floaty (like Moon gravity):**
- Gravity: -0.3
- Jump: 12
- Friction: 0.9
- Result: Slow, floaty jumps

**Snappy (like Celeste):**
- Gravity: -1.5
- Jump: 18
- Friction: 0.6
- Result: Fast, precise movement

**Slippery (like ice):**
- Gravity: -1
- Jump: 15
- Friction: 0.95
- Result: Hard to control, lots of sliding

**Heavy (like tank):**
- Gravity: -2
- Jump: 12
- Friction: 0.5
- Acceleration: 0.5
- Result: Slow to start/stop, heavy feel

---

## The Update Loop

All physics happens in the forever loop:

```
forever
  // 1. Get player input (acceleration)
  if <key pressed?> then
    change [velocity v] by [acceleration]
  end

  // 2. Apply physics forces
  change [y-velocity v] by [gravity]
  set [x-velocity v] to ((x-velocity) * (friction))

  // 3. Move the player
  change x by (x-velocity)
  change y by (y-velocity)

  // 4. Check collisions (see collision-detection.md)
end
```

This runs 30 times per second in Scratch, creating smooth motion!

---

## Real-World Applications

These physics concepts are used in:
- **All video games**: Mario, Celeste, Hollow Knight
- **Simulations**: Flight simulators, racing games
- **Animations**: Movie physics, special effects
- **Robotics**: Robot movement and balance
- **Real physics**: How objects actually move!

You're learning real physics and math by making games!

---

## Experiment Ideas

Try changing these values and see what happens:

1. Set gravity to -5 (very strong)
2. Set friction to 0.99 (almost none)
3. Set jump to 30 (super jump)
4. Make gravity 0 (no gravity!)
5. Make friction 0.5 (high friction)

Understanding how these numbers affect feel is key to good game design!

---

## Next Level: Advanced Physics

Once you master these basics, you can add:
- Acceleration limits (max speed)
- Directional friction (different on ground vs. air)
- Bounce when hitting ground hard
- Conveyor belts (force in a direction)
- Wind (constant horizontal force)
- Swimming (different gravity and friction)

The same principles apply - just more variables and forces!

---

## Challenge

Can you create these movement styles?

1. **Super Mario**: Snappy jumps, good air control
2. **Sonic**: Very fast, lots of momentum
3. **VVVVVV**: Gravity flip (reverse gravity direction)
4. **Jetpack**: Hold space to fly up against gravity

Use what you learned about velocity, gravity, and friction to recreate these!
