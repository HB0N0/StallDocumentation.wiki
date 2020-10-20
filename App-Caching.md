## Einleitung
Für die beste User-Experience brauchen wir noch ein caching system, das automatisch Änderungen an der Website erkennt, und lokal gespeicherte Dateien aktualisiert. Da die komplette Website im Normalfall aus dem lokalen Speicher geladen wird, ist die App so schnell geladen wie eine richtige Android App.   
**Dies ist ein Entwurf, die Umsetzung kann noch abweichen!**   
   
### Neue Versionen erkennen
Da die Website auf dem Raspberry Pi auch nur bei bestehender Internet-Verbindung, (also eher selten) geupdatet wird, und wenn dann über Github, lässt sich eine Version ganz einfach am letzten git-Commit festmachen. Jeder git-Commit hat eine eindeutige Id, wenn diese sich also auf dem Server ändert, hat sich auch sicher etwas an der Seite verändert.    
Wenn die App lädt muss sie also einfach nur die Server git-commit-ID mit der letzten lokalen git-commit-ID vergleichen. Das kann auch im Hintergrund geschehen während die App ganz normal die Nutzeroberfläche lädt. Falls diese IDs unterschiedlich sind, sollte aber trotzdem der ganze lokale cache gelöscht werden und der Webview neu geladen werden. Das verhindert auch das nicht mehr benötigte Dateien trotzdem noch im Cache liegen bleiben.    
    
### Ressourcen laden
Bei einem Ressource-Request, also wenn eine Datei vom Server abgerufen wird, kann immer erstmal im lokalen cache gesucht werden. Nur wenn die Datei da fehlt muss sie über das Internet geladen werden, kann aber dann auch für das nächste mal lokal in den Cache gespeichert werden.
Der Server antwortet normalerweise mit einem [Cache-Control](https://developer.mozilla.org/de/docs/Web/HTTP/Headers/Cache-Control) HTTP-Header, der zu jeder Datei Informationen gibt, ob diese gecached werden darf oder nicht. Für uns ist nur der `no-cache` Header wichtig, um wichtige Informationen trotzdem immer vom Server zu laden (z.B. REST-APIs). Diese dürfen einfach nie in den lokalen Cache gespeichert werden.    
    
   

![Cache System](https://github.com/HB0N0/StallDocumentation/raw/master/cache_scheme.png)

## Implementation

### last_commit hash
[HB0N0 - 20.10.2020]    
    
    
Version Daten finden sich ab jetzt unter:   
```http://[server-ip]/version```       
    
Diese HTTP-Abfrage liefert ein JSON-Objekt mit dem git-commit-hash. Die Antwort sieht wiefolgt aus:
```json
{
   "last_commit":"b0d41fa722ca0337d77899766e2c7574cf6cd8d6"
}
```
Bei Bedarf können so auch einfach noch andere Werte hinzugefügt werden. Zum Beispiel die aktuelle release-Version der Stall Android-App. Somit könnten Nutzer auch offline - bei nur der Verbindung mit dem Server - über Updates benachrichtigt werden. Das hat aktuell aber noch nicht die höchste Priorität, da die App ja genauso über den Playstore geupdatet werden kann, und die offizielle Playstore Version vermutlich nicht mit einer .apk-Datei von einem nicht verfizierten Server überschrieben werden kann.