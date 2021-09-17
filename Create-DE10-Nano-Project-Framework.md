# _Under Construction_  

# Create the project framework

## Launch [Quartus&reg; 20.1](https://www.youtube.com/watch?v=Ah6XQUHTumo) 

- Open a shell (Ctrl + Alt + T)

        $ ~/intelFPGA_lite/20.1/quartus/bin/quartus &

## Use the **New Project Wizard** to create a new project. 

- Open the New Project Wizard

        File --> New Project Wizard

- Click __Next>__
- Set the project’s working directory to **/home/soceds/socfpga-workshop/socfpga_hw_workshop/de10nano_ghrd**. Set the project name to be **de10nano_ghrd**, and the top-level design entity to **de10nano_ghrd_top** and click **Next>**.  

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/de10-nano-images/de10_NewProjectwizard1.png" width="700" />


- On the next screen select **Empty project** and click **Next>**.  

- On the **Add Files** screen select the `.v` and `.sdc` files. Click __Open__.  

  ___Note:___ _Only the `.v` file may be visible.  In the File Name category, select __All Files__ to see all files._  

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/de10-nano-images/AddFiles_de10.png" width="700" />  
<br>    

- click **Next>** to add files.  
  

- On the next screen, select a device. Use the filtering boxes or scroll through the list of available **[Cyclone&reg; V SX Mainstream](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_51001.pdf)** devices to arrive at the **5CSXFC6C6U23I7** and select it. Then click **Next>**, then **Finish**.
  
<!--  
The device depicted here should work, and be correct.  However the one depicted below is the one that loaded and was in the source download from terasic github
<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/DSD_images/SelectDevice.png" width="700" />  
-->  

<img src="https://github.com/ArrowElectronics/arrow-soc-workshops/blob/warrior/de10-nano-images/device_selection.png" width="700" />
<br><br>  
  

***

__Next - [Create Processor System](https://github.com/ArrowElectronics/arrow-soc-workshops/wiki/Create-DE10-Nano-Processor-System)__  

__Return to - [Building the Golden Hardware Reference Design (GHRD)](Terasic-DE10-Nano-Golden-Hardware-Reference-Design-(GHRD))__  
  