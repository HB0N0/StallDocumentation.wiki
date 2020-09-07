Für die einfachere Implementierung der echtzeit Server Verbindung in neue Web-Anwendungen gibt es eine fertige JavaScript Bibliothek, die auch möglichst immer verwendet werden sollte.
Diese verwaltet alles was mit dem Nutzer zu tun hat:
* Verbindung, Wiederverbindung (SocketIo)
* Nutzeridentifikation und Wiedererkennung
* automatischer Login in Spiele

## Einbindung
```html
    <!-- Dependencies -->
    <script src="/js-cookie/js.cookie.js"></script>
    <script src="/socket.io/socket.io.js"></script>
    <!-- StallConnection -->
    <script src="/js/stall.js"></script>
```
Wichtig ist, dass sowohl [js-cookie](https://github.com/js-cookie/js-cookie) (für die verwaltung der Nutzer Cookies) als auch [SocketIO](https://socket.io/docs/) (als Verbindungs Protokoll/Manager) mit in die Website eingebunden werden.

### Verbindung aufbauen
```javascript
//Create new Stall connection Instance
let stallapp = new StallConnection();
```
```javascript
//Create new Stall connection Instance with custom properties
let stallapp = new StallConnection({namespace: '/darts'});
```

Folgende Optionen sind möglich:
* `namespace` _(string)_:  
    SocketIo Namespace mit dem die Verbindung aufgebaut werden soll. Default: `'/'`   

* `type` _(string)_:   
    Client Typ, Default: `'web'`. Sollte auch normal nicht verstellt werden. Alternativ gibt es aktuell noch `'android'` und `'led'`.   

* `persistend` _(bool)_:    
    Default: `true`. Wenn deaktiviert, bekommt der Nutzer eine art einmal-Zugang, der nach jeder Unterbrechung der Verbindung verloren ist. Dabei   wird kein Cookie benötigt.   
   
### SocketIo
Nachdem die Klasse intialisiert wurde wird automatisch die [SocketIo](https://socket.io/docs/client-api/#socket-emit-eventName-%E2%80%A6args-ack) Verbindung aufgebaut, und der Client kann darüber mit dem Server kommunizieren. 
```javascript
let socket = stallapp.io;
//socket is the socketIo instance and can be used as normaly

socket.emit('hello', {somecooldata: 'testtest12'});
socket.on('greetings', (data)=>{...});
//...
```

### Benutzernamen anzeigen / ändern.
Da die Daten auf dem Server verwaltet werden, müssen Methoden asynchron angefragt und vom Client erwartet werden. Dazu eignen sich [Promises](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise). Jede der Folgenden Methoden liefert deshalbt keinen normalen return-Wert, sondern ein Promise, der den Wert erst etwas später in einer callback-Funktion zurückgibt. Das sieht dann so aus:

```javascript
//get the username of the current user
stallapp.getUsername().then(
    function(name){
        console.log("Dein Name ist: " + name);
    }
);

//The Promise can also return a positive or negative callback:

//change the username of the current user
stallapp.setUsername('Alexander M').then(
    ()=>{ console.log('Nutzername erfolgreich geändert!')}
).catch(
    ()=>{ console.log('Nutzername unzulässig')}
);

//get an array of all usernames existig on the server:

stallapp.getUserList().then((usernames)=>{
   console.log(usernames.join(','))
});
```


