!https://cloud.githubusercontent.com/assets/9981362/5788574/bbf5c2aa-9e3e-11e4-982b-714a903257c6.png!

h1. About

The openDHANA-scriptor module lets you control "IR":http://en.wikipedia.org/wiki/Remote_control equipment from your MQTT network.

It supports the following IR senders:

* "Global Caché iTach":http://www.globalcache.com/products/itach/
* … more to come.

h2. Advice

When you design your MQTT topics for controlling your IR equipment, think "high level". Don't create a MQTT topic for every button you have on your manual IR remotes, instead think scenes:
* Create a MQTT topic for what you want to watch, television, DVD player, satellite box, Playstation etc. and let a Lua script figure out all the little nitty gritty details on which equipment should be set to what input.
* If you have a lot off channels, create a MQTT topic for what channel you want to see, "Disney Channel", "Discover Channel", etc., and let the Lua script figure out what channel number on which box must be activated, and what inputs on which receiver must be selected.

h1. Configuration files

Empty lines and lines beginning with `#`, `;` or `//` in options and configuration files are ignored.

h2. @.options@ file

Default path: @/etc/openDHANA/ir/openDHANA-ir.options@

openDHANA-ir supports the normal openDHANA-mqtt options and adds the following options:

|*@ir_devices_file@* | specifies the path to the file that defines your IR senders, and your IR controlled equipment.|
| *@ir_ircommands_file@* | specifies the path to the file that contains the IR commands for your equipment.|
| *@ir_lua_directory@* | specifies the path to the *directory* that contains your Lua scripts for the openDHANA-ir module.|

h2. @.devices@ file

Contains the definitions of the IR senders and your IR equipment.

Default path: @/etc/openDHANA/ir/openDHANA-ir.devices@

Supported commands: @itach@, @device@.



h2. @itach@ command

| *@itach@* |\3. Configure an iTach device. Specify one configuration line for each iTach that is to be controlled by this module.
Example:
@itach name="upstairs" address="upstairs-itach-1.opendhana.se" port="4998"@ |
| | *Keyword* | *Valid values* | *Description* |
| | *@name@* | string | The descriptive name for your iTach. It must be the same as the *itach* option in the *device* command. |
| | *@address@* | string | The host name or IP address for this iTach. |
| | *@port@* | string | The TCP/IP port of the iTach. This is always @4998@. |



h2. @device@ command

| *@itach@* |\3. Configure a device that is to be controlled by this module. Specify one configuration line for each device to be controlled.
Example:
@device name="Yamaha receiver" itach="upstairs" ir_port="1:2" equipment="Yamaha RX-V767"@ |
| | *Keyword* | *Valid values* | *Description* |
| | *@name@* | string | The descriptive name for your equipment. It is used in the Lua scripts that sends the IR commands. |
| | *@itach@* | string | The name of the iTach that should send the IR command to this device. It must be the same as one of the *name* fields in the *itach* command. |
| | *@ir_port@* | @"1:1"@, @"1:2"@ or @"1:3"@ | The IR port on the iTach should send the IR command to the device. |
| | *@equipment@* | string | The kind of equipment that this device is. It must match the *equipment* field in the *.ircommands* file. |


h2. File monitor

The module will monitor its @.devices@ file and if it changes it will:

# disconnect the IR senders
# reread the file
# and reconnect the new IR senders


h2. @.ircommands@ file

Contains the IR commands that are sent to your IR equipment.

Default path: @/etc/openDHANA/ir/openDHANA-ir.ircommands@


Supported commands: @ir_command@.



h2. @ir_command@ command

| *@ir_command@* |\3. Configure an IR command. Specify one configuration line for each IR command that is to be sent to your equipment by this module.
Example:
@ir_command equipment="Yamaha RX-V767" command="power on" type=sendir ir="1,341,170,21,21,21,6..."@ |
| | *Keyword* | *Valid values* | *Description* |
| | *@equipment@* | string | The descriptive name for your equipment. It must be the same as the *equipment* option in *ir_devices_file*. |
| | *@command@* | string | The name for this IR command. It is used in the Lua scripts that sends IR commands. |
| | *@type@* | @hex@ or @sendir@ | The format of the IR command. The module  will automatically convert between the formats before sending it to the IR sender. |
| | *@ir@* | string | The IR code in hex or sendir format.
Example:
@ir="0000 006D 0000 0022 00AB 00AB 0015 003F 0015 …"@
@ir="1,341,172,21,64,21,64,21,64,21,21,21,21,2,…"@ |

h2. File monitor

The module will monitor its @.ircommands@ file and if it changes it will:

# reread the file
# use the new IR codes when transmitting

h1. Lua scripts

This module uses Lua scripts to enhance its functionality. All Lua scripts exists in the *directory* specified by option @ir_lua_directory@ and must have an extension of @.lua@. The default path for @ir_lua_directory@ is: @/etc/openDHANA/ir/lua/@.

h2. Advice

* Keep your Lua scripts short and simple. If you find yourself writing long and complicated scripts, it might be time to write a new openDHANA module.
* Keep each separate script in a @.lua@ file of its own.

h2. Example

Here is an example Lua script that will listen for messages on the @set_scene@ *internal_topic* which is defined i the @.mqttmap@ file. It will send IR commands to turn the power on and off, and to change the input channels of different equipment to route the picture an sound to the television set. 

```lua
function set_scene(scene)
    if scene == "off" then
        openDHANA_send_ir("standby", "Yamaha receiver")
        openDHANA_send_ir("power off", "Samsung TV")
       end
    
    if scene == "tv" then
        openDHANA_send_ir("power on", "Yamaha receiver")
        openDHANA_send_ir("hdmi1", "Yamaha receiver")
        openDHANA_send_ir("power on", "Samsung TV")
        openDHANA_send_ir("hdmi1", "Samsung TV")
        end
    
    if scene == "ps3" then
        openDHANA_send_ir("power on", "Yamaha receiver")
        openDHANA_send_ir("hdmi4", "Yamaha receiver")
        openDHANA_send_ir("power on", "Samsung TV")
        openDHANA_send_ir("hdmi1", "Samsung TV")
        end
    
    if scene == "ps2" then
        openDHANA_send_ir("power on", "Yamaha receiver")
        openDHANA_send_ir("av5", "Yamaha receiver")
        openDHANA_send_ir("power on", "Samsung TV")
        openDHANA_send_ir("hdmi1", "Samsung TV")
        end
    
    if scene == "ps1" then
        openDHANA_send_ir("power on", "Yamaha receiver")
        openDHANA_send_ir("av6", "Yamaha receiver")
        openDHANA_send_ir("power on", "Samsung TV")
        openDHANA_send_ir("hdmi1", "Samsung TV")
        end
    
    if scene == "atv" then
        openDHANA_send_ir("power on", "Yamaha receiver")
        openDHANA_send_ir("hdmi3", "Yamaha receiver")
        openDHANA_send_ir("power on", "Samsung TV")
        openDHANA_send_ir("hdmi1", "Samsung TV")
        end
    end
```

How does the function @set_scene@ get called? It's the @internal_topic@ of a subscribe line in the @.mqttmap@ file.

```cfg
subscribe mqtt_topic="sweden/stockholm/homecinema/scene" internal_topic="set_scene" qos=2
```

When a MQTT message is published to the @sweden/stockholm/homecinema/scene@ MQTT topic, the @set_scene@ function will be called by the module with the MQTT message as a parameter.

h2. File monitor

The module will monitor the @ir_lua_directory@ directory and if it changes it will:

# start any new scripts
# stop any deleted scripts
# restart any modified scripts