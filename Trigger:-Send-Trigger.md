Since we work on 64 bit we use the [[InpOut32 driver|http://www.highrez.co.uk/Downloads/InpOut32/default.htm]] to access ports, which comes with both a 32- and 64-bit version.

1. [[Download InpOut32|http://www.highrez.co.uk/scripts/download.asp?package=InpOutBinaries]]
1. Put the driver in the subfolder ...\code\*trigger*\
1. Install the driver by running *InstallDriver.exe*
1. Look up the port address in the device manager
   1. go to LPT. Then click on the resources tab.
   1. The address is displayed in hex-code, e.g. .
   1. You can convert the hex-code using *hex2dec* in MATLAB

In MATLAB you can now use the library:  

    loadlibrary('trigger/inpout32', 'trigger/inpout32.h') % loads the library (to be done once)
    calllib('inpout32', 'Out32', 888, 255) % sends the trigger-code 255 using port 888
    unloadlibrary('inpout32') % unloads the library