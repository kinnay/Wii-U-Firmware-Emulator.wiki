[[Home]] > ELFFile
---

## Methods
### ELFFile.\_\_init\_\_(data: bytes)
Parses data as an ELF file.

Raises NotImplementedError if the ELF file is in 64-bit format.   
Raises OverflowError if the ELF file causes the parser to attempt a read outside of the data buffer.   
Raises ParseError if the ELF file is malformed in any other way.

## Attributes
| Name | Type | Description |
| --- | --- | --- |
| bitsize | int | e_ident[EI_CLASS] (X32 or X64) |
| endianness | int | e_ident[EI_DATA] (LITTLE_ENDIAN or BIG_ENDIAN) |
| os_abi | int | e_ident[EI_OSABI] |
| os_version | int | e_ident[EI_ABIVERSION] |
| type | int | e_type (RELOCATBLE / EXECUTABLE / SHARED / CORE) |
| machine | int | e_machine |
| entry_point | int | e_entry |
| flags | int | e_flags |
| programs | list&lt;[[ELFProgram]]&gt; | List of programs |

## Constants
| Name | Value |
| --- | --- |
| X32 | 1 |
| X64 | 2 |
| | |
| LITTLE_ENDIAN | 1 |
| BIG_ENDIAN | 2 |
| | |
| RELOCATABLE | 1 |
| EXECUTABLE | 2 |
| SHARED | 3 |
| CORE | 4 |