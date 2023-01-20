# gcffm Eventapp

Die gcffm Eventapp zeigt Events aus Deutschland und weltweite Großevents an.

Die App ist dabei in zwei Tabs unterteilt. Die Listenansicht und eine Kartenansicht.
Beide Tabs werden in den folgenden Kapiteln erläutert.
Anschließend werden die übergreifenden Funktionen erläutert.


## Listenansicht

Die App startet in der Listenansicht. In dieser sind die wichtigsten Informationen der Events direkt ersichtlich.
Events am heutigen Tag erhalten einen gelben Hintergrund.
Vergangene Events (es werden die letzten drei Tage mit angezeigt) werden ausgebaut dargestellt.

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/listenansicht.png" width="400" alt="Listenansicht">

Durch einen Klick auf die Koordinaten können diese in Ortsangaben umgewandelt werden:

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/koordiantenUmwandeln.png" width="400" alt="Koordinaten umwandeln">


Die Aktionen sind durch einen Klick und gedrückt halten auf eine Zeile erreichbar:

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/listeAktionen.png" width="400" alt="Aktionen">


## Kartenansicht

Auf der Kartenansicht sind alle Events aus der Listenansicht sichtbar.
Events, die sehr dicht beieinander liegen, werden dabei zusammengefasst dargestellt. Wird näher herangezoomt, sind diese als eigene Marker sichtbar.
Der Titel des Events ist jeweils unter dem Marker direkt ersichtlich.

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/kartenansicht.png" width="400" alt="Kartenansicht">


Neben den Event-Markern, ist auch ein Home-Pin sichtbar. Dieser kann auf den Heimatort verschoben werden, um in der Kategorie Heimatmodus die richtigen Events anzuzeigen. Die Kategorien Werden weiter unten beschrieben.
Wie in der Anzeige beschrieben, wird der Pin zuerst angeklickt und anschließend gedrückt gehalten, um ihn zu verschieben.

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/homePin.png" width="400" alt="Home-Pin">


Wird ein Marker angeklickt, gibt es detailliertere Informationen zu dem Event

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/marker.png" width="400" alt="Marker">

Wird das kleine Info-Icon am rechten Rand angeklickt, öffnet sich das Menü mit den Aktionen:

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/kartenAktionen.png" width="400" alt="Aktionen auf Karte">

Die Farbe der Marker je nach Eventtyp kann in den Einstellungen (Zahnrad-Symbol oben rechts) gewählt werden.
Je nachdem, ob ein Event schon war, heute stattfindet oder in der Zukunft liegt, wird die gewählte Basisfarbe leicht verändert, um das Datum zu visualisieren.


## Kategorien

Zur übersichtlichen Darstellung der Events, wird in drei Kategorien unterschieden:
- Heimatmodus
- Kartenmodus
- Global

Die Kategorie ist oben links durch ein entsprechendes Symbol gekennzeichnet.


### Heimatmodus

Der Heimatmodus ist im Standard ausgewählt und wird durch ein Haus-Symbol gekennzeichnet.
Der oben erwähnte *Home-Pin* stellt dabei den Mittelpunkt dar und kann auf der Karte gesetzt werden.
In den Einstellungen (Zahnrad-Symbol oben rechts) kann ein Radius ausgewählt werden.

Im Heimatmodus werden dann nur Events angezeigt, die sich in diesem Bereich um den *Home-Pin* befinden.
Zusätzlich kann in den Einstellungen (Zahnrad-Symbol oben rechts) eine Option gesetzt werden, dass Großevents (Megas, Gigas, Maze) immer angezeigt werden.


### Kartenmodus

Im Kartenmodus, oben links durch ein Karten-Symbol gekennzeichnet, werden nur Events angezeigt, die auf dem aktuell ausgewählten Kartenbereich sichtbar sind.

Dies ist z.B. hilfreich um Events in einer anderen Region anschauen zu können.


### Globaler Modus

Der globale Modus ist durch einen Globus gekennzeichnet und Zeigt alle Events an.


## Events laden und filtern

Events können durch das Laden-Symbol oben links vom gcffm Server geladen werden. 
Dabei erfolgt eine Einschränkung nach den oben erläuterten Kategorien:

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/eventsLaden.png" width="400" alt="Events laden">

Werden Events für eine Kategorie geladen, die aktuell nicht aktiv ist, wird die aktive Kategorie auf diese umgesetzt.
Steht man in der Listensicht ganz oben und zieht die Liste nach unten, werden Events ebenfalls neu vom Server geladen.


Die Liste bzw. Karte kann gefiltert werden. Dabei ist ein Filter nach Eventtyp möglich. Dieser lässt sich durch das Dreieck-Symbol oben rechts öffnen:

<img src="https://github.com/andre0707/gcffmEventapp/blob/main/wiki/img/filter.png" width="400" alt="Eventtyp-Filter">

Über diesen Filter können auch ignorierte Events wieder sichtbar gemacht werden.

Neben dem Eventtyp-Filter steht auch eine Suchleiste zur Verfügung. In dieser kann die Suche weiter eingeschränkt werden.
Die Suche ignoriert dabei Groß- und Kleinschreibung. Mögliche eingaben können sein: Gc-Codes, Eventtitel, Ownernamen, Koordinaten, aber auch Ortsnamen der Events. Bundesländerkürzel (z.B. *HE* für Hessen) werden ebenfalls berücksichtigt, sind aber eventuell nicht ausreichend genug.
Zu beachten ist dabei, dass die Suchleiste die Suche nur weiter einschränkt. Das heißt konkret, dass ich im Heimatmodus mitten in Hessen keine Events aus Berlin finden werde, wenn ich in der Suchleiste danach suche. Dafür wäre dann der *Kartenmodus* oder *Global* notwendig.


Die Anzahl an Events, die der Kategorie, den eingestellten Eventtypen und der Suche entsprechen, werden als Badge (roter Punkt mit weißer Zahl) unten am Tab der Liste angezeigt.


## Einstellungen

Die Einstellungen sind über das Zahnrad-Symbol oben rechts in der App erreichbar.

Hier können einige grundlegende Einstellungen vorgenommen werden.

