# DXM Configuration

## Step 1

Begin by connecting power to your DXM1200 station with a wall socket. Then connect your computer to the DXM with the RJ45 Ethernet cable.

![dxmprogconnection](images/dxmprogconnection.png){ width="800" }
/// caption
Powered up DXM after connecting programming cable
///

## Step 2

Using the DXM LCD screen and buttons, navigate to System Config -> Ethernet menu. DHCP should be turned off, so we can ensure the device does not change IP addresses. Take note of the IP address listed, we will need it to connect to the device.

![dxmethsettings](images/dxmethsettings.png){ width="500" }
/// caption
DHCP is off and the device IP is 192.168.0.1
///

## Step 3

Now we need to setup our PC to connect to the device. Use the shortcut Windows + R to open the Run prompt, then type in ncpa.cpl and hit 'Ok'. This will open the Network Connections panel.

![runncpa](images/runncpa.png){ width="400" }
/// caption
Run command to open Network Connections panel
///

## Step 4

One of your ethernet connections should now show that it is connected to an 'Unidentified network'. Right click on this adapter and open the Properties menu.

![ethproperties1](images/ethproperties1.png){ width="500" }
/// caption
Open Properties of the network adapter
///

## Step 5

In the Ethernet Properties menu, select 'Internet Protocol Version 4 (TCP/IPv4)' then click 'Properties' to open the next panel.

![ethproperties2](images/ethproperties2.png){ width="400" }
/// caption
IPv4 selected for editing
///

## Step 6

Now we will select 'Use the following IP address:' to set the static IP of our computer. In the IP address section, enter the IP address from the Banner device, but change the final octet (xxx.xxx.xxx.___) to something unique. Then enter the subnet mask that matches the DXM settings. The Default Gateway and DNS settings can be left blank.

When ready, click 'Ok' then 'Close' on the Ethernet Properties menu.

![ethproperties3](images/ethproperties3.png){ width="400" }
/// caption
Final octet of IP changed to .22
///

## Step 7

Open the DXM Configuration Software on your computer. If you do not have the software yet, please visit the [Software guide](../1-gettingstarted/c-software.md) in the Getting Started section.

Connect to the DXM using the TCP/IP method, then press 'Scan Network for DXMs'. Your device should now appear in the table. Click on your device and then 'Connect'. If the connection is successful you will see the connection message at the bottom left of the application along with a green Application Status indicator.

![dxmconnected](images/dxmconnected.png){ width="800" }
/// caption
Connection successfully made to DXM
///

## Step 8

Next, lets save the .xml configuration file so that any changes we make will be retrievable.

In the top left, go to 'File' -> 'Save As', and save your file with a memorable name.

![filesaveas](images/filesaveas.png){ width="300" }
/// caption
File > Save As prompt
///

## Step 9

In the 'Settings' -> 'System' tab, configure the Device Timezone, DST observance, and syc your PC time to the device.

![devicetime](images/devicetime.png){ width="600" }
/// caption
Timezone and current time successfully updated
///

## Step 10

In the 'Settings' -> 'Ethernet' tab, tick the box to 'Enable UDP Console'. This will allow us to see messages and errors later on in the process.

Change the IP address to 'Static'

![udpconsole](images/udpconsole.png){ width="600" }
/// caption
UDP console enabled
///

## Step 11

If you wish to setup password protection on the DXM file system or LCD screen, you can find the options in the In the 'Settings' -> 'Administration' tab.

![administration](images/administration.png){ width="600" }
/// caption
DXM administration options
///

## Step 12

Save these changes to the .xml configuration file.

![filesave](images/filesave.png){ width="225" }
/// caption
File > Save prompt
///

## Step 13

Now lets upload the configuration file to the DXMR.

Under construction...