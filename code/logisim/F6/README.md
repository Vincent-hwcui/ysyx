# F6 · miniRV 处理器

用 Logisim-evolution 4.1.0 打开 [F6-minirv.circ](F6-minirv.circ)，选择 `minirv` 主电路。处理器有 16 个 32 位通用寄存器，支持 `add`、`addi`、`lui`、`jalr`、`lw`、`sw`、`lbu`、`sb`。

GitHub 版留空了指令 ROM。第一次打开看到全零是正常的。

## 运行

1. 从 [F6 讲义](https://ysyx.oscc.cc/docs/2407/f/6.html) 下载并解压 [测试程序](https://ysyx.oscc.cc/slides/resources/archive/logisim-bin.tar.bz2)。
2. 关闭自动节拍，将 `rst` 置 1。右键单击 `InstROM` 和 `DataRAM`，分别选择“加载图像”，两边加载**同一个** `.hex` 文件。只加载 ROM 会缺少程序使用的初始数据。
3. 将 `rst` 置 0，打开“仿真”菜单中的“自动传播”和“启用自动节拍”。用 `cycles` 观察周期数。达到下表的参考周期后关闭自动节拍。
4. 查看 `pc`，从主电路进入 `RegFile` 的运行实例查看 `a0`（x10）。程序结束时 PC 会在 halt 内循环，时钟仍会继续运行。

| 程序 | 参考周期 | halt 中的 PC（十六进制） | 预期结果 |
|---|---:|---|---|
| mem.hex | 6,000 | 1218、121C、1220 | a0 = 0 |
| sum.hex | 6,000 | 224、228 | a0 = 0 |
| vga.hex | 628,000 | DB0、DB4、DB8 | a0 = 0，屏幕显示下图 |

[调试记录](../../../logs/progress.md) 里有两次运行 mem.hex 的对比。两次 a0 都是 0，只有一次跑到了 halt。

![vga.hex 在 miniRV 上的仿真输出](vga.png)

## 屏幕上的坐标从哪里来

屏幕占用地址范围 `[0x20000000, 0x20040000)`。每个像素占 4 字节，用低 24 位表示 RGB 颜色。地址的第 2 到 9 位是 X，第 10 到 17 位是 Y。例如向 `0x20000408` 写一个字，就会更新第 1 行第 2 列的像素（从 0 开始计数）。

当 `addr[31:18] == 0x800` 时，`isVGA` 有效。屏幕写使能为 `is_sw & isVGA`，RAM 写使能为 `(is_sw | is_sb) & !isVGA`。写屏幕时，RAM 保持原值。
