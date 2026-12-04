# 物理攻击战斗数据结构 (0x4927F0)

## 概述

`0x4927F0` 是物理攻击过程中所有战斗信息的集中存储区，在游戏代码中经常通过 `MOV ECX, 0x4927F0` 指令访问，然后通过各种偏移来读取或写入战斗数据。

**⭐ 此结构是两种编号体系的汇聚枢纽**：头部同时存储了**战场编号**（+0x00/+0x01）和 **Data号**（+0x04），并提供了两种指针（+0x08=角色数据指针, +0x0C=战术单位指针），是补丁代码中实现"从一种编号找到另一种编号"的关键桥梁。

> 关于两种编号体系的完整说明，参见 [unit-structure.md — 两种编号体系](./unit-structure.md#两种编号体系-)。

## 数据结构详解

### 头部区域 (0x4927F0 - 0x4927FF)

> 头部是 **两种编号体系交汇的核心**，同时存放战场编号和 Data号，以及对应的两种指针。

| 偏移 | 大小 | 类型 | 名称 | 说明 |
|------|------|------|------|------|
| `+0x00` | 1字节 | BYTE | ATTACKER_BATTLE_ID | 攻击方的**战场编号**<br>范围: 00-0E(我军), 0F-22(友军), 23-72(敌军) |
| `+0x01` | 1字节 | BYTE | CURRENT_TARGET_BATTLE_ID | 当前被攻击方的**战场编号** |
| `+0x04` | 4字节 | DWORD | ATTACKER_DATA_ID | 攻击方的**Data号**（永久角色编号）<br>512人数据: 000-1FF<br>1024人数据: 000-3FF |
| `+0x08` | 4字节 | DWORD | ATTACKER_DATA_ADDR | 攻击方角色数据指针<br>等同于 `0x484002(ATTACKER_DATA_ID)` |
| `+0x0C` | 4字节 | DWORD | ATTACKER_TACTICAL_ADDR | 攻击方战术单位指针<br>等同于 `0x4061F9(ATTACKER_BATTLE_ID)` |

### 受攻击武将列表区域

| 偏移 | 大小 | 类型 | 名称 | 说明 |
|------|------|------|------|------|
| `+0x10` | 0x74字节 | BYTE[0x73] | TARGET_BATTLE_ID_ARRAY | 所有被攻击武将的战场编号数组<br>含穿透攻击中其他受影响武将 |

### 伤害值区域

| 偏移 | 大小 | 类型 | 名称 | 说明 |
|------|------|------|------|------|
| `+0x84` | 0x1CC字节 | DWORD[0x73] | HP_DAMAGE_ARRAY | 全体被攻击武将按顺序存放HP伤害值 |
| `+0x254` | 0x1CC字节 | DWORD[0x73] | MP_DAMAGE_ARRAY | 全体被攻击武将按顺序存放MP伤害值 |

### 穿透攻击与经验区域

| 偏移 | 大小 | 类型 | 名称 | 说明 |
|------|------|------|------|------|
| `+0x424` | 1字节 | BYTE | PIERCE_RANGE | 穿透范围 |
| `+0x425` | 1字节 | BYTE | TARGET_X | 当前被攻击武将X坐标 |
| `+0x426` | 1字节 | BYTE | TARGET_Y | 当前被攻击武将Y坐标 |
| `+0x428` | 4字节 | DWORD | PERSONAL_EXP | 攻击者获得的个人经验值 |
| `+0x42C` | 4字节 | DWORD | WEAPON_EXP | 攻击者获得的武器经验值 |
| `+0x430` | 0x1CC字节 | DWORD[0x73] | ARMOR_EXP_ARRAY | 全体被攻击武将获得的防具经验值 |

### 战斗状态与特效区域

| 偏移 | 大小 | 类型 | 名称 | 说明 |
|------|------|------|------|------|
| `+0x600` | - | - | AI_ATTACK_FLAG | 是否AI攻击 |
| `+0x604` | 4字节 | DWORD | CRITICAL_HIT_FLAG | 是否发生暴击 (0=无, 非0=是) |
| `+0x608` | 1字节 | BYTE | DOUBLE_ATTACK_FLAG | 是否连击 (0=无, 非0=是) |
| `+0x60C` | 4字节 | DWORD | SHAKE_X | 挨打动作播放时位移抖动的横坐标 |
| `+0x610` | 4字节 | DWORD | SHAKE_Y | 挨打动作播放时位移抖动的纵坐标 |
| `+0x614` | 4字节 | DWORD | COUNTER_ATTACK_FLAG | 反击以及反击后反击的标志<br>通常也通过0x492E04访问 |

## 使用示例

### 获取攻击者数据指针

```asm
mov ecx, 0x4927F0         ; ECX = 战斗数据基址
mov ecx, [ecx + 0x08]    ; ECX = CharacterData*
```

### 获取攻击者战术单位指针

```asm
mov ecx, 0x4927F0
mov ecx, [ecx + 0x0C]    ; ECX = TacticalUnit*
```

### 调用点代码中访问

在 [physical-attack.md](../03-机制详解/physical-attack.md) 中提到的0x43DADA函数：
```asm
0x43DB53: mov ecx, 0x4927F0    ; 设置战斗数据基址
0x43DB58: call 0x4064F1        ; 写入战斗数据
```

## 注意事项

1. **数组大小**：所有与被攻击武将相关的数组大小都是 0x73 (115)，支持最多115个单位
2. **坐标对齐**：+0x425和+0x426是连续的两个字节，可作为WORD读取
3. **攻击者信息**：+0x08和+0x0C存储的是指针，可直接用于特技判定系统
4. **常用别名**：0x492E04是0x4927F0 + 0x614的别名，用于快速访问反击标志

## 相关文档

- [unit-structure.md](./unit-structure.md) - 了解CharacterData和TacticalUnit的详细结构
- [physical-attack.md](../03-机制详解/physical-attack.md) - 物理攻击流程详解
- [dispatcher-function.md](../01-核心引擎/dispatcher-function.md) - 特技判定中如何使用这些数据

## 补充：完整字段

| 地址 | 名称 | 说明 |
|------|------|------|
| 4927F0+604 (492DF4) | CRITICAL_HIT_FLAG | 暴击标志 (DWORD) |
| 4927F0+608 (492DF8) | DOUBLE_ATTACK_FLAG | 连击标志 (BYTE) |
| 4927F0+614 (492E04) | COUNTER_ATTACK_FLAG | 反击标志 (DWORD) — 通常用492E04访问 |