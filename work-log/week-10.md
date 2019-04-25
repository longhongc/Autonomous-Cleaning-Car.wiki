
<details>
<summary>Problem(0001 pwm permission) Solved</summary> 
  According to the configuration picture, there are 6 pwms at the external side available for A9 to acccess using linux. However the official boot image closes the possibility for pwms except 2 and 5 in the device tree.  
  
[Udoo neo external pins configuration](https://www.udoo.org/docs-neo/img/gionji/DOCS_external_pinout.PNG)  

Permission in the device tree and pinmuxing of many function is the main reasons that causes this problem. Permission is to let A9 know the existence of the device, and pinmuxing is to choose the right function for the pin.  

**Steps:**  
**Obtain permission of PWMs(step1 and 2)**  
1. Find the dtb(device tree blob/binary) file of your current device

If the Custom device trees has been used before, then choose the dtb file in /boot/dts-overlay. If not, choose the dtb file in /boot/dts instead. This can be checked by the file /boot/uEnv.txt.

![image](uploads/a4baeb3d27bc480a3beea45e7d475675/image.png)
/boot/uEnv.txt
![image](uploads/612d015d70d80993aae7c235431f0657/image.png)  

The dtb file of the system is determined by the advanced setting of your udoo neo. I have a udoo-neo full version, and i turn of the m4 and choose hdmi as default video output. Therefore, the current dtb file is imx6sx-udoo-neo-full-hdmi.dtb. 

2. Change the PWM status in the dtb file. 

Convert dtb file to dts file to read from text editor(vim).  
https://stackoverflow.com/questions/21670967/how-to-compile-dts-linux-device-tree-source-files-to-dtb   
dtc -I dts -O dtb -f imx6sx-udoo-neo-full-hdmi.dts -o imx6sx-udoo-neo-full-hdmi.dtb  
It should appears a imx6sx-udoo-neo-full-hdmi.dts. Find the pwm part and change the status from disabled to okay.  
line 400  
pwm1 02080000  0d  
pwm2 02084000  0e  
pwm3 02088000  0f  
pwm4 0208c000  10  

line 1600  
pwm5 022a4000  3c  
pwm6 022a8000  3d  
pwm  022ac000  
pwm  0022b0000  
 
![image](uploads/985d63f80ca3f7eeb61c87f48d15a2e8/image.png) 

After doing this part, the /sys/class/pwm/ should appears something like the following picture.   
![image](uploads/ce661034636e069d3d6ea9ebece9c84f/image.png)  
The below command is for testing.  
$ fdtdump imx6sx-udoo-neo-full-hdmi.dtb > /tmp/test.txt  
The dtb file can be test by reading the test.txt   

**Control the pinmuxing to PWM(step 3)**   
3. Read the pinmuxing imformation  
The setting can be found in /sys/kernel/debug/pinctrl/20e0000.iomuxc  
If the pinmuxing is pointing to pwm function, the pwm setting should looks like the following picture.   
If the function after the pwm pin isn't the pwm fuction, it means that the pinmuxing is pointing somewhere else such as group hoggrp-2.  
![image](uploads/e392b7f59069a3d15b2671d106f047ae/image.png)  

The goal now is to cancel the pin function that is default in pinmuxing setting.  
From reading /opt/dtweb/dtbkernel/arch/arm/boot/dts/imx6sx-udoo-neo-externalpins.dtsi , we can know that the two working pwm got comment out under the function hoggrp-2, which is the default function of these pins.
![image](uploads/29b0b8aae4e29019223012aac0541932/image.png)  


4. Change the pinmuxing  
Read the actual binary presentation of a pin function from   
/opt/dtweb/dtbkernel/arch/arm/boot/dts  
The binary presentation is in the imx6sx-pinfunc.h in my case. 

Take pin34(PWM1) and pin35(PWM2) for example:   
#define MX6SX_PAD_USB_H_DATA__USB_H_DATA                            0x02A4 0x05EC 0x0000 0x0 0x0  
#define MX6SX_PAD_USB_H_DATA__PWM2_OUT                              0x02A4 0x05EC 0x0000 0x1 0x0  
#define MX6SX_PAD_USB_H_DATA__ANATOP_24M_OUT                        0x02A4 0x05EC 0x0000 0x2 0x0  
#define MX6SX_PAD_USB_H_DATA__I2C4_SDA                              0x02A4 0x05EC 0x07C4 0x3 0x1  
#define MX6SX_PAD_USB_H_DATA__WDOG3_WDOG_B                          0x02A4 0x05EC 0x0000 0x4 0x0  
#define MX6SX_PAD_USB_H_DATA__GPIO7_IO_10                           0x02A4 0x05EC 0x0000 0x5 0x0  
#define MX6SX_PAD_USB_H_STROBE__USB_H_STROBE                        0x02A8 0x05F0 0x0000 0x0 0x0  
#define MX6SX_PAD_USB_H_STROBE__PWM1_OUT                            0x02A8 0x05F0 0x0000 0x1 0x0  
#define MX6SX_PAD_USB_H_STROBE__ANATOP_32K_OUT                      0x02A8 0x05F0 0x0000 0x2 0x0  
#define MX6SX_PAD_USB_H_STROBE__I2C4_SCL                            0x02A8 0x05F0 0x07C0 0x3 0x1  
#define MX6SX_PAD_USB_H_STROBE__WDOG3_WDOG_RST_B_DEB                0x02A8 0x05F0 0x0000 0x4 0x0  
#define MX6SX_PAD_USB_H_STROBE__GPIO7_IO_11                         0x02A8 0x05F0 0x0000 0x5 0x0    

Find the binary representation that is not pwm function but appears in the group hoggrp-2 in the previous dts file from step2.  
Delete it.   
I already delete  0x02A8 0x05F0 0x0000 0x5 0x0(MX6SX_PAD_USB_H_STROBE__GPIO7_IO_11) in order to enable PWM1.   
![image](uploads/ac68f7758c9831b01fcfc8934c3914b5/image.png)  

5. Compile the dts file back to dtb and reboot the system(press the restart button).
   
dtc -I dts -O dtb -o devicetree_file_name.dtb devicetree_file_name.dts  

The pwm should work fine now.






  
</details>

    