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

## System

### Default system
The default system that should be used to run ROMs. It can be either **DS** or **DSi (Experimental)**. To use the selected system, the matching BIOS directory must also be set. Be aware that to run games in DSi mode, the DS BIOS directory must also be configured since the DS BIOS files are used to run DS ROMs. Also be aware that homebrews cannot be run in DSi mode.

### DS BIOS directory
The directory in which the DS BIOS files are found. The selected folder must contain the following files with the same exact names:
* bios7.bin
* bios9.bin
* firmware.bin
If the directory is not set or the none of these files are found, a red error indicator will be displayed next to the setting. If the directory is set and an orange warning indicator is displayed, this means that some required files were not found. You can click on the warning icon to see which files are missing. If no icon is displayed next to the setting, this means that all required files were found in the selected directory.

### DSi BIOS directory
The directory in which the DSi BIOS files are found. The selected folder must contain the following files with the same exact names:
* bios7.bin
* bios9.bin
* firmware.bin
* nand.bin
If the directory is not set or the none of these files are found, a red error indicator will be displayed next to the setting. If the directory is set and an orange warning indicator is displayed, this means that some required files were not found. You can click on the warning icon to see which files are missing. If no icon is displayed next to the setting, this means that all required files were found in the selected directory.

### Show boot screen
Whether the DS boot screen should be displayed or not. If enabled, when opening a ROM, you can navigate the DS firmware before opening the game, just like in a real DS. If disabled, the ROM is loaded directly. This option must be disabled to run homebrew ROMs. This option does not apply to the DSi system since the boot screen is always shown.

### Enable JIT
Whether the JIT recompiler should be used while running the emulator. Enabling this feature provides substantial performance improvements but may very rarely freeze or crash the emulator since it's still in development. If this happens, please report the problem with the game that was running at that moment and the steps required to replicate the issue. Make sure that the problem doesn't happen with this option disabled before opening such issue.  
This option is only available in 64 bit devices.

## Video

### Filtering
The filtering that should be applied to the emulator's outputted image. The available options are:
* **None**: no filtering is applied. The output image is simply scaled and displayed in the screen. Given the low resolution of the DS screens, the image will appear pixelated
* **Linear**: applies bilinear filtering to the output image. This leaves a smoothed out image that is not as pixelated

### Threaded rendering
Whether 3D rendering should be performed on a separate thread or not. Enabling this option generally increases performance on 3D heavy games but may cause small graphical glitches.

## Audio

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

### Show soft input
Whether to show software input or hide it completely. If, for example, you use a controller, you can disable this option to avoid clutter in the screen.

### Soft input opacity
The opacity of the software input. The values range from totally transparent to totally opaque.

## Cheats

### Enable cheats
Whether cheats should be enabled or not. Regarding of this option, you can enable and disable individual cheats. However, if this option is disabled, they will never take effect.

### Import cheats
Allows you to select a cheat database file to import cheats into the emulator. If you had previously imported any cheat database, all previously imported cheat will be deleted. After you import a cheat database, you can delete the file from your device and the cheats will still be available. Currently, only databases in the XML format are supported. One example of such database file can be found on [GBATemp](https://gbatemp.net/threads/deadskullzjrs-nds-cheat-databases.488711/).