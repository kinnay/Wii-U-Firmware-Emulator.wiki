[[Home]] > PPCMMU ([[IVirtualMemory]])
---

This address translator acts like a PowerPC memory management unit.   
This class supports up to eight dbat/ibat registers.

## Methods
### PPCMMU.\_\_init\_\_(physmem: [[IPhysicalMemory]], bigEndian: bool)
Create a PPCMMU instance that reads the page table from physmem. The bigEndian parameter specifies the endianness of the page table entries.

### PPCMMU.set_data_translation(enabled: bool) -> None
Enables/disables data address translation. When data address translation is disabled and the memory access type is `DataRead` or `DataWrite` the address is returned unchanged.

### PPCMMU.set_instruction_translation(enabled: bool) -> None
Enables/disables instruction address translation. When instruction address translation is disabled and the memory access type is `Instruction` the address is returned unchanged.

### PPCMMU.set_supervisor(enabled: bool) -> None
The PowerPC MMU checks if an access is permitted for a given privilege level. Call this function to specify whether the MMU should operate in user mode or in supervisor mode.

### PPCMMU.set_rpn_size(bits: int) -> None
Normally, the physical address is formed by concatenating a 20-bit real page number with a 12-bit byte offset. This method exists because the size of the RPN and byte offset seem to be different on a real Wii U, although the exact differences between the PowerPC manual and Wii U remain unclear.

### PPCMMU.set_dbatu(index: int, value: int) -> None
### PPCMMU.set_dbatl(index: int, value: int) -> None
### PPCMMU.set_ibatu(index: int, value: int) -> None
### PPCMMU.set_ibatl(index: int, value: int) -> None
### PPCMMU.get_dbatu(index: int) -> int
### PPCMMU.get_dbatl(index: int) -> int
### PPCMMU.get_ibatu(index: int) -> int
### PPCMMU.get_ibatl(index: int) -> int
### PPCMMU.set_sr(index: int, value: int) -> None
### PPCMMU.get_sr(index: int) -> int
### PPCMMU.set_sdr1(value: int) -> None

### PPCMMU.translate(addr: int, type: int = DataRead) -> int
### PPCMMU.set_cache_enabled(enabled: bool) -> None
### PPCMMU.invalidate_cache() -> None
The [[PPCInterpreter]] automatically invalidates the cache when a tlbie instruction is executed.
