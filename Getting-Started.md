# Welcome to the StringsVR wiki!

# Getting Started
Here you will find everything you need to know and build StringsVR. If you have any questions or need help DM me on discord @stringsbutalt.
These docs are RLLY barebones rn and not very detailed. I would wait a bit till I finish these.

**(NOTE: StringsVR is NOT yet a standalone headset is a extra layer to be added to HadesVR or Relativity for Wireless Ability)**

# Software

## Setup On Windows

### Virtual Display
Virtual Display will be used as a ghost display for sunshine to stream to. (This will help save on GPU stats while not in use).

Navigate to "VR-Middleware/Virtual Display/"
Run "installCert.bat" as Administrator.

Open Device Manager
Click on any device. Navigate to the top and click Action -> Add legacy hardware.

![1](https://github.com/StringsVR/StringsVR/blob/main/Wiki/Win/Virtual%20Display/1.png)

Click Next -> Next -> Next -> Next -> Have Disk.

![2](https://github.com/StringsVR/StringsVR/blob/main/Wiki/Win/Virtual%20Display/2.png)

Navigate back to "VR-Middleware/Virtual Display/" and select "iddsampledriver.inf"

Click Next -> Next -> Finish.

If done correctly your screen should flash and you should hear a new device connected sound. 

Go to Win10 Settings -> Display.

You should see a new display added. Click on that display scroll down to "Display resolution" and select the resolution of your HMD Screen.

![3](https://github.com/StringsVR/StringsVR/blob/main/Wiki/Win/Virtual%20Display/3.png)

### Sunshine
Install [Sunshine](https://github.com/LizardByte/Sunshine/releases/download/v2024.601.193044/sunshine-windows-installer.exe)

Go through the installer and setup a account with a password. After the setup completes login and click "Applications". Click "Add New"

Set the Application Name to "VR". Navigate to "Command Preparations" & "Click New". Set the Undo Command as "taskkill /f /im vrmonitor.exe" and select Elevated.

Navigate to "Detached Commands" & "Add Detached Commands". Paste the directory of \VR-Middleware\vr.bat into the textbox. Scroll Down and click "Save"

![1](https://github.com/StringsVR/StringsVR/blob/main/Wiki/Win/Sunshine/1.png)


### USB/IP

 - Navigate to "\VR-Middleware\USBIP".
 - Install usbip_test.pfx (password: usbip)

![1](https://github.com/StringsVR/StringsVR/blob/main/Wiki/Win/USBIP/1.png)
![2](https://github.com/StringsVR/StringsVR/blob/main/Wiki/Win/USBIP/2.png)

 - Certificate should be installed into
 - "Trusted Root Certification Authority" in "Local Computer" (not current user) and "Trusted Publishers" in "Local Computer" (not current user
 - Run CMD as Administrator and run the command "bcdedit.exe /set TESTSIGNING ON" and restart your PC.

### Monitor Switcher
Monitor Switcher is used to switch the sunshine stream to the Virtual Display which is what your VR screen will be streamed on.

**(NOTE: Come back to this step after you have setup Moonlight & Sunshine)**

Stream your PC to another device such as a phone or your RPI4 while doing this step **THIS IS REQUIRED**. 

 - Navigate to "\VR-Middleware\MPS", open "MonitorSwitcherGUI.exe", it will now appear on your side bar.

 - Navigate to Win10 Settings -> Display. Scroll down to multiple displays and make sure its set to "Extend These Displays". 
 
 - Go to your side bar and click the Monitor. Save Profile -> New Profile. Name it "pc" -> Ok.

![1](https://github.com/StringsVR/StringsVR/blob/main/Wiki/Win/MPS/1.png)

 - Navigate back to Win10 Settings -> Display. Scroll down to multiple displays and make sure its set to "Show only Blank" (Blank should be the number of your virtual monitor).

 - If done right your screen will flash black and you'll be on the 2nd display. 

 - Go to your side bar and click the Monitor. Save Profile -> New Profile. Name it "vr" -> Ok.

 - Go to your side bar and click the Monitor. Click pc.

 - Navigate to "\VR-Middleware\vr.bat". Replace USER with your account on both lines its used.

**"\MPS\MonitorSwitcher.exe -load:C:\Users\USER\AppData\Roaming\MonitorSwitcher\Profiles\"**

![2](https://github.com/StringsVR/StringsVR/blob/main/Wiki/Win/MPS/2.png)

## Setup On Pi

### USB/IP
On Your Pi4 (Make sure to have PiOS no desktop). 

 - Run "sudo apt-get install usbip"
 - Run "sudo modprobe vhci-hcd"
 - Run "sudo modprobe  usbip-host"

Now Insert The Hades/Relativity USB Board into the Pi4.

 - Run "sudo usbip list -l"
 - Search for the Arduino Device (Assuming you have one device connected to your Pi4 it should be 1-1.1 or 1-1.2, but this may not always be the case)
 - Run "sudo usbip bind -b PORT" (Port Ex. 1-1.1, 1-1.3)
 - Go back to your windows machine and locate \VR-Middleware\config.ini. Change the IP to the internal IP of your Pi4 & Port to the on you just binded.

**(NOTE: U have to do all of this (except change config.ini every time you launch. StringsVR is still a work in progress and setup bootup automation is not done yet (Cause idk how to do that lol. if u know how lmk. ))**

### Moonlight-QT
There is already a wonderful and detailed guide for setting up the RPI4 with moonlight [here](https://github.com/moonlight-stream/moonlight-docs/wiki/Installing-Moonlight-Qt-on-Raspberry-Pi-4).