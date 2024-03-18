Assembler is rudimentary, you can access your global variable and label declared in your code, variables must start with @ in your assembly code.  

```
asm "
add t0,t1,t2

lb t3,@mavar(zero)
sub t0,t1,t3
";

There are special registers directly addressable : 
- `acc` for the accumulator  
- `bacc` for a second accumulator  
- `idx` for index  
- `idy` for index  
- `fapu` for the FPU accumulator  