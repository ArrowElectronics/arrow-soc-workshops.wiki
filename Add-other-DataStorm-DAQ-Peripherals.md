Peripherals in the GHRD are added in this section and the finishing touches are done to the [Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12) build.

The peripherals that will be added:  
[Avalon MM Pipeline Bridge](#add-avalon-mm-pipeline-bridge)\
[JTAG to Avalon Master Bridges](#add-jtag-to-avalon-master-bridges)\
[System ID](#add-the-System-id-peripheral)\
[On-chip Memory](#add-onchip-memory)\
[JTAG UART](#add-jtag_uart)\
[Interrupt Latency Counter](#add-interrupt-latency-counter)\
[Push Button IP](#add-push-button-ip)\
[DIP Switch IP](#add-dip-switch-ip)\
[LED IP](#add-led-ip)\
[In-System Sources and Probes](#add-in-system-sources-and-probes)\
[Interrupt Capture Module](#add-interrupt-capture-module)\
[Assign Base Addresses and Interrupt Numbers](#assign-base-addresses-and-interrupt-numbers)

All of the peripherals will be added before any connections are made. Because they are not connected, errors in red will appear in the _Messages_ window. Ignore these for now, they will all go away after the connections, addresses, and interrupts are assigned at the end of this section.


## Add Avalon MM Pipeline Bridge
- Type "pipeline" in the IP Catalog search bar to filter the component library
- In the _IP Catalog_ under _Basic Functions > Bridges and Adaptors > Memory Mapped_ find the **Avlaon-MM Pipeline Bridge** 
- Double-click it to add it to the **System Contents**
- The dialog box for the component settings will be displayed
- Check the box for _Use automatically-determined address width_
- Leave the rest of the setting at their default
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/AvalonPipelineBridge.png" width="600" />  

- Click **Finish**
- Leave the default name **mm_bridge_0**  

- Connect its __clk__ port to __clk_0.clk__ spine.
- Connect its __reset__ port to __clk_0.clk_reset__ spine.
- Connect its __s0__ port to the __hps_0.h2f_lw_axi_master__ port.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/AvalonPipelineBridgeConnections.png" width="700" />

## Add JTAG to Avalon Master Bridges
- Type "jtag" in the IP Catalog search bar to filter the component library.
- In the _IP Catalog_ under _Basic Functions > Bridges and Adaptors > Memory Mapped_ find the **JTAG to Avalon Master Bridge**  
- Double-click it to add it to the **System Contents**. 
- Click **Finish**
- Repeat this two more time to create a total of three JTAG to Avalon Master Bridges
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/JTAG_master.png" width="600" />  

- Rename them as follows: **fpga_only_master**, **f2sdram_only_master**, and **hps_only_master**
- Connect __fpga_only_master.clk__, __f2sdram_only_master.clk__, and __hps_only_master.clk__ to __clk_0.clk__ spine.
- Connect __fpga_only_master.clk_reset__, __f2sdram_only_master.clk_reset__, and __hps_only_master.clk_reset__ to __clk_0.clk_reset__ spine.
- Connect __f2sdram_only_master.master__ to __hps_0.f2h_sdram0_data__ port.
- Connect __hps_only_master.master__ to __hps_0.f2h_axi_slave__ port.


<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/JTAG_master_connections.png" width="700" />  

## Add the System ID Peripheral
- Type "system id" in the [IP Catalog](https://www.intel.com/content/www/us/en/programmable/quartushelp/18.1/index.htm#hdl/mega/mega_view_megawiz.htm) search bar to filter the component library.
- In the _IP Catalog_ under _Basic Functions > Simulation; Debug and Verfication > Debug and Performance_ find the **System ID Peripheral Intel FPGA IP**  
- Double-click it to add it to the **System Contents**. 
- In the wizard, make the following settings and change the **32 bit System ID** parameter to `0xabcd3210`
- Click **Finish**.
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/systemID.png" width="600" />  

- Rename the peripheral to **sysid_qsys**.  
- Connect its __clk__ port to __clk_0.clk__ spine.
- Connect its __reset__ port to __clk_0.clk_reset__ spine.
- Connect its __control_slave__ to __fpga_only_master.master__ and __mm_bridge_0.m0__ ports.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/systemIDconnections.png" width="700" />  

## Add Onchip Memory
- Type "onchip" in the IP Catalog search bar to filter the component library.
- In the _IP Catalog_ under _Basic Functions > On Chip Memory_ find the **On Chip Memory (RAM or ROM) Intel FPGA IP**  
- Double-click it to add it to the **System Contents**  
- Set the _S1 Data width_ to **64** and the _Total memory size_ to **65536** _bytes_  
- Leave the rest of the setting at their default  
- Click **Finish**  
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/ocram.png" width="600" />  

- Leave the default name **onchip_memory2_0**  
- Connect its __clk1__ port to __clk_0.clk__ spine.
- Connect its __reset1__ port to __clk_0.clk_reset__ spine.
- Connect its __s1__ port to __fpga_only_master.master__ and __mm_bridge_0.m0__ ports.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/ocram_connections.PNG" width="700" />  


## Add JTAG UART
- Type "jtag_uart" in the IP Catalog search bar to filter the component library.
- In the _IP Catalog_ under _Interface Protocols > Serial_ find the **JTAG UART Intel FPGA IP**  
- Double-click it to add it to the **System Contents**  
- Leave the default settings
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/JTAG_UART.png" width="600" />  

- Click **Finish**  
- Rename it **jtag_uart**  
- Connect its __clk__ port to __clk_0.clk__ spine.
- Connect its __reset__ port to __clk_0.clk_reset__ spine.
- Connect its __avalon_jtag_slave__ port to __fpga_only_master.master__ and __mm_bridge_0.m0__ ports.
- Connect its __irq__ port to __hps_0.f2h_irq0__ port.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/JTAG_UARTconnections.png" width="700" />  

## Add Interrupt Latency Counter
- Type "interrupt" in the IP Catalog search bar to filter the component library
- In the _IP Catalog_ under _Processors and Peripherals > Inter-Process Communication_ find the **Interrupt Latency Counter Intel FPGA IP** 
- Double-click it to add it to the **System Contents**
- Change the _IRQ_PORT_COUNT_ to 3
- Leave the rest of the setting at their default
- Click **Finish**
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/ILC.png" width="600" />  

- Rename it **ILC**
- Connect its __clk__ port to __clk_0.clk__ spine.
- Connect its __reset_n__ port to __clk_0.clk_reset__ spine.
- Connect its __avalon_slave__ port to __fpga_only_master.master__ and __mm_bridge_0.m0__ ports.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/ILCconnections.png" width="700" />  

## Add Push Button IP
-Find the **PIO (Parallel I/O) Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to **1** and the Direction to **Input**
- In the **Edge capture register** section check the **Synchronously capture** box and set the Edge Type to **FALLING**
- Check the **Generate IRQ** box and set the IRQ Type to **EDGE**
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/push_button.png" width="600" />  

- Click **Finish**  
- Rename it **button_pio**. To do this, highlight the peripheral and either hit F2 or right-click and select _Rename_.    
- Double-Click in the Export column of **external_connections** and press the **enter** key to accept the default export name.
- Connect its __clk__ port to __clk_0.clk__ spine.
- Connect its __reset__ port to __clk_0.clk_reset__ spine.
- Connect its __s1__ port to __fpga_only_master.master__ and __mm_bridge_0.m0__ ports.
- Connect its __irq__ port to __hps_0.f2h_irq0__ and __ILC.irq__ ports.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/button_connections.png" width="700" />

## Add DIP Switch IP
- Type "pio" in the IP Catalog search bar to filter the component library.
- In the _IP Catalog_ under _Processors and Peripherals > Peripherals_ find the **PIO (Parallel I/O) Intel FPGA IP**  
- Double-click it to add it to the **System Contents**. 
- Set the Width to `2` and the Direction to `Input`
- Check both boxes in the **Edge capture register** section and set the **Edge Typ:** to **ANY**
- Check the **Generate IRQ** box and set the **IRQ Type:** to **EDGE**
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/DIPswitches.png" width="600" />  

- Click **Finish**.
- Rename it **dipsw_pio**. 
- Double-Click in the Export column of **external_connections** and press the **enter** key to accept the default export name.
- Connect its __clk__ port to __clk_0.clk__ spine.
- Connect its __reset__ port to __clk_0.clk_reset__ spine.
- Connect its __s1__ port to __fpga_only_master.master__ and __mm_bridge_0.m0__ ports.
- Connect its __irq__ port to __hps_0.f2h_irq0__ and __ILC.irq__ ports.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/dipsw_connections.png" width="700" />


## Add LED IP
-Find the **PIO (Parallel I/O) Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to `2` and the Direction to **Output**
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/led.png" width="600" />  

- Click **Finish**
- Rename it **led_pio**
- Double-Click in the Export column of **external_connections** and press the **enter** key to accept the default export name.
- Connect its __clk__ port to __clk_0.clk__ spine.
- Connect its __reset__ port to __clk_0.clk_reset__ spine.
- Connect its __s1__ port to __fpga_only_master.master__ and __mm_bridge_0.m0__ ports.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/led_connections.png" width="700" />


## Add In-System Sources and Probes
- Type "probes" in the IP Catalog search bar to filter the component library
- In the _IP Catalog_ under _Basic Functions > Simulation; Debug and Verification > Debug and Performance > Intel FPGA In-System Sources & Probes_ find the **Intel FPGA In-System Sources & Probes** 
- Double-click it to add it to the **System Contents**
- Change the _The 'Instance ID' of this instance (optional)_ to **RST**
- Change the _Probe Port Width[0..512]_ to **0**
- Change the _Source Port Width[0..512]_ to **3**
- Check the box for _Use Source Clock_
- Leave the rest of the setting at their default
- Click **Finish**
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/source_probes.png" width="600" />  

- Leave the default name **in_system_sources_probes_0**  
- Double-Click in the Export column of **sources**, type "issp_hps_resets", then press the **enter** 
- Connect its __source_clock__ port to __clk_0.clk__ spine.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/source_probes_connections.png" width="700" />

## Add Interrupt Capture Module
- In the _IP Catalog_ under _Other_ find the **Interrupt Capture Module** 
- Double-click it to add it to the **System Contents**
- Leave the settings at their default
- Click **Finish**
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/intr_capturer.png" width="600" />  

- Leave the default name **intr_capturer_0**  
- Connect its __clock__ port to __clk_0.clk__ spine.
- Connect its __reset_sink__ port to __clk_0.clk_reset__ spine.
- Connect its __avalon_slave_0__ port to __fpga_only_master.master__ and __mm_bridge_0.m0__ ports.
- Connect its __interrupt_receiver__ port to the __hps_0.f2h_irq0__ port.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/intr_capturer_connections.png" width="700" />


## Assign Base Addresses and Interrupt Numbers

Normally, IP base addresses are assigned by performing this step: 
   From the [Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12) menu bar, select `System -> Assign Base Addresses`.  
**BUT** in this case, we need to assign the base addresses manually and lock them because the Linux device tree is expecting them to be assigned at specific addresses. To do this double-click the address in the **Base** column and modify it, then click the **open lock** icon to the left of it to **lock** the address.  


  
Make the following assignments  
  
| Port | Base Address | Interrupt (if applicable) |
|------|--------------|-----------|
| mm_bridge_0 | 0x0000_0000 | N/A |   
| button_pio | 0x0001_00c0 | IRQ #1 |    
| dipsw_pio | 0x0001_0080 | IRQ #0 |
| led_pio | 0x0001_0040 | N/A |
| onchip_memory2_0| 0x0000_0000 | N/A |
| jtag_uart | 0x0002_0000 | IRQ #2 |
| ILC | 0x0004_0000 | N/A |
| sysid_qsys | 0x0001_0000 | N/A |
| intr_capturer_0 | 0x0003_0000 | N/A |    
  
<br>  

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/address_map.png" width="850" /> 

## Specify Interconnect Requirements

There are a few directives that Platform Designer requires in order to generate the design.
- Click on the **Interconnect Requirements** tab
- Change the **Limit interconnect pipeline stages to** to **3**
- Change one of the 4 Requirements by clicking on it and using the available settings to reflect that shown in the image below. This will allow the **hps_only_master** secure access to the hps memory map
 


<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/interconnect_req.png" width="850" /> 

## Conclude settings in Platform Designer

If there are no messages in red color (or error messages), do the following:
- Click the **Generate HDL** button in the bottom right of the window 
- Click **Generate** in the **Generation window** that pops up
- Click **Close** in the **Save System** window
- Click **Close** when the **Generate** window finishes
- Optionally, close the [Platform Designer](https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-platform-designer_18_1.pdf) by clicking **Finish**  

If there are error messages in red then you very likely made a mistake or missed something. Read the message to understand the location and nature of the problem to help figure how to fix.  

<br>  

***  
 

**Next - [Creating Top-Level Design](https://github.com/ArrowElectronics/arrow-soc-workshops/wiki/Create-DataStorm-DAQ-top-level-design)**  

**Return to - [Creating Processor System](https://github.com/ArrowElectronics/arrow-soc-workshops/wiki/Create-DataStorm-DAQ-Processor-System)**  
**Return to - [GHRD top](https://github.com/ArrowElectronics/arrow-soc-workshops/wiki/DataStorm-DAQ-Golden-Hardware-Reference-Design-(GHRD))**  