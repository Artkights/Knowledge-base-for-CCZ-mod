# 洗隋6.4 法术同仇 type=2 执行链与修复证据（2026-11-27）

> 本页是可复核的原始观测归档，不是结论摘要。结论实体见 `6.4/data/mechanisms/tongchou-type2-chain.json` 与 `6.4/data/patches/tongchou-type2-fix.json`。

## 1. 样本身份

| 项 | 值 |
|---|---|
| 画像 | `profile.ccz64.xisui.tongchou-baseline` |
| ImageBase | `0x00400000` |
| 机器 | `x86-pe32` |
| 基线样本 | `基底/洗隋/Ekd5_1.exe`（修复前备份） |
| 基线 SHA256 | `ABAFA1028AB177C8A561D56B548F0EECCF469753F241A460D6202FE636B0989F` |
| 基线文件长度 | 1145856 |
| 目标样本 SHA256 | `9531425E4F0B74EB274B00154F3B083A27C3256A8924856D981F7B7C381E7235` |
| Data.e5 SHA256 | `EC884CD967C62DDC54BA58B14CD8500B20FB1814CC467B9CC5A92270091E91CF` |

同目录另有 `基底/洗隋/Ekd5.exe`，长度 1162240、SHA256 `91121D4B5F7FBB987475943A590B76308C0DDB8B6BCD17C218EEDC6568CE2AD8`，与本画像不是同一二进制；其 `0x438E78` 收集器仍是原生两圈版本，不可混用。

## 2. 站点原字节与目标字节

| 站点 | 地址 | 长度 | 原字节 | 目标字节 |
|---|---|---:|---|---|
| 施法跳板 | `0x0042E449` | 6 | `E9 92 C3 FE FF 90` | `E9 82 00 00 00 90` |
| 计数门跳板 | `0x0042E42D` | 11 | `8B 15 D4 16 49 00 38 42 23 73 31` | `E9 2E 01 00 00 90 90 90 90 90 90` |
| 计数+1跳板 | `0x0042E460` | 9 | `8B 15 D4 16 49 00 FE 42 23` | `E9 3B 01 00 00 90 90 90 90` |
| 清零跳板 | `0x0044AF6A` | 6 | `C6 45 DC 00 EB 03` | `E9 51 36 FE FF 90` |
| C 门跳板 | `0x0042E34A` | 34 | `A1 FC 27 49 00 85 C0 0F 84 1D 01 00 00 A3 E8 16 49 00 89 C1 E8 AD 83 FD FF 83 F8 01 0F 84 08 01 00 00` | `E9 31 03 00 00 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90` |

## 3. 洞内代码

### 施法洞 `0x0042E4D0`（108 字节）

```asm
0042E4D0  8b 05 d8 16 49 00          mov eax, dword ptr [0x4916d8]
0042E4D6  6b c0 61                   imul eax, eax, 0x61
0042E4D9  05 77 3e 4a 00             add eax, 0x4a3e77
0042E4DE  0f b6 40 0c                movzx eax, byte ptr [eax + 0xc]
0042E4E2  8b 0d e8 16 49 00          mov ecx, dword ptr [0x4916e8]
0042E4E8  0f b6 51 04                movzx edx, byte ptr [ecx + 4]
0042E4EC  52                         push edx
0042E4ED  ff 35 d4 16 49 00          push dword ptr [0x4916d4]
0042E4F3  e8 38 46 fe ff             call 0x412b30
0042E4F8  85 c0                      test eax, eax
0042E4FA  74 3b                      je 0x42e537
0042E4FC  8b 0d d4 16 49 00          mov ecx, dword ptr [0x4916d4]
0042E502  0f b6 49 04                movzx ecx, byte ptr [ecx + 4]
0042E506  e8 ee 7c fd ff             call 0x4061f9
0042E50B  ff 35 d8 16 49 00          push dword ptr [0x4916d8]
0042E511  51                         push ecx
0042E512  e8 df 95 fe ff             call 0x417af6
0042E517  85 c0                      test eax, eax
0042E519  74 1c                      je 0x42e537
0042E51B  ff 35 d8 16 49 00          push dword ptr [0x4916d8]
0042E521  ff 35 d4 16 49 00          push dword ptr [0x4916d4]
0042E527  ff 35 e8 16 49 00          push dword ptr [0x4916e8]
0042E52D  e8 9a e9 fe ff             call 0x41cecc
0042E532  e9 29 ff ff ff             jmp 0x42e460
0042E537  e9 2d ff ff ff             jmp 0x42e469
```

### C 门洞 `0x0042E680`（57 字节）

```asm
0042E680  0f b6 0d c8 16 49 00       movzx ecx, byte ptr [0x4916c8]
0042E687  e8 6d 7b fd ff             call 0x4061f9
0042E68C  85 c9                      test ecx, ecx
0042E68E  74 24                      je 0x42e6b4
0042E690  89 0d e8 16 49 00          mov dword ptr [0x4916e8], ecx
0042E696  e8 75 80 fd ff             call 0x406710
0042E69B  83 f8 01                   cmp eax, 1
0042E69E  74 14                      je 0x42e6b4
0042E6A0  8b 0d e8 16 49 00          mov ecx, dword ptr [0x4916e8]
0042E6A6  e8 55 ce fe ff             call 0x41b500
0042E6AB  85 c0                      test eax, eax
0042E6AD  74 05                      je 0x42e6b4
0042E6AF  e9 b8 fc ff ff             jmp 0x42e36c
0042E6B4  e9 bb fd ff ff             jmp 0x42e474
```

### 计数门洞 `0x0042E560`（27 字节）

```asm
0042E560  8b 15 d4 16 49 00          mov edx, dword ptr [0x4916d4]
0042E566  0f b6 52 04                movzx edx, byte ptr [edx + 4]
0042E56A  38 82 00 02 52 00          cmp byte ptr [edx + 0x520200], al
0042E570  0f 83 f3 fe ff ff          jae 0x42e469
0042E576  e9 bd fe ff ff             jmp 0x42e438
```

### 计数+1洞 `0x0042E5A0`（21 字节）

```asm
0042E5A0  8b 15 d4 16 49 00          mov edx, dword ptr [0x4916d4]
0042E5A6  0f b6 52 04                movzx edx, byte ptr [edx + 4]
0042E5AA  fe 82 00 02 52 00          inc byte ptr [edx + 0x520200]
0042E5B0  e9 b4 fe ff ff             jmp 0x42e469
```

### 清零洞 `0x0042E5C0`（26 字节）

```asm
0042E5C0  60                         pushal
0042E5C1  31 c0                      xor eax, eax
0042E5C3  b9 40 00 00 00             mov ecx, 0x40
0042E5C8  bf 00 02 52 00             mov edi, 0x520200
0042E5CD  fc                         cld
0042E5CE  f3 ab                      rep stosd dword ptr es:[edi], eax
0042E5D0  61                         popal
0042E5D1  c6 45 dc 00                mov byte ptr [ebp - 0x24], 0
0042E5D5  e9 99 c9 01 00             jmp 0x44af73
```

## 4. 收集器包装的原生/改写差异

`0x00438E78` 原生两圈、`i>=1` 都交换；洗隋把循环上界改成 3 并把交换条件收窄为 `i==1`：

| 位置 | 原版字节 | 现状字节 | 含义 |
|---|---|---|---|
| `0x00438E86` | `3C 02` | `3C 03` | 循环由 0..1 扩到 0..2 |
| `0x00438E8D` | `85 C0` | `3C 01` | 交换条件由 `i!=0` 收窄为 `i==1` |

`0x00438E96` 的 `xchg dword ptr [ebp+8], ecx` 会永久改写栈参数。因此 `i==1` 交换之后，`i==2`（type=2）拿到的 `[ebp+8]` 已经是**目标单位**，而不是调用方压入的攻击者单位。这是判断 A 门语义的唯一依据。

## 5. 关键函数 ABI（静态复核）

| 地址 | 输入 | 输出 | 语义 |
|---|---|---|---|
| `0x00406710` | ecx=单位 | eax=1 我方 / 0 敌方 / 2 特殊 | 读 `[ecx+5]` 经 `0x0040672D` 表 `01 01 00 00 02 01 01` 映射 |
| `0x0043FF54` | ecx=单位 | eax=1/0 | 仅 `[ecx+5]==0` 返回 1；其余返回 0 |
| `0x00418C90` | ecx=单位 | eax=`[ecx+0x0C]` | 单字节字段读取 |
| `0x004061F9` | ecx=槽号 | ecx=单位指针 | `0x004A7B20 + 槽*0x30` |
| `0x0041B500` | ecx=单位 | eax=`[ecx+0x10]` | HP；0 表示不可用 |
| `0x004198BE` | edx=特效表基址，eax=单位 DataID，栈=行号、模式 | eax=行 `byte[7]`；0=未命中 | 特效行三槽匹配 |
| `0x00412B30` | eax=射程码，栈=施法者、目标槽 | al=1/0（ret 8） | 射程模板判定 |
| `0x00417AF6` | 栈=单位、策略号 | eax=1/0（ret 8） | 引擎自身施法前置判定 |
| `0x0041CECC` | 栈=策略号、施法者、目标单位 | —（ret 0xC） | 策略执行本体，不自增计数 |

`0x00438EE2` 的 `cmp cl, 2 / jae` 因 `0x0043FF54` 只可能返回 0 或 1 而恒不成立，`0x003C..0x00FA` 分支是死代码；候选扫描恒为槽 `0..0x3B`。

## 6. 运行时观测（探针装机，战场内）

单位槽基址 `0x004A7B20`，步长 `0x30`。观测时的非空槽：

| 槽 | DataID | 阵营 | 坐标 | HP | `+0x0C` |
|---:|---|---|---|---:|---|
| 0 | `0x0002` | 0 | (8,8) | 167 | `0x02` |
| 1 | `0x0011` | 0 | (29,8) | 176 | `0x02` |
| 2 | `0x0012` | 0 | (14,8) | 160 | `0x02` |
| 60 | `0x0017` | 2 | (8,6) | 176 | `0x02` |
| 61 | `0x01AA` | 2 | (9,5) | 123 | `0x02` |
| 74 | `0x0200` | 2 | (16,8) | 103 | `0x02` |

活动特效表指针 `[0x00500C3B] = 0x00508998`，故 A 行（`0xA3`）落在 `0x00508EB0`、B 行（`0xA4`）落在 `0x00508EB8`：

| 行 | 地址 | 运行期字节 | 名单 | `byte[6]` | `byte[7]` |
|---|---|---|---|---|---|
| A `0xA3` | `0x00508EB0` | `02 00 00 04 00 04 FF 21` | `0x0002`、空、空 | `0xFF` | `0x21` |
| B `0xA4` | `0x00508EB8` | `02 00 00 04 00 04 FF 02` | `0x0002`、空、空 | `0xFF` | `0x02` |

A 行 `byte[7]` 被写入 `[0x004916D8]`，是**策略号**（`0x21`=33 毒烟）；B 行 `byte[7]` 留在 `eax`，在 `0x0042E42D` 处作为**次数上限**参与比较。

`[0x00505FDC] = 0`：该标志非 0 时 `0x00438ED3` 会让收集器直接退出，也会让 `0x0043AB25` 跳过自动选目标链路。

## 7. 未完成的验证

- 本页所有字节与反汇编为**静态复核**，运行时仅完成“模块已加载且 8 个探针站点字节匹配”的装机核验。
- **未取得**“普通友军攻击且敌人不反击时是否追加策略”的实机读数，因此修复效果不得表述为已验收。
- 探针桩位与计数地址见 `6.4/data/patches/tongchou-type2-fix.json` 的 `probePlan` 字段，仅用于下一步判定。
