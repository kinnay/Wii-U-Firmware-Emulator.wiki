[[Home]] > Interpreter
---

A base class for CPU interpreters.

## Methods
### Interpreter.run(steps: int = 0) -> None
Runs a given amount of instructions, or infinitely many if steps = 0.

### Interpreter.step() -> None
Runs a single instruction.

### Interpreter.on_data_error(callback: Callable) -> None
This function is called when a memory access of type `DataRead` or `DataWrite` has failed.

### Interpreter.on_fetch_error(callback: Callable) -> None
This function is called when a memory access of type `Instruction` has failed.

### Interpreter.on_breakpoint(callback: Callable) -> None
This function is called when the interpreter hits a breakpoint.

### Interpreter.add_breakpoint(addr: int) -> None
### Interpreter.remove_breakpoint(addr: int) -> None

### Interpreter.on_watchpoint(callback: Callable) -> None
This function is called when the interpreter detects a memory watchpoint hit.

### Interpreter.add_watchpoint(write: bool, addr: int) -> None
Install a memory watchpoint for either read or write access.

### Interpreter.remove_watchpoint(write: bool, addr: int) -> None

### Interpreter.set_alarm(interval: int, callback: Callable) -> None
This function is called after the interpreter has executed a given number of instructions. The timer is automatically restarted when this callback is called. Installing a new alarm replaces the old one.