In this part, let's activate the AI function of PortaRF. The entire process consists of three steps: connecting the device to Wi-Fi, configuring the network, and initiating the voice conversation. The current AI voice control function is just an example, proving that we can control PortaRF like using voice to control smartphones or smart speakers.

***
* Step 1: Use your computer or your phone to connect the WiFi generate by the AI MDK extension board on the PortaRF. 

First, turn on your PortaRF device. In the Wi-Fi list of your computer or your phone, you will find a WiFi SSID named as PortaRf-XXXXX, which was created by the PortaRF. Please connect your computer or your phone to this WiFi network.

***
* Step 2: Connect the AI MDK extension board to a WiFi network that can access to the internet.

Once your computer or phone joined the PortaRf-XXXXX network open the web browser on your computer or phone and enter: 192.168.4.1. This will open a control page. Here, you need to configure a Wi-Fi network accessible to the Internet for the AI MDK board, such as your home Wi-Fi or a mobile hotspot, so that it can connect to our server. Select your network from the drop-down menu, enter the password, and then click Confirm. When the page shows "Done!", it indicates that the ESP32 AI MDK board of PortaRF has successfully connected to our server. Please note: In future daily use, as long as PortaRF is powered on and the ESP32 AI MDK board is connected to the Internet, it can automatically check and complete the OTA upgrade. You do not need to perform additional operations for the firmware update operation for the AI MDK board.

***
* Step 3: Start the AI voice conversation. 

After completing the above updates, the AI voice function is ready. You can say the wake-up word: "Hi, Mayhem". After the device responds, you can issue English voice commands for testing, such as: "Open weather", "Open AIS", and "Open audio". Currently, we support the following commands. Welcome to test them one by one.
"hi, mayhem"

"open Weather Receiver"

"open ADSB Receiver"

"open AIS Receiver"

"open APRS Receiver"

"open APRS Transmitter"

"open Audio Receiver"

"open Audio at 173Mhz" (you can modify this 173Mhz to the frequency you need)

"open BLE Receiver"

"open BLE Transmitter"

"open Signal Capture"

"open File Manager"

"open IQ File Trimmer"

"open Looking Glass"

"open Microphone Transceiver"

"open NotePad"

"open OOK Transmitter"

"open POCSAG Receiver"

"open POCSAG Transmitter"

"open Radiosonde"

"open Radio Data System Transmitter"

"open RECON"

"open Signal Replay"

"open Frequency Scanner"

"open Signal Search"

"open Signal Generator"

"open soundboard"

"open Sub Ghz D"

"open TouchTunes"


***
It should be noted that for the best interaction experience, after you have finished using commands similar to Open XXX application, please be patient and wait for AI MDK's response. Also, it should be noted that the current voice function only supports English communication. Additionally, in some specific application interfaces, there may be situations where it is not possible to directly jump to other applications through voice commands. Then you need to return to the main menu before giving it new voice command, This is a known firmware configuration issue and will be fixed in a subsequent update.

The above is the complete guide for enabling AI voice interaction. We hope this will help you better explore the unlimited possibilities of PortaRF. If you encounter any problems during the operation or have any wonderful ideas you would like to share with us, please feel free to leave a comment in the section below or contact us (support@opensourcesdrlab.com). Don't forget to follow our channel to get more practical tutorials. Thank you!
