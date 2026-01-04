# Understanding Lists in Scratch

## What Are Lists?

Lists are like containers that hold multiple values in order. Think of them as a shopping list or a todo list!

**Variable** holds ONE value:
```
score = 100
```

**List** holds MANY values:
```
inventory = [sword, shield, potion, key, map]
```

---

## Creating Lists

1. Click "Variables" → "Make a List"
2. Name it (e.g., "inventory")
3. Choose "For all sprites" or "For this sprite only"

---

## Basic List Operations

### Adding Items

```
add [sword] to [inventory v]
```

Result: `[sword]`

```
add [shield] to [inventory v]
```

Result: `[sword, shield]`

### Removing Items

```
delete (1) of [inventory v]  // Delete first item
```

Result: `[shield]`

```
delete (last) of [inventory v]  // Delete last item
```

```
delete all of [inventory v]  // Clear entire list
```

### Inserting Items

```
insert [potion] at (1) of [inventory v]  // Insert at beginning
insert [key] at (2) of [inventory v]     // Insert at position 2
```

---

## Accessing List Items

### Get Item by Position

```
set [item v] to (item (1) of [inventory v])  // Get first item
set [item v] to (item (last) of [inventory v])  // Get last item
```

### Check if List Contains Item

```
if <[inventory v] contains [sword]?> then
  say [You have a sword!]
end
```

### Get List Length

```
set [count v] to (length of [inventory v])
say (join [You have ] (join (count) [ items]))
```

---

## Looping Through Lists

### Pattern: Process Every Item

```
set [i v] to [1]
repeat (length of [inventory v])
  set [current-item v] to (item (i) of [inventory v])
  say (current-item) for (1) seconds
  change [i v] by (1)
end
```

### Pattern: Find Specific Item

```
set [i v] to [1]
set [found v] to [0]
repeat (length of [inventory v])
  if <(item (i) of [inventory v]) = [key]> then
    say (join [Key is at position ] (i))
    set [found v] to [1]
  end
  change [i v] by (1)
end

if <(found) = [0]> then
  say [Key not found!]
end
```

---

## Common List Patterns for Games

### Pattern 1: Inventory System

```
// Collecting
when this sprite clicked
if <not <[inventory v] contains (item-name)?>> then
  add (item-name) to [inventory v]
  say (join [Collected ] (item-name)) for (2) seconds
  hide
else
  say [Already have this!]
end

// Using
when [i v] key pressed
if <[inventory v] contains [potion]?> then
  change [health v] by (50)
  // Remove from inventory
  set [i v] to [1]
  repeat (length of [inventory v])
    if <(item (i) of [inventory v]) = [potion]> then
      delete (i) of [inventory v]
      stop this script
    end
    change [i v] by (1)
  end
end
```

### Pattern 2: Dialogue System

```
// Create list: npc-dialogue
// Items: [Hello!], [How are you?], [Goodbye!]

when this sprite clicked
set [line-number v] to [1]
repeat (length of [npc-dialogue v])
  say (item (line-number) of [npc-dialogue v]) for (2) seconds
  change [line-number v] by (1)
end
```

### Pattern 3: Quest Tracker

```
// Lists: active-quests, completed-quests

// Accept quest
when I receive [accept quest v]
if <not <[active-quests v] contains [find cat]?>> then
  add [find cat] to [active-quests v]
end

// Complete quest
when I receive [complete quest v]
set [i v] to [1]
repeat (length of [active-quests v])
  if <(item (i) of [active-quests v]) = [find cat]> then
    delete (i) of [active-quests v]
    add [find cat] to [completed-quests v]
  end
  change [i v] by (1)
end
```

### Pattern 4: High Scores

```
when green flag clicked
add (score) to [high-scores v]

// Sort (simple bubble sort)
repeat ((length of [high-scores v]) - 1)
  set [i v] to [1]
  repeat ((length of [high-scores v]) - 1)
    if <(item (i) of [high-scores v]) < (item ((i) + 1) of [high-scores v])> then
      // Swap
      set [temp v] to (item (i) of [high-scores v])
      replace item (i) of [high-scores v] with (item ((i) + 1) of [high-scores v])
      replace item ((i) + 1) of [high-scores v] with (temp)
    end
    change [i v] by (1)
  end
end

// Show top 5
repeat (5)
  say (item (i) of [high-scores v])
end
```

---

## Advanced Techniques

### Multi-Dimensional Data

**Problem**: Store items with multiple properties

**Solution**: Use multiple lists

```
item-names:   [sword,  shield, potion]
item-values:  [50,     30,     20]
item-types:   [weapon, armor,  consumable]

// Get item info
set [i v] to [1]
if <(item (i) of [item-names v]) = [sword]> then
  set [value v] to (item (i) of [item-values v])
  set [type v] to (item (i) of [item-types v])
end
```

### Data Encoding

Store complex data as strings:

```
// Format: "name:value:type"
add [sword:50:weapon] to [items v]

// Parse (using custom blocks)
set [item-data v] to (item (1) of [items v])
set [name v] to (letters 1 to 5 of (item-data))  // "sword"
set [value v] to (letters 7 to 8 of (item-data))  // "50"
```

---

## List Performance Tips

### Tip 1: Delete from End

```
// Slow (shifts all items)
delete (1) of [list v]

// Fast (no shifting)
delete (last) of [list v]
```

### Tip 2: Limit List Size

```
if <(length of [list v]) > [100]> then
  delete (1) of [list v]  // Remove oldest
end
```

### Tip 3: Use Variables for Frequent Access

```
// Slow (reads list every frame)
forever
  if <(item (1) of [list v]) = [active]> then
    // ...
  end
end

// Fast (read once, use variable)
set [status v] to (item (1) of [list v])
forever
  if <(status) = [active]> then
    // ...
  end
end
```

---

## Common Mistakes

### Mistake 1: Wrong Index

```
// Lists start at 1, not 0!
set [item v] to (item (0) of [list v])  // ERROR!
set [item v] to (item (1) of [list v])  // CORRECT
```

### Mistake 2: Deleting While Looping

```
// WRONG - skips items
set [i v] to [1]
repeat (length of [list v])
  if <(item (i) of [list v]) = [target]> then
    delete (i) of [list v]  // Changes list size!
  end
  change [i v] by (1)
end

// CORRECT - loop backwards
set [i v] to (length of [list v])
repeat (length of [list v])
  if <(item (i) of [list v]) = [target]> then
    delete (i) of [list v]
  end
  change [i v] by (-1)
end
```

### Mistake 3: Not Checking Empty Lists

```
// WRONG - crashes if list empty
set [item v] to (item (1) of [list v])

// CORRECT - check first
if <(length of [list v]) > [0]> then
  set [item v] to (item (1) of [list v])
end
```

---

## Practice Exercises

1. **Shopping List**: Create a list of items to buy, let player add/remove items
2. **Card Deck**: Create deck of 52 cards, shuffle them, deal hands
3. **Recipe Book**: Store recipes as lists, display ingredients
4. **Quest Journal**: Track multiple quests with different states
5. **Leaderboard**: Store and sort high scores

---

## Summary

Lists are powerful for:
- Storing collections (inventory, quests, dialogue)
- Tracking multiple items
- Building complex game systems
- Creating dynamic content

Master lists, and you can build much more sophisticated games!
