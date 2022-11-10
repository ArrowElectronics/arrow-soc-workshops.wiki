## Virtual Machine
A Virtual Machine (_VM_) running a Linux OS, is required when building the Workshops. The VM needs to run inside of a player like _VMware_&reg;.

## Micro SD Card

A Micro SD Card with at least 8GB of capacity is required.

## USB to Micro SD Card Adapter

A USB to Micro SD card adapter is required. [One like this](https://www.amazon.com/Anker-Portable-Reader-RS-MMC-Micro/dp/B006T9B6R2/ref=sr_1_4?crid=23EE0ALWFOPI3&dchild=1&keywords=usb+to+micro+sd+card+reader+adapter&qid=1608830596&sprefix=usb++to+micro+sd+card+reader%2Caps%2C177&sr=8-4) can be used.

## Install the USB Programmer

The USB Programmer provides a JTAG path to the Cyclone V SoC device. It supports programming and debug capability for developers. In order to use it with the Intel FPGA tools in the VM, the Windows drivers must be installed.

### DataStorm DAQ

If you are using the DataStorm DAQ then install the Arrow USB Programmer

[Download and install the Arrow USB Programmer Windows Drivers](https://shop.trenz-electronic.de/trenzdownloads/Trenz_Electronic/Software/Drivers/Arrow_USB_Programmer/Arrow_USB_Programmer_2.4/Arrow_USB_Programmer_2.4_win64.zip)

Connect the Arrow USB Programmer to the Virtual Machine. The image below will be visible after the DataStorm DAQ JTAG port is connected to the host computer. 
  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/arrow_blaster.png" width="300" hspace="40"/>

### Arrow SoCKit or DE10-nano

If you are using the Arrow SoCKit or DE10-nano, install the Quartus Prime Programmer.

[Download and install the Quartus Prime Programmer](https://cdrdv2.intel.com/v1/dl/getContent/757262/757276?filename=QuartusProgrammerSetup-22.1std.0.915-windows.exe)

The image below will be visible after the development kit JTAG port is connected to the host computer. 
  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/arrow_blaster.png" width="300" hspace="40"/>

## Install the VM and software  

A core i5 or i7 machine running Windows is required with at least 100 Gbytes of free disk space. The VM includes the Quartus and SoC EDS development tools. Yocto requires significant hard drive space to build its respective images.

### Getting the Workshop Virtual Machine (VM)
1. Download a [VMware Workstation Player&reg;](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
1. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/socfpga_workshop/Ubuntu+64-bit.7z) VM and unzip it.
1. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    1. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.

   **Note:** The default VM is configured for 32GB memory and 8 Processors. If your machine has less resources, make adjustments in the **_Edit virtual machine settings_**.

1. Click \"*Play virtual machine*\". You will be asked about copying or moving it, select \"*I Copied it*\". 
1. Select "Yes" when the message __Cannot connect the virtual device sata0:1 because no corresponding device is available on the host.Do you want to try to connect this virtual device every time you power on the virtual machine?__ is displayed
1. You should see the Ubuntu 64-bit VM in the image below. The password for the VM is _**soceds1**_

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" hspace="40"/> 



<br><br>  

## Clone the Workshop source code

* Open a shell in the VM player (Ctrl + Alt + T)

* Clone the workshop source code

        $ cd ~

        $ git clone -b warrior_20.1 https://github.com/arrow-socfpga/socfpga-workshop.git

        $ cd socfpga-workshop

## Open a web browser in the VM

Open the Firefox web browser in the VM. Close the Windows browser and continue following wiki page instructions only in the VM.

The Firefox browser will open with its Home page set to open to this content. Click the firefox icon on the desktop in the VM or follow the instructions below.

* Open a shell in the VM player (Ctrl+Alt+T)

        $ firefox

<br>


__[Return to Home](Home)__  