`.rodata` and `.code` allows you to choose the address in ROM.  
`.org` position in ROM, it is recommended to use it after a .rodata/.code  
`.bss` indicates the address of the bss  

`.map.func` allows you to indicate the addresses of variables in functions  
`.map.funcspm` allows you to indicate the address of the SPM for the functions  
`.map.funclib` the same but for libs  
`.map.spm` allows you to indicate the address of the SPM  
`.map.lib` allows you to indicate the address of the lib  

Example:
```
.map.spm 0x00
.map.lib 0x80

.org 0
.code 0x8000
```