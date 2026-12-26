# 一生一芯 · ysyx

跟着 [v24.07 讲义](https://ysyx.oscc.cc/docs/2407/) 学做处理器。这里放我搭的电路、跑过的程序和调试记录。

## miniRV

<a href="code/logisim/F6/vga.png"><img align="right" width="148" src="code/logisim/F6/vga.png" alt="miniRV 运行 vga.hex 后的屏幕输出"></a>

在 Logisim 里搭了一颗 32 位单周期 CPU。它有 16 个通用寄存器，只支持 8 条指令。右边这张图是它跑完 `vga.hex` 后的屏幕输出。

画一个点用的也是 `sw`。比如把 `0x00FFFF00` 写到 `0x20000408`，屏幕上第 2 列、第 1 行就会亮起一个黄点。坐标从 0 开始算。

[运行电路](code/logisim/F6/README.md) · [下载 .circ](code/logisim/F6/F6-minirv.circ?raw=true) · [调试记录](logs/progress.md)

<br clear="right">

## 之前的实验

| 实验 | 结果 |
| --- | --- |
| [F5 · 8 位 sCPU](code/README.md#scpu) | 用 `li`、`add`、`bner0` 三条指令算出 1 到 10 的和，最后 `r2 = 0x37`（55）。 |
| [F3 · 数字电路](notes/F-preliminary/F3-digital-logic.md) | 从晶体管搭逻辑门，做到加法器、寄存器和电子钟。 |

## 接下来

[E 阶段](notes/E-entry/README.md) 先补 C 语言和 Verilog，再用 Verilator 跑仿真。目标是完成 PA1。

[实验笔记](notes/F-preliminary/README.md) · [课程资料](docs/resources.md) · [学习路线](docs/learning-roadmap.md) · [MIT](LICENSE)
