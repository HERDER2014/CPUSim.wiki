## 16bit CPU simulator - Manual  
### Contents  
1. System Requirements  
2. Instruction Set  
3. Program Functions  
4. Troubleshooting  

***  
***  
###1. System Requirements  
To use the program, we recommend at least a **Dual Core** - processor.  

***  

###2. Instruction Set  
**Notes**  
`X` = hexadecimal number  
`R` = (value) in register  
`[R]` = (value) address of the value in register  
`[X]` = (value) address the hexadecimal value  

**Shift commands**  
> `MOV a, b` - writes the value of y in x  
>> MOV R, x  
>> MOV R [R]  
>> MOV R [x]  
>> MOV [R], R  
>> MOV [x] R  
>> MOV R, R  
>> MOV R [R + x]   
>> MOV [R + x], R   
>> MOVB [x] R (writes the value as a byte)  
>> MOVW [x] R (writes the value as a word (default setting when using MOV))  
   
**Arithmetic operations**  
> `ADD a, b` - adds the values of a and b, writes the result to a  
>> ADD R, x  
>> ADD R [R]  
>> ADD R [x]  
>> ADD R, R  
>
> `SUB a, b` - subtracts the value of a and b, writes the results to a  
>> SUB R, x  
>> SUB R [x]  
>> SUB R [R]  
>> SUB R, R  
>  
> `MUL a, b` - multiplies the values of a and b, writes the result to a  
>> MUL R, x  
>> MUL R [x]  
>> MUL R [R]  
>> MUL R, R  
>
> `DIV a, b` - divides the value of b by a, writes the result to a  
>> DIV R, x  
>> DIV R [x]  
>> DIV R [R]  
>> DIV R, R  
>
> `MOD a, b` - divides the value of b by a, writes the rest in a  
>> MOD R, x  
>> MOD R [x]  
>> MOD R, [R]  
>> MOD R, R  
>
> `INC a` - increases the value of a  
>> INC R  
>
> `DEC a`  - decreases the value of a  
>> DEC R  

**Compare instructions**  
> `CMP a, b` - compares the value of a with b, and sets in the following cases a "Flag"  
> A = b - sets 'Z' flag  
> A < b - sets 'S' flag  
>> CMP R, x  
>> CMP R, R  

**Jump instructions**  
> `JMP a` - unconditional jump: jumps to address a  
>> JMP [R]  
>> JMP [x]  
>> JMP lbl  
>  
> `JS a` - conditional jump: if S flag is set, jump to address a  
>> JS lbl  
>> JS [x]  
>> JS [R]  
>  
> `JNS a` - conditional jump: if S flag is not set, jump to address a  
>> JNS lbl  
>> JNS [x]  
>> JNS [R]  
>  
> `JZ a` - conditional jump: if Z flag is set, jump to address a  
>> JZ lbl  
>> JZ [x]  
>> JZ [R]  
>  
> `JNZ a` - conditional jump: if Z flag is not set, jump to address a     
>> JNZ lbl  
>> JNZ [x]  
>> JNZ [R]  
>   
> `JE a`  - conditional jump: equivalent to JZ    
>> JE lbl  
>> JE [x]  
>> JE [R]  
>   
> `JNE a`  - conditional jump: equivalent to JNZ    
>> JNE lbl  
>> JNE [x]  
>> JNE [R]  
>  
> `JO a`  - conditional jump: if O flag (overflow) is set, jump to address a  
>> JO lbl   
>> JO [x]   
>> JO [R]   
>    
> `JNO a` - conditional jump: if O flag (overflow) is not set, jump to address a  
>> JNO lbl  
>> JNO [x]  
>> JNO [R]  
>   
>`jk a` - conditional jump: if K flag is set, jump to address a  
>>jk lbl  
>>jk [x]  
>>jk [R]   
>
>`jnk a` - conditional jump: if K flag is not set, jump to address a  
>>jnk lbl  
>>jnk [x]  
>>jnk [R]  
>
> `CALL a` - CALL a subroutine: stores the address after the CALL command on the stack and jumps from the subroutine, which can be terminated by `RET`  
>> CALL [x]  
>> CALL [R]  
>> CALL lbl  
>  
>> `RET` - terminates the subroutine and continues at the address stored in the stack  
  
**Stack commands**  
> `PUSH a` - stores the value a in RAM on the stack  
>> PUSH R  
>> PUSH x  
>  
> `POP a` - clears the top value of the stack (with parameter a: and place it in a from)  
>> POP  
>> POP R  
  
**Logical Commands** 
> `NOT a` - NOT operation  
>> NOT R  
>  
> `AND a, b` - AND operation  
>> AND R, x  
>> AND R, R  
>  
> `OR a, b` - OR operation  
>> OR R, X  
>> OR R, R  
>  
> `XOR a, b` - XOR operation  
>> XOR R, x  
>> XOR R, R  
  
**Input and output commands**  
> `IN a` - input a key command  
>> IN R  
>  
> `OUT a` - output from the video RAM  
>> OUT R  
>> OUT x  
   
**Other commands**  
> `lbl` - created a label, are bound to the instance with `JMP lbl`.  
> `db` - stores a byte at the current address of the instruction pointer (drop byte)  
> `ckb` - deletes all keystrokes in the cache (clear keyboard buffer)   
  
> `; #RAM: [VALUE]` - affects the size of the RAM (as a hexadecimal value)  
> `; #VRAM: [VALUE]` - affects the amount of VRAM (value in hexadecimal)  
> `; #CLOCK: [VALUE]` - affects the timing  
> `; #CLOCKUNIT: [Hz, kHz, kHz, max]` - affects the unity of the timing  
  
***  
###3. Program Functions  
**Assemble program and start**  
Assemble the program by clicking on `Assemble`.  
Choose one of the following options:  
`Run` - the program is executed without delay  
`Step` - executes a program step of  
`Step Over` - if CALL follows as a next program step, the program is executed until RET is reached (= sub-function is executed)  
  
**Meaning of cell markers in RAM**  
Colours indicate positions of certain pointers in RAM:  
yellow cell - Instruction Pointer  
blue cell - Base Pointer  
dark green cell - Stack Pointer  
light green cell - Video Pointer  
pink cell - cell referred to the current program step  
  
**Edit size of (V-)RAM**   
Choose from the menu `Options`.  
To change the size of the RAM, change the value (in bytes) of `RAM Size`. To change the size of the V-RAM, change the value (in bytes) of `V-RAM Size`. The change will take effect with the next assembly.  
  
**Nummerical system change (hexadecimal <-> decimal)**  
Choose from the menu `Options`.  
Change the system by clicking on `Hexadecimal` to a hexadecimal or alternatively by clicking on `Decimal` to a decimal. Note that the change only affects the values in the code, but NOT the register values: Register values are still displayed as a hexadecimal value.  
  
**Breakpoint**  
If a program does not work as expected, setting a so-called breakpoints in the search for the error can help. The program automatically stops at the desired location to read, for example, values in RAM.  
Set a breakpoint by clicking on the corresponding line number. The red color and the red mark before the line number mark the breakpoint. It is possible to set multiple breakpoints within a program.  

**Clock frequency change**  
After the assembly of the program you have the ability to influence the execution speed. By setting `max` the program runs at the highest possible speed. Otherwise, the given speed is used.  

**Look For**  
Use the search feature to quickly find the desired location in longer code. Press `Strg` + `F` to access the search function (or alternatively via the menu by `edit` and` `Find ...).  
To search for whole words only, put a checkmark in front of `Whole words only`. For the attention of upper and lower case put a tick in front of `Case sensititve`. To search the entire file and not to start at the current line, put a checkmark in front of "Search Entire file".  
  
**Video RAM output show**  
Open the window of the Video RAM output by clicking on `Show Screen`. Values stored in the video RAM area will be displayed here.  
  
**Saving and Opening**  
Save the code by choosing `file` and `Save` or `Save As ...` from the menu bar. You can open it with `open ...`  in a later session.  
  
***  
  
### 4. Troubleshooting  
  
**Error Messages**    
`Wrong Number of Operands`  
The number of operands of the function does not match the expected. Check the syntax of the command that is used.  
  
`Invalid Operands`  
The operands of the instruction are invalid and may not be used in this form. Check the requirements for the operands of the command.  
  
**FAQ**  
  
1. `MOV` in RAM overwrites bytes in the screen output.  
A: `MOV` writes by default a Word, use` MOVB` to prevent overwriting.  
  
2. What is the difference between each registry?  
A: AX (total) - whole register is used  
AL (low) - rear part of the register is used  
AH (high) - front part of the register is used  