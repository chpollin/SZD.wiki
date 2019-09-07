## Status
6.9.2019<br/><br/>
* Autographenliste bis Buchstabe H von VH bearbeitet
* OM und VH besprechen Einzelfälle per Skype
* Arbeiten bis Mitte Oktober abgeschlossen <br/><br/>

7.8.2019 <br/><br/>
**Überlegungen zur Sortierung**<br/>
* Separieren der Objekte in eigene Liste (und Subpage auf Website) oder als eine Kategorie innerhalb der Autographensammlung (ebenso Musik, Literatur)?<br/>
* Sortierung anlegen als mehrstufiges Systems, z.B. Literatur, darin nach Autorinnen, darin nach Objekten.<br/><br/>


19.7.2019 <br/><br/>
Autographenliste auf http://glossa.uni-graz.at/context:szd vorhanden in dt.; Verlinkung im Feld Nachbesitzer bereinigt, Signatur in neuer Zeile (analog zu Bibliothek und Werken)<br/><br/>
Geklärt im **Skypegespräch vom 17.7.** wurden die Themen:<br/>
* Feinerschließung der Organisationen - erfolgt später, da es bisher keinen Organisationenindex gibt
* Anonym verfasste Schriften (Hochzeitsvertrag franz. Könige, Von der Materie...) werden analog zu Bibliothek mit _ohne Verfasser_ angegeben
* Element `<object>` bezeichnet alles, was kein Text ist (Schreibtisch, Haarlocke etc.) und also keine Sprache hat; so können lang-Tags automatisiert vergeben werden
* Unter der Kategorie `<object>` gibt es zukünftig Erinnerungsstücke `<object_pers>`, die einer Person betreffen; all diese Objekte werden unter der betroffenen Person `<person_affected>`eingeordnet; die "Autoren" dieser Stücke werden zu "Beteiligten Personen"
* Bzgl. der Übersetzung sollen zunächst (in SZD V2 Ende September) nur die Feldbezeichnungen übersetzt erscheinen, die Inhalte auf dt.
* Die Permalinks zu Digitalisaten in der NLI und der British Library werden nach vorläufiger Fertigstellung der Überarbeitung geprüft (Praktikantin klickt durch)


## ToDo/Lösungsvorschläge

### ToDo:
* Bei Umfang/Einband – nach „Seiten“ kein Satzzeichen (momentan noch ein Punkt gesetzt)
* Anzeige Autor*Innennamen: momentan in Spalte VerfasserIn „Vorname Nachname“ –  zur Vereinheitlichung immer gleich: „Nachname Vorname“ (wie bei Werken)
* Anzeige des Titels in der Listenansicht abgekürzt – nicht innerhalb von Worten kürzen/ganze Worte anzeigen (z.B. SZDAUT.55)
* Falsche Zuordnungen bei gleich lautenden Nachnamen: 
Arnim, Bettina: „Petofy dem Sonnengotte“ (SZD-AUT17) – ist in der Listenansicht „Arnim, Achim“ von zugeordnet; oder
Bach, Carl Philipp Emanuel – ihm zugeordnet auch Johann Sebastian Bach;
* Titel – momentan noch gesamtes Feld kursiv, aber nur ausgezeichnete Elemente sollen kursiv gesetzt werden;
* Sprachauszeichnung momentan noch bei Katalog Musik vorhanden!
* Alphabetische Sortierung angleichen (z.B. Bäuerle SZDAUT.39 am Ende von „B“, ebenso Béranger, Březina etc.)
* Achtung: bei Einträgen „o.V.“ sind jetzt zwei Beethoven-Sachen (Quittung und Ansuchen) eingeordnet - Kategorie "Betroffene Person" einführen; zusätzlich findet sich hier bei allen vier Einträgen die Spalte „Veröffentlichung“ – die so gar nicht existiert für die Autographen - der Rest (etwa Beschreibung) fehlt...

### Zu klären:
* Eventuell Link nach außen auch in zugeklappter Titelzeile gleich anzeigen - und mit anderem Symbol (etwa Kamera, siehe Werke)? Begriff "Externe Ressource" ersetzen durch "Digitalisat"?!
* Sollen die "Beteiligten Personen" suchbar gemacht werden (wie aktuell der Fall)? Dann müssten sie alle im Personenindex ergänzt werden. Oder bläst das den Index derzeit unnötig auf? 
("Beteiligte Personen" werden von Oliver und Verena noch wesentlich reduziert auf die tatsächlich essentiellen Personen)
* Wording "Autographensammlung" und "Autograph Collection" okay? Hier sind zukünftig noch neue Kategorien (Bsp. Musik, Literatur, Kunst) zu berücksichtigen und dann kann auch diese Frage final geklärt werden; darin "Verfasser/in" gleich "Künstler/in";
* Nur `<name>` als Auszeichnung für Personen, für die Vor- und Nachname nicht zutrifft (Bsp. Marie Antoinette, Königin von Frankreich oder Michelangelo Buanarotti) so zulässig?
* Josef Danhauser "Beethoven auf dem Sterbebett" (SZDAUT.844) & Josef Teltscher "Skizzenbuch..." (SZDAUT.845) - hier neben Kategorie "Autor" (Danhauser/Teltscher) noch Kategorie "Betroffene Person" (Beethoven) ergänzen;
* Achtung: Neuer Eintrag: Titel „Buchbestellung (Fälschung!); Autor: Schiller, Friedrich; jetzt am Ende des Katalogs mit provisorischer Nummerierung „SZDAUT.XXX“ – wie einordnen??

### Lösungsvorschläge:
* Worunter werden Goethes Zeichnungen geführt: Autor trifft nicht zu, es bräuchte also z.B. ein Element wie "creator"?    Vorschlag: Neueinführung der Kategorie "Kunst"
* Wie funktioniert Sortierung, da sie nach SZDAUT-Nummern nicht möglich ist sobald neue Stücke hinzukommen
Vorschlag: wenn technisch nicht anders lösbar - also immer neue Sortierung bei Ergänzung von Stücken notwendig - dann Vergabe neuer Identifikatoren in 5er/10er Schritten (Vergabe neuer Identifikatoren bei Schaffung neuer Kategorien ohnehin notwendig)
* "Nachbesitzer" ev. ändern zu "Heutiger Standort" (analog zu Bibliothek, Werke) - Angabe schon auf "Heutiger Standort" reduziert! 

### Neu zu erstellen:
* Text zu Autographensammlung für Glossar (OM)