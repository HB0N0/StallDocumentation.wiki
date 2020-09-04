Für jedes Deck auf dem Server eine JSON-Datei im Verzeichnis **/cah_module/decks/** anlegen.
Der Dateinname ist egal, wichtig ist dass die Datei auf **.json** endet.
Zum Beispiel:
`meinErstesDeck.json`

Am einfachsten ist es, wenn man einfach mit **Rechtsklick->Neu->Textdokument** eine neue Textdatei erstellt und sie anstatt mit der Endung *.txt* mit der Endung *.json* abspeichert. Man kann dann trotzdem noch mit **Rechtsklick->Texteditor** den Inhalt bearbeiten.

Für den Inhalt kann einfach die Vorlage von unten kopiert und ensprechend bearbeitet werden.

### Aufbau
Der Inhalt einer solchen Deck-Datei sieht folgendermaßen aus:

```javascript
{
  "name": "[preview name of the deck]",
  "author": "[Autor oder Quelle]",
  "lang": "[Sprache, z.B: de]",
  "id": "[deck_id]",
  "whiteCards": [
    "Deine Mudda",
    "Ethnische Säuberung.",
    ...
    "Katzenbabys"
  ],
  "blackCards": [
    {
      "text": "Für mehr ___ in der Öffentlichkeit!",
      "pick": 1
    },
    ...
    {
      "text": "Probleme mit ___? Versuche es mit ___!",
      "pick": 2
    }
  ]
}
```

### Erklärung
| property   | description                                                                   |
|-----------:|-------------------------------------------------------------------------------|
| **name**       | Anzeigename des Decks                                                         |
| **author**     | Autor oder Nickname des Erstellers                                            |
| **lang**       | Sprache des Decks, derzeit unterstützt: de,en,us                              |
| **id**         | eindeutige ID des Decks, darf in keinem anderen Deck nochmal verwendet werden. Einfach den Namen des Decks in Kleinbuchstaben ohne Leerzeichen nehmen. |
| **whiteCards** | Array (Liste) aus Antwortmöglichkeiten                                                |
| **blackCards** | Array (Liste) aus Black Cards, also den Fragekarten                                                |

#### Die Black Card
| property   | description                                                                   |
|-----------:|-------------------------------------------------------------------------------|
| **text** | Fragesatz, Leerstellen müssen mit mid. 3 Unterstrichen gekennzeichnet werden. Es müssen nicht zwangsläufig Leerstellen in der Frage vokommen, wichtig ist, dass der Wert bei "pick" stimmt |
| **pick** | Anzahl der Leerstellen, wieviele Karten pro Spieler gelegt werden müssen|


