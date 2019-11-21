## Status
21.11.2019<br/><br/>
Unter data\Index\Person gibt es jetzt ein File SZDPER_simplList.xml Dieses bildet den aktuellen Personenindex und sollte entsprechend angepasst, verbessert und ergänzt werden. Unabhängig davon können die Namen in den Daten der BIB, AUT, MSK etc. anderes angegeben werden (z.B. andere Schreibung auf Titelblatt), sie sind dann über die GND-Nummer trotzdem verknüpft und werden bei der Suche gefunden.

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