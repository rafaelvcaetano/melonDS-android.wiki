In this page you can find what each emulator setting does and how to use it.

## General

### Theme
Allows you to change the theme of the app (light or dark). For devices running at least Android 9, an additional option called "System default" is available, which allows the app to follow the device's preferred theme.

## ROMs

### Search directories
Allows you to specify the directory in which the emulator should scan for ROMs. Currently, only one directory can be specified but the emulator will scan that folder recursively (meaning that folders inside that folder will also be scanned).

### Icon filtering
The filter to be applied to ROM icons when displayed in the ROM listing screen and home screen ROM shortcuts. The available options are:
* **None (Pixelated)**: applies no filtering to the ROM icons. This leaves the icons unmodified and given the low resolution of those icons, they will have a pixelated appearance
* **Linear (Smooth)**: applies bilinear filtering to the ROM icons. This leaves a smoothed out icon that is not as pixelated

### Max. ROM cache size
Allows you to configure the maximum amount of storage that extracted ROMs can occupy. If you try to load a compressed ROM but there's not enough space to fit in the cache, the least unused extracted ROMs will be deleted until there is enough space to extract the new one. If the ROM you are trying to load is larger than the max. cache size, then all other extracted ROMs will be deleted and you will still be able to play that ROM, but the cache will be larger than the maximum specified size.

### Clear extracted ROM cache
Allows you to delete files extracted from compressed ROMs. Extracted ROMs allow the game to load faster but if you have a lot of different compressed ROMs, it can take a lot of storage. In this option, you can see the space occupied by those extracted files and if you click it, all extracted files will be deleted.

## System

### Firmware user settings
Allows you to configure the user settings of the internal firmware, such as nickname, message, favourite colour, etc. These settings don't take effect if you are using a custom BIOS.

### Custom BIOS and firmware
Allows you to configure custom BIOS and firmware files. You can read more about the options available in this section in the [Custom BIOS and firmware](https://github.com/rafaelvcaetano/melonDS-android/wiki/Custom-BIOS-and-firmware) Wiki page.

### Enable JIT
Whether the JIT recompiler should be used while running the emulator. Enabling this feature provides substantial performance improvements but may very rarely freeze or crash the emulator since it's still in development. If this happens, please report the problem with the game that was running at that moment and the steps required to replicate the issue. Make sure that the problem doesn't happen with this option disabled before opening such issue.  
This option is only available in 64 bit devices.

## Video

### Filter
The filter that should be applied to the emulator's outputted image. Most filters attempt to smooth the image, while others apply special visual effects.

### Threaded rendering
Whether 3D rendering should be performed on a separate thread or not. Enabling this option generally increases performance on 3D heavy games but may cause small graphical glitches.

### FPS counter position
Allows you to configure the visibility and in-screen position of the emulator's FPS counter.

## Audio

### Enable sound
Whether sound output should be enabled or not.

### Microphone source
The source of the DS microphone source. The available options are:
* **None**: disables microphone input
* **Blow**: simulates a constant blowing noise
* **Device microphone**: uses the device microphone to capture sound and directs that sound to the DS. This option requires the Audio Recording permission to be given. If the permission is granted and then revoked, the emulator will default to the **Blow** option.

## Save Files

### Save next to ROM file
Whether to put save files in the same directory as the ROM file or in a different one. If disabled, the directory must be specified through the ["Save file directory"](#save-file-directory) option. If this option is disabled and no save file directory is specified, the emulator will still put saves in the same directory as the ROM.

### Save file directory
The directory in which to put and search save files. This option is only available if ["Save next to ROM file"](#save-next-to-rom-file) is disabled. If this option is modified, the emulator will not move saves from the previous directory to the new one.

### Save state location
The location in which to put save state files. The available options are:
* **Save file directory**: put save state files in the same directory as the standard save files
* **ROM directory**: put save state files in the same directory as the ROM
* **Internal directory**: put save state files in the app's internal directory. This avoid cluttering the ROM or save directories with save state files but makes them more difficult to access in case you want to back them up

## Input

### Key mapping
Allows you to map controller keys to emulator inputs.

### Layouts
Allows you to manage software input layouts. Here you can select the layout to use by default, create new layouts or edit existing ones.

### Show soft input
Whether to show software input or hide it completely. If, for example, you use a controller, you can disable this option to avoid clutter in the screen.

### Vibrate on touch
Whether the device should vibrate to provide feedback whenever you click on a software input button.

### Vibration strength
Allows you to adjust the strength of the vibration when clicking on software a input button.

### Soft input opacity
The opacity of the software input. The values range from totally transparent to totally opaque.

## Cheats

### Enable cheats
Whether cheats should be enabled or not. Regarding of this option, you can enable and disable individual cheats. However, if this option is disabled, they will never take effect.

### Import cheats
Allows you to select a cheat database file to import cheats into the emulator. If you had previously imported any cheat database, all previously imported cheat will be deleted. After you import a cheat database, you can delete the file from your device and the cheats will still be available. Currently, only databases in the XML format are supported. One example of such database file can be found on [GBATemp](https://gbatemp.net/threads/deadskullzjrs-nds-cheat-databases.488711/).