# System Profile

| Component | Specification |
| :--- | :--- |
| CPU Model Name & Cores |  AMD Ryzen AI 7 350 w/ Radeon 860M (16 Cores) |
| Total & Available RAM |  11Gi / 10Gi |
| Primary Storage Size & Type |  722.9M (SSD) |
| Operating System & Kernel | Ubuntu (WSL2) — Linux tank 6.18.58.1-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Tue Oct 27 00:24:11 UTC 2026 x86_64 GNU/Linux |

## Binary Number Representation

### Decimal 75 to Binary (Repeated Division by 2)
* $75 \div 2 = 37$ remainder **1** (LSB)
* $37 \div 2 = 18$ remainder **1**
* $18 \div 2 = 9$ remainder **0**
* $9 \div 2 = 4$ remainder **1**
* $4 \div 2 = 2$ remainder **0**
* $2 \div 2 = 1$ remainder **0**
* $1 \div 2 = 0$ remainder **1** (MSB)

Reading remainders from bottom to top: **$75_{10} = 1001011_2$**

### Binary 110101 to Decimal (Positional Weight Method)
$$110101_2 = (1 \times 2^5) + (1 \times 2^4) + (0 \times 2^3) + (1 \times 2^2) + (0 \times 2^1) + (1 \times 2^0)$$
$$= 32 + 16 + 0 + 4 + 0 + 1 = 53_{10}$$

Computers use binary internally because digital hardware relies on transistors that operate reliably in two distinct voltage states—ON (1) and OFF (0)—minimizing signal interference and logic errors.
