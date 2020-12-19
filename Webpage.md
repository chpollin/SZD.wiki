# Startseite

## Startbild + Tooltip anpassen

STARTSEITE.xml entspricht dem Datenstrom `STARSEITE` in [https://gams.uni.graz.at/context:szd](https://gams.uni-graz.at/archive/objects/context:szd).  

In [STARTSEITE.xml](https://github.com/chpollin/SZD/blob/master/webpage/STARTSEITE.xml) wird der Text für die Startseite in XML/TEI angegeben.

Über Cirilo kann das angezeigte Bild geändert werden. Dazu muss man den Datenstrom [STARTBILD](http://glossa.uni-graz.at/archive/objects/context:szd/datastreams/STARTBILD/content) anpassen. Weiters kann man im [STARTSEITE.xml](https://github.com/chpollin/SZD/blob/master/webpage/STARTSEITE.xml) in folgender Struktur den Hyperlink und den Tooltip anpassen:

```
<figure type="home">
  <graphic url="/archive/objects/context:szd/datastreams/STARTBILD/content"/>
  <caption><ref target="https://stefanzweig.digital">Stefan Zweig digital</ref></caption>
</figure>
```

`t:ref/@target` den Hyperlink und innerhalb des `t:ref` den Tooltip.


# About

$mode = 'about'

Der Text unter [Projekt](http://glossa.uni-graz.at/archive/objects/context:szd/methods/sdef:Context/get?mode=about&locale=de) kann im Datenstrom _ABOUT_ in [https://gams.uni.graz.at/context:szd](https://gams.uni-graz.at/archive/objects/context:szd) angepasst werden und entspricht [ABOUT.xml](https://github.com/chpollin/SZD/blob/master/webpage/ABOUT.xml)

# Impressum 

$mode = 'imprint'

Der Text unter [Impressum](http://stefanzweig.digital/archive/objects/context:szd/methods/sdef:Context/get?mode=imprint&locale=de) (im Footer der Seite) kann im Datenstrom _IMPRINT_ in [https://gams.uni.graz.at/context:szd](https://gams.uni-graz.at/archive/objects/context:szd) angepasst werden und entspricht [IMPRINT.xml](https://github.com/chpollin/SZD/blob/master/webpage/IMPRINT.xml)

# Neues 

$mode = 'news'`

Der Text unter [Neues](http://glossa.uni-graz.at/archive/objects/context:szd/methods/sdef:Context/get?locale=de&mode=news) kann im Datenstrom _NEWS_ in [https://gams.uni.graz.at/context:szd](https://gams.uni-graz.at/archive/objects/context:szd) angepasst werden und entspricht [NEWS.xml](https://github.com/chpollin/SZD/blob/master/webpage/NEWS.xml)

`<div xml:lang="de">` und `<div xml:lang="en">` definieren die Einträge in den zwei Sprachen und mit `<div type="news" n="2">` werden die News-Einträge klassifiziert. Das @n definiert die Reihenfolge der Einträge, wobei höhere @n weiter oben sind bzw. die Sequenz im XML einhalten. (neue Einträge stehen weiter oben). 

## Hyperlinks mit neuem Tab

Können mit `<ref target="https://www.google.com/" type="href">Ein Link</ref>` hinzugefügt werden.

## Bilder

```
<figure>
  <graphic url="https://www.filmtourismus.de/wp-content/uploads/2016/06/vor-der-morgenroete-drehorte.jpg"/>
  <caption><ref target="https://stefanzweig.digital">Text zum Bild</ref></caption>
</figure>
```

und ohne Bildunterschrift:

```
<figure>
  <graphic url="https://www.filmtourismus.de/wp-content/uploads/2016/06/vor-der-morgenroete-drehorte.jpg"/>
</figure>
```

# EN|DE

Wird in allen XML/TEI über ein `<div xml:lang="de">` und ein `<div xml:lang="en">` gesteuert. 

# XSLT

szd-context.xsl
* `$mode = 'about'`
* `$mode = 'news'`
* `$mode = 'imprint'`
* `$mode = ''` bzw. `<otherwise>` für Home