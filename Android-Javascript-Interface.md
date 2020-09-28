Das Javascript-Interface bietet eine Schnittstelle um aus Javascript in einem Webview auf native Android Funktionen zuzugreifen.   

Das JsInterface ist (wenn vorhanden) unter dem Namen "Android" zu finden. Wenn die Seite aus einer nicht StallApp umgebung, also dem normalen Browser geladen wird gibt es das Interface nicht. Deshalb vor allen Aufrufen immer prüfen ob es Existiert. Ausserdem kann es sein, wenn User eine alte Version der App installiert haben, dass Funktionen damals noch nicht eingebaut waren. Deshalb sollte man auch prüfen ob die Funktion existiert.

```Javascript
if(typeof Android != 'undefined'){ //Existiert das JavascriptInterface?
    if(typeof Android.requestDJ == 'function'){  //Existiert die Funktion?
        Android.requestDJ() //Funktion Aufrufen
    }
}
```

`setUserId(String id)`   
   Sende ID über den SocketIO mittels `socket.emit('changeUserId', id)` von Android aus. Damit lassen sich Socket Verbindungen linken, sodasss sie auf den gleichen Nutzer zugreifen können


`requestDJ()`

`vibrate(duration)`

`keepScreenOn(boolean)`

`openSettings()`