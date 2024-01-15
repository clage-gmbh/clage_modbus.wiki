# Home Assistant
The most widely used open system is [Home Assistant](https://www.home-assistant.io).
It is
* [Open Source](https://de.wikipedia.org/wiki/Open_Source) and thus free of business interests
* The software is free, so you don't pay for services you don't need
* [On-premises_software](https://en.wikipedia.org/wiki/On-premises_software) and thus protecting privacy
* Can be accessed through a web-based [user interface](https://en.wikipedia.org/wiki/User_interface) or by using [companion apps](https://en.wikipedia.org/wiki/Second_screen) for [Android](https://play.google.com/store/apps/details?id=io.homeassistant.companion.android) and [iOS](https://apps.apple.com/de/app/home-assistant/id1099568401)
* Can be accessed local or remote
* May or may not use third party cloud services
* Is providing [modbus](https://www.home-assistant.io/integrations/modbus/) and a large number of other interfaces
* Can be purchased as a [ready-made, preconfigured device](https://www.home-assistant.io/green/) or, if required, operated on hardware of your choice.
* Commercial services via clouds can be purchased separately if required via [Home Assistant Cloud](https://www.home-assistant.io/cloud/):
  * [Amazon Alexa](https://www.home-assistant.io/integrations/alexa/)
  * [Google Assistant](https://www.home-assistant.io/integrations/google_assistant/)

## Integration
The most practical way to integrate some Modbus RTU devices in Home Assistant is using a Modbus RTU to Modbus TCP Gateway.
You can plan the route of the bus cable independently of other infrastructure and connect it to an existing LAN at any location.
Each entity of data can be accessed by:
* Hostname or IP address of the gateway
* Server/Slave Address of the device (for CLAGE ISX these are the last two digits of the S/N or 100 if '00')
* Type and ID of the modbus register.

### Quickstart
* Open your `configuration.yaml` with your `File editor` Add-on.
* Copy and paste [the YAML code example](../blob/main/homeassistant/configuration.yaml)
* Change the **host name** or **IP address** to fit for your modbus TCP **gateway**.
* Change all the **slave IDs** to fit for your ISX setting.
* If using several devices do adjust the **unique_id** entries to stay unique.
* Let your configuration check from the `developer tools` `YAML`.
* Restart your Home Assistant.
* Go to `Settings`, `Devices & services`, tab `Entities` and search for `clage`
* Click in Entities and the settings &#9881; to adjust the friendly name, icon etc.
* Integrate the new entities in your favorite dashboards.

<!--
### By Jinja Template
It you plan to integrate a bunch of devices it is better to use a Jinja Template to create the modbus integration inside of `configuration.yaml`.
Therefore we need to create a directory called `custom_templates` inside of the configuration directory.
This can be done using the `File editor` Add-on or from command line (e.g. by `ssh`).
Kopie the [clage_iwh.yaml](../blob/main/homeassistant/custom_templates/clage_iwh.yaml) into this directory.

t.b.c.
-->


## Usage
### RGB Bulb for operation state
A simple usage of the parameters of an instantaneous water heater (IWH), is to visualize the current operating state by using an &#128997;&#129001;&#128998; **&#128161;**.
This can be easily done, using an automation blueprint.
* `Settings`, `Automations & scenes`, tab `Blueprints`, button `IMPORT BLUEPRINT`
* enter URL `https://github.com/clage-gmbh/clage_modbus/blob/main/homeassistant/blueprint/rgb_bulb_by_iwh.yaml`
* click `RGB bulb controlled by IWH` and enter entities to be used:
  * Temperature setting of IWH device
  * Flow sensor of IWH device
  * RGB light entity to control
