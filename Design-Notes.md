# OverView

1. We contrive to implement OOP design for each hardware component of the von Neumann Architecture.
2. Each concept of the architecture has been implemented as a Java interface or an ADT.  
3. The working process of a machine is simulated by method invocations.
4. Technology selection
    - 4.1 JavaFx: MVC framework, which builds the UI with FXML (similar syntax as HTML) and CSS.
    - 4.2 Apache Maven: Provides software life cycle management support.
    - 4.3 Junit 4: Unit test framework that we use to test Service Components.
    - 4.4 GitHub: Version control, product release, issue report and assignment.

# Feature highlights
1. 2-way Data Flowing (MVC and Observer pattern)
    - 1.1 View to Model  
    When a data change happens on simulator interface (View), it will be captured in Controller,
    then sent to Service ADTs (Model) for further handling. (Powered by JavaFx)  
    
    - 1.2 Model to View  
    When a data change happens within a Service ADT (Model), the Service ADT will notify 
    Controller about it, then Controller renders the change on simulator interface (View). 
    (Powered by Java Observer and Observable)  
    ![](https://i.loli.net/2018/02/09/5a7d3784869ac.png)
    
2. Binary to Instruction  
Reflection is used in converting 16-bits binary data to an instruction.

3. Singleton ADTs  
As simulator has only 1 CPU, 1 DRAM module and 1 PC register... 
Those ADTs are implemented as singletons accordingly.

4. JSON ROM loader  
Binary instructions are stored and loaded as JSON objects in ROM. (Powered by Google GSON)




## Project 1

1. CPU  
   - Registers  
     Register interface is a generic interface, 
     the type variable is to be set in every class that implements this interface.
       
   - Control Unit  
     Schedules the synchronous running of a 3-phases instruction (fetch, decode, execute),
     or the asynchronous running of pipe-lined instructions (feature to be implemented).
     
2. DRAM
    - DRAM Address  
      Implements Binary interface, 12-bits Binary.
    - DRAM Data  
      Implements DRAMData interface (extends Binary interface), 16-bits Binary.
    - DRAM  
      Reads and writes DRAMData type by DRAMAddress type.
      
3. Instruction
    - Instruction interface  
      Defines behaviors of Instruction, breaks an Instruction into 3 tasks (onFetch, onDecode, onExecute)
    - InstructionImpl  
      Implements Instruction interface, super class of any Instruction.
    - LSImpl (LS is for Load and Store)  
      Extends InstructionImpl, overrides onDecode method.
    - LDAImpl, LDXImpl, LDRImpl, STXImpl, STRImpl  
      Extends LSInstructionImpl, overrides onExecute method.
        
  ![Machine.png](https://i.loli.net/2018/02/11/5a7f6d907edeb.png)
  
**********

## Project 2
1. SRAM
    - Cache interface  
    Defines behaviors of Cache, including write to lower level storage media or read lower level storeage. 
    - SRAM interface  
    SRAM interface extends Cache interface, for SRAM is the cache of DRAM. SRAM reads and writes upon DRAM address.
    - SRAMImpl  
    Implements SRAM interface, use FIFO policy to manage data blocks, capacity: 16 blocks.
    - DRAMBlock interface  
    A container that reads and writes DRAM data, capacity : 4 words.
2. IO Devices
    - Device interface  
    Accepts machine input and outputs to outside or the other way around.
    - Printer  
    Implements Device interface, accepts machine input and display output to user.
    - Keyboard  
    Implements Device interface, accepts user input and outputs it to machine.  
    
3. Instruction
    - TransferImpl (Transfer instruction)  
      Extends InstructionImpl, overrides onDecode method, super class of JCC, JGE, JMA, JNE, JSR, JZ, RFS, SOB.
    - airthRCImpl (Arithmetic and Logical instruction)  
      Extends InstructionImpl, overrides onDecode method, super class of RRC, SRC.
    - arithRRImpl (Arithmetic and Logical instruction)  
      Extends InstructionImpl, overrides onDecode method, super class of MLT，DVD, AND, OR, NOT, TRR.
    - arithRXAImpl (Arithmetic and Logical instruction)  
      Extends InstructionImpl, overrides onDecode method, super class of AIR, SIR, AMR, SMR.
    - IOImpl (IO instruction)  
      Extends InstructionImpl, overrides onDecode method, super class of OUT, IN.   

![Imgur](https://i.imgur.com/adkjJeC.jpg)


## Project 3
## Project 4