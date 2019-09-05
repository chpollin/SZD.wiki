## Status
5.9.2019<br/><br/>
Der Personenindex auf Glossa entspricht bzgl. der Anzeigenamen nicht dem Personenabgleichslisten-Excel.

19.7.2019<br/><br/>
Besprochen wurde folgendes Problem:

Wenn man Tolstoi (mit i) in unserer Suche eingibt, bekommt man "Das schönste Grab der Welt" nicht als Suchergebnis, obwohl in den Daten zu diesem Objekt der GND-Eintrag Tolstois vorhanden ist. Sucht man unter Tolstoj (mit j) findet man das Original allerdings. Das liegt daran, dass aktuellen nur die anderen Schreibvarianten der Autoren, Editoren etc. aber nicht der Personensuchwort-Personen im Volltextindex aufgenommen sind.  


## ToDo
Siehe https://github.com/chpollin/SZD/issues/5

### Zu klären:
* Sollen die "Beteiligten" der Autographenliste in den Personenindex aufgenommen werden?
* Warum sollen nicht verknüpfte Namen aus der Liste entfernt werden (spätere Nutzung von Namen, die jetzt noch nicht verknüpft sind)?


## Arbeitsschritte

SZDPER.xml kann um weitere Personen erweitert werden. Dazu wird ein neues 

`<person xml:id="SZDPER.">`
  `<persName ref="GND">`
    `<surname>...`
    `<forename>...`
  `</persName>`
`</person>`

angelegt. Beim Ingest wird für die Personenliste ein TOTEI-XSLT aktiv, das die semantische Anreicherung (birth, death, variantname, etc.) durch die GND vornimmt. 