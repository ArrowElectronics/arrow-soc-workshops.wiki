## Top-Level design

- In [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY), Add the additional required files to the project.

   - `Click Project -> Add/Remove Files in Project...` 
   - Navigate to the project folder and add the following files. 

| File | Description |
| --- | --- |
|datastormdaq_ghrd.qsys| Platform Designer IP reference file |
|datastormdaq_ghrd_top.v | edge detect verilog source file |
|datastormdaq_ghrd_timing.sdc | SDC Timing Constraints file |

- Click **OK** in the **Settings - system_top** window.

## Add assignments

- Perform the **Analysis & Synthesis** <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/synthesis_symbol.png" width="25" valign="middle" /> step to be able to add pin assignments,
- Open a Tcl Console in [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY) by selecting `View -> Utility Windows -> Tcl Console`,
   - At the tcl prompt, type 
 
    `$ cd ~/datastormdaq-workshop/socfpga_hw_workshop/datastormdaq_ghrd`      
    `$ source datastormdaq_ghrd_assign.tcl`

- This will assign all pins for the project. There are a few hundred so this will take a few minutes to complete.

- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" valign="middle" />.

## Convert the FPGA image file to the Raw Binary Format (RBF)

1. Open a Nios II Embedded Command Shell

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

2. Navigate to the FPGA image folder

        $ cd ~/datastormdaq-workshop/socfpga_hw_workshop/datastormdaq_ghrd/output_files 

3. Convert the FPGA image file to the RBF format

        $ quartus_cpf -c -o bitstream_compression=on datastormdaq_ghrd_top.sof soc_system.rbf
  
<br>  

***
<br>  

**[Next - Validating the GHRD with System Console](Validating-the-DataStorm-DAQ-GHRD-with-System-Console)**   
**[Back to - Adding other Peripherals](Add-other-DataStorm-DAQ-Peripherals)**  
**[Back to GHRD top](https://github.com/ArrowElectronics/arrow-soc-workshops/wiki/DataStorm-DAQ-Golden-Hardware-Reference-Design-(GHRD))**


