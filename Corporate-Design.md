Auf dieser Seite finden sich alle Design Richtlinien. Das Design der neuen Stallapp orientiert sich an warmen Farben und organischen Formen.
## Logo
<img src="https://github.com/HB0N0/StallDocumentation/raw/master/logo_foreground.svg" width="100"/>   
<img src="https://github.com/HB0N0/StallDocumentation/raw/master/logo_background.svg" width="100"/>  
 
## Farben
![Color Palette](https://github.com/HB0N0/StallDocumentation/raw/master/color-palette.png)
Unsere wichtigste Farben sind [hier](https://coolors.co/ffd98f-fcbf49-f6a543-e74e36-d82e2a-003049) in einer Farbpalette zusammengefasst.

Zusätzlich sind einige extra Farben für Profile vorgesehen. Diese dürfen aber nur durch den angegebenen Farbnamen referenziert werden, um später noch Änderungen daran vornehmen zu können.
## Profilfarben SCSS:
```scss
$colors: (
  'purple': (
    'fg': #C898FF,
    'bg': #533378
  ),
  'darkblue': (
    'fg': #A4B7EC,
    'bg': #2C3C8D
  ),
  'lightblue': (
    'fg': #238D95,
    'bg': #7CF5ED
  ),
  'green': (
    'fg': #4F7D32,
    'bg': #88D556
  ),
  'yellow': (
    'fg': #BF9124,
    'bg': #F5F53D
  ),
  'red': (
    'fg': #FFB8B8,
    'bg': #EF1E1E
  ),
  'brown': (
    'fg': #E9BFB2,
    'bg': #812508
  ),
  'black': (
    'fg': #B1B1B1,
    'bg': #191919
  )
);
```

## Schriftarten
![Montserrat](https://github.com/HB0N0/StallDocumentation/raw/master/montserrat-regular.png)   
Die Hauptschriftart ist die Google-Font [Montserrat](https://fonts.google.com/specimen/Montserrat). Diese sollte in allen Texten verwendet werden.  

![Montserrat Bold](https://github.com/HB0N0/StallDocumentation/raw/master/montserrat-bold.png)   
Für Überschriften ist die Bold-Version "Montserrat Bold" vorgesehen. `font-weight: 700`   
  