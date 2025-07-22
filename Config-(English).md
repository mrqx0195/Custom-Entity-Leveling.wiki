# Custom Entity Leveling Configuration File Guide

## Table of Contents
1. [Configuration File Overview](#configuration-file-overview)
2. [Global Configuration](#global-configuration)
3. [Level Configuration](#level-configuration)
   - [Basic Settings](#basic-settings)
   - [Entity Matching Rules](#entity-matching-rules)
   - [Attribute Modifiers](#attribute-modifiers)
   - [Status Effects](#status-effects)
   - [Command Display Settings](#command-display-settings)
4. [Configuration Example](#configuration-example)

---

## Configuration File Overview
The configuration file uses JSON format and contains the following main sections:
```json
{
  "levelingList": [...],  // Entity level configuration list
  "listCommandText": ...  // Global command text
}
```

---

## Global Configuration

### `listCommandText`
- **Purpose**: Sets the output text for the `/customEntityLeveling list` command
- **Format**: Supports [Minecraft text component format](https://minecraft.wiki/w/Text_component_format)
- **Placeholder**: `%s` will be replaced with the level list
- **Default Value**: `"Available levels: %s"`

Example:
```json
"listCommandText": "Available levels: %s"
```

---

## Level Configuration
Each level configuration is defined in the `levelingList` array and contains the following settings:

### Basic Settings
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | String | "example_level" | **Unique identifier** to distinguish different levels |
| `levelName` | String | "Example Level" | Level display name, supports text components |
| `entityName` | String | "Example Level %s" | Entity name format, `%s` is the original entity name |
| `spawnChance` | Float | 0.0 | Entity spawn probability (0.0-1.0) |
| `lootTable` | String | "minecraft:chests/simple_dungeon" | [Loot table](https://minecraft.wiki/w/Loot_table) used when the entity dies |
| `visible` | Boolean | true | Whether to display in the command list |

### Entity Matching Rules
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `isBlackList` | Boolean | false | Whether to enable blacklist mode |
| `entityList` | String Array | [] | List of entity IDs |

**Matching Logic**:
- **Whitelist Mode** (`isBlackList: false`): Applies configuration only to entities in the list
- **Blacklist Mode** (`isBlackList: true`): Applies configuration to entities **except** those in the list

Entity ID format: `"namespace:entity_type"` (e.g., `"minecraft:zombie"`)

### Attribute Modifiers
The `attributeList` array defines entity attribute enhancements:

```json
"attributeList": [
  {
    "attribute": "minecraft:generic.max_health",
    "value": 20.0,
    "operation": "add_value",
    "tooltip": " - %s"
  }
]
```

| Field | Type | Description |
|-------|------|-------------|
| `attribute` | String | [Attribute ID](https://minecraft.wiki/w/Attribute) (e.g., `"minecraft:generic.attack_damage"`) |
| `value` | Float | Modification value |
| `operation` | String | Operation type: `"add_value"`, `"add_multiplied_base"`, `"add_multiplied_total"` |
| `tooltip` | String | Tooltip text displayed in command lists |

### Status Effects
The `effectList` array defines entity status effects:

```json
"effectList": [
  {
    "effect": "minecraft:glowing",
    "amplifier": 0,
    "duration": -1,
    "visible": false,
    "tooltip": " - %s"
  }
]
```

| Field | Type | Description |
|-------|------|-------------|
| `effect` | String | [Effect ID](https://minecraft.wiki/w/Status_effect) |
| `amplifier` | Integer | Effect level (0=base level) |
| `duration` | Integer | Duration in ticks, -1=permanent |
| `visible` | Boolean | Whether to show particle effects |
| `tooltip` | String | Tooltip text displayed in command lists |

### Command Display Settings
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `listCommandText` | String | " - %s" | Level list item format, `%s`=level name |
| `listCommandEntityText` | String | "\n - %s" | Entity list format, `%s`=entity name |
| `listCommandTooltips` | String | Multiline text | Hover tooltip content |

**Tooltip Placeholders**:
- `%1$s`: Whether blacklist mode is enabled
- `%2$s`: Entity list
- `%3$s`: Attribute list
- `%4$s`: Effect list
- `%5$s`: Spawn probability

---

## Configuration Example
```json
{
  "levelingList": {
    "//reference": "https://github.com/mrqx0195/Custom-Entity-Leveling/wiki",
    "value": [
      {
      "id": "elite_monsters",
      "levelName": "§6Elite Monsters",
      "entityName": "§6[Elite]§r %s",
      "isBlackList": false,
      "entityList": ["minecraft:zombie", "minecraft:skeleton"],
      "spawnChance": 0.3,
      "lootTable": "minecraft:chests/stronghold_corridor",
      "attributeList": [
        {
          "attribute": "minecraft:generic.max_health",
          "value": 30.0,
          "operation": "add_value",
          "tooltip": "§c❤ +%s"
        }
      ],
      "effectList": [
        {
          "effect": "minecraft:strength",
          "amplifier": 1,
          "duration": -1,
          "visible": true,
          "tooltip": "§4Strength Effect"
        }
      ],
      "visible": true,
      "listCommandText": "§6- %s",
      "listCommandEntityText": "\n§7 - %s",
      "listCommandTooltips": "§6Elite Monsters Configuration\n\n§cBlacklist Mode: %1$s\n§aEntity List: %2$s\n§eAttribute Enhancements: %3$s\n§dSpecial Effects: %4$s\n\n§bSpawn Chance: %5$s"
      }
    ]
  },
  "listCommandText": {
    "//": [
      "Set prompt text for '/customElementLeveling list'. Supports translatable text   ",
      "components (requires client resource pack). See:                                ",
      "https://minecraft.wiki/w/Text_component_format                                  "
    ],
    "//default": "Available levels: %s",
    "value": "§aAvailable Elite Levels: %s"
  }
}
```

**Effect Description**:
1. 30% chance to spawn elite zombies and skeletons
2. +30 max health points
3. Permanent Strength I effect (with particles)
4. Uses stronghold corridor loot table on death
5. `/customEntityLeveling list` command displays:
   ```
   Available Elite Levels: 
   - Elite Monsters [hover for details]
   ```

> **Tip**: Use color codes (§) to customize text colors, e.g., §6=gold, §a=green