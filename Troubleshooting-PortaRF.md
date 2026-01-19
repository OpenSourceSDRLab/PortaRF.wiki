# Hardware

## The touchscreen does not work
If the touchscreen of a new PortaRF does not work properly or does not work at all, and a calibration does not help, maybe there is some screen protector in the edges of the screen, below the front plate.  

| Instruction | Picture |
| --- | --- | 
| It is easy to remove the screen protector from the edges. Click the pictures for bigger images. | <a href="https://github.com/user-attachments/assets/4ef3f6be-b39e-4347-aa64-21abe88cf3f4"><img src="https://github.com/user-attachments/assets/4ef3f6be-b39e-4347-aa64-21abe88cf3f4" alt="PortaRF" width="300"/></a>
| 1. Remove the antenna (optional but more handy) and the red joystick knob. | <a href="https://github.com/user-attachments/assets/2314d2e9-67ef-4048-a582-0ee004d02681"><img src="https://github.com/user-attachments/assets/2314d2e9-67ef-4048-a582-0ee004d02681" alt="PortaRF_wo_ant-knob" width="300"/></a> |
| 2. The front plate is clipped over the back plate. Start at any corner, I recommend the below right, where the SD Card is inserted) and lift the front plate with your fingers. You don't need any tool or hard force, it goes very easy off. If you fee resistance, start at another edge or with another finger. | <a href="https://github.com/user-attachments/assets/60d63c76-fddb-4726-b365-03a91d22b991" ><img src="https://github.com/user-attachments/assets/60d63c76-fddb-4726-b365-03a91d22b991" alt="PortaRF_open-edge" width="300"/></a> |
| 3. From there take one side after another to lift the front plate. | <a href="https://github.com/user-attachments/assets/d49efcf4-826a-4d29-947e-e1628cfac18a" ><img src="https://github.com/user-attachments/assets/d49efcf4-826a-4d29-947e-e1628cfac18a" alt="PortaRF_wo_faceplate" width="300"/></a> |
| 4. Without the front plate, you can see if there is any plastic from the screen saver left in the edges. Most likely at the top edges. | <a href="https://github.com/user-attachments/assets/8607c39f-910c-4a68-824b-0b2373cf3764" ><img src="https://github.com/user-attachments/assets/8607c39f-910c-4a68-824b-0b2373cf3764" alt="PortaRF_screen" width="300"/></a> |
| 5. The assembling works the other way. Put the front plate on the back plate. Push from one edge around the sides. There is no force needed, it clicks very smooth. Attach the red joystick knob and antenna. |

## Does not boot with sd-card inserted.
When turning on the HackRF with the sd-card inserted, it does not fully boot into the Mayhem firmware and is stuck on the following screen: ![HackRF Stuck on boot](https://i.imgur.com/X5ECGuX.jpeg) 
When removing the sd-card, the HackRF does fully boot into the Mayhem firmware.

Try a persistent memory reset (SETTINGS, P.Mem Mgmt, reset, reboot device) and check if SETTINGS/SD Card is not having "enable high speed IO enabled". This should fix the problem.

## Does not boot with sd-card inserted.
When turning on the HackRF with the sd-card inserted, it does not fully boot into the Mayhem firmware and is stuck on the following screen: ![HackRF Stuck on boot](https://i.imgur.com/X5ECGuX.jpeg) 
When removing the sd-card, the HackRF does fully boot into the Mayhem firmware.

Try a persistent memory reset (SETTINGS, P.Mem Mgmt, reset, reboot device) and check if SETTINGS/SD Card is not having "enable high speed IO enabled". This should fix the problem.

## AI MDK Extension Board not working after connecting to WIFI
If the AI commands are not working after connecting the AI MDK Extension Board to the WIFI, it can be that your Router / AdGuard / PiHole is blocking the connection with the server. Make sure to whitelist "ota.hackpp.net". This is the server that the AI MDK Extension Board connects to.

Also note when using the OpenSourceSDRLab version of the Mayhem firmware, the AI voice command supports two paramaters. When using the direct Mayhem firmware, the AI voice command only supports one single paramater. For example: open audio receiver is okay, but open audio receiver at 100 Mhz is not working. Because audio receiver and 100 Mhz are two parameters.