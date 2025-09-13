All instructions assume that you have prepared the hardware components, which in this case would be a Raspberry Pi 3B+ or later. We also assume that you are using a Linux computer that you are familiar with. Prerequisite is to have the [rpi-imager](https://github.com/raspberrypi/rpi-imager) and  installed [Ansible](https://docs.ansible.com/). In order to ssh into the prepared Raspberry Pi, you have to replace the ssh-keys in the firstrun.sh file [here](https://github.com/freitaglab/BerryMetre/blob/5a83019edbf2ec623bf017854e5ef83fa2c51d82/BerryPiGateway/firstrun.sh#L15) and [here](https://github.com/freitaglab/BerryMetre/blob/5a83019edbf2ec623bf017854e5ef83fa2c51d82/BerryPiGateway/firstrun.sh#L18).

**ATTENTION:** Make sure to use the correct device to prepare the image. In this example, the SD card is available under */dev/sdb*
```
cd BerryPiGateway
sudo ./prepareimage.sh /dev/sdb

```
## Prepare the Raspberry Pi (bootstrapping)
* Remove the SD card from the card reader
* Insert the SD card into the Raspberry Pi
* Connect the Raspberry Pi to the local network
* Power up the Raspberry Pi and wait until it has been prepared

Optionally, you can connect the Raspberry Pi to a screen, and connect a keyboard and a mouse.

Make sure that you can ssh into the Raspberry Pi, which will be named *berrygateway*:
```
ssh berrycells@berrygateway
```
Logout from the Pi and execute ansible to provision the BerryPiGateway
```
ansible-playbook -i inventory.yaml playbooks/pb_bootstrap_gateway.yaml
```
This process will take a few minutes, since it updates the Raspberry Pi to the newest version, installs all required packages including the window manager and a wifi hotspot.

## Save and shrink a Berry Gateway image
If you are happy with an image, you might want to save some time and just create an image of the SD card. To do so, download [pishrink](https://github.com/Drewsif/PiShrink/blob/master/pishrink.sh) and follow these steps:

1. Insert the master SD card into the SD card reader
2. Note the device name of the SD card reader, e.g. /dev/sda
3. Determine the most recent version of the OS image
4. Execute dd and pishrink as below
```
sudo dd if=/dev/sda of=pigateway.img bs=1024k status=progress
sudo pishrink.sh pigateway.img pigateway.shrink.img
```

## Flash a shrinked Berry Gateway image onto an SD card
1. Insert a new SD card into the SD card reader
2. Note the device name of the SD card reader, e.g. /dev/sda
3. Note the name of the master image, e.g. pigateway.shrink.img
4. Execute the command below
```
sudo dd if=pigateway.shrink.img of=/dev/sda bs=1024k status=progress
```
Insert the SD card into your Raspberry Pi and boot the system once. This will resize the Raspberry Pi image to the size of the SD card and reboot into the prepared image.
