![openDHANA logotype](https://cloud.githubusercontent.com/assets/9981362/5788574/bbf5c2aa-9e3e-11e4-982b-714a903257c6.png)

The architecture of **open**DHANA is based on small modules doing very specific task, but interconnected they create a large system.

The communication between the **open**DHANA modules are done through the [MQTT](http://mqtt.org)-protocol
on top of TCP/IP.

Since TCP/IP can be used on every conceivable communications link from mobile 3G connections, satellite link, through broadband connections up to optical fiber links, and through [VPN](http://en.wikipedia.org/wiki/Virtual_private_network)s, there is a very high probability that your **open**DHANA modules can talk to each other wherever they are in the world.

Each **open**DHANA module usually have two "sides" or two "legs". One side is the MQTT side where it talks to other modules and other MQTT compatible systems. The other side is usually very hardware specific, such as serial devices, Z-Wave networks, [IR](http://en.wikipedia.org/wiki/Remote_control) controlled home cinema equipment and so on.


<img src="https://cloud.githubusercontent.com/assets/9981362/5788804/e7566aa0-9e4b-11e4-8a34-b70663a20bf1.png">

In the picture above we have two sites connected via VPN, the main house and your summer house.
* You can control lights, and get information from different motion, light and heating sensors in your Z-Wave network.
* You can turn on the heat in your summer house before departure from your main house with the **open**DHANA-ozw module in the summer house.
* You can control your home cinema and other A/V equipment in your home with the **open**DHANA-ir modules.
* The **open**DHANA-scriptor module will run scripts that turn on the lights at dusk, turns them off at bed
time and wakes you up in the morning with music. It's only the imagination that sets the limit.
* To get a nice GUI we'll use the **open**DHANA-visual module, both to present information and to get a nice, touch based, control system.
* The **open**DHANA-serial can control A/V switches, projectors and other equipment controllable through a serial interface.  
* The **open**DHANA-logger module will log values and graph it.
* Future **open**DHANA modules will be able to control even more equipment and systems.
* … and don't forget, you can connect other MQTT based systems to **open**DHANA!
