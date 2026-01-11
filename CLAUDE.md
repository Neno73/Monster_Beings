# Monster Beings - Project Context

## Overview
Turn-based 3v3 monster combat game built in Godot 4.x. Similar to Monster Legends/Pokemon.

## Tech Stack
- **Engine:** Godot 4.x
- **Language:** GDScript
- **MCP:** godot-mcp for scene creation and debugging

## Project Structure
```
Monster_Beings/
├── assets/placeholder/     # Placeholder sprites (colored rectangles)
├── data/
│   ├── monsters/           # Monster .tres resource files
│   └── skills/             # Skill .tres resource files
├── docs/                   # Game design documentation
├── src/
│   ├── core/               # Data classes (MonsterData, SkillData, etc.)
│   ├── battle/             # Battle system (BattleManager, TurnQueue, etc.)
│   └── ui/                 # UI scripts
└── scenes/                 # Godot scene files (.tscn)
```

## Key Conventions

### GDScript Style
- Use snake_case for variables and functions
- Use PascalCase for classes and enums
- Use UPPER_SNAKE_CASE for constants
- Prefer static typing: `var health: int = 100`

### Resource Pattern
Monsters and skills are defined as Godot Resources (.tres files) for easy editing:
- `MonsterData` - defines a monster template
- `SkillData` - defines a skill
- `StatusEffect` - defines a status effect type

### Runtime State
`MonsterInstance` wraps `MonsterData` with runtime state (current HP, active effects, cooldowns).

## Core Mechanics Quick Reference

### Turn Order
- Based on monster's effective speed (base speed + modifiers)
- No randomness - pure speed calculation
- Extra turns insert immediately after current turn

### Damage Formula
```
final_damage = (strength * skill_percent) * element_mod * attacker_mods * defender_mods
```

### Skill Damage Keywords
| Keyword | Percentage |
|---------|------------|
| very_low | 15% |
| low | 25% |
| moderate | 50% |
| heavy | 75% |
| very_heavy | 90% |
| massive | 100%+ |

### Element Advantage
- Strong against target: +50% damage
- Weak against target: -50% damage
- See `docs/GAME_DESIGN.md` for full chart

### Stamina System
- Each monster has max stamina
- Skills cost stamina
- Rest action: skip turn, recover 50% max stamina
- Some effects can drain/restore stamina

### Cooldowns
- Skills have cooldowns (X turns after use)
- Counted in that monster's turns
- Some effects can activate/deactivate cooldowns

## Development Notes

### Current Phase
MVP: Local PvP with placeholder visuals, 10 monsters

### Testing
Run Slugram vs Slugram battles to verify:
- Turn order calculation
- Damage formula
- Status effect ticking
- Cooldown decrementing
- Win condition

## Files to Reference
- `docs/GAME_DESIGN.md` - Full mechanics documentation
- `docs/MONSTER_FORMAT.md` - How to create monster data
