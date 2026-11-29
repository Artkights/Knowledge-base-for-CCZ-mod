# 6.4 函数与入口

<!-- GENERATED: tools/build_reference.py; DO NOT EDIT -->

结构化事实来源：`6.4/data/functions/effect-range-binding-functions.json`、`6.4/data/functions/engine-effect-assignment.json`、`6.4/data/functions/reclassified-64.json`、`6.4/data/functions/strategy-and-range-functions.json`、`6.4/data/functions/tongchou-type2-functions.json`

| 函数 | 地址 | 调用约定/输入 | 返回 | 含义 | 状态/证据 |
|---|---|---|---|---|---|
| `fn.64.effect-group-query.9112` 特效组查询（基础号+项数） | `0x0043C794` (va) | cdecl；ECX 由 0x4079DA 使用，栈参 (base, flag, count); [ebp+8]=起始特效号, [ebp+0xC]=标志, [ebp+0x10]=项数 | EAX=1 命中 / 0 未命中（ECX 同步） | 先 0x4079DA(unit, base) 判断是否存在；存在且 flag==0 时再 0x407AF2(unit, base, count) 组扫描。6.4 的穿透加载器以 (0x33,0,5)、范围解析以 (0x32,0,5) 调用，是 6.4 版穿透/远距的入口。 | `candidate` / `static-verified` |
| `fn.64.effect-presence.9112` 单特效存在性判定 | `0x004079DA` (va) | thiscall；ECX=单位指针，栈参 (paramID); ECX=单位指针, [ebp+8]=参数号 | EAX≠0 表示拥有 | 被 0x43C794、0x43F8C0（0x4079DA(unit,0x32) 与 (unit,0)）反复调用；是 6.4 判断远距/穿透候选是否生效的原子桩。 | `candidate` / `static-verified` |
| `fn.64.pierce-loader.9112` 穿透加载器（含穿透攻击替换） | `0x0040782D` (va) | thiscall；ECX=单位指针，无栈参; ECX=单位指针 | AL=穿透范围码 | 0x505FDC≠0 返回 0；0x500E9A==2 且 0x484E27 命中返回其值；否则 0x43C794(unit,0x33,0,5) 查穿透攻击，非 0 直接作为穿透范围码（替换）；未命中按单位类型查 0x407881 表。 | `candidate` / `static-verified` |
| `fn.64.state-range-remap.9112` 状态类型→状态范围重映射 | `0x0040CCCC` (va) | cdecl；4 个栈参，前两个为输出槽; [ebp+8]=范围(出), [ebp+0xC]=标志(出), [ebp+0x10]=单位, [ebp+0x14]=类型码 | EAX=范围, EDX=替换标志 | 特效 0x7D（或 0x42108C）命中时：类型 9/0x0A→范围 0x0B、类型 7/0x0D→范围 0x0C；特效 0x7E 命中且类型 2/3/4→0x0C；特效 0x83 命中且类型≥0x0E 时范围至少 0x0C。命中即置标志 1（替换）。由 0x43F839 在范围解析内调用。 | `candidate` / `static-verified` |
| `fn.64.xisui.assignment-provider` 洗隋6.4四参数特效渠道提供器 | `0x0041301E` (va) | ECX unit; four stack arguments; ret 0x10; {'ECX': '当前单位', 'ebp+8': '个人/兵种selector', 'ebp+0C': '装备selector', 'ebp+10': '聚合模式', 'ebp+14': '效果值模式'} | {'EAX': '按调用链聚合后的数值；不能单凭参数将其叫作布尔'} | 从00500C3B取活动表，调用4198BE读取3加1共享N，再经43C794读装备与413009寄存器聚合，随后处理独立专属/套装来源。 | `canonical` / `static-verified` |
| `fn.64.xisui.assignment-reader` 洗隋6.43加1活动特效读取器 | `0x004198BE` (va) | register context plus two stack arguments; ret 8; {'EDX': '活动表基址', 'ECX': '单位上下文', 'AX': '由外层取得的人物匹配token', 'ebp+8': '个人selector', 'ebp+0C': '聚合模式'} | {'EAX': '人物与兵种两来源按模式聚合后的共享N'} | 入口将selector左移3；人物匹配+0/+2/+4，兵种匹配+6；两类命中均读+7。 | `canonical` / `static-verified` |
| `fn.64.xisui.assignment-id-writer` 洗隋6.4活动特效ID分配写入器 | `0x00408811` (va) | one stack argument; ret 4; {'ebp+8': '经426E64解析的配置流；effectId/slotIndex/token'} | 未声明稳定业务返回值 | 40883D校验effectId上界；slot0..2写UInt16人物，slot3只写+6的BYTE兵种；不改+7共享N。 | `canonical` / `static-verified` |
| `fn.64.xisui.job-selector-match` 洗隋6.4兵种匹配与族函数ABI | `0x00422DA8` (va) | two stack arguments; ret 8; {'ebp+8': '槽中兵种ID', 'ebp+0C': '单位详细兵种ID'} | AL=0匹配，AL=1不匹配 | 槽ID>=80拒绝；精确标志开启时比ID，否则按族并要求分配ID<=当前ID；FF自然拒绝。 | `canonical` / `static-verified` |
| `fn.64.script-event-iterate.9112` 剧本事件表遍历（6.4） | `0x0042A058` (va) | cdecl; 全局：0x4AB020、0x49CF68 | 无 | 与 6.5 的 0x42A049 同源，但函数序言为 push ebp; mov ebp,esp; sub esp,0x30，比 6.5 多 0x30 字节栈帧并整体后移 0xF；0x42A049 在 6.4 为 nop 填充。 | `candidate` / `static-verified` |
| `fn.64.strategy-cast-entry.9112` 策略施放入口 | `0x417982` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 施放入口：ECX=上下文，0x40641F(上下文+0xC) 门控；通过后调用 0x4179B2(施放者ID, 参数, 策略ID)，返回 0 时转 0x4527FE。 | `candidate` / `static-verified` |
| `fn.64.strategy-mp-check.9112` 策略 MP 可用性检查 | `0x417af6` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | MP 可用性：先 0x423FE8(unit,4) 判状态位（置位即不可用），再 MP=0x472840(unit) 与 0x417B27(unit, 策略ID) 的成本比较，成本≤MP 返回 1。 | `candidate` / `static-verified` |
| `fn.64.strategy-mp-cost.9112` 策略 MP 成本计算 | `0x417b27` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 策略 MP 成本：record=0x484002(ID)；base=byte[record+0x0E]（0x425AD0）；v=0x44DF49(unit)=0x4101D9(unit,0x2E,0x39,1,0)；v≠0 时 base=base×(100−v)/100。 | `candidate` / `static-verified` |
| `fn.64.strategy-damage.9112` 策略伤害主函数 | `0x43c022` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 策略伤害：门控 0x415EFA（ID 0x46/0x16 例外）→命中 0x43B4B6(…,2)→特殊 ID 0x46 返 HP 差、0x09/0x15 返目标 HP；否则 等级+25 → 智力差/3（保底 0x47FA9E）→×0x4D1840[ID]/100→×0x4D21B0[series(受击方)]/100→属性加成（type0: series 0x40 +0x14（经 0x40BF0C 不可达）、地形∈{2,0x17} +0x0F；type1/3/0x26: 天气>=2 +0x0F；type2: 0x43B4A7==7 +0x0F；ID 0x14 且 0x43B4A7==0xC 伤害×2）→攻方 0x4101D9(0x28,0x38) 增幅、守方 0x4101D9(0x29,0x43) 减伤→0x44904E 防御→0x412CAA 浮动→0x43D3AE 阈值→[+0x14]==0 时 0x40CA68 暴击→上限（ID 0x16 用 MP，否则 HP）。 | `candidate` / `static-verified` |
| `fn.64.strategy-status-value.9112` 状态/能力类策略数值 | `0x43c5df` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 状态/能力类策略：ID−0x26 查 0x43C70E 30 项分类；cat0=目标当前 HP/MP−攻方[+0x10]；cat3=记录+0x0E；cat1/2=0x43F7B8(类型 0x1E) 的百分比×能力/100 +（[−0x10]==1 ? 智力/10+0x28 : 智力/2+0x46）+ 士气>rand(200) 时 rand(0..10)；统一 0x423FA1 减半、0x4131D0 双向增幅、按 +0x10/+0x14 截断。 | `candidate` / `static-verified` |
| `fn.64.strategy-hit-stub.9112` 策略命中桩 | `0x43b6f3` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 策略命中桩：mode=byte[0x4D1720+ID]；0=必败、1=必胜、2=能力曲线（攻守智力+士气）、3/4=跳表 0x43B9F3 特殊分支、≥5=固定命中率（0x64=100）；前置 ID 0x49 且 word[unit]<0xD2 直接 0。 | `candidate` / `static-verified` |
| `fn.64.strategy-hit-curve.9112` 策略命中曲线 | `0x43b50c` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 命中曲线：A≥2D→100；A≥D→90+(A−D)×10/D；A≥D/2→60+(A−D/2)×30/(D/2)；否则 30+max(A−D/3,0)×30/(D/3)。结果<85 且首次未中时扣 10 重判一次（全局 0x505EC8==1 关闭）。 | `candidate` / `static-verified` |
| `fn.64.strategy-exp.9112` 策略经验结算 | `0x420efb` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 策略经验：action+0x54C==0 返回；施放类型 2 固定 +20；否则攻守等级差：攻<守→(差×8+0x20) 上限 200；攻≥守→max(差×4−0x20,10)；命中标记 0x406604(0x492F90) 相等时经验×2。 | `candidate` / `static-verified` |
| `fn.64.strategy-range-dispatch.9112` 策略/穿透范围 12 分支分派 | `0x435ce9` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 策略/穿透范围分派：按范围码走 12 项跳转表 0x435EF8：0→尾、1/2→0x435D10(4 向)、3→0x435D27(8 向)、4/5/7→0x435E01(线段)、6/8→0x435D27、9→0x435E80(斜线)、0x0A→0x40CE50、0x0B→0x40D000；每项落格到 0x4AC748 缓冲，0xFF 终止。 | `candidate` / `static-verified` |
| `fn.64.attack-range-tier-map.9112` 攻击范围等级映射 | `0x41ce8b` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 攻击范围等级映射：0x41CE8B(r, default) 先 0x41CDEE(r) 判定，命中返回 byte[0x41CEAB+r]，否则返回 default（调用方传 1）。33 项表：01 06 03 04 12 13 0C 08 12 1F 0A 00 0D 21 0F 16 11 12 25 0C 0C 16 22 01 20 1D 03 1C 1D 23 1F 03 24；链 0x00→0x01→0x06→0x0C→0x0D→0x21（四向→九宫→没羽→大没羽）。 | `candidate` / `static-verified` |
| `fn.64.attack-range-tier-check.9112` 范围等级拓展特效判定 | `0x41cdee` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 范围等级特效判定：特效值=0x4101D9(unit, r+0x5A, 0x76, 3, 0)（即特效号=r+0x5A）；返回 特效值 & r，非 0 表示拥有该级拓展。三基底同址同字节。 | `candidate` / `static-verified` |
| `fn.64.strategy-animation-tier.9112` 策略演出类型拓展 | `0x401dff` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 策略演出类型拓展：record=0x484002(策略ID)；t=0x418C90(record)=byte[record+0xC]（动画模板）；返回 0x41CE8B(t, 2)，即同一张 0x41CEAB 表也用于策略动画模板升级。 | `candidate` / `static-verified` |
| `fn.64.fatal-range-selector.9112` 必杀范围选择器 | `0x43f8c0` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 必杀范围选择：默认取 byte[record+0xC]（0x4A7510+id×0x10 的必杀记录）；全局 0x4CE7CC==unit 且 0x500E9A==2 时改取 0x41E918(0x500E9B)+0xC；再经 0x4E4000/0x417A35 做范围拓展与在范围内敌人检测；0x423FE8(unit,0x20) 置位返回 −1/0x0B。 | `candidate` / `static-verified` |
| `fn.64.attack-range-wrapper.9112` 攻击/必杀范围包装 | `0x417a35` (va) | thiscall/ECX 或 cdecl，按函数体实际压栈；详见 semantics; 见 semantics | 见 semantics | 攻击/必杀范围包装：al=范围值；若 al==0xFF 先经 0x40658F→0x406610→0x41B782→0x44F9A0 取默认；随后 0x41CE8B(范围值, 1) 返回拓展后的范围等级。 | `candidate` / `static-verified` |
| `fn.64.tongchou.collector-wrapper` 同仇收集器包装（三圈派发） | `0x00438E78` (va) | regparm(1)+stack; ecx=目标槽号（低字节有效）; stack: [esp+4] = 攻击者单位指针; callee cleanup 4 bytes | 无返回值；内部按类型 0/1/2 各调一次 0x00438EB3 | ecx 传目标槽、栈传攻击者单位。i=0 不解引用；i=1 用 0x004061F9 把槽换成单位后 xchg 改写 [ebp+8]；i=2 复用 i=1 交换后的状态，因此 type=2 体内的 [ebp+8] 是目标单位。 | `canonical` / `static-verified` |
| `fn.64.tongchou.collector-body` 同仇候选收集体内层 | `0x00438EB3` (va) | regparm(3)+stack; ecx=槽号, eax=类型 0/1/2; stack: [esp+4] = 本次参与单位指针; callee cleanup 4 bytes | 无返回值；类型 0/1 把命中槽号追加到 0x00500EA5，0xFF 终止 | 先校验 unit(ecx) 存活与 [0x00505FDC]==0，再按 0x0043FF54 选扫描上界，逐槽过滤 [unit+0x0C]==2、跳过 [ebp+8]、按类型查 0x0042E2C8 分派表。 | `canonical` / `static-verified` |
| `fn.64.unit.camp-classifier` 单位阵营归类 | `0x00406710` (va) | regparm(1); ecx=单位指针; callee cleanup 0 bytes | eax：1=我方，0=敌方，2=原始 4 | 读 [ecx+5]，经表 0x0040672D 的 01 01 00 00 02 01 01 映射；原始 3 在 [0x00505F54]!=0 时先加一。 | `canonical` / `static-verified` |
| `fn.64.unit.player-owned-flag` 单位是否玩家直属 | `0x0043FF54` (va) | regparm(1); ecx=单位指针; callee cleanup 0 bytes | eax=1（[ecx+5]==0）或 0 | neg/sbb/inc 组合：仅当 [ecx+5]==0 时结果为 1。 | `canonical` / `static-verified` |
| `fn.64.unit.field-0c` 单位 +0x0C 字节读取 | `0x00418C90` (va) | regparm(1); ecx=单位指针; callee cleanup 0 bytes | eax = [ecx+0x0C]（零扩展） | 单条 movzx 后返回，无副作用。 | `canonical` / `static-verified` |
| `fn.64.effect.row-match` 特效行三槽匹配 | `0x004198BE` (va) | regparm(2)+stack; edx=活动特效表基址, eax=单位 DataID; stack: [esp+4] = 行号, [esp+8] = 匹配模式; callee cleanup 8 bytes | eax = 命中行的 byte[7]；0 表示未命中 | 行基址 = 表 + 行号*8，逐字比较 3 个 word 名单；命中后取 byte[7] 作为效果值，并联合 0x00406610 与 0x00422DA8 做附加判定。 | `canonical` / `static-verified` |
| `fn.64.unit.slot-to-unit` 槽号转单位指针 | `0x004061F9` (va) | regparm(1); ecx=槽号; callee cleanup 0 bytes | ecx = 0x004A7B20 + 槽*0x30 | 线性基址加步长，空槽返回的指针仍需自行判存活。 | `canonical` / `static-verified` |
| `fn.64.unit.hp-read` 单位 HP 读取 | `0x0041B500` (va) | regparm(1); ecx=单位指针; callee cleanup 0 bytes | eax = [ecx+0x10] | dword 读取，无钳制。 | `canonical` / `static-verified` |
| `fn.64.strategy.range-check` 策略射程判定 | `0x00412B30` (va) | stack; eax=射程码; stack: [esp+4] = 施法者单位指针, [esp+8] = 目标槽号; callee cleanup 8 bytes | al = 1 在范围内 / 0 不在 | 按射程码取楔形模板，与施法者坐标和目标坐标做几何比较。 | `canonical` / `static-verified` |
| `fn.64.strategy.cast-precheck` 策略施法前置判定 | `0x00417AF6` (va) | stack; stack: [esp+4] = 单位指针, [esp+8] = 策略号; callee cleanup 8 bytes | eax = 1 可施法 / 0 不可 | 比较单位当前 MP 与策略消耗，并叠加状态类限制。 | `canonical` / `static-verified` |
| `fn.64.strategy.execute` 策略执行本体 | `0x0041CECC` (va) | stack; stack: [esp+4] = 策略号, [esp+8] = 施法者单位指针, [esp+0xC] = 目标单位指针; callee cleanup 12 bytes | 无稳定返回值 | 内部完成射程/前置判定与效果结算；不修改任何计数槽。 | `canonical` / `static-verified` |

## ABI与使用边界

- `fn.64.xisui.assignment-provider`（画像 `profile.ccz64.xisui.9112`）：413070是尾部mov esp,ebp，实际入口41301E；413073 ret10h。
- `fn.64.xisui.assignment-provider`（画像 `profile.ccz64.xisui.9112`）：与6.6读取行宽、个人selector处理不同；不得仅以共同地址认定相同实现。
- `fn.64.xisui.assignment-reader`（画像 `profile.ccz64.xisui.9112`）：419928是退出序列，入口为4198BE。
- `fn.64.xisui.assignment-reader`（画像 `profile.ccz64.xisui.9112`）：原始读取器不以selector255短路；洗隋有效行仅0..179，3890仅0..254，255可能越界，不能作为通用禁用协议。
- `fn.64.xisui.assignment-id-writer`（画像 `profile.ccz64.xisui.9112`）：408839为实际写段，408865为函数尾，不是函数入口或N写入口。
- `fn.64.xisui.job-selector-match`（画像 `profile.ccz64.xisui.9112`）：内部40687C族函数：洗隋cdecl，由调用者清理栈；3890 ret4，由被调清理栈。同地址并不保证相同ABI。
- `fn.64.tongchou.collector-wrapper`（画像 `profile.ccz64.xisui.tongchou-baseline`）：原生版本只有 i=0..1 两圈且 i>=1 都交换；洗隋把 0x00438E86 由 3C 02 改为 3C 03、0x00438E8D 由 85 C0 改为 3C 01。
- `fn.64.tongchou.collector-wrapper`（画像 `profile.ccz64.xisui.tongchou-baseline`）：0x00438E96 的 xchg dword ptr [ebp+8], ecx 是永久改写，判定 type=2 参数必须考虑它。
- `fn.64.tongchou.collector-body`（画像 `profile.ccz64.xisui.tongchou-baseline`）：0x0043FF54 只返回 0/1，故 0x00438EE2 的 cmp cl,2 / jae 恒不成立，0x3C..0xFA 分支是死代码。
- `fn.64.tongchou.collector-body`（画像 `profile.ccz64.xisui.tongchou-baseline`）：类型 2 的分派目标 0x0042E2D4 只有 xor eax,eax / ret，恒返回 0，所以 type=2 不会把候选写进 0x00500EA5——该表在 type=2 时只有终止符。
- `fn.64.unit.camp-classifier`（画像 `profile.ccz64.xisui.tongchou-baseline`）：原始 0/1/5/6 → 1；原始 2/3 → 0；原始 4 → 2。
- `fn.64.unit.camp-classifier`（画像 `profile.ccz64.xisui.tongchou-baseline`）：同仇 A 门用 cmp eax,1 / je 退出，等价于“目标是友方就放弃”。
- `fn.64.unit.player-owned-flag`（画像 `profile.ccz64.xisui.tongchou-baseline`）：返回值域只有 {0,1}，任何 cmp 立即数 >=2 的分支都不可达。
- `fn.64.unit.field-0c`（画像 `profile.ccz64.xisui.tongchou-baseline`）：收集器预筛要求该值等于 2；实测战场上我方与敌方多数单位均为 2。
- `fn.64.effect.row-match`（画像 `profile.ccz64.xisui.tongchou-baseline`）：A 行（0xA3）的 byte[7] 是策略号；B 行（0xA4）的 byte[7] 是次数上限。
- `fn.64.effect.row-match`（画像 `profile.ccz64.xisui.tongchou-baseline`）：名单里的 0x0400 是空槽占位。
- `fn.64.unit.slot-to-unit`（画像 `profile.ccz64.xisui.tongchou-baseline`）：战场单位结构步长 0x30；[+4]=槽，[+5]=原始阵营，[+6]/[+7]=坐标，[+0x10]=HP。
- `fn.64.unit.hp-read`（画像 `profile.ccz64.xisui.tongchou-baseline`）：收集器用 test eax,eax / je 判定“目标不可用”；HP 为 0 即提前退出。
- `fn.64.strategy.range-check`（画像 `profile.ccz64.xisui.tongchou-baseline`）：射程码来自 0x4D1400 模板索引；模板是方向性楔形，不是圆形距离。
- `fn.64.strategy.cast-precheck`（画像 `profile.ccz64.xisui.tongchou-baseline`）：引擎自身判定，外包一层可避免自行复刻 MP/状态规则。
- `fn.64.strategy.execute`（画像 `profile.ccz64.xisui.tongchou-baseline`）：本体不自增计数，计数必须由调用方在确认成功后自行维护。
- `fn.64.strategy.execute`（画像 `profile.ccz64.xisui.tongchou-baseline`）：成功与否不能靠返回值判断，需要调用方自带前置判定。
