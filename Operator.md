The logical and artimetic operators are:  
`+ - / * %`  
`& | ^ << >>`  

move operators:  
`= += -= *= /= %= &= |= ^=`  

compare operators:  
`== != < > <= >= & &!`  

With flag carry:  
`acc ?= 0`  
`acc ?! 0`  

With flag overflow:  
`acc ?= 1`  
`acc ?! 1`  

With flag negate:  
`acc ?= 2`  
`acc ?! 2`  

With flag zero:  
`acc ?= 3`  
`acc ?! 3` 


If you use an operator, you can only put two values, otherwise only one with operator moves.
```
var += 5;
var1 = var2 + var3;
if var1 == 2
{

}
```