# Game Design Principles

## What Makes Games Fun?

Great games aren't just code - they're carefully designed experiences! Here's how to make games people love to play.

---

## The Core Loop

Every game has a core loop - the actions players repeat:

### Examples

**Platformer**:
Run → Jump → Collect → Repeat

**Shooter**:
Aim → Shoot → Dodge → Repeat

**Clicker**:
Click → Earn → Upgrade → Repeat

**Your game's core loop should be**:
- ✅ Fun on its own
- ✅ Quick (seconds, not minutes)
- ✅ Rewarding
- ✅ Easy to understand

---

## The Three Pillars

### 1. Challenge

Games need obstacles!

**Too Easy**: Boring, no satisfaction
**Too Hard**: Frustrating, players quit
**Just Right**: Challenging but achievable

**How to balance**:
- Start easy, get harder gradually
- Teach mechanics through gameplay
- Give players multiple attempts
- Show progress (you're getting closer!)

### 2. Skill

Players should improve with practice!

**Good**:
- "I'm getting better!"
- "I almost beat that level!"
- "Now I understand the pattern!"

**Bad**:
- "This is just random luck"
- "I can't tell what I did wrong"
- "There's no way to improve"

**How to enable skill**:
- Consistent rules
- Clear cause and effect
- Visible progress
- Rewards for mastery

### 3. Reward

Players need to feel accomplished!

**Types of rewards**:
- **Points/Score**: Immediate feedback
- **Unlocks**: New abilities, levels, characters
- **Progress**: Getting closer to goal
- **Mastery**: Doing better than before
- **Story**: Advancing the narrative
- **Recognition**: High scores, achievements

---

## Difficulty Curves

### The Learning Curve

```
Easy    ----→ Hard
│
│         ╱
│       ╱
│     ╱
│   ╱
│ ╱
└───────────
Start    End
```

**Perfect curve**:
- Intro: Very easy, teaches basics
- Early: Easy, builds confidence
- Mid: Moderate, engaging challenge
- Late: Hard, tests mastery
- End: Very hard, final test

### Bad Curves

**Too Flat**:
```
│ ────────────
└───────────
```
Boring! No challenge growth.

**Too Steep**:
```
│         │
│         │
│        ╱
│ ──────
└───────────
```
Frustrating! Sudden difficulty spike.

**Random**:
```
│  ╱╲  ╱╲
│ ╱  ╲╱  ╲
└───────────
```
Confusing! Inconsistent challenge.

---

## Feedback Systems

Players need to know what's happening!

### Visual Feedback

**Good examples**:
- Coin collected → sparkle effect
- Enemy hit → flash red
- Power-up → glow effect
- Damage taken → screen shake

**Implementation**:
```
when [player hit v]
// Visual
repeat (3)
  set [brightness v] effect to [50]
  wait (0.1) seconds
  set [brightness v] effect to [0]
  wait (0.1) seconds
end

// Sound
play sound [hurt v]

// Screen shake
broadcast [screen shake v]
```

### Audio Feedback

**Every action should have a sound**:
- Jump: Rising pitch
- Land: Thud
- Collect: Ting!
- Damage: Harsh sound
- Win: Victory music

### UI Feedback

**Show important info**:
- Health bar
- Score counter
- Lives remaining
- Time left
- Current quest

---

## Game Feel ("Juice")

Small details that make games feel amazing!

### Juice Techniques

**1. Squash and Stretch**:
```
when [player lands v]
set size to [120]  // Squash
wait (0.1) seconds
set size to [100]  // Back to normal
```

**2. Particles**:
```
when [coin collected v]
repeat (10)
  create clone of [Sparkle v]
end
```

**3. Screen Shake**:
```
when [explosion v]
repeat (5)
  change x by (pick random (-5) to (5))
  wait (0.05) seconds
end
```

**4. Slow Motion**:
```
when [critical hit v]
set [game-speed v] to [0.5]  // Half speed
wait (0.5) seconds
set [game-speed v] to [1]  // Normal speed
```

**5. Trails**:
```
forever
  create clone of [myself v]
end

when I start as a clone
set [ghost v] effect to [50]
repeat (10)
  change [ghost v] effect by (5)
end
delete this clone
```

---

## Player Psychology

### The Power of Near Misses

"Almost won!" makes players try again:
- Show how close they were
- "You were 5 points away!"
- "99% complete!"

### Variable Rewards

Mix it up!
- Sometimes 10 coins
- Sometimes 50 coins
- Rarely 100 coins!

Random rewards are more exciting than fixed rewards.

### The Zeigarnik Effect

Interrupted tasks create tension:
- "Level 4 of 10..."
- "Collect 7/10 gems..."
- Players want to complete sets!

---

## Pacing

Games need rhythm!

### Action → Rest → Action

**Bad pacing**:
```
Intense│███████████████
       │
       └───────────
          Time
```
Exhausting! Too much action.

**Good pacing**:
```
Intense│██  ██  ███  █
       │ └──┘└──┘ └──┘
       └───────────
          Time
```
Action with breaks to breathe.

### Example Implementation

```
// Intense wave
broadcast [spawn lots of enemies v]
wait until <(enemy-count) = [0]>

// Calm period
wait (3) seconds
say [Wave complete!] for (2) seconds

// Shop/upgrade time
broadcast [show shop v]
wait until <[shop-closed v]>

// Next wave
```

---

## Tutorial Design

### Don't Tell, Show!

**Bad tutorial**:
"Press space to jump. Press arrow keys to move. Collect coins. Avoid enemies."

**Good tutorial**:
- Level 1: Small gap → player must jump
- Level 2: Coin in air → player must jump to collect
- Level 3: Enemy in path → player must jump over

**Teach through gameplay!**

### Tutorial Principles

1. **One concept at a time**
2. **Force practice**: Must use new skill to progress
3. **Immediate feedback**: Show result of action
4. **Gradual complexity**: Combine skills later
5. **Make it fun**: Tutorial is part of the game

---

## Level Design

### The Hook

First 30 seconds are critical!

**Level 1 should**:
- Be easy
- Teach basic mechanics
- Be visually interesting
- Hook the player

### Level Progression

Each level should:
- Introduce ONE new element
- Remix previous elements
- Be beatable but challenging
- Have clear goal

**Example progression**:
- Level 1: Jump over gap
- Level 2: Jump over enemy
- Level 3: Jump to collect coin
- Level 4: Jump over enemy to collect coin (combines!)
- Level 5: Jump over two enemies to collect coin (harder)

---

## Balance

### Rock-Paper-Scissors Design

No single strategy dominates:

**Enemies**:
- Fast enemy: Hard to hit, low health
- Tank enemy: Slow, high health
- Ranged enemy: Keeps distance

**Player tools**:
- Quick shot: Good vs fast enemies
- Heavy shot: Good vs tanks
- Long-range: Good vs ranged enemies

Each has strengths and weaknesses!

### Cost-Benefit Analysis

Upgrades should be balanced:

**Overpowered**:
```
Speed Boost: Cost 10, gives 5x speed
```
Too good, breaks game!

**Balanced**:
```
Speed Boost: Cost 100, gives 1.5x speed
```
Helpful but not game-breaking.

---

## Player Progression

### Power Curve

Players should feel increasingly powerful:

```
Power
  ↑
  │           ╱
  │         ╱
  │       ╱
  │     ╱
  │   ╱
  │ ╱
  └─────────→
     Time
```

But so should challenge!

```
Power
  ↑    Player ──╱
  │         ╱
  │      Challenge
  │        ╱
  │      ╱
  │    ╱
  │  ╱
  └─────────→
     Time
```

Player slightly ahead = fun!

### Unlock Pacing

**Too fast**: Nothing to look forward to
**Too slow**: Frustrated, quit
**Just right**: Always something within reach

**Example**:
- Play 5 min → unlock character
- Play 15 min → unlock level
- Play 30 min → unlock mode
- Play 1 hour → unlock challenge

---

## Common Pitfalls

### Pitfall 1: Tutorial Hell

Don't make players read for 5 minutes before playing!

### Pitfall 2: Unfair Difficulty

Don't kill players with no warning:
- Telegraph attacks
- Give invincibility frames
- Show danger zones

### Pitfall 3: Meaningless Choices

Every choice should matter:

**Bad**: 10 weapons that all do the same thing
**Good**: 3 weapons with unique advantages

### Pitfall 4: Grinding

Don't force repetitive tasks:

**Bad**: "Kill 1000 enemies to proceed"
**Good**: "Kill 10 enemies OR find secret path"

### Pitfall 5: Invisible Progress

Show players they're advancing:
- XP bars
- Level counters
- Achievement unlocks
- Map completion %

---

## Testing Your Game

### Playtesting Questions

Watch someone play (don't help!) and ask:
- Where did they get stuck?
- What confused them?
- When did they smile?
- When did they look bored?
- Did they understand the goal?

### Metrics to Track

- **Time to first death**: Too quick = too hard
- **Completion rate**: Too low = too frustrating
- **Replay rate**: High = fun!
- **Progression**: Where do players quit?

---

## Game Design Checklist

Before releasing:

**Core Gameplay**:
- [ ] Core loop is fun
- [ ] Controls feel responsive
- [ ] Challenge is balanced
- [ ] Goals are clear

**Feedback**:
- [ ] Visual feedback for actions
- [ ] Sound effects present
- [ ] UI shows important info
- [ ] Progress is visible

**Polish**:
- [ ] Screen shake on impact
- [ ] Particles for effects
- [ ] Smooth animations
- [ ] Satisfying sounds

**Balance**:
- [ ] Difficulty curve is smooth
- [ ] No overpowered strategies
- [ ] Multiple viable approaches
- [ ] Rewards feel worthwhile

**Player Experience**:
- [ ] First 30 seconds are fun
- [ ] Tutorial teaches clearly
- [ ] Players can improve with practice
- [ ] There's something to work toward

---

## Inspiration

Great games to study:
- **Celeste**: Perfect difficulty curve, tight controls
- **Undertale**: Creative mechanics, story integration
- **Hollow Knight**: Exploration, atmosphere
- **Super Mario**: Level design, progression
- **Minecraft**: Freedom, creativity

Remix ideas, but make them your own!

---

## Final Thoughts

**Good game design is**:
- Testing and iteration
- Watching real players
- Listening to feedback
- Constantly tweaking balance

**Your first game won't be perfect**:
- That's okay!
- Every game teaches you
- Each project improves your skills

**Most important rule**:
**If you're not having fun making it, players won't have fun playing it!**

Keep designing, keep creating!
