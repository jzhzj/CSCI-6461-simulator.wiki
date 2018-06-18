# Project 1
# 1. Panel Sections
![](https://i.loli.net/2018/02/11/5a7fb79037b09.png)

## 1.1 Debug Buttons Section
- IPL  
When IPL button is pushed, machine boots up and halts at the 1st instruction, ready for the user to hit run or single step. 
- Run  
When RUN button is pushed, machine starts to execute instructions.
- Halt  
When HALT button is pushed, machine stops at current machine state.
- Single Step  
When SINGLE STEP button is pushed, machine executes the next instruction then stops.


## 1.2 Register Inspectors Section
- PC (Decimal)  
Program Counter Register. Holds the memory address of the next instruction to be executed. 


* IR(16-bits Binary, readonly)  
Instruction Register. Holds the current instruction being executed.

- MAR (Decimal)  
Memory Address Register. Holds the memory address of the word to be fetched from memory.

- MBR (16-bits Binary)  
Memory Buffer Register. Holds the word just fetched from or the word to be /last stored into memory.

- CC (4-bits Binary, readonly)  
Holds Condition Code.
 
- MFR (4-bits Binary, readonly)  
Holds ID code if a machine fault occurs.

- GPR0,1,2,3 (16-bits Binary)  
General Purpose Registers. Holds a word.

- X1,2,3 (Decimal)  
Index Registers. Holds a memory address.

## 1.3 DRAM Inspector Section

- Read Memory  
Valid memory address range to read is [0, 2048).

![](https://i.loli.net/2018/02/11/5a7fb78fe8b27.png)

- Write Memory  
Valid memory address range to write is [8, 2048). Address [0, 8) is reserved.

![](https://i.loli.net/2018/02/11/5a7fb78fec4c3.png)

# 2. Run Instructions
- Run stored instructions from ROM
    - Push IPL button to boot machine.
    - To run all instructions, push RUN button.
    - To run single step, push Single Step button.
    - Examine execution result, using Register inspector or DRAM inspector.
    - To start over, push IPL button again to reboot machine.

    ![](https://i.loli.net/2018/02/11/5a7fba072d90e.png)
        
- Run an arbitrary instruction
    - Push IPL button to boot machine.
    - Use DRAM inspector to write an arbitrary instruction into DRAM.
    - Use Register inspector, write PC register with the address of the arbitrary instruction.
    - Push Single Step button.
    - Examine execution result, using Register inspector or DRAM inspector.
    ![](https://i.loli.net/2018/02/11/5a7fb79038a66.png)

# Project 2
# 1. Panel Section

![](https://i.loli.net/2018/03/04/5a9aeb6046871.jpeg)


# 2. Run Cache Section
- Read Cache

![](https://i.loli.net/2018/03/04/5a9b15588ecf0.png)
- Write Cache

![](https://i.loli.net/2018/03/04/5a9b14b03b651.png)
# 3. Run I/O Section
- Start I/O

 ![](https://i.loli.net/2018/03/04/5a9af12907210.png)
- Input a number
   - Input each character of the number separately.(e.g When input '10', input '1'  and push enter button firstly, then input '0' and push enter button)       Note: User are only allowed to input one digit number during each input. Any other input will be regarded as illegal input.

   - After inputting all characters of the number, push enter button without any input to stop this time input. Then the printer displays 'Num' and means the number has been inputted and user are allowed to input next number. 

 ![](https://i.loli.net/2018/03/04/5a9af2854a2e3.png) 
 ![](https://i.loli.net/2018/03/04/5a9af8bf5d920.png)

- Search a number
   - Input search number
   - Get the result

 ![](https://i.loli.net/2018/03/04/5a9af73aed49b.png)

 ![](https://i.loli.net/2018/03/04/5a9af9cad138b.png)
- Illegal Input Character

  -  After input illegal character, printer displays 'Bad'. 
  -  Push enter button without any input to cancel this character input. 
  -  Then, input next character.(The last legal character has been inputted, so the user are allowed to input next character directly.)



![](https://i.loli.net/2018/03/04/5a9afbc44c13b.png)
![](https://i.loli.net/2018/03/04/5a9b20d4255b5.png)
![](https://i.loli.net/2018/03/04/5a9b211c4fbfe.png)


 