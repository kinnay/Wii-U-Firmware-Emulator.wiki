[[Home]] > IVirtualMemory
---

An abstract base class for address translation.

## Methods
### IVirtualMemory.translate(addr: int, type: int = DataRead) -> int
### IVirtualMemory.set_cache_enabled(enabled: bool) -> None
Not all subclasses use the cache, but if they do, enabling the cache results in a significant speed up. However, you must invalidate the cache when the address mapping changes.
### IVirtualMemory.invalidate_cache() -> None
Call this method to invalidate the cache manually.

## Constants
| Name | Value |
| --- | --- |
| INSTRUCTION | 0 |
| DATA_READ | 1 |
| DATA_WRITE | 2 |