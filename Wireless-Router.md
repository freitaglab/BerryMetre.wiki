We are using a TP-Link TR-MR3020 v3 since it is a small router that can be powered using USB or even a powerbank. We found a problem with the UDP communication with the out-of-the box firmware, where the receiver would randomly stop receiving packages for a few seconds. After flashing the firmware to OpenWRT, everything worked just fine. The instructions on how to flash OpenWRT onto the TR-MR3020 can be found here: [https://openwrt.org/toh/tp-link/tl-mr3020_v3](https://openwrt.org/toh/tp-link/tl-mr3020_v3)

The general procedure is:
1. Flash OpenWRT onto the router and go to 192.168.1.1 (the standard IP of OpenWRT)
2. Set a good password for the main user of the router under System->Administration
3. Setup a wireless network under Network->Wireless with the SSID BerryCells
4. Set security of the wireless network to WPA2-PSK (strong security) with a key of your choice
5. Set the IP of the router to 192.168.15.1 under Network->Interfaces

**Note:** The WiFi (SSID/Password) settings must be the same for the Wemos D1 Mini of the BerryMetre and the Big Red Button
