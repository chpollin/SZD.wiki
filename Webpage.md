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

Der Text unter [Projekt](http://glossa.uni-graz.at/archive/objects/context:szd/methods/sdef:Context/get?mode=about&locale=de) kann im Datenstrom _ABOUT_ in [https://gams.uni.graz.at/context:szd](https://gams.uni-graz.at/archive/objects/context:szd) angepasst werden und entspricht [ABOUT.xml](https://github.com/chpollin/SZD/blob/master/webpage/ABOUT.xml)

# Impressum ($mode = 'imprint'

Der Text unter [Impressum](http://stefanzweig.digital/archive/objects/context:szd/methods/sdef:Context/get?mode=imprint&locale=de) (im Footer der Seite) kann im Datenstrom _IMPRINT_ in [https://gams.uni.graz.at/context:szd](https://gams.uni-graz.at/archive/objects/context:szd) angepasst werden und entspricht [IMPRINT.xml](https://github.com/chpollin/SZD/blob/master/webpage/IMPRINT.xml)

# EN|DE

Wird in allen XML/TEI über ein `<div xml:lang="de">` und ein `<div xml:lang="en">` gesteuert. 

# XSLT

szd-context.xsl mit
* `$mode = 'about'`
* `$mode = 'imprint'`
* `$mode = ''` bzw. `<otherwise>` für Home