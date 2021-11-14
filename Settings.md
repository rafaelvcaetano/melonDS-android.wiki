In this page you can find what each emulator setting does and how to use it.

* ## [General](https://github.com/rafaelvcaetano/melonDS-android/wiki/General)
* ## [ROMs](https://github.com/rafaelvcaetano/melonDS-android/wiki/ROMs)
* ## Save Files
* ## [System](https://github.com/rafaelvcaetano/melonDS-android/wiki/System)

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