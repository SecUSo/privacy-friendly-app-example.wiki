## Handling privacy-sensitive Data
### Usage of the Clipboard
The content of the clipboard can be accessed by all applications without user notification. Thus, the clipboard is a very dangerous place for privacy-sensitive data. A Privacy Friendly App should never automatically copy data to the clipboard without informing the user. If data is copied a toast should inform the user. 
In case it is intended that data is automatically copied to the clipboard, the app should integrate the possibility the switch this behaviour off in the settings.

### Blocking of Screenshots
Apps that are dealing with data like passwords or PINs should prevent screenshots.
This question on [stackoverflow](https://stackoverflow.com/questions/9822076/how-do-i-prevent-android-taking-a-screenshot-when-my-app-goes-to-the-background) explains how to block screenshots. 

### Using of intent instead of a permission
In some cases the usage of a permission can be saved by using intent instead. For example pictures of the gallery could be accessed via intent instead of using the camera permission to take a picture. There are many such scenarios. However, usability must be taken into consideration. 