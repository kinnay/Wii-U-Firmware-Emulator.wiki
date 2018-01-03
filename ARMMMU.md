[[Home]] > ARMMMU ([[IVirtualMemory]])
---

Translates address like an ARM memory management unit.

## Methods
### ARMMMU.set_translation_table_base(base: int) -> None
Sets the physical address of the address translation table.

### ARMMMU.set_enabled(enabled: bool) -> None
Enable/disable address translation. When address translation is disabled, addresses are returned unchanged.

### ARMMMU.translate(addr: int, type: int = DataRead) -> int
### ARMMMU.set_cache_enabled(enabled: bool) -> None
### ARMMMU.invalidate_cache() -> None