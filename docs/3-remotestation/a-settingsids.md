# Setting SIDs

## Intro to Server IDs (SIDs)

In a Modbus RTU network, every device on the communication bus must have a unique Server ID (SID), also commonly called a server address or node address. This ID is simply a number assigned to each device so the Modbus master knows exactly which device it’s talking to. Because Modbus RTU uses a shared, two‑wire communication line (RS‑485), multiple devices all “listen” to the same data stream. The Server ID ensures that when the master sends a command, only the device with the matching ID responds.

Banner devices ship from the factory with a default SID of 1, so it’s essential to program each device with its own SID before connecting multiple devices to the system. If two or more devices with the default ID are wired into the RS‑485 bus at the same time, devices would respond at the same time, causing collisions, corrupted data, or complete loss of communication.

![modbusdiagram](images/modbusdiagram.png){ width="600" }
/// caption
Typical 2-wire Modbus RTU system
///

## Planning the system

Before you begin assembling or programming the system, it’s important to plan and document each device along with its assigned SID. Having a clear record of your addressing scheme makes future maintenance much easier, whether you’re replacing a faulty device or updating the system’s programming.

In this demo system, I’m using a single remote station, which includes two analog converters (for temperature and humidity) and one indicator light. If your setup includes additional stations or devices, simply continue assigning SIDs in order as you expand the list. Notice that SID 1 remains intentionally unassigned. Keeping SID 1 open ensures that if someone accidentally connects a new unconfigured sensor, it won’t interfere with the data from the devices already on the network.

![sidtable](images/sidtable.png){ width="400" }
/// caption
Device mapping in Excel
///

## Step 1

 Now you’re ready to configure the SIDs using the DXM1200 station. Power the DXM by plugging in the wall adapter, and connect it to your computer using the Ethernet cable.

 ![dxmconn](images/dxmconn.png){ width="600" }
/// caption

///

## Step 2

Connect the first device from our SID planning list. In this example, the analog to modbus converter for the temperature sensor is connected to Port 2 with a short patchcord.

A green light should appear on the converter indicating that it is powered up.

![devicepower](images/devicepower.png){ width="600" }
/// caption
Green power LED visible through plastic casing
///

## Step 3

Open the DXM Configuration Software on your computer. If you do not have the software yet, please visit the [Software guide](../1-gettingstarted/c-software.md) in the Getting Started section.

Connect to the DXM using the TCP/IP method, then press Scan Network for DXMs. Your device should now appear in the table. Click on your device and then Connect. If the connection is successful you will see the connection message at the bottom left of the application along with a green Application Status indicator.

![dxmconnected](../2-dxmbase/images/dxmconnected.png){ width="800" }
/// caption
Connection successfully made to DXM
///

## Step 4

Navigate to Tools -> Register View. This interface allows you to manually read from and write to Modbus registers.

Set the Register Source to `Remote device`.
Change the Port to `Port 2`, since the device is connected there.
Set the Address to `1` to communicate with the device currently configured at SID 1.

In the Read Registers section, set the Starting Register to `6103`, which is the register where the S15C‑I‑MQ converter stores its SID. Click Read Registers, a `1` should be returned, confirming the device is still using SID 1.

![readreg](images/readreg.png){ width="800" }
/// caption
Reading a value of 1 means the device is communicating
///

## Step 5

In the Write Registers section, set the Starting Register to `6103`.

Enter the new SID from your planning spreadsheet into the Value field (for example, `2`), then click Write Registers to apply the change.

![writereg](images/writereg.png){ width="800" }
/// caption
Writing SID 2 to the device
///

## Step 6

To confirm the write was successful, update the Address field to the device’s new SID (for example, `2`). Click Read Registers again and verify that the returned value matches the new SID.

![rereadreg](images/rereadreg.png){ width="800" }
/// caption
Reading a value of 2 means the device is communicating
///

## Step 7

Before disconnecting the device, label it with the newly assigned SID. Place the label carefully so it does not obstruct the power LED, which is useful for troubleshooting.

![sidlabel](images/sidlabel.png){ width="500" }
/// caption
Below the safety markings is good placement for the S15C-I-MQ
///

## Step 8

Repeat Steps 4 through 7 for each remaining device until all devices have been assigned their correct SIDs. Keep in mind that the register location used to store the SID can vary by device. If you’re unsure which register is used, refer to the device’s datasheet for confirmation.

For the basic devices in this system, the SID values are stored in the following locations:
<div class="center-table" markdown>
| Part Number | Description                       | SID Register |
| :---------- | :-------------------------------- | :----------: |
| S15C-I-MQ   | Analog to Modbus Signal Converter | `6103`       |
| K50PSLSQ    | Indicator Light                   | `6101`       |
</div>
![devicesdone](images/devicesdone.png){ width="500" }
/// caption
Devices done with SID configuration
///