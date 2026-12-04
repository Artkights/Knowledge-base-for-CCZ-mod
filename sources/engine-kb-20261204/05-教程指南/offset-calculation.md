# E8/E9 相对偏移计算公式

## 核心公式

E8 (call) 和 E9 (jmp) 使用相对偏移:

  偏移 = 目标地址 - (指令地址 + 5)

编码:
  E8 [偏移的32位小端表示]   → call
  E9 [偏移的32位小端表示]   → jmp

## 手工计算步骤

1. 确定指令地址 A
2. 确定下条指令地址: next = A + 5
3. 确定目标地址 target
4. offset = target - next
5. 将 offset 转为32位小端十六进制

## 示例

在 0x452A09 处写 call 0x452907:
  next = 0x452A09 + 5 = 0x452A0E
  offset = 0x452907 - 0x452A0E = -0x107
  -0x107 的32位补码: 0xFFFFFEF9
  小端: F9 FE FF FF
  → E8 F9 FE FF FF

## 验证公式

(A+5) + sign_extend(offset) == target

## 相关文档

- [注入文件格式](./injection-format.md)
- [陷阱清单](../06-陷阱清单/pitfalls-and-checklist.md)