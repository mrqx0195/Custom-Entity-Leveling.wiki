### Custom Entity Leveling Command Usage Guide

#### Table of Contents
1. [Command Overview](#command-overview)
2. [Main Command Structure](#main-command-structure)
3. [setLevel Subcommand](#setlevel-subcommand)
4. [reload Subcommand](#reload-subcommand)
5. [list Subcommand](#list-subcommand)
6. [Usage Examples](#usage-examples)
7. [Important Notes](#important-notes)

---

## Command Overview

| Function | Command Format | Description | Permission Level |
|----------|----------------|-------------|------------------|
| Set entity level | `/customEntityLeveling setLevel <LevelID> <EntitySelector>` | Applies specific level configuration to selected entities | 4 |
| Reload configuration | `/customEntityLeveling reload` | Reloads all config files | 4 |
| View available levels | `/customEntityLeveling list` | Displays configured level information | 0 |

---

## Main Command Structure
All commands start with `/customEntityLeveling` followed by specific subcommands:
```mcfunction
/customEntityLeveling <subcommand> [parameters]
```

Available subcommands:
- `setLevel` - Set entity level
- `reload` - Reload configuration
- `list` - List available levels

---

## setLevel Subcommand
**Function**: Applies specific level configuration to selected entities

### Syntax
```
/customEntityLeveling setLevel <LevelID> <EntitySelector>
```

### Parameters
| Parameter | Type | Description | Example |
|----------|------|-------------|---------|
| LevelID | String | Level ID defined in configuration | `elite_monsters` |
| Entity Selector | Minecraft Entity Selector | Expression to target entities | `@e[type=zombie]` |

### Restrictions
1. Only applicable to **non-player entities** (mobs)
2. Entities must **not be marked as leveled** (first-time spawn)
3. Requires **OP permissions** (default level 4)

### Feedback Messages
| Result | Message | Source |
|--------|---------|--------|
| Single entity success | `Successfully set level for %s.` | `setLevelSingleSuccessfulText` |
| Multiple entities success | `Successfully set level for %s entities.` | `setLevelMultipleSuccessfulText` |
| Level not found | `Cannot find level: %s!` | `setLevelNotFoundText` |
| Operation failed | `Error while setting level! View latest.log for more info.` | `setLevelFailedText` |

---

## reload Subcommand
**Function**: Reloads configuration files (no server restart required)

### Syntax
```mcfunction
/customEntityLeveling reload
```

### Restrictions
- Requires **OP permissions** (default level 4)

### Feedback Messages
| Result | Message | Source |
|--------|---------|--------|
| Success | `Custom Entity Leveling reload successfully!` | `reloadSuccessfulText` |
| Failure | `Error while reloading! View latest.log for more info.` | `reloadFailedText` |

---

## list Subcommand
**Function**: Displays detailed information of all visible level configurations

### Syntax
```mcfunction
/customEntityLeveling list
```

### Output Content
1. **Global Header**:
   - From `listCommandText` configuration
   - Example: `§aAvailable Elite Levels: %s`
   
2. **Level List**:
   - One line per visible level (`visible=true`)
   - Format defined by each level's `listCommandText`
   - Example: `§6- §6Elite Monsters`

3. **Hover Details**:
   - Shows full configuration on mouse hover
   - Content defined by `listCommandTooltips`
   - Includes:
     - Blacklist mode status
     - Entity list
     - Attribute modifiers
     - Status effects
     - Spawn chance

---

## Usage Examples

### 1. Set elite level for all zombies
```mcfunction
/customEntityLeveling setLevel elite_monsters @e[type=minecraft:zombie]
```
Success message:
```
§aSuccessfully set level for §eZombie
```

### 2. Reload configuration
```mcfunction
/customEntityLeveling reload
```
Success message:
```
§aCustom Entity Leveling reloaded successfully!
```

### 3. View all available levels
```mcfunction
/customEntityLeveling list
```
Example output:
```
§aAvailable Elite Levels: 
§6- §6Elite Monsters [hover for details]
§6- §6Boss Entities [hover for details]
```

### 4. Set special level for nearby skeletons
```mcfunction
/customEntityLeveling setLevel special_skeletons @e[type=minecraft:skeleton,distance=..10]
```
Success message:
```
§aSuccessfully set levels for §e3 §aentities
```

---

## Important Notes

1. **Entity Selection Restrictions**:
   - `setLevel` only works on non-player entities
   - Cannot reapply to entities marked with `customEntityLeveling.isLeveled`

2. **Permission Requirements**:
   - `setLevel` and `reload` require OP permissions (default level 4)
   - `list` command is available to all players

3. **Configuration Updates**:
   - Changes take effect immediately after `reload`
   - Only affects newly spawned entities, not existing ones

4. **Troubleshooting**:
   - Check `latest.log` for detailed errors when operations fail
   - Ensure correct entity ID format (e.g., `minecraft:zombie`)

5. **Loot Notifications**:
   - Kill notifications use text from level's `noticeKillerText` and `noticeAllPlayerText`

6. **Client Compatibility**:
   - All text supports localization resource packs
   - Use translation keys instead of hardcoded text for multilingual support