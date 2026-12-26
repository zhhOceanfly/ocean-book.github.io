# unicode

> 入口：[other](./other.md)

## 速览

| 项 | 说明 |
|----|------|
| Unicode | 国际通用字符集，未规定存储方式 |
| UTF-8 | 互联网最广用的 Unicode 实现 |
| UTF-16/32 | 2 或 4 字节表示字符 |
| 与 GBK | 不兼容，须经 Unicode 互转 |

## [unicode 字符集](https://zhuanlan.zhihu.com/p/38333902)

- Unicode 未规定如何存储
- **UTF-8** 为互联网主流实现
- **UTF-16**（2 或 4 字节）、**UTF-32**（固定 4 字节）

## 文字编码标准

- **ASCII**、**GB2312/GBK/GB18030**、**ISO/IEC 10646**、**Unicode**
- Unicode、GBK、Big5 是编码**值**（字符集）；UTF-8/16/32 是**表现形式**（编码格式）
- 同一汉字在 Unicode 与 GBK 码值不同；UTF-8 只针对 Unicode 组织

**互转路径**

1. GBK/GB2312 → Unicode → UTF-8
2. UTF-8 → Unicode → GBK/GB2312

## unicode 编码

- 范围：0–17 × 65536 = 0x10FFFF
- `\u`：Unicode 字符
- `0x`：十六进制整数
- `\x`：UTF-8 字节，可转 Unicode 得汉字
- 中文 Unicode：0x4E00–0x9FFF（约 20901 字）；`[\u4e00-\u9fa5]`
- Emoji：`[\x{1F600}-\x{1F64F}]`；运输符号：`[\x{1F680}-\x{1F6FF}]`

## UTF-8 编码规则

- 单字节：首位 0，后 7 位为码点；与 ASCII 相同
- n 字节（n>1）：前 n 位为 1，第 n+1 位为 0，后续字节前两位为 10

例：๑ — UTF-8 十六进制 `/xe0 /xb9 /x91` → Unicode `\u0e51`

## 站点

- [进制换算](https://www.jianshu.com/p/6c2ad1c07bf6)
- [16 进制与字节](https://www.jianshu.com/p/e51189748a43)
