# Overview of menu

The program is seperated into a headline a button row and the tabs.
In the headline the program name and the current version is displayed.
On the right side are two buttons the first enables or disables the automatic requests and the second one is the exit button.
Furthermore the current operation mode is displayed in the headline.
The following modes are available:
- **DP**: The program is running in display mode. This means that the program is only displaying the current requests and not sending any requests.
- **ME**: The program is running in ME mode. This means that the program is sending requests to the attached ME System.
- **RS**: The program is running in RS mode. This means that the program is sending requests to the attached RS System.
- **NI**: The program is running in NI mode. This means that the program is not exporting any requests as no valid inventory is found.
- **Headless**: The program is running in headless mode. This means that the program is not displaying any information and is only sending requests to the attached ME/RS System. (This will never be seen on the monitor)
For more information about the execution modes see the [Execution Modes](#execution-modes) section.

<img src="images/overview.png" alt="Overview" width="600"/>

On the bottom right corner is a heartbeat indicator. This will toggle every time the interval is reached that is set in the config file.

# Tabs

The program has eight tabs, each providing different information about the colony.
- **Requests**: Shows the current requests in the colony.
- **Work Orders**: Displays the current work orders in the colony.
- **Citizens**: Lists the current citizens in the colony.
- **Visitors**: Shows the current visitors in the colony.
- **Buildings**: Displays the current buildings in the colony.
- **Research**: Shows the current research in the colony.
- **Stats**: Displays the current stats of the colony.
- **Settings**: Allows you to change the settings of the program.
You can switch between the tabs by clicking on the side arrows. The current tab name is displayed on the right of the arrows.

## Requests

In this tab you can see the current requests in the colony and the requests of the builders.
There are multiple groups: `All`, `Builder 0`, `Builder n` and so on.

Each group can be expanded or collapsed by clicking on the group name.
Also the current count of requests is shown bfore the group name.

Each request has the following information:
- **Item Name**: The name of the item that is requested.
- **Req**: The amount of the item that is required.
- **Avail**: The amount of the item that is available in the colony / the ME/RS system.
- **Missing**: The amount of the item that is missing.

In the `All` group you can see all requests in the colony. If filtering is enabled, only the allowed requests are shown.
Only the requests in that group are sent to the ME/RS system. **Avail** will show the amount of items that are available in the ME/RS system.

In each builder group you can see the requests of that builder.
Here **Avail** will show the amount of items that are available in the colony.
Each builder group has additional information:
- **Level**: The level of the builder.
- **Type**: The type of the order given to the builder. U->Upgrade, B->Build
- **Order**: The order given to the builder. This is the name of the building that is being built or upgraded.
- **Order Level**: The current and target level of the building that is being built or upgraded.

The requests are color coded:
- **Green**: The item is available in the colony / ME/RS system.
- **Yellow**: The item is currently being transported inside the colony / is being crafted by the ME/RS system.
- **Red**: The item is not available in the colony / ME/RS system.

## Work Orders

Here you can see the current work orders in the colony.
In the table you can see the following information:
- **No**: The number of the work order in the colony
- **Type**: The type of the work order
- **Building**: The building where the work order is
- **Work Order**: The type of the work order
- **P**: The priority of the work order

<img src="images/workOrders.png" alt="Work Order Tab" width="600"/>

## Citizens

In the citizens tab you can see the current citizens in the colony.
The tab is divided into two groups:
- **Children**: The children in the colony
- **Adults**: The adults in the colony
In each line you can see the sex, name, job, happiness and health of the citizen.

<img src="images/citizens.png" alt="Citizens Tab" width="600"/>

The color of the line shows the status of the citizen:
- **Yellow**: The citizen is currently idle
- **Orange**: The citizen has no job
- **Blue**: The citizen is homeless
- **Red**: The citizen has under 50% health

## Visitors

The visitor tab shows the current visitors in the colony.
Each dark line shows a visitor's name and below that is the recruitment cost of the visitor.

<img src="images/visitors.png" alt="Visitors Tab" width="600"/>

## Buildings

Here is a table with the current buildings in the colony.

<img src="images/buildings.png" alt="Buildings Tab" width="600"/>

The table shows the following information:
- **No**: The number of the building in the colony
- **Style**: The building style
- **Type**: The type of the building
- **Level**: The level and the max level of the building
- **P**: The priority of the building
The color of the line shows the status of the building:
- **Green**: The building is build and has no problems
- **Yellow**: The building is currently being upgraded
- **Orange**: The building is currently not being guarded
- **Red**: The building is not yet build

## Research

There are two columns in the research tab. The left column shows the research that is allready done. The right column shows the research that is currently being researched.

<img src="images/research.png" alt="Research Tab" width="600"/>

## Stats

The stats tab show statistics of the colony.

- **Colony**: Show's the name of the colony
- **Citizens**: The current count of citizens and the maximum count
- **Children**: How many children are in the colony
- **Idle Citizens**: How many citizens are idle
- **Homeless Citizens**: How many citizens are homeless
- **Jobless Citizens**: How many citizens dont have a job
- **Hapiness**: The overall hapiness in the colony
- **Under Atack**: If the colony is under atack
- **Graves**: How many graves are in the colony
- **Buildings**: The count of the buildings in the colony (unfinished buildings count too)

<img src="images/stats.png" alt="Stats Tab" width="600"/>

## Settings

The settings tab allows you to change the settings of the program.
These settings are available:
- **Filter Requests**: If enabled, only the allowed requests are shown in the **All** group in the **Requests** tab.
- **Builder Requests**: If enabled, the requests of the builders are shown in the **All** group in the **Requests** tab.
- **WIFI**: If enabled, the program will use the wifi functionality. This is not yet implemented.
- **Debug Mode**: If enabled, the program will run the logging in debug mode. This will show all debug messages in the log file and create a big log file. Use with caution.
- **One Call**: If enabled, the program will only send one request to the attached ME/RS system. This will not show if an item is currently crafting.

There is also a button to save the current settings.

<img src="images/settings.png" alt="Settings Tab" width="600"/>

# Config File Documentation

The configuration file is located in the root directory of the computer. It is automatically created with default values during the first startup. If the file cannot be opened, decoded, or is from a previous version, the program will generate a new file with default values and back up the old file with a `.bak` extension.

Some configuration options can also be modified directly in the **Settings** tab of the program.

## Default Configuration

Below is an example of the default configuration file:

```json
{
    "version": "0.3.0",
    "updateInterval": 5,
    "forceHeadless": false,
    "oneCall": false,
    "testPerformance": false,
    "lastTab": 0,
    "logging": {
        "logFile": "crr.log",
        "logMode": "a",
        "logLevel": "INFO",
        "logTimeSource": "local",
        "logTimeFormat": true
    },
    "allowedRequests": {
        "enabled": false,
        "builder": true
    },
    "wifi": {
        "wifiEnable": false,
        "sendChannel": 600,
        "receiveChannel": 601
    }
}
```

The configuration file is divided into four main sections:

1. **Root**: General program settings.
2. **Logging**: Settings for the logging system.
3. **Allowed Requests**: Controls for request filtering.
4. **WiFi**: Settings for future mobile application support.

---

### Root Section

The **Root** section contains general settings for the program:

- **`version`**: The program's version. Used to verify if the configuration file is up to date. **Do not modify this value manually.**
- **`updateInterval`**: The interval (in seconds) for program updates. Default: `5`.
- **`forceHeadless`**: If `true`, the program runs in headless mode (no graphical interface). Default: `false`.
- **`oneCall`**: If `true`, the program will only send one request to the attached ME/RS system. This will not show if an item is currently crafting. Default: `false`.
- **`testPerformance`**: If `true`, the program runs in performance test mode. Default: `false`.
- **`lastTab`**: The last opened tab in the program. This value is automatically updated by the program and should not be changed manually.

---

### Logging Section

The **Logging** section configures the program's logging behavior:

- **`logFile`**: The name of the log file. Default: `"crr.log"`.
- **`logMode`**: The file mode for logging. Options:
  - `"a"`: Append to the log file. (default)
  - `"w"`: Overwrite the log file.
- **`logLevel`**: The logging level. Options:
  - `"DEBUG"`: Detailed debug information.
  - `"INFO"`: General information messages. (default)
  - `"WARNING"`: Warning messages.
  - `"ERROR"`: Error messages only.
- **`logTimeSource`**: The source of the timestamp in logs. Options:
  - `"local"`: The local time, if run on a server the server time is used. (default)
  - `"utc"`: UTC time is used.
  - `"ingame"`: The in-game time is used.
- **`logTimeFormat`**: If `true`, timestamps are displayed in 24-hour format. If `false`, they are displayed in 12-hour format. Default: `true`.

---

### Allowed Requests Section

The **Allowed Requests** section manages request filtering:

- **`enabled`**: If `true`, request filtering is enabled. Default: `false`.
- **`builder`**: If `true`, builder requests are allowed. Default: `true`.

---

### WiFi Section

The **WiFi** section contains settings for future mobile application support:

- **`wifiEnable`**: If `true`, WiFi functionality is enabled. Default: `false`.
- **`sendChannel`**: The channel used for sending data. Default: `600`.
- **`receiveChannel`**: The channel used for receiving data. Default: `601`.

---

### Notes

- Avoid manually editing the configuration file unless necessary. Use the **Settings** tab in the program for safer modifications.
- If you encounter issues with the configuration file, create a backup, delete the file, and restart the program. A new configuration file will be generated with default values.

# Execution Modes

The program can run in multiple execution modes. They are automatically detected.
The following modes are available:
- **DP**:
  The program is running in display mode. This means that the program is only displaying the current requests and not sending any requests.
  In the request tab all items have `0` as available and missing is the same as needed.
- **ME/RS**:
  The program is running in ME/RS mode. This means that the program is sending requests to the attached ME/RS System.
  The only diffrence is that in **ME** mode the program is waiting for free crafting CPUs before autocrafting.
- **NI**:
  The program is running in no inventory mode. This means that the program is not exporting any requests as no valid inventory is found.
  In this case the program will show the current available items in the request tab but won't autocraft anything.
- **Headless**:
  The program is running in headless mode. This means that the program is not displaying any information and is only sending requests to the attached ME/RS System.
  This mode can be forced in the config file.


# Installer

The installer can install the stable or latest version of the program.

When run without arguments, the installer will ask for user input.

Following arguments are available:

- `-h` or `--help`: Displays help information.
- `-y` or `--yes`: Automatically uses the default option for all questions.
- `--skip-installer-update`: Skips the update of the installer itself.

For all blank inputs, the default option will be used.

First the installer will ask if you want to update the installer itself.
After that the installer will restart itself and skipts this question.

<img src="images/installer0.png" alt="Installer Update" width="600"/>

After that the installer asks for the desired branch to install. The options are:

- `1`: Stable (default)
- `2`: dev

<img src="images/installer1.png" alt="Installer Branch" width="600"/>

Then you are asked if you want to download all files.

<img src="images/installer2.png" alt="Installer Files" width="600"/>

After that asks the installer if you want to restart the computer.
If you choose not to restart, the installer will exit.

<img src="images/installer3.png" alt="Installer Restart" width="600"/>
