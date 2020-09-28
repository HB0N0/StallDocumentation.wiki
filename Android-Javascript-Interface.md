Das Javascript-Interface bietet eine Schnittstelle um aus Javascript in einem Webview auf native Android Funktionen zuzugreifen.   

Das JsInterface ist (wenn vorhanden) unter dem Namen "Android" zu finden. Wenn die Seite aus einer nicht StallApp umgebung, also dem normalen Browser geladen wird gibt es das Interface nicht. Deshalb vor allen Aufrufen immer prüfen ob es Existiert. Ausserdem kann es sein, wenn User eine alte Version der App installiert haben, dass Funktionen damals noch nicht eingebaut waren. Deshalb sollte man auch prüfen ob die Funktion existiert.

```Javascript
if(typeof Android != 'undefined'){ //Existiert das JavascriptInterface?
    if(typeof Android.requestDJ == 'function'){  //Existiert die Funktion?
        Android.requestDJ() //Funktion Aufrufen
    }
}
```

### Android Funktionen

`setUserId(String id)`   
   Sende ID über den SocketIO mittels `socket.emit('changeUserId', id)` von Android aus. Damit lassen sich Socket Verbindungen linken, sodasss sie auf den gleichen Nutzer zugreifen können


`requestDJ()`   
    Frage über die Android-Socket Verbindung den Server an, der neue Musik-Host zu sein. Diese Funktion hat kein Callback. Aktuell wird der Host ohne Rückfrage geändert. Das heißt, wenn ein Gerät gerade schon DJ ist, wird es einfach durch das neue ersetzt. Die Warteschlange bleibt erhalten, da diese Serverseitig gespeichert ist.

`vibrate(duration)`  
    Lässt das Handy die in Millisekunden definierte Zeit lang vibrieren. Diese Funktion dient dem Haptischen Feedback, zum Beispiel nach einem Longpress event.

`keepScreenOn(boolean)`  
    Deaktiviert/Aktiviert das Display-Timeout. Damit bleibt solange die StallApp geöffnet ist der Bildschirm immer an. Das ist für zum Beispiel Videoanzeigen sinnvoll, aktuell bleibt damit der Led-Custom-Effects Screen immer an.

`openSettings()`   
    Startet die Settings-Activity über der Main-Activity. Hier können App-Spezifische Einstellungen bearbeitet werden, wie zum Beispiel die Server IP.