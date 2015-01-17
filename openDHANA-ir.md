![openDHANA logotype](https://cloud.githubusercontent.com/assets/9981362/5788574/bbf5c2aa-9e3e-11e4-982b-714a903257c6.png)

# About

The **open**DHANA-ir module lets you control [IR](http://en.wikipedia.org/wiki/Remote_control) equipment from your MQTT network.

It supports the following IR senders:

* [Global Caché iTach](http://www.globalcache.com/products/itach/)
* …more to come.

_When you design your MQTT topics for controlling your IR equipment, think "high level". Don't create a MQTT topic for every button you have on your manual IR remotes, instead think scenes._

_Create a MQTT topic for what you want to watch, television, DVD player, satellite box, Playstation etc. and let a Lua script figure out all the little nitty gritty details on which equipment should be set to what input._

_If you have a lot off channels, create a MQTT topic for what channel you want to see, "Disney Channel", "Discover Channel", etc., and let the Lua script figure out what channel number on which box must be activated, and what inputs on which receiver must be selected._

_Think "big"! :-)_
 


## Configuration files

Empty lines and lines beginning with `#`, `;` or `//` in options and configuration files are ignored.

# `.options` file

* __Default path__
    *   `/etc/openDHANA/ir/openDHANA-ir.options`

* __Description__
    * **open**DHANA-ir supports the normal **open**DHANA-mqtt options and adds the following options:
        * `ir_devices_file` - specifies the path to the file that defines your IR senders, and your IR controlled equipment.
        * `ir_ircommands_file` - specifies the path to the file that contains the IR commands for your equipment.
        * `ir_lua_directory` - specifies the path to the **directory** that contains your Lua scripts for the **open**DHANA-ir module.



# `.devices` file

* __Default path__
    *   `/etc/openDHANA/ir/openDHANA-ir.devices`

* __Description__
    *   Contains the definitions of the IR senders and your IR equipment.

* __Supported commands__
    *   `itach`
    *   `device`

## `itach` command

* __Configuration line__
    * `itach name="upstairs" address="upstairs-itach-1.opendhana.se" port="4998"`

    * `name` - a string.

      The descriptive name for your iTach. It must be the same as the `itach` option in the `device` command.

      Example: `name="upstairs"`

    * `address` - a string.

      The host name or IP address for this iTach.

      Example: `address="upstairs-itach-1.opendhana.se"`

    * `port` - a string.

      The TCP/IP port of the iTach. This is always `4998`.

      Example: `port="4998"`

## `device` command

* __Configuration line__
    * `device name="Yamaha receiver" itach="upstairs" ir_port="1:2" equipment="Yamaha RX-V767"`

    * `name` - a string.

      The descriptive name for your equipment. It is used in the Lua scripts that sends the IR commands.

      Example: `name="Yamaha receiver"`

    * `itach` - a string.

      The name of the iTach that should send the IR command to this device. It must be the same as one of the `name` fields in the `itach` command.

      Example: `itach="upstairs"`

    * `ir_port` - `"1:1"`, `"1:2"` or `"1:3"`

      The IR port on the iTach should send the IR command to the device.

      Example: `ir_port="1:2"`

    * `equipment` - a string.

      The kind of equipment that this device is. It must match the `equipment` field in the `.ircommands` file.

      Example: `equipment="Yamaha RX-V767"`

## File monitor

The module will monitor its `.devices` file and if it changes it will:

1. disconnect the IR senders
1. reread the file
1. and reconnect the new IR senders


# `.ircommands` file

* __Default path__
    *   `/etc/openDHANA/ir/openDHANA-ir.ircommands`

* __Description__
    *   Contains the IR commands that are sent to your IR equipment.

* __Supported commands__
    *   `ir_command`

## `ir_command` command

* __Configuration line__
    * `ir_command equipment="Yamaha RX-V767" command="power on" type=sendir ir="1,341,170,21,21,21,6..."`

    * `equipment` - a string.

      The descriptive name for your equipment. It must be the same as the `equipment` option in `ir_devices_file`.

      Example: `equipment="Yamaha RX-V767"`

    * `command` - a string.

      The name for this IR command. It is used in the Lua scripts that sends IR commands.

      Example: `command="power on"`

    * `type` - `hex` or `sendir`.

       The format of the IR command. **open**DHANA-ir will automatically convert between the formats before sending it to the IR sender.

       Example: `type=hex`

    * `ir` - a string.

      The IR code in hex or sendir format.

      Example: `ir="0000 006D 0000 0022 00AB 00AB 0015 003F 0015 ..."` or `ir="1,341,172,21,64,21,64,21,64,21,21,21,21,2,..."`

## File monitor

The module will monitor its `.ircommands` file and if it changes it will:

1. reread the file
1. use the new IR codes when transmitting

# Lua scripts

* __Default path__
    *   `/etc/openDHANA/ir/lua/`.

* __Description__
All Lua scripts exists in the **directory** specified by `ir_lua_directory` and must have an extension of `.lua`. 

Keep your Lua scripts short and simple. If you find yourself writing long and complicated scripts, it might be time to write a new **open**DHANA module.

Keep each separate script in a `.lua`file of its own.

Here is an example Lua script:

```lua
function set_scene(scene)
    if scene == "off" then
        openDHANA_send_ir("standby", "Yamaha receiver")
        openDHANA_send_ir("power off", "Samsung TV")
       `end
    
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

How does the function `set_scene` gets called? It's the `internal_topic`
of a subscribe line in the `.mqttmap` file.

```cfg
subscribe mqtt_topic="sweden/stockholm/homecinema/scene" internal_topic="set_scens" qos=2
```

When a MQTT message is published to the `sweden/stockholm/homecinema/scene` topic, the `set_scene` function will be called by **open**DHANA-ir with the MQTT message as a parameter.

## File monitor

The module will monitor the `ir_lua_directory` directory and if it changes it will:

1. start any new scripts
1. stop any deleted scripts
1. restart any modified scripts