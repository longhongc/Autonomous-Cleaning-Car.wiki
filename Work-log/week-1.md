# Week 1
1. **Linux**   

   I dig out my old computer and Install a Linux on it.  
   My old computer is the Asus Eee PC, it is the kind of computer could regard as an antique.  
   The spec of the computer is CPU 1GHz, Ram 4GB and a 300GB Hard drive.   

   ---
   **Notes:**  
   * Find a suitable Linux distribution:  
     Since Linux is an open source operation system. There are many different version of it. I choose Ubuntu at the very beginning. But it has some recommended system requirement which is far stronger than my old PC. Then, I google for the best Linux for 1Ghz cpu. I got my final decision, Lubuntu, there. Lubuntu is one of the Ubuntu family but based on LXDE desktop environment. Lubuntu is the lightest deviation of Ubuntu so it is perfectly fine for older hardware.

   * Install Linux:  
     There are many choices to have a Linux on PC. You can either use a virtual machine or install it directly. I've used a virtual machine before. I've many efficacy and space problem then. This time I try to install Linux directly. My old PC has a windows on it originally. The goal is to have a bi-system on my computer.  
     I check for ways to install Linux. Most of the people uses three ways. The first one is to use a CD, but I don't have one. The second one is to use a USB. The last one is to install it via internet. I choose the second one, but instead of using a USB what I used is a portable hard drive. The installing process is pretty much the same.
     To install Linux to the computer, we need to first install it on the USB. First,you need to get the iso file of your Linux distribution. Then use software like [Universal-USB-Installer](https://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/) to turn it into a version that contains the information for your computer to be able to install it through USB. Remember to set the destination of the transformed iso file on a empty USB, and by empty I mean to initialize the disk partition of the USB.  
     The last thing should be done is to clear a space on the target computer for the Linux. Linux has to be installed on an empty partition of disk. There is an important tips here worth concentration. A disk normal has a maximum of 4 major partition ,and Linux has to be on one of them. So if there is  already exist four major partitions, remember to degrade to logical disk or delete it. Linux is now ready to be installed.   
     Plug in the USB and turn on the computer. Press delete(most of the computer) to enter the bios interface. Check for the booting order. The USB options should appears. Change it to the first priority, then apply the change. Linux should start installing right away.
     A  install icon should appears on the desktop. Follows the steps should be fine. The step to cut the usable memory space into different part can refer to the following set up (10~15GB for root/, swap needs two times of the space of your ram, the rest of them goes to /home). That's all  for the installation.  

    Some additional website I found really helpful:  
    Having bi-system on PC(Chinese) <https://www.youtube.com/watch?v=rjpBTT6AmeU>  
    Partition Problem(English) <https://ubuntuforums.org/showthread.php?t=1688349>
    
2. **GitLab**  
   * Creating a SSH key:  
     SSH is a internet protocol for security. One of the popular usage is for the remote accessing system.   
     create a SSH key:
     <p class="first"><code class="cmd-host">$ ssh-keygen -t rsa -b 4096 -C &quot;your_email&#64;example.com&quot;</code></p>
    
     I got stuck immediately after I create the SSH key. How can I copy this stuff on to my GitLab?
     Here is the solution I found   
     <p class="first"><code class="cmd-host">$ cat ~/.ssh/id_rsa.pub</code></p> 

   * Feature of GitLab:
   * Markdown:
     <https://www.markdowntutorial.com/>
  