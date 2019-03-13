# Week 3  
1. **Common Communication Protocol**  

   * Hardware Protocol  
     
     <details>
       <summary>I2C</summary>  

       I2C stands for inter-integrated circuit.  
       It allows multi master-slave structure.  
       I2C consists of two signals: SCL and SDA.  
       SCL is the clock and SDA is the data signal.  
       Each slave has its own 7 bits address.   
       The MSB of the data frame indicates whether this is a read or write operation.  
       The 9th bit of the frame is the NACK/ACK bit.   
       The receiver of the message should  pull the SDA line down after reading message.
       ![image](uploads/32b49426162411f179edc0e8bfd4d465/image.png)
     </details>
     <details>
       <summary>SPI</summary>

       SPI is often used in SD card modules、RFID card reader modules、2.4GHz wireless transmitter/receiver.  
       SPI consists of four signals: MOSI、MISO、SCLK、SS/CS  
       MOSI: master sends message to slave.  
       MISO: master receives message from slave.  
       SCLK: clock  
       SS/CS: slave select/chip select  
       Apart from I2C and UART,  SPI can transfer data without interruption. Normally, any number of bits can be sent or received in a continuous stream.  
       ![image](uploads/00be7bbebcba2ddac7b2e50074122416/image.png)
     </details>
     <details>
       <summary>UART</summary>
      
       UART stands for Universal Asynchronous Receiver/Transmitter.  
       It is not a communication protocol like I2C and SPI, but a physical circuit in IC.  
       Data flows from the Tx pin of transmitting UART to the Rx pin of the receiving UART.  
       The data frame consists of a start bit、5~9 bits of data、a parity bit and a stop bit.
       There many kinds of UART like RS-232 and RS-485.  
       ![image](uploads/558d523839c34ee47c1c865a49c9167b/image.png)
     </details>
     <details>
       <summary>USB</summary>

       USB stands for universal srial bus.  
       It is an industrial standard to establish specification for different protocol and connection. 
       ![image](uploads/fc9f68eaba4d9148fff7a7eabf88b3b5/image.png)
     </details>
 
   * Network Protocal  

     <details>
       <summary>Ethernet</summary>
     </details>
     <details>
       <summary>WiFi 802.11</summary>
     </details>
     <details>
       <summary>Bluetooth </summary>
     </details>  
 
2. **Linux Development Tools**


3. **ROS**

   * introduction
 
     ROS is a robotic platform on Linux(currently). It provides standardize interface for different part of a robot like vision, control and communication. Robot expert from different domain can easily share their results on this platform.  
     Further more, ROS is open source. What ever you need, can be easily found on the ROS community. Robot making doesn't have to be build from scratch anymore, wheels are available on ROS.   
   * Basic Structure

     ![image](uploads/1d8b2f73a65947116e0a6a551b719d03/image.png)

4. **SLAM**

   * Introduction

     SLAM stands for Simultaneous localization and mapping. This is a hard work since it appears to be a chicken-egg problem. Precise localization requires a detailed map, vice versa. However, there is still many different algorithm known for solving it, at least approximately. Popular method includes particle filter、extended Kalman filter and graphSLAM.
   
   ![image](uploads/6213ce71b028143086664691ff3dcd46/image.png)  
   * Algorithm

     * mapping
       
       * Topological Map
       * Grid Map

     * sensing  
         
       * Vision:  
         * monochrome camera  
         * stereo camera  
         * RGBD camera  
       * Distance(Environment):  
         * ultrasonic sensor  
         * lidar  
         * RGBD camera
       * Distance(Robot):  
         * Odometry sensors  
         * IMU  


   * SLAM for This Project  

       I'm not capable to evaluate a SLAM algorithm on my own, so I might just use the opensource resources online. There are so many different SLAM solution implemented online. The following is some of them .
       The solution I'm looking for is for indoor 2D SLAM. Some of them are already implemented into ROS. The advantage of ROS is that there are many auxiliary package to use, like gazebo, RVIZ, frontier exploration and turtlebot.     

      * Hector SLAM  

        ROS: http://wiki.ros.org/hector_mapping    
        Sensor: laser range data  
        extended Kalman filter  

      * Gmapping  

        ROS: http://wiki.ros.org/gmapping  
        Sensor: odometry data、laser range data  
        particle filter  

      * Cartographer

        ROS: http://wiki.ros.org/cartographer  
        Sensor: odometry data、laser range data(IMU)  

      * Karto SLAM  

        ROS: http://wiki.ros.org/slam_karto  
        Sensor:  odometry data、laser range data  
        graphSLAM 

      * ICP-based SLAM
    
        ROS: http://wiki.ros.org/mrpt_icp_slam_2d  
             http://wiki.ros.org/ohm_tsd_slam  
        Sensor: laser range data、odometry data(optional)  

      
     **SLAM compare:**

      * 2D SLAM:  
         
        https://www.researchgate.net/publication/258031685_An_Evaluation_of_2D_SLAM_Techniques_Available_in_Robot_Operating_System  

      * Visual SLAM:  

        https://www.fruct.org/publications/ainl-fruct/files/Hul.pdf  
