# Scratch Tips & Tricks

## Keyboard Shortcuts

- **Duplicate code**: Drag while holding Shift
- **Delete sprite**: Right-click → Delete
- **See inside project**: Click "See inside" on others' projects
- **Full screen**: Click full screen icon above stage
- **Zoom code**: Ctrl/Cmd + scroll wheel

---

## Code Organization

### Use Custom Blocks

Instead of copying code, make custom blocks!

**Before** (repetitive):
```
move (10) steps
if on edge, bounce
next costume
wait (0.1) seconds

// Repeated in 5 places!
```

**After** (clean):
```
define animate
move (10) steps
if on edge, bounce
next costume
wait (0.1) seconds

// Use everywhere:
animate
```

**How to create**:
1. Click "My Blocks"
2. Click "Make a Block"
3. Name it
4. Drag "define [name]" into code area
5. Add code under it

---

### Broadcast for Communication

Instead of checking variables, use broadcasts:

**Messy**:
```
// In 10 different sprites checking:
forever
  if <(enemy-died) = [1]> then
    // Do something
  end
end
```

**Clean**:
```
// In enemy:
broadcast [enemy died v]

// In any sprite:
when I receive [enemy died v]
// Do something
```

---

## Performance Optimization

### Tip 1: Limit Forever Loops

**Slow**:
```
forever
  // Complex code runs 30x per second
end
```

**Fast**:
```
forever
  // Complex code
  wait (0.1) seconds  // Runs 10x per second
end
```

### Tip 2: Delete Clones

**Memory leak**:
```
when I start as a clone
forever
  move (5) steps
end
// Never deletes!
```

**Proper**:
```
when I start as a clone
forever
  move (5) steps
  if <touching [edge v]?> then
    delete this clone
  end
end
```

### Tip 3: Use Turbo Mode

For complex projects:
1. Hold Shift
2. Click green flag
3. See "Turbo Mode" appear

Runs faster! (But can cause issues with timing)

---

## Visual Effects

### Screen Shake

```
define screen shake
repeat (5)
  change x by (pick random (-5) to (5))
  change y by (pick random (-5) to (5))
  wait (0.05) seconds
end
set x to [original-x]
set y to [original-y]
```

### Smooth Movement

**Jerky**:
```
set x to (target-x)
```

**Smooth**:
```
change x by (((target-x) - (x position)) * (0.2))
```

The 0.2 controls smoothness (0.1 = very smooth, 0.5 = quick)

### Color Cycling

```
forever
  change [color v] effect by (1)
end
```

### Ghost Trail

```
when green flag clicked
pen down
set pen size to [5]
set pen color to (color)

forever
  go to [Player v]
end
```

---

## Advanced Techniques

### State Machines

Manage complex behavior:

```
when green flag clicked
set [state v] to [idle]

forever
  if <(state) = [idle]> then
    // Idle behavior
    if <key [space v] pressed?> then
      set [state v] to [jumping]
    end
  end

  if <(state) = [jumping]> then
    // Jump behavior
    if <(y position) < [-130]> then
      set [state v] to [idle]
    end
  end

  if <(state) = [attacking]> then
    // Attack behavior
  end
end
```

### Timer Tricks

```
// Reset timer
set [start-time v] to (timer)

// Check elapsed time
if <((timer) - (start-time)) > [10]> then
  // 10 seconds passed!
end

// Cooldown timer
if <(cooldown) > [0]> then
  change [cooldown v] by (-1)
else
  // Can perform action
  set [cooldown v] to [30]  // 30 frames
end
```

### Math Utilities

**Distance between points**:
```
set [dx v] to ((x1) - (x2))
set [dy v] to ((y1) - (y2))
set [distance v] to ([sqrt v] of (((dx) * (dx)) + ((dy) * (dy))))
```

**Angle to point**:
```
point towards x: (target-x) y: (target-y)
set [angle v] to (direction)
```

**Clamp value** (keep between min/max):
```
if <(value) < (min)> then set [value v] to (min) end
if <(value) > (max)> then set [value v] to (max) end
```

---

## Sound Tips

### Sound Effects

- **Collect**: Use high-pitch pluck sounds
- **Jump**: Rising pitch
- **Hit**: Low drum or bass
- **Win**: Ascending notes
- **Lose**: Descending notes

### Music Loops

```
when green flag clicked
forever
  play sound [music v] until done
end
```

### Adaptive Music

```
// Change pitch based on game speed
set pitch effect to ((game-speed) * (10))
play sound [music v]
```

---

## Sprite Tips

### Efficient Collision

Use smaller collision boxes:

```
// Before checking collision:
set size to [80]  // Smaller hitbox

if <touching [Platform v]?> then
  // Collision!
end

// After checking:
set size to [100]  // Normal size
```

### Layering

Control what appears in front:

```
go to [front v] layer
go to [back v] layer
go [forward v] (1) layers
go [backward v] (1) layers
```

### Smooth Rotation

```
// Instead of instant direction change:
turn (((target-direction) - (direction)) * (0.1)) degrees
```

---

## Debugging Tricks

### Show Variables

- Check variable boxes to display on screen
- Monitor values while game runs
- Use large monitors for important variables

### Say for Debugging

```
say (join [X: ] (join (x position) (join [ Y: ] (y position))))
```

Shows values on sprite temporarily!

### Change Color When Debugging

```
if <(debug-mode) = [1]> then
  set [brightness v] effect to [50]
end
```

Makes debug sprites obvious!

---

## Storage Tricks

### Save System (Without Cloud)

Give players a "save code":

```
// Generate code
set [save-code v] to (join (level) (join (score) (items-collected)))

// Display to player
ask [Your save code is: (save-code). Write it down!] and wait

// Load code
ask [Enter your save code:] and wait
set [save-code v] to (answer)
set [level v] to (letters 1 to 2 of (save-code))
set [score v] to (letters 3 to 7 of (save-code))
```

### LocalStorage Alternative

Use list variables (they persist between sessions!):

```
// Save
delete all of [save-data v]
add (level) to [save-data v]
add (score) to [save-data v]

// Load
set [level v] to (item 1 of [save-data v])
set [score v] to (item 2 of [save-data v])
```

---

## Community Features

### Remix Etiquette

When remixing others' projects:
- Give credit in project description
- Explain what you changed
- Don't just change colors and claim it's yours

### Getting Featured

To get your project on the front page:
- Complete project (no "WIP" or "Coming Soon")
- Good thumbnail
- Clear instructions
- Original and creative
- No bugs

### Comments & Feedback

When asking for feedback:
- "What should I add next?"
- "How's the difficulty?"
- "Any bugs you found?"

Be specific!

---

## Easter Eggs & Fun

### Secret Codes

```
when [konami code entered v]
set [lives v] to [99]
```

### Hidden Features

```
when this sprite clicked (10) times
switch costume to [secret costume v]
say [You found the secret!]
```

---

## Quick Reference Card

**Variables**: Store numbers or text
**Lists**: Store multiple values
**Broadcasts**: Send messages between sprites
**Clones**: Create copies of sprites
**Custom blocks**: Reusable code
**Pen**: Draw on stage
**Sensing**: Detect input, collisions, etc.

---

## Pro Tips

1. **Start simple**: Get basic version working first
2. **Save often**: File → Save now
3. **Test frequently**: Run game after every feature
4. **Study others**: Remix and learn from pros
5. **Join studios**: Share and get feedback
6. **Learn from errors**: Bugs teach you!
7. **Have fun**: If you're not enjoying it, try something new!

---

## Common Mistakes to Avoid

❌ Too many sprites (causes lag)
❌ Forever loops with no wait (freezes)
❌ Not deleting clones (memory leak)
❌ Complex code without comments
❌ No testing until the end
❌ Copying code without understanding

✅ Keep it simple and clean
✅ Test as you build
✅ Understand every block you use
✅ Ask for help when stuck

---

## Resources

- **Scratch Wiki**: https://en.scratch-wiki.info
- **Forums**: Ask questions, get help
- **Studios**: Join game dev studios
- **griffpatch**: YouTube tutorials
- **Explore page**: See what's possible!

Happy Scratching!
