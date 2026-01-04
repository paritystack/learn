# Week 1-2: Clicker Empire Game

## What You're Building

A fun clicking game where you earn points by clicking, then use those points to buy upgrades that automatically earn more points for you. Think "Cookie Clicker" or "Adventure Capitalist"!

## Game Features

- Click a button to earn points
- Buy auto-clickers that earn points automatically
- Multiple upgrade tiers with increasing costs
- Visual feedback when clicking
- Score display
- Upgrade shop

## Step-by-Step Build Guide

### Part 1: Basic Clicking (30 minutes)

#### Step 1: Set Up Your Project

1. Go to https://scratch.mit.edu
2. Click "Create" to start a new project
3. Name it "Clicker Empire"
4. Delete the cat sprite (right-click → delete)

#### Step 2: Create Your Click Button

1. Click "Choose a Sprite" → "Paint"
2. Draw a large, colorful button (circle or star works great!)
3. Name your sprite "ClickButton"

#### Step 3: Create the Score Variable

1. Click "Variables" → "Make a Variable"
2. Name it `score`
3. Make sure "For all sprites" is selected
4. The score should appear on your stage!

#### Step 4: Make Clicking Work

Add this code to your ClickButton sprite:

```
when green flag clicked
set [score v] to [0]

when this sprite clicked
change [score v] by (1)
```

**Test it!** Click the green flag, then click your button. Does the score go up?

#### Step 5: Add Click Animation

Make the button feel satisfying to click:

```
when this sprite clicked
change [score v] by (1)
change size by (10)
wait (0.1) seconds
change size by (-10)
```

**Test it!** The button should grow and shrink when you click it!

---

### Part 2: Auto-Clickers (45 minutes)

#### Step 6: Create Auto-Clicker Variables

Create these new variables:
- `auto-clickers` (how many you own)
- `auto-clicker-cost` (how much they cost)

#### Step 7: Create the Auto-Clicker Shop

1. Create a new sprite called "AutoClickerShop"
2. Paint it as a box or rectangle
3. Add text that says "Auto-Clicker"

#### Step 8: Make the Shop Work

Add this code to AutoClickerShop:

```
when green flag clicked
set [auto-clicker-cost v] to [10]
set [auto-clickers v] to [0]

when this sprite clicked
if <(score) > (auto-clicker-cost)> then
  change [score v] by ((auto-clicker-cost) * (-1))
  change [auto-clickers v] by (1)
  set [auto-clicker-cost v] to ((auto-clicker-cost) * (1.5))
end
```

**What's happening here?**
- When you click the shop, it checks if you have enough points
- If yes, it subtracts the cost from your score
- It adds 1 auto-clicker
- It makes the next one cost 1.5x more (gets more expensive!)

#### Step 9: Make Auto-Clickers Actually Click

Add this code to your ClickButton sprite:

```
when green flag clicked
forever
  wait (1) second
  change [score v] by (auto-clickers)
end
```

**Test it!**
1. Click to earn 10 points
2. Buy an auto-clicker
3. Watch your score go up automatically!

---

### Part 3: More Upgrades! (45 minutes)

#### Step 10: Add a Super Auto-Clicker

Create variables:
- `super-auto-clickers`
- `super-auto-clicker-cost`

Create a new shop sprite called "SuperAutoClickerShop"

Add this code:

```
when green flag clicked
set [super-auto-clicker-cost v] to [100]
set [super-auto-clickers v] to [0]

when this sprite clicked
if <(score) > (super-auto-clicker-cost)> then
  change [score v] by ((super-auto-clicker-cost) * (-1))
  change [super-auto-clickers v] by (1)
  set [super-auto-clicker-cost v] to ((super-auto-clicker-cost) * (1.5))
end
```

#### Step 11: Make Super Auto-Clickers Earn More

Update the ClickButton's forever loop:

```
when green flag clicked
forever
  wait (1) second
  change [score v] by (auto-clickers)
  change [score v] by ((super-auto-clickers) * (10))
end
```

Super auto-clickers earn 10 points per second!

---

### Part 4: Polish & Visual Feedback (30 minutes)

#### Step 12: Display Upgrade Counts

For each shop sprite, add this code:

```
when green flag clicked
forever
  set [text v] to (join (join [Auto-Clicker: ] (auto-clickers)) (join [ Cost: ] (auto-clicker-cost)))
  say (text)
end
```

This shows how many you own and the current cost!

#### Step 13: Add Visual Feedback

Make clicking more exciting:

```
when this sprite clicked
create clone of [Star v]
```

Then on a Star sprite:

```
when I start as a clone
go to [ClickButton v]
repeat (10)
  change y by (5)
  change [ghost v] effect by (10)
end
delete this clone
```

Stars will float up and fade away when you click!

---

### Part 5: Save Your Progress (Optional Advanced)

#### Step 14: Cloud Variables

If your teacher approves, you can save your progress:

1. Click on `score` variable
2. Make it a cloud variable (checkbox)
3. Do the same for auto-clickers variables

Now your progress saves automatically!

---

## Testing Checklist

- [ ] Clicking the button increases score
- [ ] Button animates when clicked
- [ ] Can buy auto-clickers when you have enough points
- [ ] Auto-clickers earn points automatically
- [ ] Upgrade costs increase after each purchase
- [ ] Can buy super auto-clickers
- [ ] Super auto-clickers earn more points
- [ ] Shop displays show current info
- [ ] Visual effects work

## Common Problems & Solutions

**Problem**: Score doesn't increase when clicking
- **Solution**: Make sure your code is on the ClickButton sprite, not the background

**Problem**: Can buy upgrades even without enough points
- **Solution**: Check your `if` condition - it should be `if score > cost`

**Problem**: Upgrades cost the same every time
- **Solution**: Make sure you're using `set cost to (cost * 1.5)` after purchasing

**Problem**: Auto-clickers don't earn points
- **Solution**: Check that your forever loop is running (it should light up yellow)

## You Did It!

Congratulations! You've built your first incremental game. Now head to `challenges.md` to make it even better!

## Next Steps

1. Save your project
2. Share it with friends and family
3. Try the challenges in `challenges.md`
4. Add your own creative ideas!
