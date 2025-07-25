### Custom Entity Leveling Configuration Guide

#### Table of Contents
1. [Configuration File Overview](#configuration-file-overview)
2. [Global Configuration](#global-configuration)
3. [Level Configuration](#level-configuration)
   - [Basic Settings](#basic-settings)
   - [Entity Matching Rules](#entity-matching-rules)
   - [Attribute Modifiers](#attribute-modifiers)
   - [Status Effects](#status-effects)
   - [Notification Settings](#notification-settings)
   - [Command Display Settings](#command-display-settings)
4. [Configuration Example](#configuration-example)

---

## Configuration File Overview
Configuration files use JSON format with these main sections:
```json
{
  "levelingList": [...],  // Entity level configurations
  "listCommandText": ..., // Global command text
  "reloadSuccessfulText": ..., // Reload success prompt
  "reloadFailedText": ..., // Reload failure prompt
  "setLevelSingleSuccessfulText": ..., // Single entity set success prompt
  "setLevelMultipleSuccessfulText": ..., // Multi-entity set success prompt
  "setLevelNotFoundText": ..., // Level not found prompt
  "setLevelFailedText": ... // Set level failure prompt
}
```

---

## Global Configuration

### Command Text Settings
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `listCommandText` | String | "Available levels: %s" | `/list` command output, `%s`=level list |
| `reloadSuccessfulText` | String | "Custom Entity Leveling reload successfully!" | `/reload` success message |
| `reloadFailedText` | String | "Error while reloading! View latest.log for more info." | `/reload` failure message |
| `setLevelSingleSuccessfulText` | String | "Successfully set level for %s." | Single entity success, `%s`=entity name |
| `setLevelMultipleSuccessfulText` | String | "Successfully set level for %s entities." | Multi-entity success, `%s`=entity count |
| `setLevelNotFoundText` | String | "Cannot find level: %s!" | Level not found, `%s`=level ID |
| `setLevelFailedText` | String | "Error while setting level! View latest.log for more info." | Set level failure |

> **Tip**: All text fields support [Formatting codes](https://minecraft.wiki/w/Formatting_codes) and translation keys (requires client resource pack)

---

## Level Configuration
Each level is defined in the `levelingList` array:

### Basic Settings
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | String | "example_level" | **Unique identifier** |
| `levelName` | String | "Example Level" | Display name (supports text components) |
| `entityName` | String | "Example Level %s" | Entity name format, `%s`=original name |
| `spawnChance` | Float | 0.0 | Spawn probability (0.0-1.0) |
| `lootTable` | String | "minecraft:chests/simple_dungeon" | [Loot table](https://minecraft.wiki/w/Loot_table) used on death |
| `visible` | Boolean | true | Show in command list |

### Entity Matching Rules
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `isBlackList` | Boolean | false | Enable blacklist mode |
| `entityList` | String Array | [] | Entity IDs |

**Matching Logic**:
- **Whitelist Mode** (`isBlackList: false`): Apply only to listed entities
- **Blacklist Mode** (`isBlackList: true`): Apply to all entities EXCEPT listed ones

Entity ID format: `"namespace:entity_type"` (e.g., `"minecraft:zombie"`)

### Attribute Modifiers
Define entity attribute enhancements in `attributeList`:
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
| `attribute` | String | [Attribute ID](https://minecraft.wiki/w/Attribute) |
| `value` | Float | Modification value |
| `operation` | String | Operation type: `"add_value"`, `"add_multiplied_base"`, `"add_multiplied_total"` |
| `tooltip` | String | Tooltip text for command list |

### Status Effects
Define entity effects in `effectList`:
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
| `effect` | String | [Effect ID](https://minecraft.wiki/w/Effect) |
| `amplifier` | Integer | Effect level (0=base) |
| `duration` | Integer | Duration in ticks (-1=permanent) |
| `visible` | Boolean | Show particle effects |
| `tooltip` | String | Tooltip text for command list |

### Notification Settings
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `noticeKiller` | Boolean | true | Notify killer |
| `noticeKillerText` | String | "Congratulations! You killed a %1$s at level %2$s!" | Killer notification, `%1$s`=entity, `%2$s`=level |
| `noticeAllPlayer` | Boolean | true | Notify all players |
| `noticeAllPlayerText` | String | "Congratulations! Player %1$s killed a %2$s at level %3$s!" | Global notification, `%1$s`=player, `%2$s`=entity, `%3$s`=level |

### Command Display Settings
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `listCommandText` | String | " - %s" | Level list format, `%s`=level name |
| `listCommandEntityText` | String | "\n - %s" | Entity list format, `%s`=entity name |
| `listCommandTooltips` | String | Multiline text | Hover tooltip content |

**Tooltip Placeholders**:
- `%1$s`: Blacklist mode status
- `%2$s`: Entity list
- `%3$s`: Attribute list
- `%4$s`: Effect list
- `%5$s`: Spawn chance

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
        "entityList": [
          "minecraft:zombie",
          "minecraft:skeleton"
        ],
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
        "listCommandTooltips": "§6Elite Monsters Configuration\n\n§cBlacklist Mode: %1$s\n§aEntity List: %2$s\n§eAttribute Enhancements: %3$s\n§dSpecial Effects: %4$s\n\n§bSpawn Chance: %5$s",
        "noticeKiller": true,
        "noticeKillerText": "§6Congratulations! You killed a %1$s (%2$s)!",
        "noticeAllPlayer": true,
        "noticeAllPlayerText": "§6Player §e%1$s §6killed a %2$s (%3$s)!"
      }
    ]
  },
  "listCommandText": {
    "//": [
      "Set prompt text for '/customElementLeveling list'. Supports translatable key",
      "(requires client resource pack). See:",
      "https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Available levels: %s",
    "value": "§aAvailable Elite Levels: %s"
  },
  "reloadSuccessfulText": {
    "//": [
      "Set prompt text for successful '/customElementLeveling reload'. Supports",
      "translatable key (requires client resource pack). See:",
      "https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Custom Entity Leveling reload successfully!",
    "value": "§aCustom Entity Leveling reloaded successfully!"
  },
  "reloadFailedText": {
    "//": [
      "Set prompt text for failed '/customElementLeveling reload'. Supports",
      "translatable key (requires client resource pack). See:",
      "https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Error while reloading! View latest.log for more info.",
    "value": "§cReload failed! Check logs for details."
  },
  "setLevelSingleSuccessfulText": {
    "//": [
      "Set prompt text for successful '/customElementLeveling setLevel' on",
      "single target. Supports translatable key (requires client resource pack).",
      "See: https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Successfully set level for %s.",
    "value": "§aSuccessfully set level for §e%s"
  },
  "setLevelMultipleSuccessfulText": {
    "//": [
      "Set prompt text for successful '/customElementLeveling setLevel' on",
      "multiple targets. Supports translatable key (requires client resource pack).",
      "See: https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Successfully set level for %s entities.",
    "value": "§aSuccessfully set levels for §e%s §aentities"
  },
  "setLevelNotFoundText": {
    "//": [
      "Set prompt text for level not found with '/customElementLeveling setLevel'.",
      "Supports translatable key (requires client resource pack).",
      "See: https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Cannot find level: %s!",
    "value": "§cLevel not found: §e%s"
  },
  "setLevelFailedText": {
    "//": [
      "Set prompt text for failed '/customElementLeveling setLevel'. Supports",
      "translatable key (requires client resource pack).",
      "See: https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Error while setting level! View latest.log for more info.",
    "value": "§cFailed to set level! Check logs for details."
  }
}
```

**Effects**:
1. 30% chance to spawn elite zombies/skeletons
2. +30 max health
3. Permanent Strength I effect (visible particles)
4. Uses stronghold corridor loot table on death
5. Sends player notifications and global announcements
6. `/customEntityLeveling list` displays:
   ```
   Available Elite Levels: 
   - Elite Monsters [hover for details]
   ```

> **Tip**: Use formatting codes (§) for custom colors (e.g., §6=gold, §a=green)

(Default auto-generated configuration for reference. Do not remove comments)
```json
{
  "levelingList": {
    "//reference": "https://github.com/mrqx0195/Custom-Entity-Leveling/wiki",
    "value": [
      {
        "id": "example_level",
        "levelName": "Example Level",
        "entityName": "Example Level %s",
        "isBlackList": false,
        "entityList": [],
        "spawnChance": 0.0,
        "lootTable": "minecraft:chests/simple_dungeon",
        "attributeList": [
          {
            "attribute": "minecraft:generic.max_health",
            "value": 20.0,
            "operation": "add_value",
            "tooltip": " - %s"
          }
        ],
        "effectList": [
          {
            "effect": "minecraft:glowing",
            "amplifier": 0,
            "duration": -1,
            "visible": false,
            "tooltip": " - %s"
          }
        ],
        "visible": true,
        "listCommandText": " - %s",
        "listCommandEntityText": "\n - %s",
        "listCommandTooltips": "§eAn example entity level.\n\n§3Is Blacklist mode: %1$s\n§7Entity List: %2$s\n§aAttribute List: %3$s\n§dEffect List: %4$s\n\n§bSpawn Chance: %5$s",
        "noticeKiller": true,
        "noticeKillerText": "Congratulations! You killed a %1$s at level %2$s!",
        "noticeAllPlayer": true,
        "noticeAllPlayerText": "Congratulations! Player %1$s killed a %2$s at level %3$s!"
      }
    ]
  },
  "listCommandText": {
    "//": [
      "Set prompt text for '/customElementLeveling list'. Supports translatable key",
      "(requires client resource pack). See:",
      "https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Available levels: %s",
    "value": "Available levels: %s"
  },
  "reloadSuccessfulText": {
    "//": [
      "Set prompt text for successful '/customElementLeveling reload'. Supports",
      "translatable key (requires client resource pack). See:",
      "https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Custom Entity Leveling reload successfully!",
    "value": "Custom Entity Leveling reload successfully!"
  },
  "reloadFailedText": {
    "//": [
      "Set prompt text for failed '/customElementLeveling reload'. Supports",
      "translatable key (requires client resource pack). See:",
      "https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Error while reloading! View latest.log for more info.",
    "value": "Error while reloading! View latest.log for more info."
  },
  "setLevelSingleSuccessfulText": {
    "//": [
      "Set prompt text for successful '/customElementLeveling setLevel' on",
      "single target. Supports translatable key (requires client resource pack).",
      "See: https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Successfully set level for %s.",
    "value": "Successfully set level for %s."
  },
  "setLevelMultipleSuccessfulText": {
    "//": [
      "Set prompt text for successful '/customElementLeveling setLevel' on",
      "multiple targets. Supports translatable key (requires client resource pack).",
      "See: https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Successfully set level for %s entities.",
    "value": "Successfully set level for %s entities."
  },
  "setLevelNotFoundText": {
    "//": [
      "Set prompt text for level not found with '/customElementLeveling setLevel'.",
      "Supports translatable key (requires client resource pack).",
      "See: https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Cannot find level: %s!",
    "value": "Cannot find level: %s!"
  },
  "setLevelFailedText": {
    "//": [
      "Set prompt text for failed '/customElementLeveling setLevel'. Supports",
      "translatable key (requires client resource pack).",
      "See: https://minecraft.wiki/w/Resource_pack#Language"
    ],
    "//default": "Error while setting level! View latest.log for more info.",
    "value": "Error while setting level! View latest.log for more info."
  }
}
```