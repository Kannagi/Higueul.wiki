`.rodata` and `.code` allows you to choose the address in ROM.  
`.org` position in ROM, it is recommended to use it after a .rodata/.code  
`.bss` indicates the address of the bss  
`.funcmap` allows you to indicate the addresses of variables in functions  
`.funcmap.spm` allows you to indicate the address of the SPM for the functions  
`.funcmap.lib` the same but for libs  
`.map.spm` allows you to indicate the address of the SPM  
`.map.lib` allows you to indicate the address of the lib  

Example:
```C
.map.spm 0x00
.map.spm 0x80

.code 0x8000
.org 0
```