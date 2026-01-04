# Parallax Scrolling Deep Dive

## What is Parallax?

Parallax is an optical effect where objects at different distances appear to move at different speeds. Your eyes use this to judge depth in real life!

---

## Real-World Example

Imagine looking out a car window:
- **Distant mountains**: Barely seem to move
- **Nearby trees**: Whiz by quickly
- **Road markers**: Blur past very fast

This is parallax! Games use it to create the illusion of 3D depth on a 2D screen.

---

## How It Works in Games

### Layer System

Create multiple background layers at different "depths":

**Layer 1 (Farthest)**: Sky/mountains
- Speed: 20% of game speed
- Gives sense of distant horizon

**Layer 2 (Far)**: Clouds/distant trees
- Speed: 40% of game speed
- Middle distance

**Layer 3 (Mid)**: Buildings/large trees
- Speed: 60% of game speed
- Closer environment

**Layer 4 (Near)**: Bushes/fence posts
- Speed: 80% of game speed
- Very close to player

**Layer 5 (Game)**: Player and obstacles
- Speed: 100% of game speed
- Where gameplay happens

---

## Implementation in Scratch

### Basic Pattern

```
when green flag clicked
set [layer-depth v] to [0.3]  // 30% speed for far layer

forever
  change x by ((game-speed) * ((layer-depth) * (-1)))

  // Loop when off screen
  if <(x position) < [-240]> then
    change x by (480)
  end
end
```

### Multiple Layers Example

```
// Sky Layer (sprite 1)
when green flag clicked
forever
  change x by ((game-speed) * (-0.2))
  if <(x position) < [-240]> then change x by (480) end
end

// Mountain Layer (sprite 2)
when green flag clicked
forever
  change x by ((game-speed) * (-0.4))
  if <(x position) < [-240]> then change x by (480) end
end

// Tree Layer (sprite 3)
when green flag clicked
forever
  change x by ((game-speed) * (-0.7))
  if <(x position) < [-240]> then change x by (480) end
end

// Ground Layer (sprite 4)
when green flag clicked
forever
  change x by ((game-speed) * (-1.0))
  if <(x position) < [-240]> then change x by (480) end
end
```

---

## Advanced Techniques

### Seamless Looping

**Problem**: Gap appears when sprite loops

**Solution**: Use two sprites side-by-side

```
// Sprite 1
when green flag clicked
set x to [0]
forever
  change x by ((game-speed) * (-1))
  if <(x position) < [-480]> then
    set x to [480]
  end
end

// Sprite 2
when green flag clicked
set x to [480]
forever
  change x by ((game-speed) * (-1))
  if <(x position) < [-480]> then
    set x to [480]
  end
end
```

Both sprites loop, creating endless scroll!

---

### Variable Speed Parallax

Speed changes based on game state:

```
when green flag clicked
set [game-speed v] to [5]

forever
  // Game gets faster
  change [game-speed v] by (0.01)

  // All layers automatically adjust!
  // because they use game-speed variable
end
```

---

### Vertical Parallax

Not just horizontal! Works for flying/falling games:

```
// For vertical scrolling game
forever
  change y by ((fall-speed) * (layer-depth))

  if <(y position) > [180]> then
    change y by (-360)
  end
end
```

---

## Creating Depth

### Layer Order (Z-axis)

In Scratch, layer order matters:

1. **Go to front**: Closest layers (near bushes)
2. **Go to back**: Farthest layers (sky)

```
when green flag clicked
go to [back v] layer  // For sky layer
```

### Size Scaling

Make distant layers smaller:

```
// Far mountains
set size to [80]%

// Near trees
set size to [120]%
```

Enhances depth illusion!

---

## Parallax Speed Calculator

### Formula

```
layer-speed = game-speed × depth-multiplier

depth-multiplier = distance / max-distance
```

### Example Calculations

If game-speed = 10:

**Layer at 20% depth**:
- Speed = 10 × 0.2 = 2 pixels/frame

**Layer at 50% depth**:
- Speed = 10 × 0.5 = 5 pixels/frame

**Layer at 100% depth** (gameplay):
- Speed = 10 × 1.0 = 10 pixels/frame

---

## Common Mistakes

### Mistake 1: All Layers Same Speed

```
// WRONG - no depth
change x by (-5)  // All layers move at 5
```

**Fix**: Use multipliers

```
// CORRECT
change x by ((game-speed) * (layer-multiplier))
```

### Mistake 2: Layers Too Similar

```
// BAD - hard to notice difference
Layer 1: 0.8 speed
Layer 2: 0.85 speed
Layer 3: 0.9 speed
```

**Fix**: Bigger differences

```
// GOOD - clear depth
Layer 1: 0.3 speed
Layer 2: 0.6 speed
Layer 3: 0.9 speed
```

### Mistake 3: Wrong Layer Order

Slow layers in front, fast layers in back = looks wrong!

**Fix**:
- Slow (far) layers: send to back
- Fast (near) layers: bring to front

---

## Creative Uses

### Camera Shake Parallax

Each layer shakes different amounts:

```
when I receive [earthquake v]
repeat (10)
  change y by (pick random (-5) to (5))  // Far layer, small shake
  wait (0.05) seconds
  set y to [0]
end

// Near layers shake more:
change y by (pick random (-15) to (15))
```

### Fog Effect

Add semi-transparent white layer:

```
// Fog layer
set [ghost v] effect to [70]
change x by ((game-speed) * (-0.5))
```

Moves slower than ground, creates atmospheric depth!

### Day/Night Cycle

Change sky layer colors:

```
forever
  change [color v] effect by (1)
  wait (1) second
end
```

---

## Performance Tips

### Tip 1: Limit Layer Count

- **Mobile/Web**: 3-4 layers maximum
- **Desktop**: 5-6 layers okay

More layers = slower game!

### Tip 2: Simple Graphics

Far layers don't need detail - player can't see it!

- Far layers: Simple shapes, solid colors
- Near layers: Detailed, textured

### Tip 3: Optimize Looping

```
// Inefficient - checks every frame
if <(x position) < [-240]> then
  change x by (480)
end

// Efficient - only when needed
if <(x position) < [-250]> then  // Bit of margin
  set x to [240]  // Jump ahead
end
```

---

## Design Guidelines

### Speed Ratios

Good ratios for 5 layers:
- Layer 1: 0.2x (sky)
- Layer 2: 0.4x (far mountains)
- Layer 3: 0.6x (mid trees)
- Layer 4: 0.8x (near grass)
- Layer 5: 1.0x (gameplay)

### Visual Tips

- **Far layers**: Lighter colors, less contrast
- **Near layers**: Brighter colors, high contrast
- **Consistent style**: All layers should match art style

---

## Testing Parallax

### Quality Checklist

- [ ] Clear sense of depth
- [ ] Smooth, no jerking
- [ ] Seamless looping (no gaps)
- [ ] Layers don't overlap badly
- [ ] Performance is good (30 FPS+)
- [ ] Speed differences noticeable

### Debug View

Temporarily make layers different colors:

```
// Far layer - tint blue
set [color v] effect to [100]

// Mid layer - tint green
set [color v] effect to [50]

// Near layer - no tint
```

Helps see layers moving!

---

## Real Game Examples

### Sonic the Hedgehog
- 3 background layers
- Far clouds move very slow
- Near hills move moderate
- Ground moves fast with Sonic

### Super Mario Bros
- 2 layers (simple)
- Far hills move 50% speed
- Ground/blocks move 100%

### Flappy Bird
- 2 layers
- Far buildings: 40% speed
- Near pipes: 100% speed

---

## Challenge Projects

1. **Forest Runner**: 4 layers (sky, mountains, trees, grass)
2. **Space Game**: Vertical parallax (stars at different depths)
3. **Underwater**: Bubbles float up at different speeds
4. **Racing Game**: Road, barriers, background scenery

---

## Summary

### Key Concepts

1. **Multiple layers**: 3-5 is ideal
2. **Speed scaling**: Far = slow, near = fast
3. **Seamless looping**: Use two sprites per layer
4. **Layer ordering**: Far layers in back

### The Magic Formula

```
layer-movement = game-speed × depth-percentage × -1
```

Master parallax, and your games will look professional!
