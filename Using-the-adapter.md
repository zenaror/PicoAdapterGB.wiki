# Flashing the firmware
First of all, get the latest release for your setup (the UF2 file)

Latest Stable Release  [![Release Version](https://img.shields.io/github/v/release/zenaro147/PicoAdapterGB?style=plastic)](https://github.com/zenaro147/PicoAdapterGB/releases/latest/)  [![Release Date](https://img.shields.io/github/release-date/zenaro147/PicoAdapterGB?style=plastic)](https://github.com/zenaro147/PicoAdapterGB/releases/latest/)
<br>Latest Development Release  [![Release Version](https://img.shields.io/github/release/zenaro147/PicoAdapterGB/all.svg?style=plastic)](https://github.com/zenaro147/PicoAdapterGB/releases/) [![Release Date](https://img.shields.io/github/release-date-pre/zenaro147/PicoAdapterGB.svg?style=plastic)](https://github.com/zenaro147/PicoAdapterGB/releases/) 

After that, connect your Pico to your computer holding the **BOOTSEL** button (or just **BOOT** in some generic boards). This should make your Pico recognized as a Storage Device on your computer called "RPI-RP2".

Now, just copy the UF2 file to the root of this device. The Pico should reset automatically after finish the copy and start to run the program automatically. Just wait until the LED starts to blink, this indicate that the default configuration was applied and the device didn't connect to the internet.

# Configuring the device
To configure your WiFi network and some other parameters, you need to put the device in "Config Mode". To do that, connect the device to a PC and, using a Serial Monitor (like Putty, TeraTerm, Hercules, or even your Android Smartphone using an OTG cable and Serial USB Terminal app) at Baud rate 115200, send any character when the text `Press any key to enter in Setup Mode...` shows up.

The message `Enter a command:` appears, you can enter the following commands below to set a value. To clear/reset the parameter, just enter the command without any value next, like this `WIFISSID=`.

The commands syntax is: `<COMMAND>=<VALUE>`, for example `WIFISSID=MY_WIFI`.

All commands are Case-Sensitive.

|   Command   | Effect |
|-------------|-------------|
| WIFISSID      | Set the SSID to use to connect. |
| WIFIPASS      | Set the password from the WiFi network to use to connect. |
| DNS1          | Set primary DNS that the adapter will use to parse the nameservers. |
| DNS2          | Set secondary DNS that the adapter will use to parse the nameservers. | 
| DNSPORT       | Set a custom DNS port to use with the DNS servers. |
| RELAYSERVER   | Set a Relay Server that will be use during P2P communications. |
| RELAYTOKEN    | Set a Relay Token that will be used on Relay Server to receive a valid number to use during P2P communications. |
| P2PPORT       | Set a custom P2P port to use during P2P communications (Local Network only). |
| UNMETERED     | Set if the device will be Unmetered (useful for Pokemon Crystal). Only accept 1 (true) or 0 (false). |

Special commands (just enter the command, without =<VALUE>):
|    Command    | Effect |
|---------------|-------------|
| FORMAT_EEPROM | Format the eeprom, if necessary. |
| SHOW_CONFIG   | Show the actual device configuration. |
| EXIT          | Quit from Config Mode and Save the new values. If you change some value, the device will reboot. |
| HELP          | Show this command list on screen. |


# Updating the firmware
To update the firmware, just follow the same steps as the [Flashing the Firmware](https://github.com/zenaro147/PicoAdapterGB/wiki/Using-the-adapter#flashing-the-firmware) section.

The only difference is that you probably already have a configuration saved. So, right after copy the UF2 file, the device will reboot and should load your saved configuration. You don't need to reconfigure everything.

It's already ready to use 😄 .

# IMPORTANT NOTES
* During the usage, sometimes the LED should turn on. This indicates that the device need to save a new configuration (this should happen especially when you try to get a new number from the relay server, or you format the "eeprom" and lost the Mobile Trainer configuration, or even during the Mobile Trainer first configuration). If this happens, **LET THE LED TURNS OFF BEFORE DO ANY OTHER ACTION IN GAME!** 
<br>This is a Pico limitation, since it doesn't have a real EEPROM, like Arduino boards. So the firmware basically use a small writable part of the flash memory to save these configurations.
<br>This memory is kind of sensible if any interrupt runs during this action and can corrupt your configuration, being necessary to format this flash memory chunck and reconfigure again using the config mode (See for [Configuring the device](https://github.com/zenaro147/PicoAdapterGB/wiki/Using-the-adapter#configuring-the-device) more details)