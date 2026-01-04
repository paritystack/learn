# Building Dialogue Systems

## Why Dialogue Systems Matter

Good dialogue:
- Tells your game's story
- Gives players choices
- Makes NPCs feel alive
- Provides quests and information
- Creates emotional connections

---

## Basic Dialogue

### Simple One-Liner

```
when this sprite clicked
say [Hello, adventurer!] for (2) seconds
```

### Multiple Lines

```
when this sprite clicked
say [Hello, adventurer!] for (2) seconds
say [Welcome to our village!] for (2) seconds
say [Please help us!] for (2) seconds
```

**Problem**: Player can't control pacing!

---

## Advanced Dialogue with Lists

### Setup

Create list: `elder-dialogue`
Add items:
1. "Greetings, young one."
2. "Dark times have fallen upon us."
3. "Will you help restore peace?"

### Implementation

```
when this sprite clicked
set [line v] to [1]
set [talking-to v] to [elder]

repeat (length of [elder-dialogue v])
  say (item (line) of [elder-dialogue v])
  wait until <key [space v] pressed?>
  change [line v] by (1)
  wait (0.3) seconds  // Prevent double-press
end

say [] // Clear dialogue
```

**Better!** Player controls pacing with spacebar.

---

## Dialogue Choices

### Two-Choice System

Create DialogueBox sprite with two buttons:

```
when I receive [show choice v]
// Create two clones for Yes/No
set [choice-type v] to [yes]
create clone of [ChoiceButton v]
set [choice-type v] to [no]
create clone of [ChoiceButton v]

when I start as a clone
if <(choice-type) = [yes]> then
  go to x: (-50) y: (-100)
  say [Yes]
end
if <(choice-type) = [no]> then
  go to x: (50) y: (-100)
  say [No]
end
show

when this sprite clicked
if <(choice-type) = [yes]> then
  set [player-choice v] to [yes]
  broadcast [choice made v]
else
  set [player-choice v] to [no]
  broadcast [choice made v]
end
delete this clone
```

### Using Choices

```
when I receive [choice made v]
if <(player-choice) = [yes]> then
  broadcast [accept quest v]
  say [Thank you! Here's the quest...]
else
  say [Oh, that's disappointing...]
  broadcast [decline quest v]
end
```

---

## Multi-Branch Dialogue

### Dialogue Tree Structure

```
// Different dialogue based on game state

if <(quest-complete) = [1]> then
  // Post-quest dialogue
  switch to list [elder-dialogue-complete v]
else
  if <(has-met-elder) = [1]> then
    // Return dialogue
    switch to list [elder-dialogue-return v]
  else
    // First meeting
    switch to list [elder-dialogue-first v]
    set [has-met-elder v] to [1]
  end
end
```

---

## Professional Dialogue System

### Components

1. **DialogueManager** (invisible sprite)
2. **DialogueBox** (UI sprite)
3. **Speaker Name** (text sprite)
4. **Portrait** (character face)
5. **Choice Buttons** (for decisions)

### DialogueManager Script

```
when I receive [start dialogue v]
// Parameters: npc-name, dialogue-list-name

// Setup
set [dialogue-active v] to [1]
broadcast [show dialogue box v]
set [current-speaker v] to (npc-name)

// Display portrait
broadcast (join [show portrait ] (npc-name))

// Show all lines
set [line v] to [1]
repeat (length of (dialogue-list-name))
  set [current-text v] to (item (line) of (dialogue-list-name))
  broadcast [update dialogue v]

  wait until <key [space v] pressed?>
  wait (0.2) seconds
  change [line v] by (1)
end

// Cleanup
broadcast [hide dialogue box v]
set [dialogue-active v] to [0]
```

### DialogueBox Script

```
when I receive [show dialogue box v]
go to x: (0) y: (-100)
show

when I receive [update dialogue v]
say (current-text)

when I receive [hide dialogue box v]
hide
say []
```

---

## Special Effects

### Typewriter Effect

Text appears one letter at a time:

```
when I receive [typewriter v]
set [displayed-text v] to []
set [char v] to [1]

repeat (length of (full-text))
  set [displayed-text v] to (letters 1 to (char) of (full-text))
  say (displayed-text)
  wait (0.05) seconds
  change [char v] by (1)
end
```

### Character Bounce

Make speaker bounce while talking:

```
when I receive [talking v]
repeat (10)
  change y by (3)
  wait (0.1) seconds
  change y by (-3)
  wait (0.1) seconds
end
```

### Sound Effects

```
when I receive [update dialogue v]
play sound [blip v]  // Sound for each line

// Or per character for typewriter:
play sound [blip v] with pitch (pick random (90) to (110))
```

---

## Advanced Features

### Dialogue Conditions

Only show certain dialogue if conditions met:

```
// Dialogue list with conditions
dialogue-lines:
[Hello!]
[CONDITION:has-sword:I see you found the sword!]
[CONDITION:quest-complete:Thank you for helping!]
[Goodbye!]

// Parser
if <(letter 1 to 9 of (line)) = [CONDITION]> then
  set [condition v] to (letters 11 to 20 of (line))
  if <(condition-variable) = [1]> then
    set [text v] to (letters 22 to (length) of (line))
    say (text)
  end
else
  say (line)
end
```

### Voice-Acted Dialogue

```
when I receive [play line v]
switch costume to [talking v]
play sound (item (line) of [voice-clips v]) until done
switch costume to [idle v]
```

### Skip Dialogue

```
when [x v] key pressed
if <(dialogue-active) = [1]> then
  broadcast [skip dialogue v]
end

when I receive [skip dialogue v]
set [line v] to (length of [dialogue-list v])
```

---

## Quest Integration

### Dialogue That Gives Quests

```
when I receive [choice made v]
if <(player-choice) = [yes]> then
  // Give quest
  add [Find the Lost Sword] to [active-quests v]
  set [quest-find-sword-stage v] to [1]
  say [Check your quest log!] for (2) seconds
end
```

### Dialogue That Checks Progress

```
when this sprite clicked
if <[active-quests v] contains [Find the Lost Sword]?> then
  if <[inventory v] contains [ancient sword]?> then
    say [You found it! Amazing!]
    broadcast [complete quest v]
  else
    say [Keep searching in the caves!]
  end
else
  say [Hello there!]
end
```

---

## Tips for Good Dialogue

### Writing Tips

1. **Keep it short**: 1-2 sentences per box
2. **Show personality**: Each NPC should sound different
3. **Add choices**: Let players feel involved
4. **Use humor**: Make NPCs memorable
5. **Advance plot**: Every line should matter

### Technical Tips

1. **Save game state**: Track what player has heard
2. **Allow skipping**: Respect player's time
3. **Visual feedback**: Show who's talking
4. **Proper pacing**: Don't rush dialogue
5. **Test thoroughly**: Make sure all branches work

---

## Common Patterns

### Greeting Based on Time

```
if <(quest-stage) = [0]> then
  say [First meeting dialogue]
else
  if <(time-of-day) = [morning]> then
    say [Good morning!]
  else
    say [Good evening!]
  end
end
```

### Repeating NPCs

```
set [random-greeting v] to (pick random (1) to (3))
if <(random-greeting) = [1]> then say [Hi there!] end
if <(random-greeting) = [2]> then say [Hello!] end
if <(random-greeting) = [3]> then say [Greetings!] end
```

### Tutorial Dialogue

```
if <(tutorial-complete) = [0]> then
  say [Press SPACE to jump!]
  wait until <key [space v] pressed?>
  say [Good! Now try moving left and right!]
  set [tutorial-complete v] to [1]
end
```

---

## Example: Complete Shop System

```
when this sprite clicked
say [Welcome to my shop!] for (2) seconds
broadcast [show shop menu v]

when I receive [buy item v]
if <(gold) >= (item-price)> then
  change [gold v] by ((item-price) * (-1))
  add (selected-item) to [inventory v]
  say [Thank you!] for (1) seconds
else
  say [Not enough gold!] for (1) seconds
end

when I receive [sell item v]
change [gold v] by ((item-value) * (0.5))
delete (item-position) of [inventory v]
say [I'll take it!] for (1) seconds
```

---

## Testing Your Dialogue

Checklist:
- [ ] All dialogue lines display correctly
- [ ] Choices lead to correct outcomes
- [ ] Can't spam-click through dialogue
- [ ] Portrait/name matches speaker
- [ ] No typos or grammar errors
- [ ] Quest integration works
- [ ] Dialogue branches based on game state
- [ ] Can skip/exit dialogue

---

## Summary

Great dialogue systems need:
1. **Lists** for storing dialogue
2. **Variables** for tracking state
3. **Broadcasts** for triggering events
4. **UI elements** for display
5. **Good writing** for engagement

Start simple, add features as needed!
