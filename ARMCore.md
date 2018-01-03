[[Home]] > ARMCore
---

## Methods
### ARMCore.reg(reg: int) -> int
### ARMCore.setreg(reg: int, value: int) -> None
### ARMCore.cpsr() -> int
### ARMCore.is_thumb() -> bool
### ARMCore.set_thumb(thumb: bool) -> None
### ARMCore.trigger_exception(type: int) -> None

## Constants
| Name | Value |
| --- | --- |
| R0 | 0 |
| R1 | 1 |
| R2 | 2 |
| R3 | 3 |
| R4 | 4 |
| R5 | 5 |
| R6 | 6 |
| R7 | 7 |
| R8 | 8 |
| R9 | 9 |
| R10 | 10 |
| R11 | 11 |
| R12 | 12 |
| SP | 13 |
| LR | 14 |
| PC | 15 |
| | |
| N | 0x80000000 |
| Z | 0x40000000 |
| C | 0x20000000 |
| V | 0x10000000 |
| | |
| UNDEFINED_INSTRUCTION | 0 |
| DATA_ABORT | 1 |
| IRQ | 2 |