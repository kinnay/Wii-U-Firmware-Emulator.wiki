[[Home]] > PPCCore
---

## Methods
### PPCCore.\_\_init\_\_(reservation: [[PPCLockMgr]])
The reservation object is required for atomic operations performed by stwcx/lwarx instructions. To ensure atomicity across multiple cores, pass the same reservation object to each of them.

### PPCCore.reg(reg: int) -> int
### PPCCore.setreg(reg: int, value: int) -> None
### PPCCore.spr(reg: int) -> int
### PPCCore.setspr(reg: int, value: int) -> None
### PPCCore.pc() -> int
### PPCCore.setpc(value: int) -> None
### PPCCore.cr() -> int
### PPCCore.setcr(value: int) -> None
### PPCCore.msr() -> int
### PPCCore.setmsr(value: int) -> None
### PPCCore.tb() -> int
### PPCCore.settb(value: int) -> None
### PPCCore.trigger_exception(type: int) -> None

### PPCCore.on_spr_read(callback: Callable) -> None
This function is called on SPR reads that are not implemented by the PPCCore class.

### PPCCore.on_spr_write(callback: Callable) -> None
This function is called on SPR writes that are not implemented by the PPCCore class.

### PPCCore.on_msr_write(callback: Callable) -> None
This function is called when the MSR is changed (either manually or by the interpreter)

### PPCCore.on_sr_read(callback: Callable) -> None
This function is called when the interpreter executes a mfsr instruction.

### PPCCore.on_sr_write(callback: Callable) -> None
This function is called when the interpreter executes a mtsr instruction.

## Constants
| Name | Value |
| --- | --- |
| r0 | 0 |
| r1 | 1 |
| r2 | 2 |
| r3 | 3 |
| r4 | 4 |
| r5 | 5 |
| r6 | 6 |
| r7 | 7 |
| r8 | 8 |
| r9 | 9 |
| r10 | 10 |
| r11 | 11 |
| r12 | 12 |
| r13 | 13 |
| r14 | 14 |
| r15 | 15 |
| r16 | 16 |
| r17 | 17 |
| r18 | 18 |
| r19 | 19 |
| r20 | 20 |
| r21 | 21 |
| r22 | 22 |
| r23 | 23 |
| r24 | 24 |
| r25 | 25 |
| r26 | 26 |
| r27 | 27 |
| r28 | 28 |
| r29 | 29 |
| r30 | 30 |
| r31 | 31 |
| | |
| XER | 1 |
| LR | 8 |
| CTR | 9 |
| DSISR | 18 |
| DAR | 19 |
| SRR0 | 26 |
| SRR1 | 27 |
| | |
| DSI | 0 |
| ISI | 1 |
| EXTERNAL_INTERRUPT | 2 |
| DECREMENTER | 3 |
| SYSTEM_CALL | 4 |
