# Clicker Game Challenges

Now that you've built your clicker game, make it even better with these challenges!

## Difficulty Levels

- Easy - Can complete in 15-30 minutes
- Medium - Requires 30-60 minutes and new concepts
- Hard - Complex feature requiring planning and testing

---

## Easy Challenges

### Challenge 1: Click Power Upgrade

**Goal**: Add an upgrade that makes each click worth more points

**What to do**:
1. Create a variable `click-power` (start at 1)
2. Create a variable `click-power-upgrade-cost` (start at 50)
3. Create a shop sprite for this upgrade
4. When bought, increase click-power
5. Change the click code to `change score by (click-power)`

**Hint**: Your click code should change from adding 1 to adding the click-power variable!

---

### Challenge 2: Better Visual Effects

**Goal**: Make clicking more exciting with colors and sounds

**What to do**:
1. Add a sound effect when clicking (click "Sounds" → choose a sound)
2. Make the button change color when clicked
3. Add more particle types (hearts, stars, sparkles)

**Code hint**:
```
when this sprite clicked
play sound [pop v]
change [color v] effect by (25)
wait (0.1) seconds
change [color v] effect by (-25)
```

---

### Challenge 3: Achievement System

**Goal**: Show messages when player reaches milestones

**What to do**:
1. Add a forever loop that checks the score
2. When score reaches 100, 1000, 10000 - say "Achievement Unlocked!"
3. Use a variable to track which achievements are unlocked

**Code hint**:
```
forever
  if <<(score) > [100]> and <(achievement-100) = [0]>> then
    say [Achievement: 100 points!] for (2) seconds
    set [achievement-100 v] to [1]
  end
end
```

---

## Medium Challenges

### Challenge 4: Prestige System

**Goal**: Let players reset for permanent bonuses

**What to do**:
1. Create a `prestige-points` variable
2. Create a prestige button
3. When clicked (if score > 1000):
   - Add 1 prestige point
   - Reset score and upgrades
   - Give permanent 2x multiplier per prestige point

**Why it's cool**: Players can reset to progress faster!

**Hint**: Multiply all earnings by `(prestige-points + 1)` or `(2 ^ prestige-points)`

---

### Challenge 5: Multiple Currency Types

**Goal**: Add a second currency earned differently

**What to do**:
1. Create `gems` variable
2. Every 10 seconds, earn 1 gem
3. Create special upgrades that cost gems instead of score
4. These upgrades give bigger bonuses

**Example**:
- 10 gems = 2x all auto-clicker production
- 50 gems = 10x click power

---

### Challenge 6: Visual Upgrade Display

**Goal**: Show icons for each upgrade you own

**What to do**:
1. Create clones of upgrade sprites for each one owned
2. Position them in a row at the bottom of screen
3. Maximum 10 visible (show "x15" if you own 15)

**Hint**: Use a loop to create clones based on the count variable

---

### Challenge 7: Random Events

**Goal**: Add surprise bonuses and challenges

**What to do**:
1. Every 30 seconds, pick a random number (1-4)
2. Based on the number:
   - 1: Bonus 2x earnings for 10 seconds
   - 2: Lucky find! Gain 100 points
   - 3: Clicking frenzy! 5x click power for 5 seconds
   - 4: Nothing happens

**Code hint**:
```
when green flag clicked
forever
  wait (30) seconds
  set [event v] to (pick random (1) to (4))
  if <(event) = [1]> then
    set [multiplier v] to [2]
    wait (10) seconds
    set [multiplier v] to [1]
  end
end
```

---

## Hard Challenges

### Challenge 8: Building Chains

**Goal**: Each upgrade boosts the previous tier

**What to do**:
1. Make super auto-clickers boost normal auto-clickers
2. Add a third tier that boosts super auto-clickers
3. Each tier gives 10% bonus to the tier below

**Example**:
- Own 5 auto-clickers = 5 points/sec
- Buy 2 super auto-clickers = 20 points/sec PLUS boost auto-clickers to 6 points/sec

**Math hint**: `auto-clicker-power = 1 + (super-auto-clickers * 0.1)`

---

### Challenge 9: Mini-Game Bonus

**Goal**: Add a mini-game that gives bonus points

**What to do**:
1. Create a "Bonus Game" button
2. When clicked, switch to a mini-game scene
3. Mini-game idea: Click falling coins before they disappear
4. Award bonus points based on performance
5. Can only play once every 60 seconds

**Skills needed**:
- Cloning for falling objects
- Timers for cooldown
- Scene switching with broadcasts

---

### Challenge 10: Automation Unlocks

**Goal**: Unlock features at certain milestones

**What to do**:
1. Hide upgrade shops initially
2. Unlock them when player reaches scores:
   - Score > 25: Auto-clicker shop appears
   - Score > 200: Super auto-clicker shop appears
   - Score > 1000: Mega auto-clicker shop appears

**Why it's cool**: Progressive unlocking teaches players gradually!

**Code hint**:
```
when green flag clicked
hide
forever
  if <(score) > [25]> then
    show
  end
end
```

---

### Challenge 11: Save Game System

**Goal**: Save progress even when closing Scratch

**What to do**:
1. Use cloud variables for important data
2. OR use a custom save code system:
   - Combine all variables into one long number
   - Display it as a "save code"
   - Let players enter code to restore progress

**Example save code format**: `[score][auto-clickers][super-auto-clickers]`
- If score=150, auto-clickers=5, super=2: Code = "15052"

---

### Challenge 12: Dynamic Difficulty

**Goal**: Game gets harder based on how you play

**What to do**:
1. Track "clicks per second"
2. If clicking very fast, costs increase faster
3. If idle (not clicking), get bonus auto-production

**Why it's cool**: Rewards different play styles!

---

## Creative Challenges

### Make It Your Own!

**Theme your game**:
- Cookie factory (click cookies)
- Space empire (click planets)
- Dragon trainer (click dragons)
- Potion maker (click cauldrons)

**Add personality**:
- Custom artwork for all sprites
- Background music
- Themed sound effects
- Story elements ("You're building a cookie empire!")

**Innovate**:
- Combine multiple challenges
- Add your own unique upgrade ideas
- Create a totally new mechanic
- Share with friends and get feedback

---

## Testing Your Challenges

After each challenge, test:
- [ ] Does it work as expected?
- [ ] Are there any bugs?
- [ ] Is it balanced (not too easy/hard)?
- [ ] Is it fun?
- [ ] Can you explain how it works to someone else?

---

## Challenge Completion Tracker

Track which challenges you've completed:

**Easy**:
- [ ] Click Power Upgrade
- [ ] Better Visual Effects
- [ ] Achievement System

**Medium**:
- [ ] Prestige System
- [ ] Multiple Currency Types
- [ ] Visual Upgrade Display
- [ ] Random Events

**Hard**:
- [ ] Building Chains
- [ ] Mini-Game Bonus
- [ ] Automation Unlocks
- [ ] Save Game System
- [ ] Dynamic Difficulty

**Creative**:
- [ ] Themed my game
- [ ] Added original mechanics
- [ ] Shared with others

---

## Tips for Success

1. **Start small**: Pick one challenge at a time
2. **Save often**: Save a copy before making big changes
3. **Test frequently**: Play your game after each change
4. **Ask for help**: If stuck, ask your mentor
5. **Be creative**: Modify challenges to match your vision

---

## Share Your Work!

When you complete challenges:
1. Save your project with a good description
2. Share it on Scratch
3. Add it to your portfolio
4. Show friends and family
5. Ask for feedback

Remember: Every feature you add teaches you new skills!

---

## Ready for More?

Once you've mastered these challenges, you're ready for Week 3-4: Platform Adventure!

The skills you learned here (variables, loops, conditionals, game economy) will be used in every game you make. Great job!
