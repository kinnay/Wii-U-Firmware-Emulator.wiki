[[Home]] > ARMInterpreter ([[Interpreter]])
---

## Methods (also see [[Interpreter]])
### ARMInterpreter.\_\_init\_\_(core: [[ARMCore]], physmem: [[IPhysicalMemory]], virtmem: [[IVirtualMemory]], bigEndian: bool)
### ARMInterpreter.on_coproc_read(callback: Callable) -> None
### ARMInterpreter.on_coproc_write(callback: Callable) -> None
### ARMInterpreter.on_software_interrupt(callback: Callable) -> None
### ARMInterpreter.on_undefined_instruction(callback: Callable) -> None