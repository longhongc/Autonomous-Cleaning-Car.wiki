device tree:  

fdtdump imx6sx-udoo-neo-full-hdmi.dtb > /tmp/test.txt  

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

/usr  
/boot  
/opt  
/opt/dtweb/dtbkernel/arch/arm/boot/dts  

dtc dtb:
https://stackoverflow.com/questions/21670967/how-to-compile-dts-linux-device-tree-source-files-to-dtb  
dtc -I dts -O dtb -o imx6sx-udoo-neo-full-hdmi.dtb imx6sx-udoo-neo-full-hdmi.dts



Problem(0001 pwm permission):  
  There is only 2 PWM available, pwm2 and pwm5.  
  I can obtain the ability to access all the command as the following picture by enabling the other pwm in the dts file.  
  The dtb file is in /boot/dts-overlay.  
  Change the status from disabled to okay.  
  ![image](uploads/985d63f80ca3f7eeb61c87f48d15a2e8/image.png)      
  ![image](uploads/ce661034636e069d3d6ea9ebece9c84f/image.png)  
  
  However, only pwm2 and pwm5 is really working.

