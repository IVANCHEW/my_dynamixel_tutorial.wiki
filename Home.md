Welcome to the my_dynamixel_tutorial wiki!

**Configuring Serial Port for Communication**

To begin configuring your computer to communicate with the dynamixel actuators: 

1. Before plugging in the USB2Dynamixel toggle, use the following:

    $ lsusb

2. Plug in the USB2Dynamixel toggle and run again:
 
    $ lsusb

3. If the device is deteceted, there will be a change in the output. Now check to see if the current user has access to the serial port:

(http://websistent.com/fix-serial-port-permission-denied-errors-linux/)

With the toggle plug in, use the following code:

    $ ls -l /dev/ttyUSB0

Expected output:

    crw-rw---- 1 root dialout 188, 0 Aug 29 09:44 /dev/ttyUSB0

Which indicates that serial port is currently in use. Then use the following code:

    $ id -Gn <Username>

E.g. $ id -Gn ivan

Expected output:

    ivan adm cdrom sudo dip plugdev lpadmin sambashare

The following line indicates that the user ivan is not subscribed to the dailout group, and is therefore not able to communicate over the serial port. Change this using:

    $ sudo usermod -a -G dialout <username>

Check if the user has been added to the group using:

    $ id -Gn <Username>