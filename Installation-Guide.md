# Installation Guide

## Requirements

The program is desingt and tested for Minecraft 1.20.1,
other verions may work

These Mods are required:
* CC: Tweaked
* Advanced Peripherals
* Applied Energistics 2 or Refined Storage
* Minecolonies


## Befor installing

You'll need:
* A Advanced Computer
* At leaset 9 Advanced Monitors
* Either an AE2 Bridge or a RS Bridge
* A Colony Integrator
* A Chest or other block with CC support with an Inventory
* Enough cables and modems to connect everything

The only placement requirements are:
* The Colony Integrator must be inside a colony (If its not the Program will tell you it)
* The Monitor must atleaset be 3x3 (I remoned only going for 3x4)

Everythin else can be either placed directly beside the computer or connected with a modem and cable.

The vannila chest can be connected from the bottom with the modem.

I recomend using Dimensional storage for ease of transportation.
The other Dim Chest should be in the warehouse and connected with a hopper (or similar) with the warehouse block.

## Installation Steps

The prefared way of installing this program is using the installer


### Using the installer

You can download the installer either from pastebin or this reposotory

Using pastebin:

`pastebin get pastebin get CCPD5tYp install.lua`

Using wget & this reposotory:

`wget https://raw.githubusercontent.com/slanda156/colony-resource-requester/main/install.lua install.lua`

After downloading the installer run it with:

`install.lua`


### Manual installation

When manual installing you need to download these files:
* `startup.lua`
* `logging.json`
* `src/logging.lua`
* `src/widgets.lua`

After downloading you can configure the logging json, if needed

To run, just reboot the computer.

## Updating

To update either use the installation script as shown above or download all .lua files.

The config files are preserved when using the installer.

Updating won't be possible for Major version changes


## After Installation

After the installation you can configer the program in the `startup.lua` and the logging configurations in the `loggin.json`.

