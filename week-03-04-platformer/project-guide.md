# Week 3-4: Platform Adventure Game

## What You're Building

A jumping platformer game like Mario or Geometry Dash! Your character can run, jump, collect coins, and avoid enemies.

## Game Features

- Smooth player movement (left/right)
- Realistic jumping with gravity
- Platform collision detection
- Collectible coins
- Enemies that move
- Multiple levels
- Score system
- Win/lose conditions

## Step-by-Step Build Guide

### Part 1: Player Movement (45 minutes)

#### Step 1: Set Up Your Project

1. Create a new Scratch project
2. Name it "Platform Adventure"
3. Keep or draw a simple player character sprite
4. Name it "Player"
5. Create a simple platform backdrop (different colored ground and sky)

#### Step 2: Create Physics Variables

Create these variables (For this sprite only):
- `x-velocity` (horizontal speed)
- `y-velocity` (vertical speed)
- `on-ground` (are we touching a platform?)

Create these variables (For all sprites):
- `score`
- `level`

#### Step 3: Basic Left/Right Movement

Add this code to Player:

```
when green flag clicked
set [x-velocity v] to [0]
set [y-velocity v] to [0]
forever
  // Horizontal movement
  if <key [right arrow v] pressed?> then
    change [x-velocity v] by (1)
  end
  if <key [left arrow v] pressed?> then
    change [x-velocity v] by (-1)
  end

  // Apply friction
  set [x-velocity v] to ((x-velocity) * (0.8))

  // Move the player
  change x by (x-velocity)
end
```

**Test it!** Press arrow keys. Your character should move left and right, then slow down when you let go!

---

### Part 2: Jumping & Gravity (60 minutes)

#### Step 4: Add Gravity

Add this to your forever loop (before changing x):

```
// Apply gravity
change [y-velocity v] by (-1)

// Move vertically
change y by (y-velocity)

// Check if on ground
if <(y position) < [-130]> then
  set y to [-130]
  set [y-velocity v] to [0]
  set [on-ground v] to [1]
else
  set [on-ground v] to [0]
end
```

**What's happening?**
- Gravity pulls you down (y-velocity decreases)
- You fall until you hit y = -130 (the ground)
- When on ground, velocity stops

**Test it!** Your player should fall and land on the ground!

#### Step 5: Add Jumping

Add this BEFORE the gravity code:

```
// Jumping
if <<key [space v] pressed?> and <(on-ground) = [1]>> then
  set [y-velocity v] to [15]
end
```

**Test it!** Press space to jump. You can only jump when on the ground!

---

### Part 3: Platforms (60 minutes)

#### Step 6: Create a Platform Sprite

1. Create a new sprite called "Platform"
2. Paint it as a rectangle (maybe brick or grass texture)
3. Make it about 150 pixels wide, 20 pixels tall

#### Step 7: Platform Collision Detection

Update your Player code to detect platforms:

Replace the ground detection code with:

```
// Save position
set [temp-y v] to (y position)

// Move
change y by (y-velocity)

// Check collision with platforms
if <touching [Platform v]?> then
  // Moving down (falling)
  if <(y-velocity) < [0]> then
    repeat until <not <touching [Platform v]?>>
      change y by (1)
    end
    set [y-velocity v] to [0]
    set [on-ground v] to [1]
  else
    // Moving up (hitting head)
    repeat until <not <touching [Platform v]?>>
      change y by (-1)
    end
    set [y-velocity v] to [0]
  end
else
  set [on-ground v] to [0]
end
```

**What's happening?**
- Check if touching platform after moving
- If falling and hit platform → stop falling, set on ground
- If jumping and hit platform above → stop jumping

**Test it!** Create some platforms at different heights and jump on them!

#### Step 8: Duplicate Platforms

Right-click your Platform sprite → Duplicate
Position them to create a level! Make platforms:
- At different heights
- Different distances apart
- Creating a path to climb

---

### Part 4: Collectibles (45 minutes)

#### Step 9: Create Coins

1. Create a new sprite called "Coin"
2. Paint it as a gold circle or use the Scratch coin sprite
3. Add this code:

```
when green flag clicked
show
forever
  if <touching [Player v]?> then
    change [score v] by (1)
    play sound [coin v]
    hide
  end
end
```

#### Step 10: Duplicate Coins

Create 10-15 coins placed around your platforms!

**Test it!** Collect all the coins. Score should increase!

---

### Part 5: Enemies (45 minutes)

#### Step 11: Create an Enemy

1. Create a new sprite called "Enemy"
2. Draw it (maybe a spike ball or monster)
3. Add simple movement:

```
when green flag clicked
set [enemy-direction v] to [1]
forever
  change x by ((enemy-direction) * (2))

  // Bounce at edges or platforms
  if <<touching [edge v]?> or <touching [Platform v]?>> then
    set [enemy-direction v] to ((enemy-direction) * (-1))
  end
end
```

#### Step 12: Enemy Collision with Player

Add to your Player sprite:

```
when green flag clicked
forever
  if <touching [Enemy v]?> then
    say [Game Over!] for (2) seconds
    stop [all v]
  end
end
```

**Test it!** Touch an enemy. Game should end!

---

### Part 6: Polish & Multiple Levels (45 minutes)

#### Step 13: Add a Win Condition

Add to Player:

```
when green flag clicked
forever
  if <(x position) > [230]> then
    say [You Won!] for (2) seconds
    change [level v] by (1)
    broadcast [next level v]
  end
end
```

#### Step 14: Level Reset

Create a new backdrop for Level 2

Add to Player:

```
when I receive [next level v]
set x to [-200]
set y to [-130]
switch backdrop to [Level 2 v]
```

For coins:

```
when I receive [next level v]
show
```

#### Step 15: Smooth Animation

Make your player face the direction they're moving:

```
when green flag clicked
forever
  if <(x-velocity) > [0]> then
    point in direction (90)
  end
  if <(x-velocity) < [0]> then
    point in direction (-90)
  end
end
```

---

### Part 7: Advanced Features (Optional)

#### Step 16: Double Jump

Modify your jump code:

```
// Create variable: jumps-left (set to 2 when on ground)

if <<key [space v] pressed?> and <(jumps-left) > [0]>> then
  set [y-velocity v] to [15]
  change [jumps-left v] by (-1)
end

// When on ground:
if <(on-ground) = [1]> then
  set [jumps-left v] to [2]
end
```

#### Step 17: Moving Platforms

Create a "MovingPlatform" sprite:

```
when green flag clicked
forever
  change x by (2)
  if <<x position> > [200]> or <(x position) < [-200]>> then
    set [direction v] to ((direction) * (-1))
  end
end
```

---

## Testing Checklist

- [ ] Player moves left and right smoothly
- [ ] Player jumps when space is pressed
- [ ] Can't jump while in the air (unless double jump)
- [ ] Gravity pulls player down
- [ ] Player lands on platforms correctly
- [ ] Can't jump through platforms from below
- [ ] Coins can be collected
- [ ] Score increases when collecting coins
- [ ] Touching enemy ends the game
- [ ] Reaching the end wins the level
- [ ] Multiple levels work

## Common Problems & Solutions

**Problem**: Player falls through platforms
- **Solution**: Make sure your collision detection runs AFTER moving, and you're checking `touching [Platform v]?`

**Problem**: Player sticks to platforms
- **Solution**: Check that you're only stopping when `y-velocity < 0` (falling down)

**Problem**: Jump feels floaty or too strong
- **Solution**: Adjust the jump velocity (15 is good, try 12-18)

**Problem**: Movement feels slippery
- **Solution**: Increase friction by changing 0.8 to 0.7 or 0.6

**Problem**: Player moves through walls
- **Solution**: Add horizontal collision detection (see `collision-detection.md`)

## Your Level Design Tips

Good platformer levels:
- Start easy, get harder
- Teach mechanics through gameplay
- Use coins to guide the player
- Create interesting jump combinations
- Test every jump yourself!

## You Did It!

You've created a full platformer with physics! Check `physics-explained.md` to understand how it works, and `collision-detection.md` for advanced techniques.

## Next Steps

1. Save your project
2. Design 3-5 unique levels
3. Add your own creative elements
4. Share with friends and family!
