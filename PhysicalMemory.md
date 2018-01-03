[[Home]] > PhysicalMemory ([[IPhysicalMemory]])
---

This class uses real memory buffers to store data.

## Methods
### PhysicalMemory.add_range(start: int, length: int) -> None

Allocates a buffer of size `length` for memory access from address `start` to `start + length`.   
Raises ValueError if the specified memory range overlaps another range.

### PhysicalMemory.add_special(start: int, length: int, readCB: Callable, writeCB: Callable) -> None
Like add_range, enables memory access from `start` to `start + length`. However, rather than allocating a buffer to store real data, this method takes function pointers that are called when a read or write is attempted in this address range.   
Raises ValueError if the specified memory range overlaps another range.

### PhysicalMemory.read(addr: int, length: int) -> bytes
### PhysicalMemory.write(addr: int, data: bytes) -> None
