# Darkest Descendants — Design Notes

Saved from Shane's notes. Built on Cat's Godot 4 Souls-like Template.
Engine: Godot 4.3. Single-player. Made on a phone.

## 1. Combat Feel ("Micro-Feedback")

### Impact and Hit-Stop
- Heavy melee hits and parries freeze for 30–60 ms (hit-stop).
- Add a small camera nudge in the direction of the hit.
- Layer the sound: flesh or armor impact, plus a low thump.

### Committed Actions, Forgiving Buffers
- Attacks lock in for set frames, so they feel heavy.
- A 120–150 ms input buffer. Dodge or parry pressed a little early still
  fires on the first frame it can.

### Readable Enemy "Tells"
- Each enemy attack has 3 phases:
  1. Wind-up: a sound, a visual glint, or a posture shift.
  2. Active strike.
  3. Recovery window (the player's chance to punish).

## 2. Bloodline / Heirloom Legacy

### Inherited Scars and Traits
- When a character dies or retires, the next one inherits an heirloom weapon
  that levels up across generations.
- Or they carry a "bloodline memory". Example: permanent resistance to the
  enemy type that killed their ancestor, or a curse or boon tied to it.

### Corrupted Relics (Risk/Reward)
- Strong items with real downsides.
- Example: "+35% damage in darkness, but drains stamina near light sources."
- The player changes their route and loadout, not just picks bigger numbers.

## 3. Atmosphere and Environmental Storytelling

### Light, Darkness and Dread
- Darkness is a tactical layer.
- Torches and lantern oil reveal traps and hidden lore.
- Staying in the dark too long makes enemies more aggressive and brings
  whispering sound cues.

### Faction Ecology in Dungeons
- Enemy types fight or react to each other when lured together.
- Example: feral beasts ambush armored guards.
- Positioning becomes a weapon.
