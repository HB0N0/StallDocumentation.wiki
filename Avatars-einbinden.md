Die Stallapp Avatars basieren auf der Open source Library [Avataaars von Pablo Stanley](https://avataaars.com/). Sie soll jedem Nutzer der App ein Gesicht verleihen, dass dann in Minigames einfach eingebunden und verwendet werden kann.   

## Erstmal die Basics
Die Avatars werden alle immer clientseitig generiert. Das hat den Vorteil, dass der Raspberry Pi entlastet wird, und die Avatars situationsabhängig angepasst werden können. Die nutzerspezifischen Einstellungen werden als Datenobjekt auf dem Server gespeichert und bei Bedarf wird daraus ein svg-Element generiert.

## Einbindung
```html
<script src="js/avataaars.js"></script>
```
#### Der Standart Avatar
Der default Avatar wird für alle Nutzer angezeigt, die ihr Aussehen noch nicht konfiguriert haben.
```javascript
Avataaars.create();
// --> "<svg width [...] </svg>"
```
#### Avatar anpassen
Verfügbare Optionen:
| name             | type   | default          | description                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|------------------|--------|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| width            | number | `null`           | Fixed width                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| height           | number | `null`           | Fixed height                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| style            | string | `circle`         | One of: `transparent`, `circle`                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| background       | string | `null`           | Background color for style: 'circle'                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| svgBackground    | string | `transparent`    | Background color for the whole svg                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| skin             | string | `tanned`         | Possible values: `tanned`, `yellow`, `pale`, `light`, `brown`, `darkBrown`, `black`                                                                                                                                                                                                                                                                                                                                                                                       |
| top              | string | `shortWaved`     | Possible values: `dreads01`, `dreads02`, `frizzle`, `shaggyMullet`, `shaggy`, `shortCurly`, `shortFlat`, `shortRound`, `sides`, `shortWaved`, `theCaesarAndSidePart`, `theCaesar`, `bigHair`, `bob`, `bun`, `curly`, `curvy`, `dreads`, `frida`, `froAndBand`, `fro`, `longButNotTooLong`, `miaWallace`, `shavedSides`, `straightAndStrand`, `straight01`, `straight02`, `eyepatch`, `turban`, `hijab`, `hat`, `winterHat01`, `winterHat02`, `winterHat03`, `winterHat04` |
| hairColor        | string | `auburn`         | Possible values: `auburn`, `black`, `blonde`, `blondeGolden`, `brown`, `brownDark`, `pastelPink`, `platinum`, `red`, `silverGray`                                                                                                                                                                                                                                                                                                                                         |
| hatColor         | string | `blue02`         | Possible values: `black`, `blue01`, `blue02`, `blue03`, `gray01`, `gray02`, `heather`, `pastelBlue`, `pastelGreen`, `pastelOrange`, `pastelRed`, `pastelYellow`, `pink`, `red`, `white`                                                                                                                                                                                                                                                                                   |
| accessories      | string | `none`           | Possible values: `none`, `kurt`, `prescription01`, `prescription02`, `round`, `sunglasses`, `wayfarers`                                                                                                                                                                                                                                                                                                                                                                   |
| accessoriesColor | string | `black`          | Possible values: `black`, `blue01`, `blue02`, `blue03`, `gray01`, `gray02`, `heather`, `pastelBlue`, `pastelGreen`, `pastelOrange`, `pastelRed`, `pastelYellow`, `pink`, `red`, `white`                                                                                                                                                                                                                                                                                   |
| facialHair       | string | `none`           | Possible values: `none`, `beardLight`, `beardMagestic`, `beardMedium`, `moustaceFancy`, `moustacheMagnum`                                                                                                                                                                                                                                                                                                                                                                 |
| facialHairColor  | string | `auburn`         | Possible values: `auburn`, `black`, `blonde`, `blondeGolden`, `brown`, `brownDark`, `pastelPink`, `platinum`, `red`, `silverGray`                                                                                                                                                                                                                                                                                                                                         |
| clothing         | string | `shirtCrewNeck`  | Possible values: `blazerAndShirt`, `blazerAndSweater`, `collarAndSweater`, `graphicShirt`, `hoodie`, `overall`, `shirtCrewNeck`, `shirtScoopNeck`, `shirtVNeck`                                                                                                                                                                                                                                                                                                           |
| clothingGraphic  | string | `pizza`          | Possible values: `skrullOutline`, `skrull`, `resist`, `pizza`, `hola`, `diamond`, `deer`, `dumbia`, `bear`, `bat`                                                                                                                                                                                                                                                                                                                                                         |
| clothingColor    | string | `black`          | Possible values: `black`, `blue01`, `blue02`, `blue03`, `gray01`, `gray02`, `heather`, `pastelBlue`, `pastelGreen`, `pastelOrange`, `pastelRed`, `pastelYellow`, `pink`, `red`, `white`                                                                                                                                                                                                                                                                                   |
| eyes             | string | `default`        | Possible values: `squint`, `closed`, `cry`, `default`, `eyeRoll`, `happy`, `hearts`, `side`, `surprised`, `wink`, `winkWacky`, `xDizzy`                                                                                                                                                                                                                                                                                                                                   |
| eyebrows         | string | `defaultNatural` | Possible values: `angryNatural`, `defaultNatural`, `flatNatural`, `frownNatural`, `raisedExcitedNatural`, `sadConcernedNatural`, `unibrowNatural`, `upDownNatural`, `raisedExcited`, `angry`, `default`, `sadConcerned`, `upDown`                                                                                                                                                                                                                                         |
| mouth            | string | `default`        | Possible values: `concerned`, `default`, `disbelief`, `eating`, `grimace`, `sad`, `screamOpen`, `serious`, `smile`, `tongue`, `twinkle`, `vomit`                                                                                                                                                                                                                                                                                                                          |   

Die Optionen sind auch als Javascript Objekt zugänglich:
```javascript
console.log(Avataaars.colors.skin.tanned);
// >> "#FD9841"

// Mit Object.keys() lassen sich alle Optionen für eine Kategorie ausgeben
console.log(Object.keys(Avataaars.paths.clothing));
// >> ["blazerAndShirt", "blazerAndSweater", ...]
// Hier sind die einzelenen Pfade hinterlegt. 
```   
### Verwendung in Javascript
    
Um den Avatar nun zu modifizieren lassen sich die Parameter per Objekt anpassen:
```javascript
var svg = Avataaars.create({
    eyes: "wink",
    clothing: "hoodie",
    hair: "dreads",
    hairColor: "blonde"
});
```

### Nutzer Einstellungen verwenden
Um den Avatars eines Nutzers auszulesen und zu verwenden benötigt man den Javascript Client StallConnection.    
[Avatars auslesen über den Websocket](https://github.com/HB0N0/StallDocumentation/wiki/JavaScript-SocketIO-Client#getavatar--setavatar---den-avatar-des-nutzers-auslesen)