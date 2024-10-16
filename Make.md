Higueul has its own build system, a file named higueul_make.txt  

`#` is used as a comment on a line

`options:` allows you to indicate the options  
- `-cycle` displays the estimated cycle  
- `-debug` displays debug mode  
- `-asm` create an out.asm file which contains the asm code  

You can indicate the target:  
- 65816  
- 6502  
- 65C02  
- huc6280  
- z80  
- 80186  
- AltairX  

`add_file:` allows you to add a file, they are separated by `;`   
`add_folder:` allows you to add a folder, they are separated by `;`  

`cmd_execute:` allows you to execute a custom order 

`compile_run:` allows you to compile the projectand indicates the name of the binary


