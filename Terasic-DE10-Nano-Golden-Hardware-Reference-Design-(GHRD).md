## Golden Hardware Reference Design
  
The [Golden Hardware Reference Design (GHRD)](https://rocketboards.org/foswiki/Documentation/GSRDGhrd) for the DE10-Nano provides a starter reference design. It includes a _[Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12)_ reference design that maps a number of HDL based [FPGA](
https://www.intel.com/content/www/us/en/products/programmable/fpga/new-to-fpgas/resource-center/overview.html) peripherals to the HPS (Hard Processor System) and the _[ARM Cortex-A9](https://developer.arm.com/ip-products/processors/cortex-a/cortex-a9)_ processors. This design is intended as a starting point for new designs.  

## Table of Contents

1. [Overview](#overview)
1. [HPS Address Maps](#hps-address-maps)
1. [Quartus build](#quartus-build)
1. [Creating project framework](Create-DE10-Nano-Project-Framework)
1. [Creating Processor System](Create-DE10-Nano-Processor-System)
1. [Adding other Peripherals](Add-other-DE10-Nano-Peripherals)
1. [Creating top-level design](Create-DE10-Nano-top-level-design)

## Overview
The Golden Hardware Reference Design is an important part of the GSRD and consists of the following components:

   - ARM Cortex&reg;-A9 MPCore HPS
   - Onchip RAM
   - One HPS User push-button input
   - One HPS reset push-button input
   - One HPS WARM reset push-button input
   - Two FPGA User push-button inputs
   - Eight user I/O for LED outputs
   - One HPS User LED output
   - JTAG Master
   - JTAG UART
   - System ID

   <img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/de10-nano-images/de10nano_ghrd_bd.png" width="800" /> 
  
<br><br>  
  
<details>  

  <summary><b>Resources</b></summary> 
  <ul> 
    <li>Quartus Info</li>
      <ul>
          <li><a href="https://www.youtube.com/watch?v=f2UQjNAfcOY">Quartus Intro video</a></li>  
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-platform-designer_18_1.pdf">Platform Designer</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-scripting.pdf">Scripting</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-design-constraints_18_1.pdf">Design Constraints</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-compiler.pdf">Design Compilation</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-design-optimization_18_1.pdf">Design Optimization</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-design-recommendations.pdf">Design Recommendations</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-programmer_18_1.pdf">Programming Intel FPGAs</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-design-debug.pdf">Debug Tools</a></li>
       </ul>
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_5v4_HPS_TRM.pdf">Cyclone V HPS Technical Reference Manual</a></li>  
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_51001.pdf">Cyclone V Overview</a></li>  
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_51002_datasheet.pdf">Cyclone V Datasheet</a></li>    
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_5v2_handbook.pdf">Cyclone V Handbook</a></li>    
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_5v3_xcvrs.pdf">Cyclone V Transceivers</a></li>
    <li><a href="https://www.intel.com/content/www/us/en/programmable/support/training/overview.html">Intel FPGA Training Courses</li>
  </ul>  

</details>


## HPS Address Maps

This section presents the address maps as seen from the HPS processor (Cortex-A9) side.

### HPS-to-FPGA Address Map

The memory map of soft IP peripherals, as viewed by the HPS (Cortex-A9) processor, starts at HPS-to-FPGA address offset 0xC000_0000.  
The offset of each peripheral in the FPGA portion of the SoC is as follows:

| __Periheral__ | __Address Offset__ | __Size (bytes)__ | __Attribute__ |
| --- | --- | --- | --- |
| onchip_memory2_0| 0x0_0000 | 64K | On-chip RAM as scratch pad |

### Lightweight HPS-to-FPGA Address Map

The memory map of system peripherals in the FPGA portion of the SoC as viewed by the HPS (Cortex-A9) processor, which starts at the lightweight HPS-to-FPGA base address 0xFF20_0000, is as follows:

| __Periheral__ | __Address Offset__ | __Size (bytes)__ | __Attribute__ |
| --- | --- | --- | --- |
| sys_id | 0x1_0000 | 8 | Unique system ID |
| led_pio | 0x1_0040 | 8 | LED output display |
| dipsw_pio | 0x1_0080 | 8 | Push button input |
| button_pio | 0x1_00c0 | 8 | DIP switch input |
| jtag_uart | 0x2_0000 | 8| JTAG UART console |

### Interrupt Routing

The HPS exposes 64 interrupt inputs for the FPGA logic. The following table lists the interrupts from soft IP peripherals to the HPS interrupt input interface.

| __Periheral__ | __Interrupt Number__ | __Attribute__ |
| --- | --- | --- |
| dipsw_pio | f2h_irq0 [0]| 2 DIP switch inputs (falling edge) |
| button_pio | f2h_irq0 [1]| 1 push button inputs (either level) |
| jtag_uart | f2h_irq0 [2]| JTAG UART |

## Quartus build
  
Use Quartus&reg; Prime Lite version 20.1. for the build. A full build should take between 25 to 60 minutes. The Build instructions will be described in a later section,.

The build will produce the following items:  

| File | Description |  
|------|-------------|
| .sof      |	SRAM Object File - FPGA programming file, resulted from compiling the FPGA hardware project   |  
| Handoff |	Folder containing a description of the hardware to be used by the Preloader Generator |    
  
<br>  
  

***
<br>  

__Next - [Create DE10-Nano Project Framework](Create-DE10-Nano-Project-Framework)__   

__Return to - [Getting Started with the DE10-Nano board](Getting-Started-with-the-DE10-Nano-board)__   
__Return to - [Custom SoC Workshop with the Terasic DE10-Nano](Custom-SoC-FPGA-Workshop-with-the-terasic-de10-nano)__   

