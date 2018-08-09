Ephedra Instructions are 64-bit fixed length. Each Instruction has an 8-bit opcode, two 16-bit operands, and a 32-bit immediate. Here is a visual representation of an Instruction:

| 8 - bits | 16 - bits            | 16 - bits             |  32 - bits                         |
| -------- | -------------------- | --------------------- | ---------------------------------- |
| Opcode   | Operand One          | Operand Two           | Immediate                          |

Here is a table of Instructions:

| Syntax                       |  C - Code        | Description                                                       |
| ---------------------------- | ---------------- | ----------------------------------------------------------------- |
| `add <Rx>`                  | `rx++;`                | Increments the value of the register.                       |
| `add <Rx>, <int>`           | `rx += i;`             | Adds the given integer to the value of the register.        |
| `jmp <lbl>`                 | `goto lbl;`            | Jumps to the given label.                                   |
| `jmp <int>`                 | `void *ptr = (void *)i; goto *ptr;` | Jumps to the given memory address.             |
| `lddw <Rx>, <Ry>`           | `rx = (uint16_t *)ry;` | Loads a DWORD from the memory location in Ry to Rx.         |