[[Home]] > PhysicalMirror ([[IPhysicalMemory]])
---

Passes all memory accesses down to another physical memory object after putting them through an address translator.

## Methods
### PhysicalMirror.\_\_init\_\_(physmem: [[IPhysicalMemory]], translator : [[IVirtualMemory]])
### PhysicalMirror.read(addr: int, length: int) -> bytes
### PhysicalMirror.write(addr: int, data: bytes) -> None