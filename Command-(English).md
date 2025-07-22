# Custom Entity Leveling Command Usage Guide

## Table of Contents
1. [Command Overview](#command-overview)
2. [Main Command Structure](#main-command-structure)
3. [setLevel Subcommand](#setlevel-subcommand)
4. [list Subcommand](#list-subcommand)
5. [Usage Examples](#usage-examples)
6. [Important Notes](#important-notes)

---

## Command Overview

| Function | Command Format | Description |
|----------|----------------|-------------|
| Set entity level | `/customEntityLeveling setLevel <LevelID> <EntitySelector>` | Applies a specific level configuration to selected entities |
| View available levels | `/customEntityLeveling list` | Displays all configured level information |

---

## setLevel Subcommand
**Function**: Applies a specific level configuration to selected entities

### Syntax
```
/customEntityLeveling setLevel <LevelID> <EntitySelector>
```

### Parameter Description
| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| LevelID | String | Level ID defined in configuration file | `elite_monsters` |
| EntitySelector | Minecraft Entity Selector | Expression to select target entities | `@e[type=zombie]` |

### Usage Restrictions
1. Can only be applied to **non-player entities**
2. Entities must be **unmarked as leveled**
3. Requires **OP permissions** (default permission level 4)

---

## list Subcommand
**Function**: Displays detailed information about all visible level configurations

### Syntax
```
/customEntityLeveling list
```

### Output Content
1. **Global Title**: From the configuration's `listCommandText`
2. **Level List**:
   - Displays one line per visible level (`visible=true`)
   - Format defined by each level's `listCommandText`
3. **Hover Details**:
   - Mouse hover shows full configuration information
   - Content defined by `listCommandTooltips`