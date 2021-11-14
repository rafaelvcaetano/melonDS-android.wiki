## Save next to ROM file
Whether to put save files in the same directory as the ROM file or in a different one. If disabled, the directory must be specified through the ["Save file directory"](#save-file-directory) option. If this option is disabled and no save file directory is specified, the emulator will still put saves in the same directory as the ROM.

## Save file directory
The directory in which to put and search save files. This option is only available if ["Save next to ROM file"](#save-next-to-rom-file) is disabled. If this option is modified, the emulator will not move saves from the previous directory to the new one.

## Save state location
The location in which to put save state files. The available options are:
* **Save file directory**: put save state files in the same directory as the standard save files
* **ROM directory**: put save state files in the same directory as the ROM
* **Internal directory**: put save state files in the app's internal directory. This avoid cluttering the ROM or save directories with save state files but makes them more difficult to access in case you want to back them up