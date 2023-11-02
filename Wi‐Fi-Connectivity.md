melonDS for Android supports Wi-Fi connectivity. The official Nintendo WFC service has been shutdown since 2014, but there are alternative services that can be used with melonDS. One such service is [Kearu WFC](https://kaeru.world/projects/wfc), which is the recommended one.

Here you can find information on how to setup your melonDS installation to access this service:
* [With a custom BIOS and firmware](#setup-with-a-custom-BIOS-and-firmware)
* [With the built-in BIOS and firmware](#setup-with-built-in-bios-and-firmware)

# Setup with built-in BIOS and firmware

To start, load a game that has Wi-Fi connectivity and launch the WFC settings. Inside, you will find this screen:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/3591fec6-5dee-435b-b61c-bfde288e4da4)

Click on the blue button that says "Nintendo Wi-Fi Connection Settings". You will see this screen:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/31bdceaf-db6f-4e3c-8a44-08655674cec1)

Click on the "Ready" button of "Connection 1", and then scroll to the bottom. You will see this:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/244b2899-8ab0-4496-bf4f-33768f1fd7af)

Then, set the "Auto-obtain DSN" option to "No", and set the following information:
* Primary DNS: `178.62.43.212`
* Secondary DNS: `178.62.43.212`

Then, click on "Test Connection" and wait for the test to finish. It should run successfully. After this, you should be able to access the Wi-Fi services inside the game.

![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/4818fd3f-899f-4641-a9e8-bc5fcf342440)

# Setup with a custom BIOS and firmware

To start, load a game that has Wi-Fi connectivity and launch the WFC settings. Inside, you will find this screen:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/3591fec6-5dee-435b-b61c-bfde288e4da4)

Click on the orange button that says "Options". You will see this screen:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/e9b397c0-8922-4000-b24c-4826d55e6f60)

Click on the "Erase Nintendo WFC Configuration" button and then confirm the operation.  
After you have erased your WFC configuration, you will see a black screen. Reset the emulation (either by re-launching the game or choosing the "Reset" option in the pause menu). After you boot the game again, enter the WFC settings screen, just like in the first step. Inside the WFC settings screen, click the blue button that says "Nintendo Wi-Fi Connection Settings".  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/3591fec6-5dee-435b-b61c-bfde288e4da4) 
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/a622bd0f-ebde-4b15-b7fa-bec4269555e1)

Then, click on one of the connections, and you will find this screen:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/9ed25d15-06d9-4593-9ada-6b7184192194)

Click on the button that says "Search for an Access Point", and wait a bit. Then, you should see this screen:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/6800b876-f29c-4d71-a906-b0b568e7b724)

Click on "melonAP", confirm the operation, and you should see a popup indicating that the connection was successful. Then, you should be back to the root WFC settings screen as shown in the first step. Once again, click on the blue button that says "Nintendo Wi-Fi Connection Settings". This time, it will look like this:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/31bdceaf-db6f-4e3c-8a44-08655674cec1)

Click on the "Ready" button of your connection, and then scroll to the bottom. You will see this:  
![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/244b2899-8ab0-4496-bf4f-33768f1fd7af)

Then, set the "Auto-obtain DSN" option to "No", and set the following information:
* Primary DNS: `178.62.43.212`
* Secondary DNS: `178.62.43.212`

Then, click on "Test Connection" and wait for the test to finish. It should run successfully. After this, you should be able to access the Wi-Fi services inside the game.

![image](https://github.com/rafaelvcaetano/melonDS-android/assets/9086379/4818fd3f-899f-4641-a9e8-bc5fcf342440)