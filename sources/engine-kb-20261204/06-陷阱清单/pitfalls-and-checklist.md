# x86 汇编注入常见陷阱与检查清单

## 陷阱1: 指令字节数算错 (高频!)

每条指令必须写出完整 HEX 再统计, 禁止心算!
高频易错:
  movzx reg, word [mem]  = 0F B7 + ModRM + disp → 通常7字节
  mov word [mem], 0      = 66 C7 05 + addr4 + 0000 → 9字节
  mov [reg+disp32], ax   = 66 89 + ModRM + disp32 → 7字节

## 陷阱2: 栈不平衡导致崩溃

每条 push 必须有对应的 pop, 或 add esp, N
jz/jnz 跳转必须跳到正确的栈状态位置

## 陷阱3: 存储地址与代码重叠 (自修改代码)

存储区必须放在所有指令之后, 不能与jmp/call的字节重叠

## 陷阱4: 从战场地址+04读Data号 (高频bug!)

战场单位: +00-03=Data编号(DWORD), +04=出场顺序, +05=势力归属
movzx reg, word [战场地址+04] → 读的是出场顺序+势力归属!
正确: 直接读 [4927F4]

## 陷阱5: call 4061F9 后 ecx 被破坏

call 4061F9 返回时 ecx = 被攻击者战场地址 (非data号!)
需要data号时从 [4927F4] 重新读取

## 陷阱6: jmp 跳过 push 参数

改写 call [4F002C] 为 jmp 后, 原 push 0 参数可能被跳过

## 陷阱7: __thiscall 调用约定

call 0x4101D9 是 __thiscall 约定, ecx 必须是战场内存地址

## 陷阱8: 近战base=0时 dec回绕

循环回退时 al 从0 dec 变成 0xFF → jae 永远成立 → 死循环
修复: pop eax 后先 cmp al,ah; je skip

## 陷阱9: ja vs jae 的 off-by-one

概率判定 rand(0,99) < 效果值 应使用 jae, 不是 ja
ja 会导致多1%触发概率

## 陷阱10: 相邻注入点被拆分

两个注入点地址相邻应合并为一个段

## 完整检查清单

□ 每条 jmp/jcc/call 的偏移是否按公式验证?
□ 每个 push 是否有对应 pop? jz/jnz 跳转的栈状态是否正确?
□ 存储地址是否完全在代码段之外?
□ call 4061F9 后是否重新读取了 data号?
□ 注入点是否合并了相邻段?
□ 520200 表偏移是否按 WORD 计算 (×12 / ×2)?
□ 表值=0 的处理: 回退机制是否正确?
□ __thiscall 函数调用前 ecx 是否正确设置?

## 相关文档

- [E8/E9偏移计算](../05-教程指南/offset-calculation.md)
- [注入文件格式](../05-教程指南/injection-format.md)