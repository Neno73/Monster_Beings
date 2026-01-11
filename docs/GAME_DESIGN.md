# Monster Beings - Game Design Document

## Battle Overview
- 3v3 turn-based combat
- Each player selects 3 monsters before battle
- Turns based on speed stat (highest goes first)
- Battle ends when all monsters on one team are defeated

---

## Monster Stats

| Stat | Description |
|------|-------------|
| Speed | Determines turn order (higher = earlier) |
| Strength | Base damage for attacks |
| Life | Maximum HP |
| Stamina | Resource for using skills |

---

## Element System

### 8 Elements
Fire, Water, Earth, Nature, Electric, Dark, Light, Metal

### Weakness/Resistance Chart

| Element | Strong Against (+50% dmg) | Weak Against (-50% dmg) |
|---------|---------------------------|-------------------------|
| Fire | Nature, Metal | Water, Earth |
| Water | Fire, Earth | Electric, Nature |
| Earth | Fire, Electric | Water, Nature |
| Nature | Water, Earth | Fire, Metal |
| Electric | Water, Metal | Earth, Dark |
| Dark | Light, Electric | Light, Metal |
| Light | Dark, Nature | Dark, Fire |
| Metal | Nature, Dark | Fire, Electric |

### Element Modifier Rules
- If attacker's element is strong vs ANY of target's elements: +50% damage
- If attacker's element is weak vs ANY of target's elements: -50% damage
- If both conditions apply (strong vs one, weak vs another): they cancel out (1.0x)

---

## Damage Formula

```
base_damage = attacker.strength * skill.damage_percent

element_mod = calculate_element_modifier(skill.element, target.elements)
attacker_mod = 1.0 + attacker.damage_boost - attacker.damage_reduction_debuff
defender_mod = 1.0 - defender.damage_protection

final_damage = base_damage * element_mod * attacker_mod * defender_mod
```

### Damage Keywords
Skills use descriptive keywords for damage amounts:

| Keyword | Percentage of Strength |
|---------|------------------------|
| very low | 15% |
| low | 25% |
| moderate | 50% |
| heavy | 75% |
| very heavy | 90% |
| massive | 100% |
| devastating | 120% |

---

## Stamina System

- Each monster has a Stamina stat (max stamina)
- Skills cost stamina to use
- If stamina < skill cost, skill cannot be used
- **Rest Action:** Skip turn, recover 50% of max stamina
- Some skills/effects can drain or restore stamina

---

## Cooldown System

- Skills have cooldowns (0 = no cooldown, usable every turn)
- Cooldown counts in that monster's turns
- Example: 3-turn cooldown means 3 of YOUR turns must pass
- Some effects can manipulate cooldowns (activate/deactivate)

---

## Accuracy System

- Skills have accuracy (0.0 to 1.0, typically 0.9 or 1.0)
- On skill use: roll random, if > accuracy, skill misses
- Miss = turn is lost, stamina still spent, cooldown still starts
- Accuracy modifiers (like Blind) are multiplicative:
  - 90% accuracy skill + 50% Blind = 90% * 50% = 45% effective accuracy

---

## Status Effects

### Default Duration
All effects last 3 turns (of the affected monster's turns) unless specified otherwise.

### Effect Categories

**DOTs (Damage Over Time / "Tortures")**
| Effect | Damage | Element | Extra |
|--------|--------|---------|-------|
| Burn | 9% max HP | Fire | - |
| Drown | 7% max HP | Water | +7% stamina drain |
| Poison | TBD | Nature | - |
| Bleed | TBD | - | - |

**Healing Over Time**
| Effect | Healing |
|--------|---------|
| Regeneration | 20% max HP per turn |
| Minor Regeneration | TBD (case-by-case) |

**Buffs (Applied to Self/Allies)**
| Effect | Magnitude | Notes |
|--------|-----------|-------|
| Damage Protection | -50% incoming damage | Applied to defender |
| Haste | +25% speed | Recalculates turn order |
| Damage Boost | +X% outgoing damage | TBD |

**Debuffs (Applied to Enemies)**
| Effect | Magnitude | Notes |
|--------|-----------|-------|
| Damage Reduction | -35% outgoing damage | Applied to attacker |
| Blind | -50% accuracy | Multiplicative with skill accuracy |
| Minor Blind | TBD | Case-by-case |
| Slow | -X% speed | Recalculates turn order |

**Control Effects**
| Effect | Mechanic |
|--------|----------|
| Taunt | All single-target enemy attacks must target this monster |
| Stun | TBD |
| Freeze | TBD |

### Effect Timing
- **Start of Turn:** DOTs tick, healing ticks
- **Passive:** Damage modifiers, accuracy modifiers, speed modifiers
- **On Hit:** Some effects trigger when dealing/receiving damage

### Stacking
- Same effect from multiple sources: TBD (refresh duration vs stack?)
- Different effects: all apply independently

---

## Turn System

### Turn Order Calculation
1. Get all alive monsters from both teams
2. Calculate effective speed: `base_speed * (1 + speed_modifiers)`
3. Sort by effective speed (descending)
4. Process turns in order

### Extra Turns
- Some skills grant "extra turn"
- Extra turn = immediately next in queue (before anyone else)

### Speed Modifier Changes
- When Haste/Slow applied or removed, recalculate turn order
- Does not affect current turn, takes effect from next turn

---

## Traits (Passive Abilities)

Monsters have traits (R1-R5 ranks, all active for MVP):

**Common Trait Types:**
- Immunity: Cannot receive certain status effects
- Status Caster: Auto-applies effect at battle start
- Stat Boost: Passive stat increase
- Triggered: Activates on certain conditions

**Example from Slugram:**
- R1: Taunt (always active)
- R2: Drown Immunity
- R3: Burn Immunity
- R4: Status Caster: Self Damage Protection
- R5: Status Caster: Ally Area Minor Regeneration

---

## Skill Structure

Each skill has:
- **Name**
- **Stamina Cost**
- **Cooldown** (in monster's turns)
- **Target Type:** Single/AoE, Enemy/Ally/Self
- **Accuracy:** 0.0 - 1.0
- **Element**
- **Effects:** List of what the skill does (damage, heal, apply status, etc.)

### Conditional Effects
Some skills have conditions:
- "Lose Regeneration to deal heavy instead" = if user has Regen, remove it for bonus damage

---

## Win Condition

Battle ends when all monsters on one team have 0 or less HP.
