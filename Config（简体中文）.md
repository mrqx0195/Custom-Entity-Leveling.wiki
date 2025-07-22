# 自定义实体等级 配置文件指南

## 目录
1. [配置文件概述](#配置文件概述)
2. [全局配置](#全局配置)
3. [等级配置](#等级配置)
   - [基础设置](#基础设置)
   - [实体匹配规则](#实体匹配规则)
   - [属性修改器](#属性修改器)
   - [状态效果](#状态效果)
   - [命令显示设置](#命令显示设置)
4. [配置示例](#配置示例)

---

## 配置文件概述
配置文件采用JSON格式，包含以下主要部分：
```json
{
  "levelingList": [...],  // 实体等级配置列表
  "listCommandText": ...  // 全局命令文本
}
```

---

## 全局配置

### `listCommandText`
- **作用**：设置`/customEntityLeveling list`命令的输出文本
- **格式**：支持[Minecraft文本组件格式](https://minecraft.wiki/w/Text_component_format)
- **占位符**：`%s` 将被替换为等级列表
- **默认值**：`"Available levels: %s"`

示例：
```json
"listCommandText": "可用的等级: %s"
```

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
| `lootTable` | 字符串 | "minecraft:chests/simple_dungeon" | 实体死亡时使用的[战利品表](https://minecraft.wiki/w/Loot_table) |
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
| `attribute` | 字符串 | [属性ID](https://minecraft.wiki/w/Attribute) (如 `"minecraft:generic.attack_damage"`) |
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
| `effect` | 字符串 | [效果ID](https://minecraft.wiki/w/Status_effect) |
| `amplifier` | 整数 | 效果等级 (0=基础等级) |
| `duration` | 整数 | 持续时间(刻)，-1=永久 |
| `visible` | 布尔值 | 是否显示粒子效果 |
| `tooltip` | 字符串 | 命令列表中显示的提示文本 |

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
        "listCommandTooltips": "§6精英怪物配置\n\n§c黑名单模式: %1$s\n§a实体列表: %2$s\n§e属性增强: %3$s\n§d特殊效果: %4$s\n\n§b生成概率: %5$s"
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
    "value": "§a可用的精英等级: %s"
  }
}
```

**效果说明**：
1. 30%概率生成精英僵尸和骷髅
2. 增加30点最大生命值
3. 永久力量I效果（显示粒子）
4. 死亡时使用要塞走廊战利品表
5. 命令`/customEntityLeveling list`显示：
   ```
   可用的精英等级: 
   - 精英怪物 [悬停查看详情]
   ```

> **提示**：使用颜色代码（§）可自定义文本颜色，如 §6=金色，§a=绿色