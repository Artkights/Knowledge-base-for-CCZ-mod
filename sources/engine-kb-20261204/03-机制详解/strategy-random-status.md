# 策略附带随机异常状态 — 注入补丁解析

## 概述

本补丁实现了一个新特技：持有该特技的角色在**策略攻击**命中并造成伤害后，有一定概率使**所有受击目标**陷入**随机异常状态**（中毒/麻痹/禁咒/混乱之一），概率由特技的**特效值**控制（如特效值=50则50%触发）。

| 属性 | 值 |
|------|-----|
| 个人特效号 | `0xC0` (192) |
| 装备特效号 | `0x00` (不可通过装备获取) |
| 注入点 | `0x4259AF` |
| Code Cave | `0x41A627` |
| 兼容性 | 与策略偷钱补丁兼容（注入点在其之前） |
| 当前版本 | v2（多目标遍历） |

## 版本历史

| 版本 | 变更 | 状态 |
|------|------|------|
| v1 | 仅对首目标生效，`push/pop` 传递效果值，`ja` 概率判定 | ⚠️ 已废弃 |
| v2 | 遍历所有目标，`mov edi, eax` 保存效果值，`jae` 修正概率 | ✅ 当前 |

### v1 → v2 变更详述

| 问题 | v1 行为 | v2 修复 |
|------|---------|---------|
| 单目标 | 读取 `[ecx+0x0D]` 首目标编号，其他目标被忽略 | `for(ebx=0; ebx<0x73; ebx++)` 循环遍历 `TARGET_BATTLE_ID_ARRAY[ebx]` 和 `HP_DAMAGE_ARRAY[ebx]` |
| 概率引用 | `push eax` → `pop edx`（隐式依赖 `0x47FB13` 的 `ret 0x04`） | `mov edi, eax`（寄存器直取，与栈解耦） |
| 概率条件 | `cmp eax, edx; ja skip` → 触发条件 `rand <= 效果值`（多 1%） | `cmp eax, edi; jae skip` → 触发条件 `rand < 效果值`（精确） |

## 注入策略

```
策略攻击结算流程
    │
0x4259A7: call 0x41E5C2              ; 策略相关处理
0x4259AC: mov ecx, [ebp-0x04]        ; ecx = 策略数据结构
0x4259AF: ★ jmp 0x41A627             ; → 本补丁注入（替换原 call 0x422F2E）
    │
    └── 0x41A627: Code Cave 逻辑
        ├── 校验策略伤害值 > 0（首目标，快速跳过无伤害情况）
        ├── 调用 0x4101D9 核心引擎（效果值标志=0，获取特效值）
        ├── [循环开始] 遍历 TARGET_BATTLE_ID_ARRAY[i]，遇到 0xFF 退出
        │   ├── 校验 HP_DAMAGE_ARRAY[i] > 0（此目标命中且造成伤害）
        │   ├── 特效值%概率判定 via 0x47FB13 (rand < 效果值 ?)
        │   ├── 随机选择异常状态 (0-3) via 0x47FB13(4)
        │   └── 写入目标 unit[0x1E] 状态字节
        ├── [循环结束] i++, i < 0x73 则继续
        ├── call 0x422F2E（执行原被替换的调用）
        └── jmp 0x4259B4（回到原流程，若策略偷钱已安装则链入）
```

## 关键数据结构

`[ebp-0x04]` 指向策略战斗数据结构（基址 `0x497AF8`，详见 [strategy-data-structure.md](../02-数据结构/strategy-data-structure.md)）：

| 偏移 | 内容 | 对应策略结构字段 |
|------|------|-------------|
| `+0x01` | 施法者战场编号 | `CASTER_BATTLE_ID` |
| `+0x0D + index` | 目标方战场编号 | `TARGET_BATTLE_ID_ARRAY[index]`（0xFF 哨兵终止） |
| `+0x108 + index*4` | 策略伤害值 | `HP_DAMAGE_ARRAY[index]`（DWORD 数组） |

## 多目标遍历模式

### 遍历结构

```asm
xor ebx, ebx                       ; ebx = 循环索引 i = 0
.loop:
    mov ecx, [ebp-0x04]            ; ecx = 策略数据基址
    movzx eax, byte [ecx+ebx+0x0D] ; al = TARGET_BATTLE_ID_ARRAY[i]
    cmp al, 0xFF                   ; 哨兵值 → 退出
    je .loop_end

    cmp dword [ecx+ebx*4+0x108], 1 ; HP_DAMAGE_ARRAY[i] >= 1 ?
    jl .next                        ; 未命中 → 跳过

    ; ... 对此目标执行状态判定 ...

.next:
    inc ebx
    cmp ebx, 0x73                  ; 最多 115 个目标
    jl .loop
.loop_end:
```

### 关键约束

- **索引寄存器**：使用 `ebx`（`push ebx`/`pop ebx` 保护调用者现场）
- **数组大小**：`0x73` (115)，与战场最大单位数一致
- **哨兵值**：`TARGET_BATTLE_ID_ARRAY` 的未使用位置填充 `0xFF`
- **伤害数组**：`HP_DAMAGE_ARRAY` 是 `DWORD[0x73]`，使用 `[ecx+ebx*4+0x108]` 访问（`ebx*4` 缩放因子）

### 寄存器保护

v2 在进入循环前保存 `ebx` 和 `edi`：

```asm
push ebx         ; 保护调用者 ebx
push edi         ; 保护调用者 edi
mov edi, eax     ; edi = 效果值（寄存器保存，与栈解耦）
; ... 循环 ...
pop edi          ; 恢复
pop ebx          ; 恢复
```

## 异常状态位编码

状态写入 `unit[0x1E]`，使用位掩码：

| 状态 | rand(4) 索引 | 掩码 | 位 |
|------|-------------|------|-----|
| 中毒 | 0 | `0xC0` | bit 6-7 |
| 麻痹 | 1 | `0x30` | bit 4-5 |
| 禁咒 | 2 | `0x0C` | bit 2-3 |
| 混乱 | 3 | `0x03` | bit 0-1 |

写入前先 `mov dl, [ecx+0x1E]` 读取当前状态字节，再用 `or dl, mask` 叠加，不覆盖已有状态。

## Code Cave 反汇编 (v2)

```asm
; === 头部校验 ===
0x41A627: mov ecx, [ebp-0x04]             ; ECX = 策略数据结构
0x41A62A: cmp dword [ecx+0x108], 1        ; 首目标伤害 >= 1?（快速跳过）
0x41A631: jl .trampoline                   ; 无伤害 → 跳过

; === 核心引擎判定 ===
0x41A637: movzx ecx, byte [ecx+0x01]      ; 施法者战场编号
0x41A63B: call 0x4061F9                   ; → 战术单位指针
0x41A640: push 0x00                       ; 效果值标志 = 0
0x41A642: push 0x01                       ; 叠加标志 = 1（不可叠加）
0x41A644: push 0x00                       ; 装备特效号 = 0x00
0x41A646: push 0xC0                       ; 个人特效号 = 0xC0
0x41A64B: call 0x4101D9                   ; → 核心引擎 EAX = 效果值
0x41A650: test eax, eax
0x41A652: jz .trampoline                  ; EAX=0 → 无特技

; === 循环初始化 ===
0x41A658: push ebx                        ; 保护调用者 ebx
0x41A659: push edi                        ; 保护调用者 edi
0x41A65A: mov edi, eax                    ; ★ EDI = 效果值（寄存器保存）
0x41A65C: xor ebx, ebx                    ; EBX = 循环索引 = 0

; === 遍历循环 ===
.loop:
0x41A65E: mov ecx, [ebp-0x04]             ; ECX = 策略数据基址
0x41A661: movzx eax, byte [ecx+ebx+0x0D] ; AL = TARGET_ARRAY[ebx]
0x41A666: cmp al, 0xFF                    ; 哨兵值?
0x41A668: je .loop_end                     ; 结束遍历

0x41A66A: cmp dword [ecx+ebx*4+0x108], 1 ; HP_DAMAGE[ebx] >= 1?
0x41A672: jl .next                         ; 未命中 → 下一个

; === 概率判定 ===
0x41A674: push 0x64                       ; 上限 = 100
0x41A676: call 0x47FB13                   ; → EAX = rand(0, 99)
0x41A67B: cmp eax, edi                    ; rand < 效果值 ?
0x41A67D: jae .next                        ; ★ 大于等于 → 不触发

; === 随机选择状态 ===
0x41A67F: mov ecx, [ebp-0x04]             ; ECX = 策略数据基址
0x41A682: movzx ecx, byte [ecx+ebx+0x0D] ; ECX = 目标战场编号
0x41A687: call 0x4061F9                   ; → 目标战术单位指针
0x41A68C: push 0x04                       ; 上限 = 4
0x41A68E: call 0x47FB13                   ; → EAX = rand(0, 3)
0x41A693: mov dl, [ecx+0x1E]              ; 读取当前状态字节

; === 状态位写入（按 rand 结果分支）===
0x41A696: cmp eax, 0
0x41A699: jz .poison
0x41A69B: cmp eax, 1
0x41A69E: jz .paralysis
0x41A6A0: cmp eax, 2
0x41A6A3: jz .silence
.confuse:
0x41A6A5: or dl, 0x03                     ; 混乱 (bit 0-1)
0x41A6A8: jmp .write
.poison:
0x41A6AA: or dl, 0xC0                     ; 中毒 (bit 6-7)
0x41A6AD: jmp .write
.paralysis:
0x41A6AF: or dl, 0x30                     ; 麻痹 (bit 4-5)
0x41A6B2: jmp .write
.silence:
0x41A6B4: or dl, 0x0C                     ; 禁咒 (bit 2-3)
.write:
0x41A6B7: mov [ecx+0x1E], dl              ; 写入状态字节

; === 循环控制 ===
.next:
0x41A6BA: inc ebx                          ; i++
0x41A6BB: cmp ebx, 0x73                   ; i < 115?
0x41A6BE: jl .loop

.loop_end:
0x41A6C0: pop edi                          ; 恢复调用者 edi
0x41A6C1: pop ebx                          ; 恢复调用者 ebx

; === Trampoline 返回 ===
.trampoline:
0x41A6C2: mov ecx, [ebp-0x04]             ; 恢复 ECX
0x41A6C5: call 0x422F2E                   ; 执行原被替换的调用
0x41A6CA: jmp 0x4259B4                    ; 回到原流程
```

## 配置说明

| 配置项 | 偏移 | 默认值 |
|--------|------|--------|
| 装备特效号 | 补丁中 `0x41A645` | `00` |
| 个人特效号 | 补丁中 `0x41A647` | `C0` |

## 已知陷阱 ⚠️

### Code Cave 偏移量计算陷阱

在 v2 开发过程中，`0x41A687` 处的 `call 0x4061F9` 偏移量计算出现错误：

```
错误: E8 6D BB FF FF → call 0x4161F9  (高字节 FF 应为 FE)
正确: E8 6D BB FE FF → call 0x4061F9
```

**根因**：当 `call` 地址与目标函数距离超过 `0x8000` 时，偏移量的第 3 字节（小端序的第 2 字节）会进位。在此案例中，手动计算时将 `0xFFFEBB6D` 误写为 `0xFFFFBB6D`（差 `0x10000`），导致调用了完全错误的函数地址，游戏闪退。

**预防措施**：
1. 所有手工计算的 `call`/`jmp` 偏移量**必须通过 MCP 汇编器 `assemble` 或独立反汇编验证**
2. 优先使用汇编器的 `write_to_memory` 直接写入，而非手工编码字节
3. 补丁加载后，在 x64dbg 中逐条检查所有分支的目标地址

## 合规审查记录

本补丁已完成与 [code_caves_and_safe_patching.md](../01-核心引擎/code_caves_and_safe_patching.md) 的逐条对照：

| 检查项 | 状态 | 备注 |
|--------|------|------|
| 注入点选择 | ✅ | 0x4259AF 替换 5字节 call，与原流程兼容 |
| 指令长度匹配 | ✅ | 5字节 jmp 替换 5字节 call |
| 相对跳转范围 | ✅ | 所有 jmp/call通过 MCP 汇编器+独立反汇编双重验证 |
| 寄存器使用 | ✅ | ebx/edi 通过 push/pop 保护；效果值用 edi 保存与栈解耦 |
| 堆栈平衡 | ✅ | 0x47FB13 确认 ret 0x04；0x4101D9 确认 ret 0x10 |
| 代码洞选择 | ✅ | 0x41A627~0x41A6CE (168字节)，后续大量 NOP 可用 |
| 偏移量验证 | ✅ | 全量 call/jmp 偏移通过 x64dbg 在线反汇编验证（v2 修复后） |
| Trampoline 模式 | ✅ | 原 call 0x422F2E 在 0x41A6C5 恢复 |
| 回跳点安全 | ✅ | jmp 0x4259B4 与原策略偷钱跳转共存 |

## 相关文档

- [随机状态攻击](./random-status-attack.md) — 物理攻击版本的类似机制
- [属性下降效果](./attribute-reduction-on-hit.md) — 同源的内联桩架构
- [策略数据结构](../02-数据结构/strategy-data-structure.md) — 策略数据结构详解（含多目标遍历模式）
- [特效值机制](./effect-value.md) — 效果值传递路径、概率判定模板、噬心毒咒案例
- [函数速查表](../04-函数速查/function-index.md) — 相关函数地址
- [Code Cave 规范](../01-核心引擎/code_caves_and_safe_patching.md) — 注入式补丁书写规范
- [补丁注入文件格式](../05-教程指南/injection-format.md) — 书写与加载注入补丁的格式规范
