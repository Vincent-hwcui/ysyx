# 实验环境

F 阶段用 Windows 和 Logisim-evolution 4.1.0。复现 [miniRV](../code/logisim/F6/README.md) 的三个实验只需要 Logisim 和对应的测试程序。

## E3 准备在 Linux 上验证的工具

| 用途 | 工具 |
| --- | --- |
| 编译和调试 C 程序 | GCC、Make、GDB、Python 3 |
| 跑 NEMU | SDL2、readline |
| 编译 RISC-V 程序 | RISC-V 交叉编译工具链 |
| 跑 RTL 仿真、看波形 | Verilator、GTKWave |
| 逻辑综合 | Yosys |

环境搭好以后，先编译一个小程序，再试试能不能打开波形。参考 [E3 讲义](https://ysyx.oscc.cc/docs/2407/e/3.html) 和 [工具链接](resources.md)。
