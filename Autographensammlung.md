## Status
21.11.2019<br/><br/>
* Autographenliste von OM und VH im zweiten Durchgang der Bearbeitung
* Arbeiten an der deutschen Version vorraussichtlich bis 16.12. abgeschlossen (Deadline: Ende Jänner)<br/><br/>

7.8.2019 <br/><br/>
**Überlegungen zur Sortierung**<br/>
* Separieren der Objekte in eigene Liste (und Subpage auf Website) oder als eine Kategorie innerhalb der Autographensammlung (ebenso Musik, Literatur)?<br/>
* Sortierung anlegen als mehrstufiges Systems, z.B. Literatur, darin nach Autorinnen, darin nach Objekten.<br/><br/>


19.7.2019 (Update 21.11.2019) <br/><br/>
Autographenliste auf http://glossa.uni-graz.at/context:szd vorhanden in dt.; Verlinkung im Feld Nachbesitzer bereinigt, Signatur in neuer Zeile (analog zu Bibliothek und Werken)<br/><br/>
Geklärt im **Skypegespräch vom 17.7.** wurden die Themen:<br/>
* Feinerschließung der Organisationen (Antiquariate, Zeitungen etc.) - erfolgt später, da es bisher keinen Organisationenindex gibt
* Element `<object>` bezeichnet alles, was kein Text ist (etwa Zeichnungen etc.) und also keine Sprache hat; so können lang-Tags automatisiert vergeben werden
* Unter der Kategorie `<object>` gibt es zukünftig Erinnerungsstücke `<object_pers>`, die einer Person betreffen (Haarlocke, Obersschöpfer, Schreibtisch, etc.); all diese Objekte werden unter der betroffenen Person `<person_affected>`eingeordnet; die "Verfasser" dieser Stücke werden zu "Beteiligten Personen" (Bsp.: Danhauser/Teltscher)
* Bzgl. der Übersetzung (erfolgt ab Ende Jänner 2020) soll die dt. Version gleichzeitig mit der engl. Fassung spätestens im Juni verfügbar sein
* Die Permalinks zu Digitalisaten in der NLI und der British Library werden nach vorläufiger Fertigstellung der Überarbeitung geprüft (Praktikantin klickt durch) - Frage ob Permalinks der NLI auch direkt zur englischen Version des Katalogs verfügbar sind

**Besprechung 20.11.2019** <br/><br/>
* Link zu externen Ressourcen auch außen in zugeklappter Titelzeile anzeigen - mit Symbol wie gehabt (Kamera-Symbol soll ausschließlich zum Viewer führen)
* Hierarchisierung im Fall des Vorhandenseins von "Betroffene Person" & "Verfasser/Schöpfer" nicht möglich: also weiterhin Einordnung unter "Betroffene Person" und Auszeichnung des Verfassers/Schöpfers als "Beteiligte Person" bei gleichzeitiger Erläuterung im Beschreibungsfeld (Bsp. Zeichnungen Teltschers/Danhausers Beethoven betreffend)



## ToDo/Lösungsvorschläge

### ToDo: https://github.com/chpollin/SZD/issues/11

### Zu klären:
* Begriff "Externe Ressource" ersetzen durch "Digitalisat"?!
* Sollen die "Beteiligten Personen" suchbar gemacht werden (wie aktuell der Fall)? Dann müssten sie alle im Personenindex ergänzt werden. 
("Beteiligte Personen" werden von Oliver und Verena noch wesentlich reduziert auf die tatsächlich essentiellen Personen)
* Wording "Autographensammlung" und "Autograph Collection" okay? Hier sind zukünftig noch neue Kategorien (Bsp. Musik, Literatur, Kunst) zu berücksichtigen und dann kann auch diese Frage final geklärt werden; darin "Verfasser/in" gleich "Künstler/in";
* Nur `<name>` als Auszeichnung für Personen, für die Vor- und Nachname nicht zutrifft (Bsp. Marie Antoinette, Königin von Frankreich oder Michelangelo Buanarotti) so zulässig?

### Lösungsvorschläge:
* Element "creator" (Schöpfer) für Zeichnungen (Bsp. Goethe); Vorschlag: Neueinführung der Kategorie "Kunst"
* Wie funktioniert Sortierung, da sie nach SZDAUT-Nummern nicht möglich ist sobald neue Stücke hinzukommen
Vorschlag: wenn technisch nicht anders lösbar - also immer neue Sortierung bei Ergänzung von Stücken notwendig - dann Vergabe neuer Identifikatoren in 5er/10er Schritten (Vergabe neuer Identifikatoren bei Schaffung neuer Kategorien ohnehin notwendig)


### Neu zu erstellen:
* Text zu Autographensammlung für Glossar (OM)