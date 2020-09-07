Der Websocket wird mittels [SocketIo](https://socket.io/docs/) betrieben, deshalb ist Socketio clientseitig auch zwingend erforderlich.

> Für die Verbindung aus JavaScript Anwendungen sollte auf unsere Bibliothek `StallConnection` zurückgegriffen werden. [Dokumentation](https://github.com/HB0N0/StallDocumentation/wiki/JavaScript-SocketIO-Client)

Der Zugriff ist standartmäßig konfiguriert und auf Port 80 am Server erreichbar.
```javascript
const socket = io('/');
```

Um sich als Client bei dem Server zu registrieren ist aber noch mehr nötig. SocketIo hat die Möglichkeit Query-Parameter mit angeben zu können. Die funtionieren wie GET-Parameter bei einer Website und werden einmal beim verbinden übermittelt.

### Query Parameter
* `type` _(String)_   
gibt Information welches Gerät sich mit dem Server verbindet. [`'web'`, `'android'`, `'led'`]
* `client_id` _(String)_  **optional**  
   Ein automatisch vom Client generierter (10 Zeichen) String, um Geräte eindeutig wiederzuerkennen. Dieser sollte clientseitig gespeichert sein (z.B. in einem Cookie oder in den Shared Preferences) und bei jedem Verbinden gleich sein. Somit können Nutzer da weitermachen wo sie aufgehört haben.
* `client_name` _(String)_  **optional**  
Gewünschter Nutzername. Kann auch während der Verbindung noch geändert werden. Hier sollten Android Geräte den Geräte Namen mit übermitteln.

### Beispiel
In Javascript ist das so umgesetzt:

```javascript
var socket = io('/', {
  query: {
    client_id: "fs8hisd83z",
    type: "web"
  },
  'sync disconnect on unload' : true
});
```

Danach können Events mit
```javascript
socket.on('beispiel', (data)=>{
   ...
});
```
empfangen, bzw Nachrichten mit
```javascript
socket.emit('beispiel', {});
```
gesendet werden.

### Namespaces
Für Spiele werden Namespaces verwendet. Dadurch erhalten z.B. nur Nutzer in einem bestimmten Spiel bestimmte Nachrichten. 
Ein Namespace ist wie ein Website-Verzeichnis und muss beim Verbinden mit dem Websocket definiert werden: 
```javascript
var socket = io('/namespace1');
```