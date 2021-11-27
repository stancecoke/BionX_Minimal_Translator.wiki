Welcome to the BionX_Minimal_Translator wiki!

Short description:
This project makes it possible to run a BionX Motor without further BionX components like a BionX Battery or a BionX Console.

You can use any "no-name" Battery pack. You can use any Kunteng Display like KT-LCD3, KT-LCD5, see link in readme.

The schematic can be found in the [KiCAD-Folder](https://github.com/stancecoke/BionX_Minimal_Translator/blob/master/KiCAD/BMT.pdf)  

[Download an install the STM32 Workbench](https://www.ac6-tools.com/downloads/SW4STM32/install_sw4stm32_win_64bits-v2.9.exe)  
Open the Workbench, import the repo by file --> import --> git --> Projects from git --> clone URL. Copy the address 'https://github.com/stancecoke/BionX_Minimal_Translator' to the dialog window and choose an empty folder.  
Press the "run" button to start compiling and flashing.

For flashing, you'll need a [ST-LinkV2 Programmer](http://www.ebay.de/itm/ST-Link-V2-Link-fur-STM8-STM32-komp-USB-Programmer-Debugger-mit-SWIM-SWD-JTAG/172332741554?hash=item281fd4f3b2:g:5cQAAOSwFdtXz1gX)   

Connect it to the bluepill board by jumper wires  
GND-->GND  
3.3V-->3.3V  
SWDIO-->SWDIO  
SWCLK-->SWCLK   


![PCB](https://www.pedelecforum.de/forum/index.php?attachments/1605775269523-png.353014/)  

![PCB 3D](https://www.pedelecforum.de/forum/index.php?attachments/1602330426249-png.345508/)  

![Pinout BMT](https://endless-sphere.com/forums/download/file.php?id=298583)

[BOM at reichelt.de](https://www.reichelt.de/my/1772804).

**How to activate permanent regen (like negative levels in the original console):**  
Switch to the assistlevel "0", touch the brake lever, the brake symbol in the KT-Display is shown permanantly, switch to the wanted regen level.  
To disable permanent regen, do the same, go to assistlevel zero and touch the brake lever. The brake symbol disappears.

