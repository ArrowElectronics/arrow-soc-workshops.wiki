The hardware layer for the custom board now exists. Add this layer to the build and reference the newly defined my-custom-soc-board MACHINE. Finally, build the custom __console-image-minimal__, copy the image to an SD card and boot the custom board. 

## Change the Configuration to Build for the my-custom-soc-board MACHINE

The MACHINE variable in the .../poky/build/conf/local.conf file specifies the machine for the build. For this example, set the MACHINE variable to "my-custom-soc-board". 

1. Open the .../poky/build/conf/local.conf file in the default editor, gedit
2. Navigate to the line MACHINE ?= "cyclone5". 
3. Change the line to read. MACHINE ?= "my-custom-soc-board"
4. Save the file.


## Add the meta-my-custom-soc-board Layer to the Layer Configuration File

Ensure that the OE environment is set up correctly. Open a shell (Ctrl+Alt+T)

        $ cd ~/socfpga-workshop/socfpga_yocto_workshop/poky
        $ source oe-init-build-env

Before you can use a layer during a build, you must add it to your bblayers.conf file, which is found in the Build Directory's conf directory.

First remove the meta-altera layer used previously. Use the bitbake-layers add-layer command to add the layer to the configuration file:

        $ bitbake-layers remove-layer ../meta-altera
        $ bitbake-layers add-layer ../meta-my-custom-soc-board



## Build the custom console-image-minimal

Repeat the build. This will incrementally build portions of code specific to the my-custom-soc-board MACHINE and the Linux version selected. This build will not take as long as the previous build since it will be incremental.

        $ bitbake console-image-minimal

If the build fails before completion, rerun  **bitbake console-image-minimal**. Failures can occur due to dependencies and out of order execution.

## Copy the Linux image to a micro SD card.

Yocto builds a complete SD card image, including formatting for binary, FAT, and Linux partitions. 

Insert a micro SD card (at least 4GB) into a USB adaptor. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card adaptor into a USB slot. The new drive letter will show up as /dev/sdX/ where 'X' represents the actual letter (a,b,c,d etc).

        $ cat /proc/partitions

Use the dd utility to write the yocto image to the SD card. 

 ***Exercise caution: _dd_ targeted at an incorrect drive letter can brick your computer!***

        $ sudo dd if=tmp/deploy/images/my-custom-soc-board/console-image-minimal-my-custom-soc-board.wic of=/dev/sdX bs=1M seek=0
        $ sudo sync

Eject the mounted drive before removing the SD card media.

## Boot the Linux image.  *** sjk add snapshots to configure boards for boot.

<br>

**DE10-nano**

* Plug in the SD card.
* Press the Warm Reset button to begin the boot.

<br>

**DataStorm DAQ**

* Plug in the SD card.
* Set the jumpers as shown.
* connect a micro-USB between the DataStorm DAQ and a PC
* Open a terminal program set to 115200 baud, and connected to the proper COM port.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/custom-image-boot-DSD.png" width="300" hspace="30"/>

* Plug in the Power Adapter and press the __HPS RST WARM__ Button to begin the boot.
* Use __root__ for  login

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/custom-image-boot-DSD-console.png" width="700" hspace="30"/>

<br><br>

**SoCKit**

* Plug in the SD card.

* Press the Warm Reset button to begin the boot.

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/warm-reset.png" width="300" hspace="30"/>

* Use __root__ for  login

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/SoCKit-boot-log.png" width="700" hspace="30"/>

## Review the boot log

Review the console boot log. The reader should see many of the custom layer features reflected there. A [copy of the expected boot log](https://github.com/ArrowElectronics/arrow-soc-workshops/blob/master/boot_log.pdf) has been provided. All relevant customizations are shown highlighted. 

Show references to the customization

__[Next - Examine the live system](examine-the-live-system)__

__[Return to - Review the Linux Kernel recipe](review-the-linux-kernel-recipe)__

__[Return to - Building a Custom Linux BSP for SoC FPGA Systems Using the Yocto Project](Building-a-Custom-Linux-BSP-for-SoC-FPGA-Systems-Using-the-Yocto-Project#table-of-contents)__



