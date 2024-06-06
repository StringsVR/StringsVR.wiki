# Welcome to the StringsVR wiki!

# Getting Started
Here you will find everything you need to know and build StringsVR. If you have any questions or need help DM me on discord @stringsbutalt.

**(NOTE: StringsVR is NOT a standalone headset is a extra layer to be added to HadesVR or Relativity for Wireless Ability)**

# Software

## Setup On Windows

### Virtual Display
Virtual Display will be used as a ghost display for sunshine to stream to. (This will help save on GPU stats while not in use).

Navigate to "VR-Middleware/Virtual Display/"
Run "installCert.bat" as Administrator.

Open Device Manager
Click on any device. Navigate to the top and click Action -> Add legacy hardware.

Click Next -> Next -> Next -> Next -> Have Disk.

Navigate back to "VR-Middleware/Virtual Display/" and select "iddsampledriver.inf"

Click Next -> Next -> Finish.

If done correctly your screen should flash and you should hear a new device connected sound. 

Go to Win10 Settings -> Display.

You should see a new display added. Click on that display scroll down to "Display resolution" and select the resolution of your HMD Screen.

### Sunshine
Install [Sunshine](https://github.com/LizardByte/Sunshine/releases/download/v2024.601.193044/sunshine-windows-installer.exe)

Go through the installer and setup a account with a password. After the setup completes login and click "Applications". Click "Add New"

Set the Application Name to "VR". Navigate to "Command Preparations" & "Click New". Set the Undo Command as "taskkill /f /im vrmonitor.exe" and select Elevated.

Navigate to "Detached Commands" & "Add Detached Commands". Paste the directory of \VR-Middleware\vr.bat into the textbox. Scroll Down and click "Save"

### Monitor Switcher
Monitor Switcher is used to switch the sunshine stream to the Virtual Display which is what your VR screen will be streamed on.

**TODO**

##Setup On Pi