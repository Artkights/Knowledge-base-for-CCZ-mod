# 大杀四方 机制详解

## 概述

**大杀四方**是一种注入式特技（补丁实现），效果为：角色（物理攻击或策略）击杀敌人后可再次行动，每回合限触发 N 次（N 为特效值），不可叠加。

### 核心设计

利用 `unit[0x24]` 字段作为状态存储：
- **bit7**：再动触发标志。`0x80` = 本回合击杀后已触发（等待 post-action handler 处理），`0x00` = 未触发/已处理
- **bit6~0**：本回合已使用的再动次数计数器。回合重置时清零

### 触发链

```
物理/策略击杀 → 包装函数（设 bit7）→ 角色行动结束
  → try_second_action 桥接 → Handler（检查 bit7）→ 恢复行动 + 计数器+1
```

---

## 特技参数

| 参数 | 值 |
|------|-----|
| 装备特效号 | 0（不使用装备特效） |
| 个人特效号 | 0xC1 (193) |
| 效果值标志 | 0（使用效果值 = 表示每回合可触发次数 N） |
| 叠加标志 | 1（不可叠加） |

---

## 注入地址布局

### Hook 点（7 个）

| Hook | 地址 | 修改 | 作用 |
|------|------|------|------|
| 1 | `0x4037FF` | `call 0x4D3520` | 物理攻击击杀检测 → 物理包装函数 |
| 2 | `0x420F97` | `call 0x4D3620` | 策略攻击击杀检测 → 策略包装函数 |
| 3 | `0x44AF8F` | `jmp 0x4D3600` | 回合重置循环 → 清零 `[ecx+0x24]` + 原始 `0x508B00` 逻辑 |
| 4a | `0x412D79` | `nop; nop` | 绕过 `jnz 0x412DB0`（解除 `0x508B00 ≠ 0` 时阻止 Hook 4b 的限制） |
| 4b | `0x412D7B` | `jmp 0x4D3550` | try_second_action → 桥接函数 |

### Code Cave（6 个）

| 段 | 地址 | 大小 | 作用 |
|----|------|------|------|
| 1 | `0x4D3500` | 20B | 桩函数：`push 效果值/不可叠加/装备号/个人号; call 0x4101D9; ret` |
| 2 | `0x4D3520` | 47B | 物理包装函数：从 `[combat_data+0x0C]` 取 TacticalUnit* |
| 2a | `0x4D3620` | 47B | 策略包装函数：从 `[combat_data+0x08]` 取 TacticalUnit* |
| 3 | `0x4D3590` | 71B | 再动判定函数（Handler）：清除 bit7 → 计数器+1 → restore_action → update_ui |
| 4 | `0x4D3600` | 20B | 回合重置：`[ecx+0x24]=0` + `[eax+0x508B00]=0`（保留原始逻辑） |
| 5 | `0x4D3550` | 56B | 桥接函数：顺序执行 二次行动 与大杀四方（互不抢占） |

---

## 完整流程

### Phase 1：击杀检测 → 设 bit7

```
击杀发生（物理/策略）
  ↓
包装函数（0x4D3520 / 0x4D3620）:
  1. call 0x4D34BB        ; 原版击杀计数
  2. 从 combat_data 取 TacticalUnit*
     - 物理: [ecx+0x0C]   ; ecx = 0x4927F0 指针
     - 策略: [ecx+0x08]   ; ecx = 0x497AF8 指针
  3. call 0x4D3500        ; 桩函数判定特技
  4. 比较已用次数 < 特效值N → 设 bit7
  ↓
unit[0x24] bit7 = 1（待 handler 处理）
```

### Phase 2：行动结束 → Handler

```
角色行动结束
  ↓
try_second_action (0x412D52):
  ...
  0x412D79: nop; nop       ; ★ 绕过 0x508B00 检查
  0x412D7B: jmp 0x4D3550   ; → 桥接函数
  ↓
桥接函数 (0x4D3550):
  1. 检查 0x508B00[i] == 0?
     是 → call 0x421175 判定二次行动
           成功 → jmp 0x412D89（原始二次行动恢复流程）
  2. push unit_index
     call 0x4D3590（大杀四方 Handler）
     成功 → mov eax,1; jmp 0x412DB0
     失败 → xor eax,eax; jmp 0x412DB0
  ↓
Handler (0x4D3590):
  1. unit_index → TacticalUnit* (call 0x4061F9)
  2. test unit[0x24], 0x80 → jz return_false
  3. and unit[0x24], 0x7F  ; 清除 bit7，保留计数器
  4. 检查单位存活 (unit[0x0C] == 2?)
  5. inc unit[0x24]         ; 计数器+1
  6. call 0x406690(unit, 0x06)   ; restore_action
  7. call 0x43E6AA                ; update_action_ui
  8. return true → 角色获得额外行动
```

### Phase 3：回合重置

```
新回合开始 → 重置循环 (0x44AF70):
  ↓ 对每个 i=0~249:
  call 0x4061F9 → ecx = TacticalUnit*
  [ecx+0x23] = 0
  call 0x406690(unit, 0x06)
  movzx eax, [ebp-0x24]          ; 取循环计数器
  jmp 0x4D3600                    ; ★ Hook 3
  ↓
Code Cave 段4:
  [ecx+0x24] = 0                 ; ★ 清零大杀四方计数器
  movzx eax, [ebp-0x24]
  [eax+0x508B00] = 0             ; 原始逻辑：重置二次行动状态
  jmp 0x44AF97                   ; 回到主循环
```

---

## 关键数据结构

| 地址/偏移 | 说明 |
|-----------|------|
| `unit[0x24]` | 1 字节，bit7=再动触发标志，bit6~0=已用次数 |
| `0x4927F0 + 0x0C` | 物理攻击方 TacticalUnit 指针 |
| `0x497AF8 + 0x08` | 策略施法者 TacticalUnit 指针 |
| `0x508B00[i]` | 二次行动状态数组（与本特技独立，桥接函数中检查） |

---

## 与 二次行动 的共存

桥接函数 `0x4D3550` 设计为**顺序执行**（非 if-else）：

1. 先检查 `0x508B00[i] == 0` → 尝试触发**二次行动**
2. 无论二次行动成功与否，**都会继续尝试大杀四方**
3. 两个特技互不抢占

这意味着拥有两个特技的角色：可以在"攻击 → 二次行动 → 击杀 → 大杀四方再动"的链条中连续行动。

---

## 调试记录与注意事项

### 已解决问题

| 问题 | 根因 | 修复 |
|------|------|------|
| 非二次行动单位 block 在 Hook 4 | `0x412D79 jnz` 检查 `0x508B00≠0` 提前返回 | NOP `0x412D79`，改由桥接函数自行检查 |
| 同时拥有双技能时大杀四方不触发 | 旧桥接为 if-else，二次行动成功就跳过 handler | 改为顺序执行 |
| 策略攻击闪退 | 包装函数统一用 `[ecx+0x0C]`，策略结构该偏移是目标索引 | 创建策略专用包装函数 `0x4D3620`（偏移 `+0x08`） |
| 跨回合计数器不重置 | Hook 3 误放在死区 `0x452B5E`（大段 NOP） | 迁移到正确地址 `0x44AF8F`（回合重置循环内） |

### 关键教训

1. **物理与策略数据结构偏移不同**：`+0x0C` 在物理结构中 = TacticalUnit*，在策略结构中 = 目标索引（BYTE）。策略的 TactUnit 在 `+0x08`
2. **回合重置循环位置**：正确地址是 `0x44AF70`（循环体），Hook 插入点在 `0x44AF8F`（`0x508B00` 重置前）。不要误放在 NOP 死区
3. **`debug_init` 会重新加载磁盘 EXE**：内存中的修改会丢失。每次 `debug_init` 后需要重新写入所有补丁代码
4. **汇编器编码歧义**：`mov ebp, esp` 可用 `8B EC` 或 `89 E5` 两种编码，语义相同但字节不同

---

## 相关文档

- [second-action.md](./second-action.md) — 二次行动机制（共用 try_second_action 流程）
- [combat-data-structure.md](../02-数据结构/combat-data-structure.md) — 物理战斗数据结构
- [strategy-data-structure.md](../02-数据结构/strategy-data-structure.md) — 策略数据结构
- [effect-value.md](./effect-value.md) — 特效值/效果值机制
