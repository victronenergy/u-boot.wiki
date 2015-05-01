The imx_usb tool can be used to upload binaries on the USB OTG, see https://github.com/boundarydevices/imx_usb_loader.

A linux kernel can be loaded and jump to with an adjusted mx6_usb_work.conf, e.g.:

<pre>
mx6_qsb
hid,1024,0x10000000,1G,0x00907000,0x31000
/home/jeroen/software/u-boot-build/u-boot.imx:dcd
/home/jeroen/software/linux-fslc/arch/arm/boot/zImage:load 12000000
/home/jeroen/software/linux-fslc/arch/arm/boot/dts/imx6dl-nitrogen6x.dtb: load 13000000
/home/jeroen/software/u-boot-build/u-boot.imx:clear_dcd,load,plug,jump header
</pre>

Loading can then simply be done with
<code>sudo ./imx_usb</code>

And from the u-boot console the preloaded linux image can be jumped into with
<code>bootz 0x12000000 - 0x13000000</code>

If there is a persistant storage this can be made the default boot with
<pre>
setenv bootcmd 'bootz 0x12000000 - 0x13000000'
saveenv
</pre>

Boot Options Control Selection
<pre>
BOOT_MODE[1:0]  BT_FUSE_SEL Value  Boot Options Controlled By
-------------------------------------------------------------
| 00            | 0                |  eFUSEs                |
|               | 1                |                        |
-------------------------------------------------------------
| 01            | 0                |  GPIO pins             |
|               | 1                |  eFUSEs                |
-------------------------------------------------------------
| 10            | 0                |  GPIO pins             |
|               | 1                |  eFUSEs                |
-------------------------------------------------------------
</pre>

BOOT_CFG1[7:4]
<pre>
Boot Device
0000 NOR/OneNAND (EIM)
0001 Reserved
0011 Serial ROM (I2C/SPI)
010x SD/eSD/SDXC
011x MMC/eMMC
1xxx NAND
</pre>