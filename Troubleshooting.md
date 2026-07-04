# Checking for device revision
As the PxLite gadget is rather modular, I have decided to sign each (important) component with separate revision number.
When creating issues or bug reports, it is helpful to check for revision number of the affected component.

Component revisions are printed on the specification plate, which is attached to the back of the unit:
![Specification plate](https://github.com/user-attachments/assets/ed129b96-898a-48af-87bf-ef9b87c95efa)

Contents of this plate is as follows:
* Ver - components revisions, where:
  * SO - preinstalled software version
  * MB - mainboard revision
  * SB - sensor board revision
  * TB - touch board revision
  * CA - 3D-printed case revision
  * SC - LED panel type
* S/N - serial number of the unit
* Key - preprogrammed authentication key for cloud functionality


# Manual firmware update
If you use the gadget without the internet, or you encounter critical issue with the device's firmware that cannot be resolved by performing online update there is a possibility to manually download and install firmware through the USB port.

After downloading the upgrade package you need to unpack it and run flash.bat (on Windows) or flash.sh (on Linux) with the one argument, which is the port name.

## Windows
- Boot the gadget into recovery mode, by plugging the USB cable into the computer and, when "Loading" message appears, holding the power button
- Open the terminal and navigate to extracted directory contents
- Run ```flash.bat PORT_NAME```, for example ```flash.bat COM1```
- Wait for the process to complete

## Linux
- Boot the gadget into recovery mode, by plugging the USB cable into the computer and, when "Loading" message appears, holding the power button
- Open the terminal and navigate to extracted directory contents
- Set executable permissions by running command ```chmod +x flash.sh```
- Run ```./flash.sh PORT_NAME```, for example ```./flash.sh /dev/ACM0```
- Wait for the process to complete
