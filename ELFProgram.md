[[Home]] > ELFProgram
---

## Attributes
| Name | Type | Description |
| --- | --- | --- |
| type | int | p_type |
| fileoffs | int | p_offset |
| virtaddr | int | p_vaddr |
| physaddr | int | p_paddr |
| filesize | int | p_filesz |
| memsize | int | p_memsz |
| flags | int | p_flags |
| alignment | int | p_align |

## Constants
| Name | Value |
| --- | --- |
| PT_NULL | 0 |
| PT_LOAD | 1 |
| PT_DYNAMIC | 2 |
| PT_INTERP | 3 |
| PT_NOTE | 4 |
| PT_SHLIB | 5 |
| PT_PHDR | 6 |