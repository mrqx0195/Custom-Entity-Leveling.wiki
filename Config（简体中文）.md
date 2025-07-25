# 自定义实体等级 配置文件指南

## 目录
1. [配置文件概述](#配置文件概述)
2. [全局配置](#全局配置)
3. [等级配置](#等级配置)
   - [基础设置](#基础设置)
   - [实体匹配规则](#实体匹配规则)
   - [属性修改器](#属性修改器)
   - [状态效果](#状态效果)
   - [通知设置](#通知设置)
   - [命令显示设置](#命令显示设置)
4. [配置示例](#配置示例)

---

## 配置文件概述
配置文件采用JSON格式，包含以下主要部分：
```json
{
  "levelingList": [...],  // 实体等级配置列表
  "listCommandText": ..., // 全局命令文本
  "reloadSuccessfulText": ..., // 重载成功提示
  "reloadFailedText": ..., // 重载失败提示
  "setLevelSingleSuccessfulText": ..., // 单个实体设置成功提示
  "setLevelMultipleSuccessfulText": ..., // 多个实体设置成功提示
  "setLevelNotFoundText": ..., // 等级未找到提示
  "setLevelFailedText": ... // 设置等级失败提示
}
```

---

## 全局配置

### 命令文本设置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `listCommandText` | 字符串 | "Available levels: %s" | `/list`命令输出文本，`%s`=等级列表 |
| `reloadSuccessfulText` | 字符串 | "Custom Entity Leveling reload successfully!" | `/reload`成功提示 |
| `reloadFailedText` | 字符串 | "Error while reloading! View latest.log for more info." | `/reload`失败提示 |
| `setLevelSingleSuccessfulText` | 字符串 | "Successfully set level for %s." | 单个实体设置成功提示，`%s`=实体名称 |
| `setLevelMultipleSuccessfulText` | 字符串 | "Successfully set level for %s entities." | 多个实体设置成功提示，`%s`=实体数量 |
| `setLevelNotFoundText` | 字符串 | "Cannot find level: %s!" | 等级未找到提示，`%s`=等级ID |
| `setLevelFailedText` | 字符串 | "Error while setting level! View latest.log for more info." | 设置等级失败提示 |

> **提示**：所有文本字段支持[格式化代码](https://zh.minecraft.wiki/w/%E6%A0%BC%E5%BC%8F%E5%8C%96%E4%BB%A3%E7%A0%81)和翻译键（需客户端资源包）

---

## 等级配置
每个等级配置在`levelingList`数组中定义，包含以下设置：

### 基础设置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `id` | 字符串 | "example_level" | **唯一标识符**，用于区分不同等级 |
| `levelName` | 字符串 | "Example Level" | 等级显示名称，支持文本组件 |
| `entityName` | 字符串 | "Example Level %s" | 实体名称格式，`%s`为原实体名称 |
| `spawnChance` | 小数 | 0.0 | 实体生成概率(0.0-1.0) |
| `lootTable` | 字符串 | "minecraft:chests/simple_dungeon" | 实体死亡时使用的[战利品表](https://zh.minecraft.wiki/w/%E6%88%98%E5%88%A9%E5%93%81%E8%A1%A8) |
| `visible` | 布尔值 | true | 是否在命令列表中显示 |

### 实体匹配规则
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `isBlackList` | 布尔值 | false | 是否启用黑名单模式 |
| `entityList` | 字符串数组 | [] | 实体ID列表 |

**匹配逻辑**：
- **白名单模式** (`isBlackList: false`)：仅对列表中的实体应用配置
- **黑名单模式** (`isBlackList: true`)：对列表中**除外**的实体应用配置

实体ID格式：`"命名空间:实体类型"` (如 `"minecraft:zombie"`)

### 属性修改器
`attributeList`数组定义实体属性增强：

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

| 字段 | 类型 | 说明 |
|------|------|------|
| `attribute` | 字符串 | [属性ID](https://zh.minecraft.wiki/w/%E5%B1%9E%E6%80%A7) (如 `"minecraft:generic.attack_damage"`) |
| `value` | 小数 | 修改值 |
| `operation` | 字符串 | 操作类型: `"add_value"`, `"add_multiplied_base"`, `"add_multiplied_total"` |
| `tooltip` | 字符串 | 命令列表中显示的提示文本 |

### 状态效果
`effectList`数组定义实体状态效果：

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

| 字段 | 类型 | 说明 |
|------|------|------|
| `effect` | 字符串 | [效果ID](https://zh.minecraft.wiki/w/%E7%8A%B6%E6%80%81%E6%95%88%E6%9E%9C) |
| `amplifier` | 整数 | 效果等级 (0=基础等级) |
| `duration` | 整数 | 持续时间(刻)，-1=永久 |
| `visible` | 布尔值 | 是否显示粒子效果 |
| `tooltip` | 字符串 | 命令列表中显示的提示文本 |

### 通知设置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `noticeKiller` | 布尔值 | true | 是否通知击杀者 |
| `noticeKillerText` | 字符串 | "Congratulations! You killed a %1$s at level %2$s!" | 击杀者通知文本，`%1$s`=实体名，`%2$s`=等级名 |
| `noticeAllPlayer` | 布尔值 | true | 是否通知所有玩家 |
| `noticeAllPlayerText` | 字符串 | "Congratulations! Player %1$s killed a %2$s at level %3$s!" | 全服通知文本，`%1$s`=玩家名，`%2$s`=实体名，`%3$s`=等级名 |

### 命令显示设置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `listCommandText` | 字符串 | " - %s" | 等级列表项格式，`%s`=等级名称 |
| `listCommandEntityText` | 字符串 | "\n - %s" | 实体列表格式，`%s`=实体名称 |
| `listCommandTooltips` | 字符串 | 多行文本 | 悬停提示内容 |

**提示文本占位符**：
- `%1$s`：是否为黑名单模式
- `%2$s`：实体列表
- `%3$s`：属性列表
- `%4$s`：效果列表
- `%5$s`：生成概率

---

## 配置示例
```json
{
  "levelingList": {
    "//reference": "https://github.com/mrqx0195/Custom-Entity-Leveling/wiki",
    "value": [
      {
        "id": "elite_monsters",
        "levelName": "§6精英怪物",
        "entityName": "§6[精英]§r %s",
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
            "tooltip": "§4力量效果"
          }
        ],
        "visible": true,
        "listCommandText": "§6- %s",
        "listCommandEntityText": "\n§7 - %s",
        "listCommandTooltips": "§6精英怪物配置\n\n§c黑名单模式: %1$s\n§a实体列表: %2$s\n§e属性增强: %3$s\n§d特殊效果: %4$s\n\n§b生成概率: %5$s",
        "noticeKiller": true,
        "noticeKillerText": "§6恭喜！你击杀了一只%1$s（%2$s）！",
        "noticeAllPlayer": true,
        "noticeAllPlayerText": "§6玩家 §e%1$s §6击杀了一只%2$s（%3$s）！"
      }
    ]
  },
  "listCommandText": {
    "//": [
      "Set prompt text for '/customElementLeveling list'. Supports translatable key    ",
      "(requires client resource pack). See:                                           ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Available levels: %s",
    "value": "§a可用的精英等级: %s"
  },
  "reloadSuccessfulText": {
    "//": [
      "Set prompt text for successfully using '/customElementLeveling reload'. Supports",
      "translatable key (requires client resource pack). See:                          ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Custom Entity Leveling reload successfully!",
    "value": "§a自定义实体等级重载成功！"
  },
  "reloadFailedText": {
    "//": [
      "Set prompt text for using failed '/customElementLeveling reload'. Supports      ",
      "translatable key (requires client resource pack). See:                          ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Error while reloading! View latest.log for more info.",
    "value": "§c重载失败！请查看日志文件。"
  },
  "setLevelSingleSuccessfulText": {
    "//": [
      "Set prompt text for successfully using '/customElementLeveling setLevel' on     ",
      "single target. Supports translatable key (requires client resource pack). See:  ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Successfully set level for %s.",
    "value": "§a成功设置 §e%s §a的等级"
  },
  "setLevelMultipleSuccessfulText": {
    "//": [
      "Set prompt text for successfully using '/customElementLeveling setLevel' on     ",
      "multiple targets. Supports translatable key (requires client resource pack).    ",
      "See: https://minecraft.wiki/w/Resource_pack#Language                            "
    ],
    "//default": "Successfully set level for %s entities.",
    "value": "§a成功设置 §e%s §a个实体的等级"
  },
  "setLevelNotFoundText": {
    "//": [
      "Set prompt text for level not found when using '/customElementLeveling          ",
      "setLevel'. Supports translatable key (requires client resource pack). See:      ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Cannot find level: %s!",
    "value": "§c未找到等级: §e%s"
  },
  "setLevelFailedText": {
    "//": [
      "Set prompt text for using failed '/customElementLeveling setLevel'. Supports    ",
      "translatable key (requires client resource pack). See:                          ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Error while setting level! View latest.log for more info.",
    "value": "§c设置等级失败！请查看日志文件。"
  }
}
```

**效果说明**：
1. 30%概率生成精英僵尸和骷髅
2. 增加30点最大生命值
3. 永久力量I效果（显示粒子）
4. 死亡时使用要塞走廊战利品表
5. 击杀时发送玩家通知和全服公告
6. 命令`/customEntityLeveling list`显示：
   ```
   可用的精英等级: 
   - 精英怪物 [悬停查看详情]
   ```

> **提示**：使用颜色代码（§）可自定义文本颜色，如 §6=金色，§a=绿色

（下面是游戏自动生成的默认配置文件，作为参考。注意注释不能删除，否则会导致解析错误）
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
      "Set prompt text for '/customElementLeveling list'. Supports translatable key    ",
      "(requires client resource pack). See:                                           ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Available levels: %s",
    "value": "Available levels: %s"
  },
  "reloadSuccessfulText": {
    "//": [
      "Set prompt text for successfully using '/customElementLeveling reload'. Supports",
      "translatable key (requires client resource pack). See:                          ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Custom Entity Leveling reload successfully!",
    "value": "Custom Entity Leveling reload successfully!"
  },
  "reloadFailedText": {
    "//": [
      "Set prompt text for using failed '/customElementLeveling reload'. Supports      ",
      "translatable key (requires client resource pack). See:                          ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Error while reloading! View latest.log for more info.",
    "value": "Error while reloading! View latest.log for more info."
  },
  "setLevelSingleSuccessfulText": {
    "//": [
      "Set prompt text for successfully using '/customElementLeveling setLevel' on     ",
      "single target. Supports translatable key (requires client resource pack). See:  ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Successfully set level for %s.",
    "value": "Successfully set level for %s."
  },
  "setLevelMultipleSuccessfulText": {
    "//": [
      "Set prompt text for successfully using '/customElementLeveling setLevel' on     ",
      "multiple targets. Supports translatable key (requires client resource pack).    ",
      "See: https://minecraft.wiki/w/Resource_pack#Language                            "
    ],
    "//default": "Successfully set level for %s entities.",
    "value": "Successfully set level for %s entities."
  },
  "setLevelNotFoundText": {
    "//": [
      "Set prompt text for level not found when using '/customElementLeveling          ",
      "setLevel'. Supports translatable key (requires client resource pack). See:      ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Cannot find level: %s!",
    "value": "Cannot find level: %s!"
  },
  "setLevelFailedText": {
    "//": [
      "Set prompt text for using failed '/customElementLeveling setLevel'. Supports    ",
      "translatable key (requires client resource pack). See:                          ",
      "https://minecraft.wiki/w/Resource_pack#Language                                 "
    ],
    "//default": "Error while setting level! View latest.log for more info.",
    "value": "Error while setting level! View latest.log for more info."
  }
}
```