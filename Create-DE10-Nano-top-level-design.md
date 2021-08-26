# _Under Construction_  

## Top-Level design

- In [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY), Add the additional required files to the project.

   - `Click Project -> Add/Remove Files in Project...` 
   - Navigate to the project folder and add the Platform Designer file. 

| File | Description |
| --- | --- |
|de10nano_ghrd.qsys| Platform Designer IP reference file |


- Click **OK**.

## Add assignments

- Perform the **Analysis & Synthesis** <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/synthesis_symbol.png" width="25" valign="middle" /> step to be able to add pin assignments,
- Open a Tcl Console in [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY) by selecting `View -> Utility Windows -> Tcl Console`,
   - At the tcl prompt, type 
 
    `$ cd ~/socfpga-workshop/socfpga_hw_workshop/de10nano_ghrd`      
    `$ source de10nano_ghrd_assign.tcl`

- This will assign all pins for the project.

- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" valign="middle" />.

## Convert the FPGA image file to the Raw Binary Format (RBF)

1. Open a Nios II Embedded Command Shell

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

2. Navigate to the FPGA image folder

        $ cd ~/socfpga-workshop/socfpga_hw_workshop/de10nano_ghrd/output_files 

3. Convert the FPGA image file to the RBF format

        $ quartus_cpf -c -o bitstream_compression=on de10nano_ghrd_top.sof soc_system.rbf
  
<br>  

***
<br>  

**Next - [Validating the GHRD with System Console](Validating-the-DE10-Nano-GHRD-with-System-Console)**   

**Return to - [Adding other Peripherals](Add-other-DE10-Nano-Peripherals)**  
**Return to - [GHRD top](https://github.com/ArrowElectronics/arrow-soc-workshops/wiki/Terasic-DE10-Nano-Golden-Hardware-Reference-Design-(GHRD))**


