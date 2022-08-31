The fastest way to get started if you have a BerryMetre, is to use it in Access Point mode and your local computer. Prerequisites and assumptions for this steps are:
* You have Python 3.9 or later installed on your computer
* You have git on your computer
* The Wemos D1 Mini has been flashed properly and you know the WiFi credentials that you have set [here](https://github.com/freitaglab/BerryMetre/blob/main/BerryMetreWemosWiFiRelay/src/main.cpp#L9)
* Your local WiFi adapter has been configured for the SSID and set up using the static IP address 192.168.15.2

1. Clone the repository: `git clone https://github.com/freitaglab/BerryMetre.git`
2. Change into the receiver directory: `cd BerryMetre/BerryMetrePythonReceiver/`
3. Install Python requirements: `pip -r requirements.txt`
4. Create a file berrytwitter.py as described [here](https://github.com/freitaglab/BerryMetre/blob/main/BerryMetrePythonReceiver/BerryMetrePythonReceiver.py#L31) (or comment this line if you are not using automatic tweets)
5. Create a file berryconfig.py as described [here](https://github.com/freitaglab/BerryMetre/blob/main/BerryMetrePythonReceiver/BerryMetrePythonReceiver.py#L37), set forwardUdp to False

Start the script through the command line using `python BerryMetrePythonReceiver.py`. There should be no error messages, only a depreciation warning from the Brother printer module. If everything works, you should receive data from the BerryMetre and a proper J-V-curve will be shown in real-time if a solar cell is attached. The script does not automatically adjust the axis, so you might want to adjust xmax and ymax in the berryconfig.py to fit the scales of your solar cells.