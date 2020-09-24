Das Javascript-Interface bietet eine Schnittstelle um aus Javascript in einem Webview auf native Android Funktionen zuzugreifen. 

`setUserId(String id)`   
   Sende ID über den SocketIO mittels `socket.emit('changeUserId', id)` von Android aus. Damit lassen sich Socket Verbindungen linken, sodasss sie auf den gleichen Nutzer zugreifen können


`requestDJ()`

`vibrate(duration)`

`keepScreenOn(boolean)`

`openSettings()`