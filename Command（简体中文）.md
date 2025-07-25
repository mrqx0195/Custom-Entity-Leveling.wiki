# 自定义实体等级 指令使用指南

## 目录
1. [指令概述](#指令概述)
2. [主指令结构](#主指令结构)
3. [setLevel 子指令](#setlevel-子指令)
4. [reload 子指令](#reload-子指令)
5. [list 子指令](#list-子指令)
6. [使用示例](#使用示例)
7. [注意事项](#注意事项)

---

## 指令概述

| 功能 | 指令格式 | 描述 | 权限等级 |
|------|----------|------|----------|
| 设置实体等级 | `/customEntityLeveling setLevel <等级ID> <实体选择器>` | 为选定实体应用特定等级配置 | 4 |
| 重载配置文件 | `/customEntityLeveling reload` | 重新加载所有配置文件 | 4 |
| 查看可用等级 | `/customEntityLeveling list` | 显示所有配置的等级信息 | 0 |

---

## 主指令结构
所有指令均以`/customEntityLeveling`开头，后接具体操作子指令：
```mcfunction
/customEntityLeveling <子指令> [参数]
```

可用子指令：
- `setLevel` - 设置实体等级
- `reload` - 重载配置文件
- `list` - 列出可用等级

---

## setLevel 子指令
**作用**：为指定实体应用特定等级配置

### 语法
```
/customEntityLeveling setLevel <等级ID> <实体选择器>
```

### 参数说明
| 参数 | 类型 | 描述 | 示例 |
|------|------|------|------|
| 等级ID | 字符串 | 配置文件中定义的等级ID | `elite_monsters` |
| 实体选择器 | Minecraft实体选择器 | 选择目标实体的表达式 | `@e[type=zombie]` |

### 使用限制
1. 只能应用于**非玩家实体**（生物实体）
2. 实体必须**未被标记为已分级**（首次生成）
3. 需要**OP权限**（默认权限等级4）

### 执行反馈
| 结果 | 反馈文本 | 文本来源 |
|------|----------|----------|
| 设置单个实体成功 | `Successfully set level for %s.` | `setLevelSingleSuccessfulText` |
| 设置多个实体成功 | `Successfully set level for %s entities.` | `setLevelMultipleSuccessfulText` |
| 等级ID未找到 | `Cannot find level: %s!` | `setLevelNotFoundText` |
| 设置失败 | `Error while setting level! View latest.log for more info.` | `setLevelFailedText` |

---

## reload 子指令
**作用**：重新加载配置文件（无需重启服务器）

### 语法
```mcfunction
/customEntityLeveling reload
```

### 使用限制
- 需要**OP权限**（默认权限等级4）

### 执行反馈
| 结果 | 反馈文本 | 文本来源 |
|------|----------|----------|
| 重载成功 | `Custom Entity Leveling reload successfully!` | `reloadSuccessfulText` |
| 重载失败 | `Error while reloading! View latest.log for more info.` | `reloadFailedText` |

---

## list 子指令
**作用**：显示所有可见等级配置的详细信息

### 语法
```mcfunction
/customEntityLeveling list
```

### 输出内容
1. **全局标题**：
   - 来自配置的`listCommandText`
   - 示例：`§a可用的精英等级: %s`
   
2. **等级列表**：
   - 每个可见等级（`visible=true`）显示一行
   - 格式由各等级的`listCommandText`定义
   - 示例：`§6- §6精英怪物`

3. **悬停详情**：
   - 鼠标悬停显示完整配置信息
   - 内容由`listCommandTooltips`定义
   - 包含：
     - 是否为黑名单模式
     - 实体列表
     - 属性修改器列表
     - 状态效果列表
     - 生成概率

---

## 使用示例

### 1. 为所有僵尸设置精英等级
```mcfunction
/customEntityLeveling setLevel elite_monsters @e[type=minecraft:zombie]
```
成功反馈：
```
§a成功设置 §e僵尸 §a的等级
```

### 2. 重载配置文件
```mcfunction
/customEntityLeveling reload
```
成功反馈：
```
§a自定义实体等级重载成功！
```

### 3. 查看所有可用等级
```mcfunction
/customEntityLeveling list
```
输出示例：
```
§a可用的精英等级: 
§6- §6精英怪物 [悬停查看详情]
§6- §6Boss级生物 [悬停查看详情]
```

### 4. 为附近骷髅设置特殊等级
```mcfunction
/customEntityLeveling setLevel special_skeletons @e[type=minecraft:skeleton,distance=..10]
```
成功反馈：
```
§a成功设置 §e3 §a个实体的等级
```

---

## 注意事项

1. **实体选择限制**：
   - 只能对非玩家实体使用`setLevel`
   - 无法对已标记为`customEntityLeveling.isLeveled`的实体重复设置

2. **权限要求**：
   - `setLevel`和`reload`需要OP权限（默认等级4）
   - `list`指令所有玩家可用

3. **配置更新**：
   - 使用`reload`后立即生效
   - 不影响已生成的实体，仅影响新生成的实体

4. **错误排查**：
   - 设置失败时检查`latest.log`获取详细错误信息
   - 确保实体ID格式正确（如`minecraft:zombie`）

5. **战利品通知**：
   - 击杀等级实体时，通知文本来自对应等级的`noticeKillerText`和`noticeAllPlayerText`

6. **客户端兼容**：
   - 所有文本支持本地化资源包
   - 使用翻译键替代硬编码文本可实现多语言支持