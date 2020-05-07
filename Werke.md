# TEI Annotation

## @ana in `<biblFull>` [tag abuse, fix needed]

`<biblFull ana="02_Die" xml:id="SZDMSK.166">`

@ana dient als Hilfskonstruktion, damit die Sortierung gesteuert werden kann. Manche Objekte sind "wichtiger" als andere bzw. beginnen gleich (Werknotizen 1, Werknotizen 2: ...). Damit dann Objekte die "uusammengehören" auch an die gleiche Stelle sortiert werden, auch wenn es nicht der alphabetischen Sortierung entspricht.

## Beilagen 

Damit man Beilagen und Objekte miteinander verknüpfen kann
Beispiel: "Werknotizen 7"; Referenz zum neuen "Beilagen-Objekt".

"Sternstunden der Menschheit: Das erste Wort über den Ozean" [Beilage]: neuer Eintrag für die Beilage im Sinne eines eigenen Eintrages in der SZDMSK-Liste.

_Das erste Wort über den Ozean | Manuskript | SZ-AAP/W45.1 [Beilage]_

### TEI
Für jede Beilage muss ein neues SZDMSK angelegt werden und eben mit den vorhanden Elementen befüllt werden. Beim alten Eintrag muss der Text zur Beilage entfernt werden. An diese Stelle kommt ein

`<item ana="szdg:Enclosures">`
   `<ref target="#SZDMSK.TEST" ana="szd:hasPhysicalRelation">Das erste Wort über den Ozean</ref>`
`</item>`

`<item ana="szdg:Enclosures">`: definiert eine Beilage
_<ref target="#SZDMSK.TEST">_: definiert  die Verknüpfung zum Beilagen-Objekt

Mit `ana` kann die Art der Relation genauer beschreiben werden:
  * `ana="szd:hasPhysicalRelation"` = "physische Verknüpfung"
  * `ana="szd:hasContentRelation"` = "inhaltliche Verknüpfung"

Das neue Beilagen-Objekt braucht weiters noch eine Ordnungskategorie

`<term type="classification" xml:lang="de">Romane/Erzählungen</term>`
`<term type="classification" xml:lang="en">Novels/Stories</term>`

Und die Referenz zum "Grundobjekt". Definiert wie ein "Personensuchwort" in  `<keywords>`

`<term ref="#SZDMSK.64" ana="szdg:Enclosures">Werknotizen 7</term>` 

Und einen Einheitssachtitel, damit es an die richtige Stelle zugeordnet wird

`<title type="Einheitssachtitel">Sternstunden der Menschheit: Das erste Wort über den Ozean</title> `
