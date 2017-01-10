![openDHANA logotype](https://cloud.githubusercontent.com/assets/9981362/5788574/bbf5c2aa-9e3e-11e4-982b-714a903257c6.png)

Welcome to the **open**DHANA wiki!

(This information is for openDHANA 0.1. A new version 0.3 is in the works)

**open**DHANA is an open system for home automation and home cinema control.

The acronym stands for:

* **open** - as in open source.
* **Distributed** - you can have one or more **open**DHANA nodes with one or more **open**DHANA modules running on each node, in your house or across the country, or the globe. A node can be any Linux computer including the Raspberry PI.
* **Home** - the **open**DHANA modules focuses on common home automation and home cinema tasks.
* **Automation** - **open**DHANA uses [Lua scripting](http://www.lua.org) in selected modules and integrates it with the modules basic drivers and the MQTT network.
* **Network** - **open**DHANA speaks [MQTT](http://mqtt.org) between the **open**DHANA modules and other MQTT compatible system such as [openHAB](http://www.openhab.org), [Domoticz](http://www.domoticz.com), [Arduino](http://www.arduino.cc) and many more. **open**DHANA can work as a system of its own or can complement other systems.
* **Architecture** - the entire **open**DHANA architecture focuses on small, independent, building blocks that combined creates a reliable, competent and adaptable system.

What makes opeDHANA unique? It's its distributed architecture, and its embracing of the publish/subscribe pattern for communication. It also isolates the modules and the scripts from the details of the MQTT broker which makes it easier to adopt, and add, other implementations and technologies for publish/subscribe mechanisms.


**open**DHANA is still in its early stages, and is far from finished or feature complete. There are only a few modules right now, but more are coming.

**open**DHANA stands on the shoulder of giants. Without their excellent work, **open**DHANA wouldn't exist:

* [OpenZWave](http://openzwave.com)
* [Mosquitto](http://mosquitto.org)
* [Lua](http://www.lua.org)
* [libwebsockets](https://libwebsockets.org/trac/libwebsockets)