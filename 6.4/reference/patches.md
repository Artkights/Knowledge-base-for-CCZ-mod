# 6.4 Hook、补丁与定位器

<!-- GENERATED: tools/build_reference.py; DO NOT EDIT -->

结构化事实来源：`6.4/data/patches/tongchou-type2-fix.json`

## 同仇 type=2：真实射程、专用次数与目标来源改造

ID: `patch.64.tongchou.real-range-and-count`；类型: `hook`；画像: `profile.ccz64.xisui.tongchou-baseline`；状态: `candidate`；证据: `static-verified`

> 历史候选：用于查询、逆向和迁移设计。若站点缺少 `expectedBytes` 或完整指令边界，不得自动写入。

| 地址 | 原字节 | 目标字节 | 写入方式 | 长度 | 完整指令边界 |
|---|---|---|---|---:|---|
| `0x0042E449` (va) | `E9 92 C3 FE FF 90` | `E9 82 00 00 00 90` | instruction-prefix-terminal-transfer | 6 | True |
| `0x0042E42D` (va) | `8B 15 D4 16 49 00 38 42 23 73 31` | `E9 2E 01 00 00 90 90 90 90 90 90` | instruction-prefix-terminal-transfer | 11 | True |
| `0x0042E460` (va) | `8B 15 D4 16 49 00 FE 42 23` | `E9 3B 01 00 00 90 90 90 90` | instruction-prefix-terminal-transfer | 9 | True |
| `0x0044AF6A` (va) | `C6 45 DC 00 EB 03` | `E9 51 36 FE FF 90` | instruction-prefix-terminal-transfer | 6 | True |
| `0x0042E34A` (va) | `A1 FC 27 49 00 85 C0 0F 84 1D 01 00 00 A3 E8 16 49 00 89 C1 E8 AD 83 FD FF 83 F8 01 0F 84 08 01 00 00` | `E9 31 03 00 00 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90` | instruction-prefix-terminal-transfer | 34 | True |
| `0x0042E4D0` (va) | `90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90` | `8B 05 D8 16 49 00 6B C0 61 05 77 3E 4A 00 0F B6 40 0C 8B 0D E8 16 49 00 0F B6 51 04 52 FF 35 D4 16 49 00 E8 38 46 FE FF 85 C0 74 3B 8B 0D D4 16 49 00 0F B6 49 04 E8 EE 7C FD FF FF 35 D8 16 49 00 51 E8 DF 95 FE FF 85 C0 74 1C FF 35 D8 16 49 00 FF 35 D4 16 49 00 FF 35 E8 16 49 00 E8 9A E9 FE FF E9 29 FF FF FF E9 2D FF FF FF` | function-entry-prefix | 108 | True |
| `0x0042E680` (va) | `90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90` | `0F B6 0D C8 16 49 00 E8 6D 7B FD FF 85 C9 74 24 89 0D E8 16 49 00 E8 75 80 FD FF 83 F8 01 74 14 8B 0D E8 16 49 00 E8 55 CE FE FF 85 C0 74 05 E9 B8 FC FF FF E9 BB FD FF FF` | function-entry-prefix | 57 | True |
| `0x0042E560` (va) | `90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90` | `8B 15 D4 16 49 00 0F B6 52 04 38 82 00 02 52 00 0F 83 F3 FE FF FF E9 BD FE FF FF` | function-entry-prefix | 27 | True |
| `0x0042E5A0` (va) | `90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90` | `8B 15 D4 16 49 00 0F B6 52 04 FE 82 00 02 52 00 E9 B4 FE FF FF` | function-entry-prefix | 21 | True |
| `0x0042E5C0` (va) | `90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90` | `60 31 C0 B9 40 00 00 00 BF 00 02 52 00 FC F3 AB 61 C6 45 DC 00 E9 99 C9 01 00` | function-entry-prefix | 26 | True |

ABI: 洞内沿用引擎既有约定：0x00412B30(ret 8)、0x00417AF6(ret 8)、0x0041CECC(ret 0xC)；洞内不改动 ebp 帧

桩入口: `0x0042E4D0`

返回: `成功后经 0x0042E460 计数，再回 0x0042E469 取下一候选；失败直接 0x0042E469`

重定位: `0x0042E4F3 call 0x00412B30 射程判定`；`0x0042E512 call 0x00417AF6 施法前置`；`0x0042E52D call 0x0041CECC 策略执行`；`0x0042E560 计数门洞 -> 0x0042E438`；`0x0042E5A0 计数 +1 洞 -> 0x0042E469`；`0x0042E5C0 清零洞 -> 0x0044AF73`；`0x0042E680 C 门洞 -> 0x0042E36C`
