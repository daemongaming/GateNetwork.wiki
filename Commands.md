![GateNetwork plugin for Minecraft, with multiserver multiworld portals support!](https://raw.githubusercontent.com/daemongaming/GateNetwork/main/resources/images/logo-text.png)

## Commands

Note: Most commands are player only, which means they should be used in-game and not in the console. Support for console commands will be added in an upcoming version.

### /gate

* **build**
    * *Builds a default structure for you in the world which can be used to set a new gate.*
    * Note: This is just the structure; to make a gate functional, use the "/gate new" command.
* **new**
    * *Sets the gate for the world with your location as the center-bottom block of the ring.*
    * Note: In the default structure, it is the obsidian block directly adjacent to the block the trapdoor is on.
* **delete**
    * *Permanently removes the gate info for the world the command is used in.*
    * Note: This is permanent.
* **set**
    * *Sets the setting for a world's gate to the value input. Options: name, pointoforigin, address*
    * Usage: ``/command (world) (setting) (value)``
    * Example: ``/gate set world name World_Name`` ( *or* ) ``/gate set world pointoforigin HEART_POTTERY_SHERD`` ( *or* ) ``/gate set world address 1,2,3,5,6,7``
    * Note: The name setting only accepts a single value; the pointoforigin setting only accepts item IDs; and the address setting only accepts the numbers 1-43, with values 0, 4, 8, 13, 22, & 36 being reserved. 
* **dial**
    * *Establishes a wormhole connection between your world's gate (or a specified world) and a destination world's gate.*
    * Usage: ``/command (from_world_OPT) (to_world)``
    * Example: ``/gate dial world`` ( *or* ) ``/gate dial world world_nether``
    * Note: Dialing a gate by command follows the same rules as trying to dial an address in the dialing device.
* **info**
    * *Displays information about a world's gate.*
    * Usage: ``/command (world)``
    * Example: ``/gate info world``
* **list**
    * *Lists all gates in the server network.*
* **toggle**
    * *Toggles the specified plugin configuration option between on/off (true/false). Options: silent_mode, debug_mode, easy_mode*
    * Usage: ``/command (option) (setting)``
    * Example: ``/gate toggle easy_mode true``
    * Note: These options are still being worked on and more will be added in upcoming versions (such as op requirements, permissions, etc.)

***

<< [Gate usage](https://github.com/daemongaming/GateNetwork/wiki/Gate-usage)