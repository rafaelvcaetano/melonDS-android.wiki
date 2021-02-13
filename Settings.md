I this page you can find what each emulator setting does and how to use it.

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
