[[Home]] > ARMMMU ([[IVirtualMemory]])
---

Translates address like an ARM memory management unit.

## Methods
### ARMMMU.\_\_init\_\_(physmem: [[IPhysicalMemory]], bigEndian: bool)
Create an ARMMMU instance that reads the page table from physmem. The bigEndian parameter specifies the endianness of the page table entries.

### ARMMMU.set_translation_table_base(base: int) -> None
Sets the physical address of the address translation table.

### ARMMMU.set_enabled(enabled: bool) -> None
Enable/disable address translation. When address translation is disabled, addresses are returned unchanged.

### ARMMMU.translate(addr: int, type: int = DataRead) -> int
### ARMMMU.set_cache_enabled(enabled: bool) -> None
### ARMMMU.invalidate_cache() -> None