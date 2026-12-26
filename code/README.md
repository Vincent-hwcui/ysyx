# Logisim 电路索引

## miniRV

打开 [F6-minirv.circ](logisim/F6/F6-minirv.circ)，选 `minirv` 看整机，进入 `GPRf6` 看寄存器。测试程序的加载步骤和结束地址见 [运行说明](logisim/F6/README.md)。

## sCPU

早期工程一直沿用了第一个译码器的文件名。打开 [F3-2to4-decoder.circ](logisim/F3-2to4-decoder.circ)，在左侧选 `Scpu` 就能看到 F5 的处理器。

`SumRom` 存求和程序，`Fetch` 负责取指，`GPR` 里有四个 8 位寄存器。加法走 `Adder8`，条件跳转用 `Comparator8`。程序结束后，`r2` 显示十六进制的 `37`，换成十进制就是 55。

## 同一份工程里的 F3 子电路

| 想看什么 | 在左侧找 |
| --- | --- |
| 译码、编码 | `Decoder24`、`Decoder38`、`Decoder416`、`Decoder12`、`Encoder164`、`Encoder164p` |
| 多路选择和数码管 | `Multiplexer121`、`Multiplexer341`、`Seg7`、`Seg7hex`、`Seg7Switch` |
| 加减法和溢出 | `HalfAdder`、`FullAdder`、`YuanMaAdder4bit`、`FanMaAdder4bit`、`Adder4bitOverflowJudge` |
| 锁存器和触发器 | `SRLatch`、`DLatch`、`DFlipFlop`、`DFlipFlopEnReset` |
| 计数和显示 | `Register4Bit`、`Counter4Bit`、`Sum1to10`、`Digit9`、`Digit5`、`EClock` |

这些子电路可以互相调用。比如打开 `Decoder38`，能看到里面用了两个 `Decoder24`。
