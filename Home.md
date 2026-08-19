<p align="center"><img src="https://www.clage.com/assets/gfx/logo.svg" alt="CLAGE GmbH" width="150"> <i>Modbus</i></p>

# Using CLAGE devices in Modbus networks

In this Project you can find detailed descriptions including example applications how to control a [**CLAGE**](https://www.clage.com/en) device over modbus.

Automatically translated versions <span class="notranslate" translate="no">[**DE**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=de&_x_tr_hl=de-DE&_x_tr_pto=wapp), [**FR**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=fr&_x_tr_hl=fr-FR&_x_tr_pto=wapp), [**NL**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=nl&_x_tr_hl=nl-NL&_x_tr_pto=wapp), [**PL**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=pl&_x_tr_hl=pl-PL&_x_tr_pto=wapp), [**PT**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=pt&_x_tr_hl=pt-PT&_x_tr_pto=wapp), [**ES**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=es-ES&_x_tr_pto=wapp), [**RU**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=ru&_x_tr_hl=ru-RU&_x_tr_pto=wapp), [**CS**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=cs&_x_tr_hl=cs-CS&_x_tr_pto=wapp), [**SK**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=sk&_x_tr_hl=sk-SK&_x_tr_pto=wapp), [**BG**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=bg&_x_tr_hl=bg-BG&_x_tr_pto=wapp), [**SR**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/Home?_x_tr_sl=auto&_x_tr_tl=sr&_x_tr_hl=sr-SR&_x_tr_pto=wapp)</span> *Do not click twice. There is no translation of the translation. If links don't work, try using the untranslated version. Unfortunately, GitHub does not yet support translation exceptions.*

## Short

To control distributed instant water heaters in a building, they need to be part of a network.
This can be done by radio interfaces using [ISM](https://en.wikipedia.org/wiki/ISM_radio_band) bands (WLAN or BLE).
More reliable and interference-free networking of devices can be done by wire.
High reliability combined with a minimum installation effort and optimum economy can be reached by [Modbus](https://en.wikipedia.org/wiki/Modbus) (see [Wiring](#wiring)).

## Hardware

* [CLAGE GmbH E-Moduldurchlauferhitzer ISX](https://www.clage.com/de/produkte/e-moduldurchlauferhitzer/isx) providing 
  * [**REST API**](https://github.com/clage-gmbh/rest_api) by WLAN and **Modbus RTU** by wire.
  * [Quick guide](https://www.clage.com/de/Mediacenter/ad4cc1fb9b068faecfb70914acc63395/ISX-KA-de-en-fr-nl-pt-es-pl-ru-cs-sk-bg-sr.pdf)
  * [Complete guide](https://www.clage.de/links/gma/ISX-GMA-9120-34486)
  * [Image](https://raw.githubusercontent.com/clage-gmbh/clage_modbus/main/doc/clage_isx.png)

CLAGE devices can be combined with plenty other Modbus RTU devices within a shared bus and using shared gateways.

## Documentation

The REST API documentation can be found in [clage-gmbh/rest_api](https://github.com/clage-gmbh/rest_api).

A CSV table combining all parameters attributes with header including function codes and old naming.

* [Combined CSV table](../blob/main/src/clage_modbus_tab.csv)

Strings are currently not supported.
For application it is recommended to identify parameters by name and use the tables for runtime mapping to Modbus RTU.
It is not recommended to manually create hard coded copies of this table.
The **mapping** of the device parameters **to the modbus register** addresses/IDs (0 - 9999) is provided as a

* [CSV table](../blob/main/src/clage_modbus_mapping.csv) or alternatively
* [Python map](../blob/main/src/clage_modbus_mapping.py) for python usage.

The **types**, **units** and **factors** of the device parameters are provided as a

* [CSV table](../blob/main/src/clage_param.csv) or alternatively
* [Python map](../blob/main/src/clage_param.py) for python usage.

For using the Modbus RTU interface there is an open source command line tool written in Python [[clage_modbus.py]] to demonstrate the usage.
This command line tool, can also be loaded as a python module providing a class to access parameters of a CLAGE device.

As an example there are two scripts available providing simple graphical display:

* [clage_modbus_gui1.py](../blob/main/src/clage_modbus_gui1.py)
* [clage_modbus_gui2.py](../blob/main/src/clage_modbus_gui2.py)

### Signals and Naming

Modbus is a very old protocol with a huge historic background.
Modbus has two times two sorts of signals.
There are 
* **discrete signals** also known als **boolean** or **switching** signals that can be represented by a **single bit**

and there are 
* **analog signals** also known als **registers** that are represented by **16 bits**.

Both types of signals can be **input** or **output**.
For historical reasons a discrete output (dout) on modbus is called a **coil**, because these switching outputs long time ago where used to drive relays or other small inductive loads.
In the same way discrete inputs (din) on modbus are sometimes called **contact**, because these switching inputs long time ago where used to read the state of a physical electrical connection.
In the same way analog inputs and outputs have common historic names:

| signal type | signal direction | short    | bits | access types | function codes | historic names   | memory mapping address |
| ----------- | ---------------- | -------- | ---- | ------------ | -------------- | ---------------- | ---------------------- |
| discrete    | output           | **dout** | 1    | read / write | 01, 05, 15     | coil             | 00001                  |
| discrete    | input            | **din**  | 1    | read only    | 02             | contact          | 10001                  |
| analog      | output           | **aout** | 16   | read / write | 03, 06, 16     | holding register | 40001                  |
| analog      | input            | **ain**  | 16   | read only    | 04             | input register   | 30001                  |

**CAUTION:** Each of the four signal types is numbered separately. So `ain 0` and `aout 0` are completely independent signals.
For each of the four signal types, there may be an independent signal 0 (`din 0`, `dout 0`, `ain 0`, `aout 0`).

Each signal of a modbus device has one of these four types and a number or ID within this signal types numbering (0 - 9999).
For CLAGE devices these signal types and IDs can be found in the [modbus mapping CSV table](../blob/main/src/clage_modbus_mapping.csv).

For historical reasons the four signal types are sometimes "mapped" into a common memory space.
Therefore each of the signal types has a starting and ending address in this memory space.
That is the reason why there can be only 10000 of each signal type (0 - 9999).

To keep things as simple as possible, here we identify each signal by its signal type short (din, dout, ain, aout) and its ID (0 - 9999) without using outdated memory addressing or signal usages for coils or contacts.
As an example `aout 14` is what historically was the _holding register_ at the memory address 40015 accessed by function codes 03, 06 and 16.
In the same way `dout 27` is what historically was the _coil_ at the memory address 28 accessed by function codes 01, 05 and 15.

### Data types

Beyond the signal types, each parameter does have a data type.
Parameters of type boolean (1 bit) are represented by a discrete signal type.
Parameter of other types (e.g. byte or word) are represented by an analog signal, as long as they fit into 16 bits.
Parameter of larger types are represented by consecutive analog signals (also called registers).

All values are encoded as standard **big-endian** binary with the Most Significant Byte (MSB) transmitted before the Least Significant Byte (LSB).
This is also true for data types that do need multiple registers.
E.g. the 32 bit unsigned integer 0x12345678 is transmitted in two consecutive registers the first with 0x1234 followed by the second with 0x5678 and thus with the bytes 0x12, 0x34, 0x56, 0x78 transmitted on the UART.

CLAGE devices do operate with types as defined in ISO/IEC 14882:

| short | ISO/IEC name | signing  | bits | number of modbus signals/registers           |
| ----- | ------------ | -------- | ---- | -------------------------------------------- |
| bool  | bool         | -        | 1    | one coil or contact, discrete signal         |
| u8    | uint8_t      | unsigned | 8    | lower 8 bits of a analog signal or register  |
| u16   | uint16_t     | unsigned | 16   | all 16 bits of a analog signal or register   |
| u32   | uint32_t     | unsigned | 32   | two consecutive analog signals or registers  |
| u64   | uint64_t     | unsigned | 64   | four consecutive analog signals or registers |
| float | float        | signed   | 32   | two consecutive analog signals or registers  |
| i8    | int8_t       | signed   | 8    | lower 8 bits of a analog signal or register  |
| i16   | int16_t      | signed   | 16   | all 16 bits of a analog signal or register   |
| i32   | int32_t      | signed   | 32   | two consecutive analog signals or registers  |
| i64   | int64_t      | signed   | 64   | four consecutive analog signals or registers |

Each parameter of a modbus device has one of these types and a number or ID within this signal types numbering of the first or only register used.
Parameter that need to be represented by more than one modbus signal, are represented by consecutive registers.
For CLAGE devices these can be found in the [parameter CSV table](../blob/main/src/clage_param.csv).

## Wiring

![Wiring Diagram](https://raw.githubusercontent.com/clage-gmbh/clage_modbus/main/doc/modbus_verkabelung_en.svg?sanitize=true)

Example of five devices connected to a gateway connecting all devices to a LAN.

* Follow your **local regulations** for all installations.
* Cables and wires that have a voltage strength of at least 2 kV AC voltage according to **DIN VDE 0829 part 522** or **DIN EN 50090-5-2** may be laid without any distance to the power supply lines (230/400 V) in accordance with **DIN EN 50090-2-2/A1** (VDE 0829-2-2/A1).
* The wiring should preferably be done with a [YCYM 2x2x0,8](https://www.google.com/search?q=YCYM+2x2x0%2C8) or similar cable.
* Like for any other [EIA-485](https://en.wikipedia.org/wiki/RS-485) (RS-485) bus, multiple devices shall be connected to a network in a **linear**, [multidrop bus](https://en.wikipedia.org/wiki/Multidrop_bus) way.
* Do **never branch** a bus cable.
* Like any other EIA-485 the two data lines shall be connected by **one pair** of a [**Twisted Pair** Cable](https://en.wikipedia.org/wiki/Twisted_pair).
* Do never mix wires of different pairs.
* If using same type of cable for Modbus and any others (e.g. KNX, BACnet, DMX512, ...) do use **different colors**, to clearly distinguish between different applications (e.g. green for KNX and violet for Modbus).
* Do not mix different application on different pairs of the same cable.
* Do not connect more than 32 devices on a single bus cable. If more devices are to be networked, form groups of fewer than 32 devices, each of which is connected to the LAN with a gateway (see grouping below).
* Usual YCYM 2x2x0.8 cable for data communication has two twisted pairs
  * white and yellow used for A+ and B- signal of the EIA-485
  * black for ground and red optionally used for DC, but not needed and not connected inside of CLAGE devices
* CLAGE devices do not provide any internal termination
* CLAGE devices do provide (from left to right):
  * VBUS (most common red; not connected optional to loop through)
  * Ground (most common black)
  * 485 A+ (most common white)
  * 485 B- (most common yellow)

![Wiring Diagram](https://raw.githubusercontent.com/clage-gmbh/clage_modbus/main/doc/isx_anschluss_cad.svg?sanitize=true)

* The bus shall be **terminated on both sides** by a single 120 &#8486; resistor or a correct bias network with termination.
* CLAGE devices can be mixed with other modbus RTU devices on the same bus.
  * Each device needs to be set to a unique modbus server ID in the range of 1 to 247.
  * Each CLAGE device is preset to a server ID derived from the last two digits of the serial number. Due to the fact that `0`is used for modbus broadcast, each device with a serial number ending with `00` is preset to server ID 100.
  * Each device must be configured to the same [baudrate](https://en.wikipedia.org/wiki/Baud), the same type of parity and the same number of stopbits. Default of CLAGE devices is `19200,n,1`

Like any other RTU Modbus RTU device, CLAGE instant water heaters may be connected to a bus that is connected to a modbus RTU/TCP gateway.
This allows the control of several devices on the RTU bus via a single gateway from within a LAN (see [[clage_modbus.py]] option `-i`  or `--ip_addr`).

### Grouping and Gateways

![Wiring Diagram](https://raw.githubusercontent.com/clage-gmbh/clage_modbus/main/doc/isx_groups.svg?sanitize=true)

Grouping of devices takes advantage of Modbus and LAN for economical networking.

If more then 31 devices are to be networked, do form groups of fewer than 32 devices.
Each group can be connected by a gateway to the local network (LAN).
This allows the routing of the bus cables to be adapted to the structure of the building, while at the same time limiting the number of devices per bus.
Since the devices are preconfigured at the factory with the last two digits as the bus ID, buses can easily be installed without prior configuration.
You just have to make sure that no two devices with the same two final digits of the serial number are connected to one bus cable.
The building control can later address any number of devices using

* the **IP address** of the respective gateway and
* the **modbus ID** of the instantaneous water heater connected behind the gateway.

Combining modbus RTU bus topology with gateways to LAN allows the advantages of both concepts to be used:

* A single wire can be installed to connect several devices.
* The wire may be routed directly together with the power supply cables.
* Such buses can be connected at any point to a LAN using a single gateway per bus (not per device).

With this concept one can connect plenty devices distributed over a huge building with minimum costs and installation effort.
No [star network](https://en.wikipedia.org/wiki/Star_network) or separated wire channels are needed.
This leads to interference-free wired networking with optimum economy and higher reliability than any radio interface.

> **Hint**: Behind the RTU/TCP modbus gateway the water heating devices can be controlled by [**Modbus TCP**](https://en.wikipedia.org/wiki/Modbus#Modbus_TCP_frame_format) only. There is no REST API as provided over WLAN and thus the smartphone APP will not work in LAN via Modbus Gateway.

## Usage

Each CLAGE instant water heater can be controlled in the same way as known from any existing modbus devices.
Control parameters are therefore mapped to modbus registers:

* [CSV table](../blob/main/src/clage_modbus_tab.csv) and a
* [Python map](../blob/main/src/clage_modbus_mapping.py)

To recognize a CLAGE device and its register mapping version, there are three hard coded analog inputs:

* AIN 400: `modbus_clage_magic_number` shall return 0xC1A6
* AIN 401: `modbus_version_major` returns the major modbus mapping version (1 as of mai 2024)
* AIN 402: `modbus_version_minor` returns the minor modbus mapping version (2 as of mai 2024 for FW v0.5.4)

With mapping v1.2 there has been added a `modbus_word_order_big_endian` DOUT that is `false` on default for backward compatibility.
To get a big endian word order for 32 bit and 64 bit values, this flag can be set to `true`.
Otherwise it can be read to check if words need to be swapped to fit local system requirements.

Any device capable of making modbus client requests can be configured to read and write water heater parameters.

This can also be done by a PC with

1. a EIA-485 UART interface or
2. over LAN using a RTU/TCP gateway

For test an demonstration CLAGE is providing a python script,  see [[clage_modbus.py]]

### Examples
Assuming a CLAGE instant water heater with S/N xxxxxx-xxxx **`97`** connected to a EIA-485 serial adapter to a PC.
Assuming the serial adapter to be **`COM1`** the current temperature setting e.g. can be read using the common modbus RTU tool **`mbpoll`** by:

`mbpoll -m rtu -b19200 -d8 -s1 -P none -F -a97 -r1 -t4 COM1`
* `-m rtu` using modbus RTU as protocol
* `-b19200` using 19200 baud
* `-d8` using 8 bits of data
* `-s1` using 1 bit to stop
* `-P none` using no parity
* `-F` RS-485 mode (/RTS on (0) when sending; depends on the adapter used)
* `-a97` Connecting modbus server ID 97
* `-r1` Reading first register (counted from 1 not 0 !!!)
* `-t4` Read 16 bit analog out (holding register) as decimal value
* `COM1` Using USB to UART EIA-485 adapter connected to first COM port

Using **`clage_modbus.py`**:

`clage_modbus.py -s 97 -r temp_setpoint_C10 -u COM1`
* `-s 97` Connecting modbus server ID 97
* `-r temp_setpoint_C10` Read temperature setpoint (implies type uint16_t on first aout)
* `-u COM1`  Using USB to UART EIA-485 adapter connected to first COM port

Same on **POSIX** system (e.g. **linux**):

`clage_modbus.py -s 97 -r temp_setpoint_C10 -u /dev/ttyUSB0`

Using a modbus RTU to **modbus TCP gateway** connected to `192.168.5.160`:

`clage_modbus.py -s 97 -r temp_setpoint_C10 -i 192.168.5.160`
* `-i 192.168.5.160` Using modbus TCP on gateway on IP address 192.168.5.160 (default port 502)

Using mbpoll to **set** the temperature **setpoint** to 34,5 °C and the maximum flow to 9,5 l/min:

`mbpoll -m rtu -b19200 -d8 -s1 -P none -F -a97 -r1 -t4 /dev/ttyUSB0 345 95`

Same using **`clage_modbus.py`**:

`clage_modbus.py -s 97 -w temp_setpoint_C10=34.5 -w flow_max_lmin10=9.5 -u COM1`

Same using **`clage_modbus.py`** via **Gateway**:

`clage_modbus.py -s 97 -w temp_setpoint_C10=34.5 -w flow_max_lmin10=9.5 -i 192.168.5.160`

Read **intake** and **outtake** temperature measurement:

`clage_modbus.py -s 97 -r temp_in_C10 -r temp_out_C10 -u COM1`

Same using **`mbpoll`**:

`mbpoll -m rtu -b19200 -d8 -s1 -P none -F -a97 -r1 -t3 -c2 COM1`
* `-t3` Request read only 16 bit input register
* `-c2` Request two consecutive registers (intake and outtake)

## Auto Detection

If you are planing to create an advanced modbus system with a plug and play like behavior, there is a need to automatically detect devices connected to a bus.
For a single modbus there are possible server IDs ranging from 1 to 247.
The ID zero is used for broadcasts but can not get replies.

To be able to scan a bus for a CLAGE device, there is a hard coded constant provided as analog input 400.
The value shall be hex `C1A6` (first 4 characters of CLAGE, decimal `49574`).
By requesting this register for all 246 possible server IDs a bus can easily be scanned for any CLAGE device.
If looking for CLAGE devices in their factory default setting, the scanned range can be reduced.
In factory setting, each device is using the last two digits of the serial number as its bus ID.
Devices with a serial number ending with "00" are using the bus ID 100 to prevent using the broadcast ID.
So scanning for new CLAGE devices installed just needs to be done from ID 1 to 100.

In the same way AIN 401 is providing the modbus mapping mayor version und AIN 402 the minor version.
An increased minor version is indicating changes that are still backward compatible, like additional parameters mapped.
An increased mayor version is indicating changes that are not necessarily backward compatible.
This enables a check for compatibility.

Looking a the parameter AIN 311 one can read the number of power levels the device is providing to be selected after installation (MPS).
Parameter AIN 310 is providing the level index selected by the electrician who setup the device.
This level index [0 ... (AIN 311 -1)] is referencing one of the possible maximum power rates that can be selected.
These power levels can be read in AIN 312 to 315.
Applying the level index to the array of power levels is providing the maximum power this device may consume from the supply network.

## Load Management

By adjusting the temperature and maximum flow of water the effective load can be limited.
The effective load is linear to the **temperature difference between inlet and outlet** and is linear to the **water flow rate**.
If there is a need to reduce the effective electrical load of an instant water heater, one can decide to reduce the flow, the temperature difference or both.

## License

Copyright 2023, 2024, 2025 CLAGE GmbH, Germany

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at
      <http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

All code here is provided under the [Apache License 2.0](https://fossa.com/blog/open-source-licenses-101-apache-license-2-0/) or above.

## Integration
> **Disclaimer:** The CLAGE GmbH does not provide any service for third-party software or systems.
We do not guarantee the accuracy, reliability, or suitability of this software or systems and are not responsible for any damages or losses resulting from its use.
By using third-party software or systems, you agree that we are not liable for any direct, indirect, incidental, special, or consequential damages arising from the use of third-party software or systems.
You acknowledge that you use third-party software or systems at your own risk and that you are solely responsible for any consequences that may arise.

[Modbus](https://en.wikipedia.org/wiki/Modbus) is a data [communications protocol](https://en.wikipedia.org/wiki/Communications_protocol) originally published by Modicon in 1979.
Since then, Modbus has become very popular because it is openly documented, royalty-free and easy to implement.
As a result, it is now very widely used as an open interface on devices like wall boxes, PV charger, electricity meter, heat pumps, et al.

CLAGE instant water heaters with modbus RTU can be integrated as a modbus server/slave to any other system able to operate as a modbus client/master.
Integration is done in the same manner as with any other modbus server/slave device.
This can be done directly by modbus RTU interfacing or using a [gateway](#connect-by-gateway) to LAN (modbus TCP, MQTT), KNX or other.
Some systems can integrate RTU devices directly and some do need the use of a gateway providing modbus TCP via LAN:

For details on selected systems see [[systems]].

### Open Systems

* **[Home Assistant](https://www.home-assistant.io/):** [Configuring modbus communication](https://www.home-assistant.io/integrations/modbus/) see [[systems#home-assistant]]
* **[ioBroker](https://www.iobroker.net/):** [Adapter – Modbus](https://www.iobroker.net/docu/index-258.htm)
* **[openHAB](https://www.openhab.org):** [Modbus Binding](https://www.openhab.org/addons/bindings/modbus/)
* **[Node-RED](https://nodered.org):** [node-red-contrib-modbus](https://flows.nodered.org/node/node-red-contrib-modbus)
* **[FHEM](https://fhem.de/fhem.html):** [FHEM Wiki Modbus](https://wiki.fhem.de/wiki/Modbus)
* t.b.c.

Open systems are usually [Open-source software](https://en.wikipedia.org/wiki/Open-source_software) which can be used on suitable hardware.
They offer the freedom of a manufacturer-independent solution without market restrictions.
They were developed for building automation and not as a business model.
Most can be operated on readily available hardware such as the Raspberry Pi available from inexpensive [DIY module](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) to [EN 50022 modules](https://revolutionpi.com/shop/de/revpi-core-se) for DIN rail mounting.
In some cases there are providers of preconfigured systems (ready to run servers) e.g.:
* [Home Assistant Green](https://www.home-assistant.io/green)
* [DSGW-210-x-1](https://www.dusuniot.com/landing-pages/openhab-home-automation-gateway/) an openHAB server by Dusun IoT, Hangzhou, Zhejiang, China with branches in US, HK and VN

### [Proprietary](https://en.wikipedia.org/wiki/Proprietary_software) or [Commercial](https://en.wikipedia.org/wiki/Commercial_software)

* **[Gira X1](https://partner.gira.de/systeme/knx-system/knx-produkte/server/x1.html):** using [Logic module Modbus interface](https://partner.gira.de/service/download/index.html?type=D&id=4488)
* **[Gira HomeServer](https://partner.gira.de/systeme/knx-system/knx-produkte/server/homeserver.html):** since firmware update 4.12 the Modbus module is included
* **[EisBaer SCADA](https://www.busbaer.de/en):** [Modbus-Master](https://www.busbaer.de/de/news?story=269882)
* **[homematic IP](https://homematic-ip.com):** using CCU3 and [RedMatic](https://github.com/rdmtc/RedMatic)
* **[myHomeControl](https://www.myhomecontrol.ch):** Licenses for [Modbus TCP](https://www.myhomecontrol.ch/produkt/myhomecontrol-lizenzoption-modbustcp/) or [RTU](https://www.myhomecontrol.ch/produkt/myhomecontrol-lizenzoption-modbusrtu/)
* **[LogicMachine](https://openrb.com/):** [LM Modbus profile description](https://openrb.com/docs/modbus.htm)
* **[IP-Symcon](https://www.symcon.de):** [Modbus RTU/TCP](https://www.symcon.de/de/service/dokumentation/modulreferenz/modbus-rtu-tcp/)
* **[IFTTT](https://ifttt.com/plans):** by [Timberwolf Server](https://ifttt.com/timberwolf_server/actions/switch_on)
* **[APPMODULE KNX-IP-Router](https://bab-technologie.com/appmodule):** using [MODBUS TCP Connect](https://www.bab-appmarket.de/de/modbus-tcp-connect.html)
* t.b.c.

<!-- Platforms in question:
* **[wibutler](https://dbt-platform.com):**
* **[SmartThings](https://www.smartthings.com/):**
-->

### Corporate Platforms

Due to their business models, the three major platforms for voice control (Amazon Alexa, Google Assistant, Apple Siri) do not allow the direct integration of devices via free and open interfaces.
Therefore, the integration must be carried out via a system that pays the required fees.
This can be done in different ways:
* Many proprietary systems offer open or free interfaces and platform connections that are funded through device costs or fees.
  * **[Amazon Alexa](https://alexa.amazon.com)**:
    * **[myHomeControl Skill](https://www.amazon.de/myHomeControl-by-BootUp/dp/B06XNN7X9K)**
    * **[Logic Machine Skill](https://www.amazon.de/-/en/Logic-Machine/dp/B09WRF878K)** see [Amazon Echo (Alexa) integration](https://openrb.com/amazon-echo-alexa-integration/)
  * **[Google Assistant](https://assistant.google.com)**:
    * **[iRidium gateway](https://58iridi.com/homekit/)**

* Some proprietary systems do offer interfacing to cloud based voice control by dedicated devices.
  * **[Gira S1](https://www.gira.de/produkte/smart-home/gira-s1)**

* Some open systems do provide platform connection that is funded by fee.
  * **[Amazon Alexa](https://alexa.amazon.com)**:
    * **[Home Assistant](https://www.home-assistant.io/integrations/alexa/)**
  * **[Google Assistant](https://assistant.google.com)**:
    * **[Home Assistant](https://www.home-assistant.io/integrations/google_assistant/)**

t.b.c.

### Integration by Ontology

[EEBUS](https://www.eebus.org) has published a whitepaper [Code of Conduct 1.0](https://www.eebus.org/wp-content/uploads/2026/08/CoC_1_0_Whitepaper_V5_EN_FIN.pdf) *An analysis of the requirements for home appliances and heat pumps* in its [specifications media](https://www.eebus.org/specifications-media/).
As of 15 July 2026 for home appliances, the whitepaper considers only washing machines, tumble dryers, washer-dryers and dishwashers.
However, the fundamental idea of integrating devices by semantically mapping their interfaces - in the form of ontologies - to semantic frameworks is applicable to any device with a communication interface.
The [subdirectory src/saref](../blob/main/src/saref/README.md) contains an initial draft of a Python script that can be used to augment the Modbus/RTU parameter table with semantic information.

### Connect by Gateway

* Modbus RTU (twisted pair) to Modbus **TCP** (LAN)
  * any of [Google Search](https://www.google.de/search?q=modbus+rtu+tcp+gateway)
  * e.g. [WaveShare Industrial Serial Server RS485 to RJ45 Ethernet TCP/IP to Serial](https://eckstein-shop.de/WaveShare-Industrial-Serial-Server-RS485-to-RJ45-Ethernet-TCP-IP-to-Serial)
* Modbus RTU to **KNX**
  * any of [Google Search](https://www.google.de/search?q=modbus+rtu+knx)
  * e.g. [Weinzierl 5256 KNX Modbus RTU Gateway 886 1TE mit 250 frei konfigurierbaren Kanälen](https://www.steckplatz.de/Weinzierl-5256-KNX-Modbus-RTU-Gateway-886-1TE-mit-250-frei-konfigurierbaren-Kanaelen/C8S28P46)
* Modbus RTU to **MQTT**
  * e.g. [WCC Lite – mini RTU and gateway](https://elseta.com/wcc-lite/) *MQTT and REST* (not CLAGE REST !!!)
* Modbus RTU over air (**LoRaWAN**) *e.g. to link buildings*
  * e.g. [RS485-BL - LoRaWAN RS485-Modbus/UART Converter](https://www.antratek.de/rs485-bl-lorawan-rs485-uart-converter)
* Modbus RTU/TCP to [**BACnet**](https://en.wikipedia.org/wiki/BACnet)
  * e.g. [Modbus TCP & RTU Master auf BACnet IP & MS/TP Server Applikation](https://www.intesis.com/de/produkte/protocol-translator/bacnet-gateways/modbus-tcp-rtu-master-to-bacnet-ip-ms-tp-server-application)
  * e.g. [Gateway BACnet/IP Server / Modbus RTU Master HD67671-IP-X-A1](https://www.wachendorff-prozesstechnik.de/produktgruppen/gateways-und-protokollwandler/produkte/modbus/rtu-nach-bacnet/)

And many more.
