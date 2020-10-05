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

### `setUserId(String id)`   
Sende ID über den SocketIO mittels `socket.emit('changeUserId', id)` von Android aus. Damit lassen sich Socket Verbindungen linken, sodasss sie auf den gleichen Nutzer zugreifen können


### `requestDJ()`   
Frage über die Android-Socket Verbindung den Server an, der neue Musik-Host zu sein. Wenn ein Gerät gerade schon DJ ist, wird es durch das neue ersetzt. Callback events sind in der Warteschlangenoku ganz unten genauer beschrieben. Die Warteschlange bleibt immer erhalten, da diese Serverseitig gespeichert ist.    
Nachdem in Android versucht wurde, eine Verbindung mit Spotify aufzubauen muss aus Android die Javascript Funktion **request_dj_finished** ausgeführt werden, die die Ladeanimation von den "Request-DJ" Buttons entfernt.    
Zum Beispiel so:
```java
webView.evaluateJavascript("(()=>{if(typeof request_dj_finished == 'function')request_dj_finished()})()");
// hier wird auch noch überprüft ob diese Funktion definiert ist, damit ist es Error-sicher fall mal eine andere Seite geladen ist
```

### `vibrate(duration)`  
Lässt das Handy die in Millisekunden definierte Zeit lang vibrieren. Diese Funktion dient dem Haptischen Feedback, zum Beispiel nach einem Longpress event.

### `keepScreenOn(boolean)`  
Deaktiviert/Aktiviert das Display-Timeout. Damit bleibt solange die StallApp geöffnet ist der Bildschirm immer an. Das ist für zum Beispiel Videoanzeigen sinnvoll, aktuell bleibt damit der Led-Custom-Effects Screen immer an.

### `openSettings()`   
Startet die Settings-Activity über der Main-Activity. Hier können App-Spezifische Einstellungen bearbeitet werden, wie zum Beispiel die Server IP.

### `exitApp()`
Die Android App beenden. Wird z.B. bei einem BackButtonEvent Aufgerufen, wenn in der Website nicht mehr zurück gegangen werden kann.

## Java Events für die Website
Die hier Dokumentierten Java Events müssen an die Webview Website weitergegeben werden. Die Website gibt `true` oder `false` zurück, je nachdem ein Event innerhalb der Seite behandelt wurde oder nicht. Am besten eine funktion anlegen, die überprüft ob das StallApp Modul in der Website geladen ist.
```javascript
function triggerWebEvent(String name, ValueCallback callback){
    webView.evaluateJavascript("(()=>{if(typeof stallapp !== 'undefined'){return stallapp.trigger(" + name + ")}else{return false})()", callback);
}
```

### `deviceBackButton`
Wenn die zurück Taste des Smartphones an die Website weitergeleitet wird, kann diese selber Dialoge schließen oder zwischen Seiten navigieren. Dazu muss jeder zurück-Event erstmal an die Website weitergeleitet werden:
```kotlin
//@override
//onDeviceBackbutton ... {
    triggerWebEvent('deviceBackButton', new ValueCallback<Boolean>() {
        @Override
        public void onReceiveValue(Boolean v) {
            if(v == true){
                //Event is handled by the Website, do nothing
            }else{
                //Event is not handled by the Website, call either Webview.goBack() or close App
            }
        }
    }))
... }
```