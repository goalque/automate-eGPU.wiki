
It’s a common belief that Macs need a “Mac EFI” in order to show the boot screen or Apple logo. As to new TB Macs, I had a theory that this is not true. There is always a protocol how the computer talks with the GPU. Macs are not an exception to this rule. After browsing of several hundred pages of specification white papers how EFI works, I got an idea that finally took a form of EFI application.

The development version, which is not available for public, is nearly a full-fledged eGPU boot manager. Push the power button of your 2014 Mac mini or nMP, and the custom welcome screen appears on your eGPU monitor, without having to go through Apple's startup manager by holding down the Option key. If the internal HDMI interface is in use, select “Switch screen”, and the screen output is switched between integrated and external graphics in real time. My EFI app makes also Maxwell cards (such as GTX 980 / GTX 980Ti) Mac friendly with the Nvidia’s original PC UEFI rom. R9 AMDs are compatible out of the box.
 
The demo application has the following restrictions:
* Doesn’t include “Launch on Startup” option
* The UEFI driver is downloaded into memory from the USB stick when you power on your Mac whereas the development version reads the driver from the eGPU on the fly
* “Load Windows”, “Load OS X” and “Disable dGPU” and “Warm restart” are restricted for a MBP11,5.
* You still need to use automate-eGPU.sh script in OS X
 
The application detects your Mac hardware: Model Identifier, CPU, integrated/dedicated GPUs, and eGPU.
 
I explain the menu options briefly,
 
1. **Load OS X**. Loads OS X immediately if "Warm restart" is turned off. If once selected, the app remembers the selection on next boot and [*] is shown at the end of the row.

2. **Load Windows**. Loads Windows immediately if "Warm restart" is turned off. If once selected, the app remembers the selection on next boot and [*] is shown at the end of the row.

3. **Switch screen**. Values [iGPU or eGPU]. If the value [eGPU] is activated output on startup and "Load GOP drivers" is turned on, automate-eGPU EFI welcome screen appears on the monitor which is connected to an external GPU.

4. **Warm restart ON/OFF**. When booting from cold power state, the app waits for 5 seconds, then restarts the Mac before chain loading to Windows/OS X. If menu option (1) or (2) is selected after this is turned on, additional restart is not carried out but 5 seconds delay is still valid before booting to the default OS of this application (different than Apple's default).

5. **Disable dGPU ON/OFF**. Disables dGPU completely on next boot when turned on and activates iGPU.

6. **Load GOP drivers ON/OFF**. Loads eGPU.rom and creates eGPU.efi which is loaded on next boot.

7. **Launch on startup**. Value [ON] will force Mac to boot automatically from the USB. Remember to turn this off or choose "Reset system" to have normal boot behaviour.
 
**F1** = Cold restart, **F2** = Shut Down
 
The UI is programmed from the scratch by calling Simple Text Output Protocol methods, no dependencies on GRUB or rEFInd. I like to keep things simple.
Install procedure is straightforward:

1. Format an USB stick in OS X Disk Utility (Choose Erase, Format: MS-DOS (FAT), Scheme: Master Boot Record)
2. Create a folder structure in Finder as follows: [EFI/Boot/bootx64.efi EFI/Boot/eGPU.rom], where eGPU.rom is your VBIOS file. The app detects if the ROM contains UEFI section. If not, “Switch screen” doesn’t work.
3. Power on Mac with eGPU connected, hold down Option key and choose "EFI Boot" disk.
 
I don’t see much practical advantage in implementing Apple’s startup manager via eGPU, since all the Thunderbolt Macs have integrated or dedicated graphics for this purpose. Well, I was curious, so I did it anyway.
 
I noticed byte flipping when I compared the PCI binary path in closed clam-shell mode vs lid open. This observation led me to reconstruct the PCI path to point to eGPU, restarted the Mac by holding Option key down, and Apple’s native boot screen was mirrored to the eGPU monitor with a PC UEFI card. No Mac EFI. If the path is not correct byte by byte till the end, there is a high risk that your Mac may remain into black screen loop. So this feature is not included in demo.
 
That’s enough about boot screens. I promised Optimus automation for a MBP11,5, and it is provided as “Disable dGPU ON/OFF” option. You will see black screen about 10 seconds, but the internal display is activated as soon as Windows has loaded.
 
Remember that you use this demo app at your own risk, it’s not optimized and there are likely bugs. I’m not responsible if your Mac won’t boot. This proof-of-concept app is free and for personal use only.

<table>
<tr>
<td>
![](http://i.imgur.com/W5of4CF.jpg)
</td>
<td>
![](http://i.imgur.com/wzH1Ll9.jpg)
</td>
<td>
![](http://i.imgur.com/I67ytcA.jpg)
</td>
</tr>
</table
<td>


