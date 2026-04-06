# sds1202X-E-custom-boot-logo
this is a guide on how to change the boot logo on a siglent sds1202X-E with firmware version 1.3.27

hardware required:
torx bit size 10,
a small flat head screw driver,
a tty serial to usb interface (i used a ch341 eeprom programer with the jumber set to serial mode),
3 wires (for serial connection in oscilloscope),
a computer with a way to communicate with the serial to usb device (i used putty on windows 11).
a usb flash drive with at least 1gb of space on it. 

software required:
some kind of serial console (i used putty),
photo veiwer capable of viewing photo details (specificly photo size in pixels and can open a bmp file),

NOTE: I am not liable for any damage done to your oscilloscope so proceed at your own risk.

how to part 1:
1. unplug from power and unscrew all four torx screws, 2 next to front flip up legs, 2 under carry handle.
2. pry open plastic outer case.
3. unscrew both torx screws on the 2 sides of the metal sheilding.
4. take off back metal sheilding.
5. identify the serial bus, usaully between the usb barrel connector and the pass/fail trig out connector.
6. solder the first wire to the pinhole labeled GND and label the wire ground on the other end(or just use black as the wire color).
7. solder the second wire to the pinhole labeled TX and label that wire tx on the other end(in my case i used a blue wire to indicate tx).
8. solder the third wire to the pinhole labeled RX and label that wire rx on the other end(i used yellow for rx).
9. feed the 3 wires through the metal sheilding and place the sheilding back and screw it in with the 2 short torx screws.
10. poke a hole through the plastic sticker on the case between the usb and trig out connectors(my sds1202X-E had a hole there for what looked like a sd card slot but it was covered by the plastic sticker).
11. feed the 3 wires through that hole and and place the outer case back on and screw the 4 torx screws back in.

how to part 2:
1. with oscilloscope unplugged from power connect your serial to usb interface to your oscilloscope by connecting the GND(black in my case) to ground of the serial device, TX(blue) to RX on the serial device, and RX(yellow) to TX of the device.
2. connect serial device to computer and start serial console with that device with a baud rate of 115200.
3. plug in oscilloscope and dont turn on.
4. on your computer open the photo you wish to use and make sure it is 800x480 pixels size and that it is a 24-bit bmp file.
5. plug in your usb drive to the computer and format it to FAT32.
6. put your bmp file onto the usb drive and change the file format to bin and eject the usb drive.
7. plug the usb drive into the usb port on the oscilloscope.
8. now with the serial interface open press enter (multible times) right after you power on your oscilloscope if done right you will be at a new line starting with "zynq-uboot>" if it continues to output boot information power off the oscilloscope and try again.
9. type   printenv logo_addr     and press enter and write down the address it equals.
10. now type   usb start  and press enter and make sure it outputs this " scanning usb for storage devices... 1 Storage Device(s) found" if it says 0 instead of 1 unplug and plug in the usb drive and enter the command again.
11. now type   fatload usb 0:1 0x2000000 XXXX.bin   and replace XXXX with the name of the bmp file you put on the usb device and press enter and write down how many bytes it read.
12. now type   nand erase XXXX 0x200000     and replace XXXX with the address you wrote down from step 9 (it should look something like 0xC00000 in my case this was the address of logo_addr) and press enter.
13. now type   nand write 0x2000000 XXXX ${filesize}     and replace XXXX with the address you wrote down and press enter.
14. to double check and make sure your logo was written right, type     nand read 0x3000000 XXXX ${filesize}    replace XXXX with the address you wrote down and press enter after that type    cmp.b 0x2000000 0x3000000 ${filesize}    and press enter.
15. now make sure that the the last output from step 14 has the same exact amount of bytes as from step 11 if the bytes dont match then start over from step 11, if they are the same, your write was successful and you can type   restart    to restart the oscilloscope.

if all steps done correctly you should see your boot logo when you turn on your sds1202X-E.
