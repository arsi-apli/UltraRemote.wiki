# Installation:
Save the file ChituFirmware_x.y.z.tar.gz to the root of the USB stick and select Version Upgrade > LNW Upgrade from the printer menu.
The printer checks the name of the tar.gz file, so the custom fw is named as x.y.z+1 After installation, version x.y.z from the header of the bin file will be used.

# Back to original firmware:
Download the original version from the manufacturer's website and rename the file ChituFirmware_x.y.z.tar.gz to ChituFirmware_x.y.z+1.tar.gz
(ChituFirmware_1.5.0.tar.gz to ChituFirmware_1.5.1.tar.gz) Save the file to the root of the USB stick and select Version Upgrade > LNW Upgrade from the printer menu.

# What if something goes wrong:
If the bootloader remains functional(After switching on, the logo will be displayed). Extract ChituFirmware_x.y.z.tar.gz and save the ChituUpgrade.bin file to the root of the USB stick. Connect the USB stick to the printer and turn on the printer. Once turned on, the upgrade will start.