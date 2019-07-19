SZD wiki!

## Personenliste

SZDPER.xml kann um weitere Personen erweitert werden. Dazu wird ein neues 

`<person xml:id="SZDPER.">`
  `<persName ref="GND">`
    `<surname>...`
    `<forename>...`
  `</persName>`
`</person>`

angelegt. Beim Ingest wird für die Personenliste ein TOTEI-XSLT aktiv, das die semantische Anreicherung (birth, death, variantname, etc.) durch die GND vornimmt. 