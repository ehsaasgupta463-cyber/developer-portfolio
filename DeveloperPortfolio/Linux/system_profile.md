# Linux System Profile

> **Generate this file on your own Linux environment.** Run `bash Tools/collect_linux_data.sh` from the repository root. It will replace this template with the actual information reported by your machine. If you are using WSL or a virtual machine, the information may describe the Linux guest environment rather than the full Windows host.

| Component | Specification |
|---|---|
| CPU model | `RUN Tools/collect_linux_data.sh` |
| Number of cores | `RUN Tools/collect_linux_data.sh` |
| Total RAM | `RUN Tools/collect_linux_data.sh` |
| Available RAM | `RUN Tools/collect_linux_data.sh` |
| Primary storage size and type | `RUN Tools/collect_linux_data.sh` |
| Operating system | `RUN Tools/collect_linux_data.sh` |
| Kernel version | `RUN Tools/collect_linux_data.sh` |

## Binary Number Representation

### 1. Convert decimal 75 to binary

Divide the number by 2 and record each remainder. Read the remainders from bottom to top.

```text
75 ÷ 2 = 37 remainder 1
37 ÷ 2 = 18 remainder 1
18 ÷ 2 =  9 remainder 0
 9 ÷ 2 =  4 remainder 1
 4 ÷ 2 =  2 remainder 0
 2 ÷ 2 =  1 remainder 0
 1 ÷ 2 =  0 remainder 1
```

Therefore, **75 in decimal = 1001011 in binary**.

### 2. Convert binary 110101 to decimal

Multiply each binary digit by its positional power of 2, starting with 2⁰ on the right.

```text
1 × 2⁵ = 32
1 × 2⁴ = 16
0 × 2³ =  0
1 × 2² =  4
0 × 2¹ =  0
1 × 2⁰ =  1
             --
Total       = 53
```

Therefore, **110101 in binary = 53 in decimal**.

### Why computers use binary

Computers use binary because their electronic circuits can reliably represent two states, such as ON and OFF, which can be represented by 1 and 0.
