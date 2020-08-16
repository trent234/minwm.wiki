Start by installing SXMO on the sd card. To do this, download the latest image here:  
http://images.lrdu.org/pinephone/  

Then copy the image file to the SD card. Don't mount the sd card, just find the disk name with:  
`sudo fdisk -l`  

Mine was `/dev/mmcblk` for instance and yours will likely be the same but double check.  
The command to copy the image to the SD card was:  
`sudo dd if=sxmo_pinephone-sd.0.1.8-20200726.img of=/dev/mmcblk0`  

Then pop the SD card back in your Pinephone, plug it in, it'll boot.
Log in with username: mo and password: mo

Navigation on stock SXMO is unintuitive (one area I seek to improve) check out the userguide here for more info, but I will list the minimum to get minwm working.  

Double tap volume up to launch to global menu screen, then tap volume down until wifi is selected, then tap the power button to select. This will launch nmtui. Use two fingers to swipe up to launch the keyboard. Now, connect to your wifi.  

Check what IP was assigned to your phone, I did so by logging on to my router and checking there. For me, I see the phone was assigned 192.169.1.15 on my LAN.

SSH into your phone like so:
`$ ssh mo@192.168.1.15`

TBD
sudo apk -U upgrade
cd opt/ 
git clone..
make..





