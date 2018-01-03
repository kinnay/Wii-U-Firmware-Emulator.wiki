[[Home]] > VirtualMemory ([[IVirtualMemory]])
---

A simple address translation class.

## Methods
### VirtualMemory.add_range(virt: int, phys: int, length: int) -> None
Maps `virt` - `virt + length` to `phys` - `phys + length`.   
Raises ValueError if the virtual address range overlaps an existing range.

### VirtualMemory.translate(addr: int, type: int = DataRead) -> int