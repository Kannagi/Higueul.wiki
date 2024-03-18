## Things to know
- parentheses are for constants.
- function calls and their declarations are followed by `:`, which indicates that it is a label

- `spm` allows you to declare variables in a reserved space, all spm variables share the same address
- `lib` is in the same principle
- `funclib` and `funcspm` are the same but for the arguments.
- `proc` is the same as func , but does not end with an automatic return

- `loop` and `while`, it always starts with the keyword `do`

- quotes can be on multiple lines

- variable and function names can contain `.`  

- variable and function names starting with `.` are reserved by the compiler don't do it  

## Function
- the number of arguments is limited to 8.
- the return always writes on the accumulator

- If a variable is declared in a function, it will be allocated.
- If a variable is outside of a function then it will be in the .bss segment


