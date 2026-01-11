# Monster Data Format

This document describes how to define monsters for Monster Beings.

---

## Monster Template

```
Name: [Monster Name]

Role: [Brief description of the monster's combat role and playstyle]

Stats:
Speed: [number]      # Determines turn order
Strength: [number]   # Base damage multiplier
Life: [number]       # Maximum HP
Stamina: [number]    # Maximum stamina for skills

Traits:
R1: [Trait name and description]
R2: [Trait name and description]
R3: [Trait name and description]
R4: [Trait name and description]
R5: [Trait name and description]

Skills:
[Skill definitions - see below]
```

---

## Skill Format

```
[Skill Name] -- [stamina cost] stamina, [cooldown] turn cooldown, [targeting], [accuracy]% accuracy, [element]
[Description of what the skill does]
```

### Targeting Options
- `Single, Enemy` - One enemy target
- `Single, Ally` - One ally target
- `Single, Self` - Self only
- `AoE, Enemy` - All enemies
- `AoE, Ally` - All allies
- `AoE, All` - Everyone (both teams)

### Damage Keywords
Use these words to describe damage amounts:
- `very low damage` = 15% of Strength
- `low damage` = 25% of Strength
- `moderate damage` = 50% of Strength
- `heavy damage` = 75% of Strength
- `very heavy damage` = 90% of Strength
- `massive damage` = 100% of Strength

### Healing Keywords
- `Restores X% of life` - Heals based on max HP
- `Restores X% of stamina` - Restores stamina

---

## Example Monster: Slugram

```
Name: Slugram

Role: Water and Earth tank with taunt as a trait, regeneration and damage reductions.

Stats:
Speed: 6000
Strength: 5100
Life: 300000
Stamina: 300

Traits:
R1: Taunt
R2: Drown Immunity
R3: Burn Immunity
R4: Status Caster: Self Damage Protection
R5: Status Caster: Ally Area Minor Regeneration

Skills:

Muddy Waters -- 50 stamina, 3 turn cooldown, Single, Self, 100% accuracy, Earth
Applies Regeneration and Damage Protection to itself. Restores 50% of its life.

Slime Coat -- 50 stamina, 3 turn cooldown, AoE, Enemy, 100% accuracy, Water
Restores 40% of its life. Applies Damage Reduction and Minor Blind to all enemies.

Shell Tactics -- 160 stamina, 0 turn cooldown, Single, Self, 100% accuracy, Earth
Restores 100% of life to itself.

Gastropod Guardian -- 40 stamina, 2 turn cooldown, AoE, Enemy, 90% accuracy, Water
Applies Drown to all enemies. Applies Minor Regeneration to all allies.

Conch Crusher -- 40 stamina, 2 turn cooldown, Single, Enemy, 90% accuracy, Earth
Deals moderate earth damage to an enemy. Lose Regeneration to deal heavy instead.

Mucus Momentum -- 30 stamina, 4 turn cooldown, Single, Self, 100% accuracy, Water
Restores 10% of life to itself. Gains one extra turn.

Water Dweller -- 0 stamina, 0 turn cooldown, Single, Self, 100% accuracy, Water
Restores 20% of life to itself.
```

---

## Status Effects Reference

When writing skill descriptions, use these effect names:

### Positive (Buffs)
- `Regeneration` - Heals 20% HP at start of turn (3 turns)
- `Minor Regeneration` - Heals less (TBD) at start of turn
- `Damage Protection` - Reduces incoming damage by 50%
- `Haste` - Increases speed by 25%

### Negative (Debuffs/DOTs)
- `Burn` - 9% fire damage at start of turn
- `Drown` - 7% water damage + 7% stamina drain at start of turn
- `Damage Reduction` - Target deals 35% less damage
- `Blind` - Reduces accuracy by 50%
- `Minor Blind` - Reduces accuracy (less than Blind)
- `Taunt` - Forces enemies to target this monster

---

## Conditional Effects

Some skills have conditional bonuses:
- `"Lose [Effect] to [bonus]"` - Sacrifice a buff for extra power
- Example: "Lose Regeneration to deal heavy instead"

---

## Trait Types

### Immunities
- `[Effect] Immunity` - Cannot receive that status effect

### Status Casters
- `Status Caster: Self [Effect]` - Apply effect to self at battle start
- `Status Caster: Ally [Effect]` - Apply effect to all allies at battle start
- `Status Caster: Ally Area [Effect]` - Same as above (alternate wording)

### Passive Effects
- `Taunt` - Always active, forces targeting
- `[Stat] Boost` - Permanent stat increase

---

## Notes for New Monsters

1. **Balance stats** - Higher speed = faster but usually lower other stats
2. **Element synergy** - Skills should mostly match monster's elements
3. **Role clarity** - Tank, DPS, Support, Control - pick a focus
4. **Stamina economy** - Mix of cheap and expensive skills
5. **Cooldown variety** - Some spammable (0), some powerful (3-4)
