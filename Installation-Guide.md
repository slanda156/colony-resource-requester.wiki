# Requirements

The program is tested for Minecraft 1.20.1 and 1.21.1, other versions may not work.

These Mods are required:

* CC: Tweaked
* Advanced Peripherals
* Applied Energistics 2 or Refined Storage (Optional)
* Minecolonies

# Before installing

You'll need:

* An Advanced Computer
* At least 6 Advanced Monitors
* Either an AE2 Bridge or a RS Bridge
* A Colony Integrator
* A Chest or other block with CC support with an Inventory
* Enough cables and modems to connect everything

The only placement requirements are:

* The Colony Integrator must be inside a colony (If not, there will be an **ERROR**)
* The Monitor must at least be 3x2 (I recommend going for 3x3)

Everything else can be either placed directly beside the computer or connected with a modem and cable.

The vanilla chest can be connected from the bottom with the modem.

⚠️ **Important:** ⚠️

> If you connect the Inventory Block with modems, the Bridge must also connected with a modem to the same network.

I recommend using the mod **DimStorage** for ease of transportation.
The First Dimensional Chest can be placed directly on the computer or connected with network cable and modems.
The second Dimensional Chest should be in the warehouse and connected with a hopper (or similar) with the warehouse block.

# Installation Steps

The preferred way of installing this program is using the installer.

## Using the installer

You can download the installer either from pastebin or this reposotory.

Using pastebin:

``` shell
pastebin get CCPD5tYp install.lua
```

Using wget & this repository:

``` shell
wget https://raw.githubusercontent.com/slanda156/colony-resource-requester/main/install.lua install.lua
```

After downloading the installer run it with:

``` shell
install.lua -y
```

For more information go to the [User Guide](User-Guide.md#installer).

## Manual installation

When manually installing you need to download these files:

* `startup.lua`
* `src/logging.lua`
* `src/widgets.lua`
* `src/function.lua`
* `src/validation.lua`
* `src/types.lua`

To run, just reboot the computer or run `startup.lua`.

# Updating

To update either use the installation script as shown above or download all `.lua` files listed in [Manual Installation](#manual-installation).

The config files are preserved when using the installer.

# After Installation

After the installation you can configer the program in the `startup.lua` and the logging configurations in the `logging.json`.
