# Flashing

#### Note: This guide assumes you have an unmodified Qin F21 Pro running Stock Android.

#### This port was developed on an MT6761 Qin F21 Pro 3/32 Revision 3.

#### Credits: many steps and images in these instructions were ripped from [AlikornSause/Notes-on-QIN-F21-PRO](https://github.com/AlikornSause/Notes-on-QIN-F21-PRO). Thankyou to them for their excellent guide!

1. In Android Developer Settings, enable usb debugging and bootloader unlock (OEM UNLOCKING)
2. Start up mtkclient (note: I've found the mtkclient livecd is the easiest way to use it)
3. Power off the device and power back on in BROM mode. To do this, hold the Owl/Heart/Qinguard button and back button and connect the device to your computer, while mtkclient is running.

<img src="https://github.com/user-attachments/assets/0b3f8312-71f7-4ac1-b2d1-e6e21251a2b4" width="200">

4. Make a full backup!

MTK devices are *weird*. If you mess up, you can delete your IMEI, Wifi MAC, etc., and/or brick your device. This backup will allow you to always restore back to stock, the device becomes almost invincible!

- Open the **Read partition(s)** tab.
- Click **Select all partitions**.
- Unselect **userdata** from the list
- Enable **Dump GPT**.
- Press **Read Partition(s)** and select a safe place to store the backup.
- Click **OK** and wait for the process to complete.

  <img src="https://github.com/user-attachments/assets/0ca80eec-4827-429b-9ba9-ec3a00ba5556" width="300">

> **DO NOT touch anything, move the cable, or interrupt the process!**

- When it says its **done** you should have a bunch of files in the directory you chose. Again, **keep them safe**
- Now, we will backup the **Preloader**
    - Open the **Flash Tools** tab.
    - Click **Read preloader**
    - Select a safe place to store it.

5. Go into the *Flashing* tab and press *Unlock Bootloader*
6. Download [this vbmeta](https://github.com/AlikornSause/Notes-on-QIN-F21-PRO/blob/main/vbmeta_a.bin) file
   - This file is needed to enable booting the patched image.
   - It comes from [this](https://xdaforums.com/t/guide-xiaomi-qin-f21-pro-mt6761-global-rooted-with-play-store.4425811/post-88203539) post from XDA Forums. The author of the post, @-gloim- claims that the file comes from [this](https://xdaforums.com/t/guide-xiaomi-qin-f21-pro-custom-firmware-root-playstore-certified.4405615/) tutorial.
   - This file solved this issue appearing on the screen:

     ```
     dm-verity corruption
     Your device is corrupt.
     It can't be trusted and may not work properly
     Press power button to continue.
     Or, device will power off in 5s
     ```
7. Flash the patched vbmeta file
   - Open the **Write Partition(s)** tab.
   - Find **vbmeta_a** in this list.
   - Click **Set** next to the **vbmeta_a** and select [the vbmeta file](https://github.com/AlikornSause/Notes-on-QIN-F21-PRO/blob/main/vbmeta_a.bin) you downloaded earlier.
   - **MAKE SURE NO OTHER PARTITION IS SELECTED!**
   - Click **Write partition** and let it do its thing

> **DO NOT touch anything, move the cable, or interrupt the process!**

8. When it says its done, unplug your phone.
9. Power your device up
    - You should see an **Orange state warning**. This is **normal**. It means the bootloader is unlocked.\
      [NOTE: some googled devices seem to not show this message]
    - The message should not be worrying. The phone will boot in 5 seconds.
  <img src="https://github.com/sharks-dev/sailfish-on-duoqin-f21pro/blob/main/images/orange_state.jpg?raw=true" width="300">

10. Confirm stock system still works fine, then run `adb reboot recovery`

11. After entering Recovery Mode, you will see this screen:

<img src="https://github.com/user-attachments/assets/51cc821b-59e7-48a0-a0bd-fc692de65811" width="200">

To enter the menu, **hold down the power/hangup button and press the up button on the "joystick"**:

<img src="https://github.com/user-attachments/assets/c80d086b-f327-4733-b43a-26f6bcef1f44" width="200">

12. Download [this archive](https://www.mediafire.com/file/tl8hv77gl0vo6sd/qin_f21_pro_mtk.zip/file)
   - It comes from [this xda thread](https://xdaforums.com/t/guide-xiaomi-qin-f21-pro-custom-firmware-root-playstore-certified.4405615/)
   - It contains boot_2.bin, which is a largely unmodified from stock boot image but which has a Russian TWRP recovery.
13. From the stock recovery menu, enter fastbootd
<img src="https://github.com/sharks-dev/sailfish-on-duoqin-f21pro/blob/main/images/stock_recovery_enter_fastbootd.jpg?raw=true" width="300">
<img src="https://github.com/sharks-dev/sailfish-on-duoqin-f21pro/blob/main/images/fastbootd.jpg?raw=true" width="300">

14. Run `fastboot flash system /path/to/andyyans/lineage-18.1-20240121-UNOFFICIAL-arm64_bvS.img && fastboot flash boot /path/to/boot_2.bin && fastboot reboot recovery`

15. Wipe /data and reboot to system
<img src="https://github.com/sharks-dev/sailfish-on-duoqin-f21pro/blob/main/images/stock_recovery_wipe.jpg?raw=true" width="300">

16. Confirm Lineage18.1 is functional, re-enable developer options, then reboot to bootloader (`adb reboot bootloader`)

17. `fastboot flash userdata /path/to/userdata.img && fastboot reboot recovery`
Note: don't boot to Lineage from this point on or you'll upset your userdata partition.
<img src="https://github.com/sharks-dev/sailfish-on-duoqin-f21pro/blob/main/images/twrp.jpg?raw=true" width="300">

18. You now have sailfish userdata but its only 3GB. We need to resize it. If we could sideload the zip, TWRP should do that for us but for some reason it doesn't work. Instead we do it manually:

```
adb shell
umount /dev/block/platform/bootdevice/by-name/userdata
/system/bin/e2fsck -f -y /dev/block/platform/bootdevice/by-name/userdata
/system/bin/resize2fs -f /dev/block/platform/bootdevice/by-name/userdata
exit
```

19. Now reboot to bootloader for the last time and flash hybris boot:

`adb reboot bootloader && fastboot flash dtbo dtbo.img && fastboot flash boot hybris-boot.img && fastboot reboot`

20. Should boot SFOS now.
<img src="https://github.com/sharks-dev/sailfish-on-duoqin-f21pro/blob/main/images/sailfish.jpg?raw=true" width="300">

21. Probably you should `zypper ref; zypper dup` once you're in
