Für die einfachere Implementierung der echtzeit Server Verbindung in neue Web-Anwendungen gibt es eine fertige JavaScript Bibliothek, die auch möglichst immer verwendet werden sollte.
Diese verwaltet alles was mit dem Nutzer zu tun hat:
* Verbindung, Wiederverbindung (SocketIo)
* Nutzeridentifikation und Wiedererkennung
* Nutzerdaten lesen / schreiben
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
## Methoden
### `getUsername` / `setUsername` Benutzernamen anzeigen / ändern.
Da die Daten auf dem Server verwaltet werden, müssen Methoden asynchron angefragt und vom Client erwartet werden. Dazu eignen sich [Promises](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise). Jede der Folgenden Methoden liefert deshalbt keinen normalen return-Wert, sondern ein Promise, der den Wert erst etwas später in einer callback-Funktion zurückgibt. Das sieht dann so aus:

```javascript
//get the username of the current user
stallapp.getUsername().then(
    function(name){
        console.log("Dein Name ist: " + name);
    }
);
```

```javascript
//The Promise can also return a positive or negative callback:

//change the username of the current user
stallapp.setUsername('Alexander M').then(
    ()=>{ console.log('Nutzername erfolgreich geändert!')}
).catch(
    ()=>{ console.log('Nutzername unzulässig')}
);

```

### `getUser` - Information über aktuellen Benutzer
Mittels getUser erhält man ein Objekt mit allen Daten des aktuellen Benutzers, welche in der Datenbank gespeichert sind.   
{  
* `client_id` _(String)_:   
    Die Client-ID, also ein Identifikations-Token, für die aktuelle Verbindung, die mittels eines Cookies immer gleich bleibt.   

* `user_id` _(String)_:   
    Die User-ID weist einer Verbindung einen Nutzer zu. Normalerweise ist jede Verbindung ein neuer "Nutzer". In manchen fällen müssen mehrere Verbindungen aber über den selben Nutzer-Account verfügen. Zum Beispiel das Android-Backend bekommt die selbe user_id wie die Front-End Socketverbindung.   

* `type` _(String)_:   
    Der Geräte-Typ der aktuellen Verbindung (`web`|`android`|`led`)   

* `username` _(String)_:   
    Der aktuelle Benutzername der Verbindung   

* `online` _(Boolean)_:   
    Status der aktuellen Verbindung, ist aber bei diesem Aufruf ziemlich sicher immmer `true` :)   

* `persistend` _(Boolean)_:   
    Gibt an ob der aktuelle Client eine persistenter, also ein sich nicht ändernder ist. Das hängt davon ab ob beim Verbinden eine client_id übermittelt wurde, die im Cookie clientseitig gespeichert ist.   

* `data` _(Object)_:   
    Das Data Object enthält extra Benutzer-Parameter wie zum Beispiel Game-Highscores.   

* `socket_id` _(String)_:   
    Die socket_id der Verbindung. Ist die gleiche wie wenn man direkt `stallapp.io.id` nutzt.   

* `namespace` _(String)_:   
    Enthält den Namespace mit dem der Benutzer gerade Verbunden ist.  

* `last_connection` _(String)_:   
    Datum und Zeit der letzten Verbindung des Clients. Ist also Clientseitig immer der moment in dem die Seite geladen hat.   

* `created_at` _(String)_:   
    Datum und Zeit wann der Benutzer angelegt wurde, also zum ersten mal eine Verbindung aufgebaut wurde.   

* `id` _(String)_:   
    Nochmal die user_id

}   
  
Beispiel:
```javascript
//get an array of all users existig on the server:

stallapp.getUser().then((user)=>{
   console.log(user);
   //>>{ username: "darth_vader", ...
});
```
### `getColor` / `setColor` - Profilfarbe anzeigen / ändern
Die Profilfarbe ist eine, für jeden Nutzer selbst wählbare Farbe die die visuelle wiedererkennung eines Nutzers erleicherten soll. So wird zum Beispiel der Nutzername in der spezifischen Farbe anzegeigt. Die erlaubten Farben werden durch die Design-Guidlines festgelegt.

```javascript
stallapp.setColor('red');

stallapp.getColor().then((color)=>{
   console.log(color);
   //>>'red'
});
```

### `getAvatar` / `setAvatar` - Den Avatar des Nutzers auslesen   
Der Avatar eines Users wird auf dem Server als JSON konfiguration gespeichert. Diese Methode ist relativ robust zu eventuellen änderung an der svg-generierung. Die aktuelle Konfigurtion des Clients lässt sich mit getAvatar auslesen und mit setAvatar überschreiben.
```javascript
stallapp.getAvatar().then((config)=>{
   let svg = Avataaars.create(config);
});

// Set the User Avatar (not recommened from third party applications)
let config = {
   clothing: "hoodie",
};
stallapp.setAvatar(config);
```
Will man den Avatar von anderen Nutzern anzeigen, muss deren Avatar konfiguration aus der Datenbank gelesen werden. Da die Konfiguration in der Datenbank ein wenig komprimiert gespeichert ist muss man, befor man die Konfiguration verwenden kann diese wieder entpacken:
```javascript
stallapp.getUser().then((user_db_row)=>{
    let encoded_avatar = user_db_row.avatar; //This is no valid Avatar configuration
    let config = stallapp.parseAvatarData(encoded_avatar); // get configuration from encoded Data
    var svg = Avataaars.create(config);
});
```
Als erweiterte Funktion lässt sich der Avatar eines Nutzers auch anpassen, ohne das diese änderung auf dem Server gespeichert wird.    
Im Folgenden wird dem Avatar eine lachender Mund hinzugefügt:
```javascript
// All parameters specified in the extra config will overwrite the users self configured values
var extraconfig = {
    mouth: 'smile',
    eyes: 'happy'
}
stallapp.getUser().then((user_db_row)=>{
    let config = stallapp.parseAvatarData(user_db_row.avatar, extraconfig);
    var happy_svg = Avataaars.create(config);

});

// or simple:
stallapp.getAvatar(extraconfig).then((config)=>{
   var happy_svg = Avataaars.create(config);
});
```

### `getInGame` / `setInGame` - Das aktuelle "Spiel"
Das aktuelle Spiel wird auch im Nutzerprofil gespeichert. Das ermöglicht das wiederaufnehemn eines Spielstandes nachdem ein Nutzer seine Verbindung unterbrochen hatte. Das aktuelle "Game" ist die Spiel-Id bei mehreren paralell möglichen Spielen auf dem Server.   
Eine Spiel-Id sieht dann zum Beispiel so aus:
`cah_asjhkdhas`   
[**spiel**] + `_` + [**spiel_id**]

Diese Ids sollten aber vorallem Serverseitig verwendet werden.
```javascript
stallapp.setInGame('cah_asjhkdhas');

stallapp.getInGame().then((color)=>{
   console.log(color);
   //>>'cah_asjhkdhas'
});
```

### `getUserList` - Liste aller Benutzer auf dem Server
Diese Funktion liefert ein Array aus Benutzer Objekten. Diese enthalten immer den Nutzernamen und die Profil-Farbe des Nutzers

```javascript
//get an array of all users existig on the server:

stallapp.getUserList().then((users)=>{
   console.log(users);
   //>>[{ username: "darth_vader", color: 'black'}, ...]
});
```

### `setData` / `getData` - extra Benutzer-Daten speichern
Um die Benutzerdatenbank möglichst flexibel zu halten, ist noch eine weitere Funktion mit eingebaut:   
Nutzerbezogene, auf dem Server gespeicherte Objekte, die auch nach einem Neustart des Servers bestehen bleiben. Diese sollen vor allem dem Speichern von Highscores, oder spielbezogene Nutzereinstellungen dienen. Deshalb bitte keine übergroßen JSON-Objekte einspeichern, da das die Datenbankgeschwindigkeit beeinträchtigt.    
   
Mittels `setUserdata(path, value)` lassen sich Daten dynamisch zu einem JSON-Objekt in der Datenbank hinzufügen / ändern.
Hierbei entspricht der `path` dem Pfad des Parameters, der geänderd werden soll. Dieser startet immer mit dem root Element `'$'` und selektiert die Variable dann mittels Punkten als Objektabstufung (wie in den meisten Programmiersprachen). Für erweiterte Nutzung kann man sich sonst noch die [JSON1-Dokumentation](https://www.sqlite.org/json1.html#path_arguments) anschauen, mithilfe der die Daten gespeichert werden.
   
```javascript
stallapp.setData('$.myElement.var1', "Testwert");
```
   
in der Datenbank sieht das ganze dann so aus:

```json
{
    "myElement": {
        "var1": "Testwert"
    }
}
```
mittels `getData(path)` lassen sich Daten auch wieder auslesen.

```javascript
stallapp.getData('$.myElement.var1').then((data)=>{
   console.log(data);
   //>>"Testwert"
});

stallapp.getData('$.myElement.othervar').then((data)=>{
   console.log(data);
   //>>null
});
```

Mit getData können auch größere Teile des Objekts ausgelesen werden, das JSON-Object wird dann automatisch als JavaScript Objekt zurückgegeben.
    
```javascript
stallapp.getData('$.myElement').then((data)=>{
   console.log(data);
   //>>{var1: "Testwert"}
});
```
   
Um Daten aus dem Objekt zu löschen, kann einfach der Pfad an einem bestimmten Punkt auf null gesetzt werden.

```javascript
stallapp.setData('$.myElement.var1', null);
```

Danach sieht das Server Objekt nur noch so aus:

```json
{
    "myElement": {}
}
```
## Events
Events können mit `stallapp.on({eventname}, {funktion})` behandelt werden. Ein Event-Listener kann mit stallapp.off({eventname}, {funktion (optional)} auch wieder entfernt werden.

| event              | payload    | description                                                                                                                                                     |
|--------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `deviceBackButton` | `none`     | Wird aufgerufen, wenn auf einem Android Gerät die Zurück Taste gedrückt wird, funktioniert aber nur innerhalb der StallApp                                      |
| `username:change`  | `username` | Wird aufgerufen wenn lokal der Nutzername geändert wird. Das Event wird nicht vom Server ausgelöst und ist daher bis jetzt nicht von anderen Geräten aufrufbar. |
| `color:change`     | `color`    | Genau wie beim `username:change` gibt jedoch bei einer Änderung die neue Farbe zurück.                                                                          |
| `avatar:change`     | `avatar_config`    | Genau wie beim `username:change` gibt jedoch bei einer Änderung die aktuelle Avatar-Konfiguration zurück.                                                                          |