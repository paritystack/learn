# Debugging Guide

## What is Debugging?

Debugging is finding and fixing problems (bugs) in your code. Every programmer debugs - it's a normal part of coding!

---

## The Debugging Mindset

### Don't Panic!

Bugs are learning opportunities:
- ❌ "My code is broken and I'm terrible"
- ✅ "There's a bug I can find and fix"

### Be a Detective

Ask questions:
- What should happen?
- What actually happens?
- When does it happen?
- What's different between working and broken?

---

## Common Bugs & Solutions

### Bug 1: Code Doesn't Run

**Symptom**: Click green flag, nothing happens

**Causes & Fixes**:

1. **No "when green flag clicked" block**
```
Fix: Add the event block at the top
```

2. **Code on wrong sprite**
```
Fix: Check which sprite is selected
```

3. **Variable not created**
```
Fix: Make sure all variables exist
```

4. **Script turned off**
```
Fix: Right-click script → Make sure not grayed out
```

---

### Bug 2: Sprite Disappears

**Symptom**: Sprite vanishes, can't see it

**Causes & Fixes**:

1. **Hidden**
```
Fix: Add "show" block at start
```

2. **Off stage**
```
Fix: Add "go to x: (0) y: (0)" at start
```

3. **Wrong layer**
```
Fix: Add "go to front layer"
```

4. **Size is 0**
```
Fix: Add "set size to (100)%"
```

5. **Ghost effect at 100**
```
Fix: Add "set ghost effect to (0)"
```

---

### Bug 3: Movement Doesn't Work

**Symptom**: Arrow keys don't move sprite

**Causes & Fixes**:

1. **No forever loop**
```
BAD:
when green flag clicked
if <key [right arrow v] pressed?> then
  change x by (5)
end
// Only checks once!

GOOD:
when green flag clicked
forever
  if <key [right arrow v] pressed?> then
    change x by (5)
  end
end
```

2. **Variable not updating position**
```
// If using velocity variables:
set [x-velocity v] to [5]
// But forgetting to move:
change x by (x-velocity)  // ADD THIS!
```

3. **Sprite direction locked**
```
Fix: Check rotation style (left-right, don't rotate, all around)
```

---

### Bug 4: Collision Doesn't Work

**Symptom**: Sprite passes through walls/platforms

**Causes & Fixes**:

1. **Checking wrong sprite name**
```
if <touching [Wall v]?> then
// Make sure "Wall" matches exact sprite name!
```

2. **Checking before moving**
```
BAD:
if <touching [Wall v]?> then
  // Check here
end
change x by (5)  // But move after!

GOOD:
change x by (5)
if <touching [Wall v]?> then
  change x by (-5)  // Undo move
end
```

3. **Hitbox size**
```
// Sprite too small/large for accurate collision
Fix: Adjust costume size or use color detection
```

---

### Bug 5: Clones Not Working

**Symptom**: Clones don't appear or don't delete

**Causes & Fixes**:

1. **Original sprite not hidden**
```
when green flag clicked
hide  // ADD THIS!

when I start as a clone
show
```

2. **Clones never delete**
```
when I start as a clone
forever
  move (5) steps
  // ADD DELETION CONDITION:
  if <touching [edge v]?> then
    delete this clone
  end
end
```

3. **Too many clones**
```
// Creating 300+ clones crashes Scratch
Fix: Always delete old clones
```

---

### Bug 6: Variables Wrong Value

**Symptom**: Score, health, etc. has wrong number

**Causes & Fixes**:

1. **Not resetting at start**
```
when green flag clicked
set [score v] to [0]  // Always reset!
```

2. **Wrong math operator**
```
change [score v] by (10)    // Adds 10 ✓
change [score v] to (10)    // Sets to 10 (loses old score!)
```

3. **Variable for wrong sprite**
```
// "For this sprite only" vs "For all sprites"
Fix: Check variable scope
```

---

### Bug 7: Game Lag/Slow

**Symptom**: Game runs slow, choppy

**Causes & Fixes**:

1. **Too many forever loops without wait**
```
BAD:
forever
  // Complex code
end

GOOD:
forever
  // Complex code
  wait (0.03) seconds  // Small wait
end
```

2. **Too many clones**
```
Fix: Delete offscreen clones
if <(distance to [Player v]) > [300]> then
  delete this clone
end
```

3. **Complex collision detection every frame**
```
Fix: Only check when needed
if <(moving) = [1]> then
  if <touching [Wall v]?> then
    // Handle collision
  end
end
```

---

## Debugging Techniques

### Technique 1: Say for Debugging

Show values to see what's happening:

```
forever
  say (join [X: ] (join (x position) (join [ Speed: ] (x-velocity))))
end
```

See variables update in real-time!

### Technique 2: Sound Alerts

Add sounds when things happen:

```
if <touching [Wall v]?> then
  play sound [pop v]  // You'll hear if this triggers
  // Rest of code
end
```

### Technique 3: Color Debugging

Change sprite color when debugging:

```
if <(on-ground) = [1]> then
  set [color v] effect to [0]  // Blue when on ground
else
  set [color v] effect to [50]  // Green when in air
end
```

Visual feedback!

### Technique 4: Step Through Code

Add waits to slow down:

```
when green flag clicked
set [score v] to [0]
wait (1) second  // Pause to see each step
change [score v] by (10)
wait (1) second
say (score)
```

### Technique 5: Simplify and Test

Remove code until it works:

1. Remove half the code
2. Test - does it work?
3. If yes, bug is in removed half
4. If no, bug is in remaining half
5. Repeat until you find the bug!

### Technique 6: Variable Watchers

Check variable boxes to display on stage:
- See values change in real-time
- Spot when values are wrong
- Understand when code runs

---

## Common Error Messages

### "Sprite not found"
**Cause**: Referencing sprite that doesn't exist
**Fix**: Check sprite name spelling

### "Variable undefined"
**Cause**: Using variable before creating it
**Fix**: Make variable first

### "List empty"
**Cause**: Trying to access item from empty list
**Fix**: Check list length first
```
if <(length of [list v]) > [0]> then
  set [item v] to (item 1 of [list v])
end
```

---

## Debugging Workflow

### Step 1: Reproduce the Bug

Make it happen consistently:
- What exact steps cause it?
- Does it happen every time?
- Does it happen on specific levels?

### Step 2: Isolate the Problem

Narrow it down:
- When does it work?
- When does it break?
- What's different?

### Step 3: Form a Hypothesis

Guess what's wrong:
- "I think the collision check isn't running"
- "Maybe the variable isn't resetting"
- "Possibly the clone isn't deleting"

### Step 4: Test Your Hypothesis

Add debugging code:
```
say [Checking collision...]
if <touching [Wall v]?> then
  say [Collision detected!]
end
```

### Step 5: Fix and Verify

- Make the fix
- Test extensively
- Make sure it didn't break something else!

---

## Specific Bug Scenarios

### Scenario 1: "Player Falls Through Platform"

**Debug process**:

1. **Check collision timing**
```
// Add this to see when collision checked:
if <touching [Platform v]?> then
  play sound [pop v]
  say [Touching!]
end
```

2. **Verify collision happens**
- If sound plays → collision detected
- If no sound → check sprite names, positioning

3. **Check response**
```
if <touching [Platform v]?> then
  say [Detected!]
  change y by (5)  // Is this running?
  say [Moved up!]
end
```

4. **Likely causes**:
- Moving before collision check
- Velocity too high (skips over platform)
- Platform named wrong

---

### Scenario 2: "Score Doesn't Increase"

**Debug process**:

1. **Verify collection detection**
```
when this sprite clicked  // Coin
say [Clicked!]  // Does this show?
```

2. **Check score change**
```
when this sprite clicked
say [Before change]
change [score v] by (10)
say [After change]
say (score)  // Does this show 10?
```

3. **Check variable scope**
- Is it "For all sprites"?
- Is it the right variable?

4. **Likely causes**:
- Wrong variable name
- Setting instead of changing
- Collision not detected

---

### Scenario 3: "Enemy Spawns Too Fast"

**Debug process**:

1. **Show spawn events**
```
when I start as a clone
say [Enemy spawned!]  // Count how many appear
```

2. **Check delay**
```
when I receive [spawn enemy v]
say [Spawning...]
wait (2) seconds
say [Creating clone]
create clone of [Enemy v]
```

3. **Find multiple spawn triggers**
- Are there multiple scripts spawning?
- Is spawn script running multiple times?

4. **Likely causes**:
- Multiple broadcast triggers
- No wait in spawn loop
- Multiple sprites spawning

---

## Prevention Tips

### Write Clean Code

```
// BAD - messy, hard to debug
when green flag clicked
set [x v] to [0] set [y v] to [1] set [z v] to [5]
if <<(x) > [5]> and <(y) = [1]>> then change [score v] by (10) end

// GOOD - organized, easy to debug
when green flag clicked
set [x v] to [0]
set [y v] to [1]
set [z v] to [5]

if <<(x) > [5]> and <(y) = [1]>> then
  change [score v] by (10)
end
```

### Use Comments

```
// Reset player position
go to x: (0) y: (0)

// Apply gravity
change [y-velocity v] by (-1)

// Check platform collision
if <touching [Platform v]?> then
  // Land on platform
  set [y-velocity v] to [0]
  set [on-ground v] to [1]
end
```

### Test Frequently

Don't write 100 lines then test!
- Write 10 lines → test
- Add feature → test
- Change something → test

Find bugs early!

### Save Versions

Before major changes:
- File → Save as a copy
- Name it "Game v1", "Game v2"
- If new version breaks, go back!

---

## When You're Really Stuck

### Take a Break

Sometimes you need to:
- Walk away for 10 minutes
- Come back with fresh eyes
- See obvious solution immediately!

### Ask for Help

Good questions:
- "My player falls through platforms. I checked collision detection and it runs, but the player doesn't stop. Here's my code..."

Bad questions:
- "My game doesn't work, help!"

### Search Scratch Forums

Someone probably had same bug:
- Search error message
- Search "Scratch [your problem]"
- Check Scratch Wiki

### Start Over (Last Resort)

If code is too tangled:
- Remake the feature from scratch
- Often faster than debugging mess
- You'll write better code second time!

---

## Debugging Checklist

When stuck, check:
- [ ] Green flag block exists
- [ ] Code on correct sprite
- [ ] All variables created
- [ ] Sprite is visible (not hidden, not off stage)
- [ ] Forever loops have wait blocks
- [ ] Clones are deleted when done
- [ ] Variable names spelled correctly
- [ ] Math operators correct (change vs set)
- [ ] Collision checks after movement
- [ ] Scripts not accidentally disabled

---

## Remember

**Every programmer debugs**:
- Professionals spend 50% of time debugging
- It's normal!
- You're not bad at coding

**Bugs make you better**:
- You learn from every bug
- Understanding why it broke teaches you
- Next project will have fewer bugs

**Stay curious**:
- Why did that happen?
- What can I learn?
- How can I prevent this next time?

Happy debugging!
