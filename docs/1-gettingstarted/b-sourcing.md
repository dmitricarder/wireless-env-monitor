# BOM & Sourcing

## Banner Engineering

The core hardware of the system is from Banner Engineering. Their system of Modbus RTU sensors and hubs combined with the 900mHz radios allow the system to function seamlessly.

For a single base station you will need:

| Part Number             | Qty   | Cost (USD) | Description                           |
| :---------------------- | :---: | ---------: | :------------------------------------ |
| BCD-M12DM-RJ45-2        | 1     | $48.00     | D-Code M12 to RJ45 Ethernet (2m)      |
| DXM1200-B2R2            | 1     | $637.00    | DXM1200 Controller                    |
| PSW-24-1                | 1     | $66.00     | Power Supply (100-240V AC to 24V DC)  |

For each remote station you will need:

| Part Number             | Qty   | Cost (USD) | Description                           |
| :---------------------- | :---: | ---------: | :------------------------------------ |
| BC-M12F4A-M12M4-22-0.15 | 2     | $37.00     | 4 pin M12 to Right Angle (0.15m)      |
| K50PSLSQ                | 1     | $115.00    | Indicator Light                       |
| MQDMC-401               | 2     | $31.00     | 4 pin M12 to Flying Leads (0.3m)      |
| PSW-24-1                | 1     | $66.00     | Power Supply (100-240V AC to 24V DC)  |
| R70SR9MQ                | 1     | $214.00    | Serial Multihop Radio 900 MHz 1 W     |
| R95-8M125-M125Q-P       | 1     | $115.00    | 8-Port Molded Junction Box            |
| S15C-I-MQ               | 2     | $109.00    | Analog to Modbus Signal Converter     |

You may also find a few optional accessories useful, such as magnets for mounting stations without drilling and a programming cable for configuring the Banner devices. Additionally, keeping a dedicated power supply on hand allows your calibration lab to quickly plug in and power the temperature/humidity transmitter during calibration procedures.

| Part Number             | Qty   | Cost (USD) | Description                           |
| :---------------------- | :---: | ---------: | :------------------------------------ |
| BWA-BK-020              | 2     | $28.00     | 2x 80lb Pull Magnets with Screw Pack  |
| BWA-UCT-900             | 1     | $209.00    | RS-485 to USB Adapter Cable           |
| PSW-24-1                | 1     | $66.00     | Power Supply (100-240V AC to 24V DC)  |

## Dwyer Omega

The RHPX temperature and humidity transmitter was selected for its good measurement accuracy (±0.9°F/±0.5°C), calibration capability, integrated LCD display, and versatile analog outputs—ideal for converting signals to Modbus RTU. With the built‑in DIP switches you can easily customize the transmitter’s output. Switch between metric or imperial temperature units and select your preferred humidity parameter, including %RH, enthalpy, dew point, or absolute humidity.

For applications requiring the highest level of environmental monitoring confidence, a custom NIST‑traceable calibration option is available, though it may extend lead times by 5–10 weeks. To maximize system uptime, consider ordering additional transmitter. The quick‑swap connections designed into the enclosure allows you to remove a transmitter for calibration and immediately install a calibrated spare, ensuring continuous and reliable measurements.

| Part Number             | Cost (USD) | Description                                |
| :---------------------- | ---------: | :----------------------------------------- |
| RHPX-2SSA0-00-LCD       | $275.30    | Relative Humidity/Temperature transmitter  |

If you want to learn more about the RHPX transmitter, you may visit the user guide and specs [here](https://assets.dwyeromega.com/manuals-do/AQ_RHPX_A_Manual.pdf){:target="_blank"}.

## Miscellaneous Items

In addition to the components listed above, there are a few supplementary items you may already have available or can easily source on your own. Items such as zip ties for cable management, taps and screws for mounting devices to brackets, colored heat‑shrink to distinguish temperature and humidity sensor wiring, and a tools for assembly.

Components:
| Description                 | Qty                    |
| :-------------------------- | :--------------------- |
| Small zipties               | Handful                |
| M4 x 20mm screws            | 2 per Remote Station   |
| M5 x 10mm screws            | 4 per Transmitter      |
| 1/4-20 x 0.5 in screws      | 2 per DXM Base Station |
| Two colors of 1" Heatshrink | 6" length              |

Tools:
| Description               |
| :------------------------ |
| Allen Wrenches            |
| M4 & M5 Tap               |
| Label Maker               |

## 3D Printed Components

The main enclosure and transmitter brackets leverage additive manufacturing to produce the custom components. Each part is designed to fit within a 256 mm × 256 mm build area, matching the standard plate size of the Bambu Lab X1E. The included [Bambu Studio .3mf file](files/Wireless_Environment_Station_v4.3mf) already contains optimized print settings for proper support, strength, and print reliability—so all you need to do is select your printer, choose the appropriate build plate, and confirm your filament. The files are preconfigured for ASA filament, chosen for its excellent strength, durability, and heat resistance, though you’re welcome to switch to any material that best suits your manufacturing environment. 

In total, producing all components for one remote station requires approximately 15 hours of print time and 430 grams of filament.

![Bambu Studio](images/bambustudioplates.png){ width="800" }
/// caption
Plates in the Bambu Studio .3mf file
///