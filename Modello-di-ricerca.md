Il risultato di una ricerca si può trovare in uno dei tre stati consentiti:

- **wholeMode**: vengono considerate tutte le facoltà
- **facultyMode**: viene considerata solo una facoltà
- **poolMode**: vengono elencati tutti i siti correlati ad un sito masterPool (non vengono applicati i filtri)

la modalità **wholeMode** è astratta, in realtà in questa modalità si possono presentare due possibili sottomodalità:

- **allFacultyMode**: vengono elencate solo le facoltà
- **projectMode**: vengono elencati solo i siti (quando il filtro applicato produce meno di n (default 10) siti)

infine esiste una terza modalità whole ibrida che si innesta quando vine applicato il filtro w4 (valido solo per gli studenti)

il percorso di ricerca è indicato nel grafico dalle frecce nere, le frecce verde mostrano il percorso back di ritorno

![schema-ricerca-portale](https://cloud.githubusercontent.com/assets/807019/5410544/e614659c-81f5-11e4-90bd-63163353058b.png)
