`.define` defined a word to replace, it can be a number or a word, or other character, it reads everything until the end of the line.  

`.macro` create a macro with 8 possible arguments (.arg1 - .arg8).  
`.endmacro` indicates the end of the macro.  

Example:
```
.define PI 3.14

.macro
acc = .arg1;
var = .arg2;
.endmacro
```