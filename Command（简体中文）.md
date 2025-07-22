# 自定义实体等级 指令使用指南

## 目录
1. [指令概述](#指令概述)
2. [主指令结构](#主指令结构)
3. [setLevel 子指令](#setlevel-子指令)
4. [list 子指令](#list-子指令)
5. [使用示例](#使用示例)
6. [注意事项](#注意事项)

---

## 指令概述

| 功能 | 指令格式 | 描述 |
|------|----------|------|
| 设置实体等级 | `/customEntityLeveling setLevel <等级ID> <实体选择器>` | 为选定实体应用特定等级配置 |
| 查看可用等级 | `/customEntityLeveling list` | 显示所有配置的等级信息 |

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
1. 只能应用于**非玩家实体**
2. 实体必须**未被标记为已分级**
3. 需要**OP权限**（默认权限等级4）

---

## list 子指令
**作用**：显示所有可见等级配置的详细信息

### 语法
```mcfunction
/customEntityLeveling list
```

### 输出内容
1. **全局标题**：来自配置的`listCommandText`
2. **等级列表**：
   - 每个可见等级（`visible=true`）显示一行
   - 格式由各等级的`listCommandText`定义
3. **悬停详情**：
   - 鼠标悬停显示完整配置信息
   - 内容由`listCommandTooltips`定义

