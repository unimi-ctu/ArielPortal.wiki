Allo scopo di avere un unico punto in cui definire questi elementi complessi immaginiamo di definire una struttura riutilizzabile composta di questi elementi

- Titolo e descrizione
- Comandi
- Scheda sito
- Editor colori
- Dialog rimuovi da preferiti

questi elementi dovrebbero configurarsi in modo automatico nel momento in cui vengono collocati negli elenchi

facciamo degli esempi: 

quando compaiono in un elenco normale devono riportare come comandi: "info" e nel caso "aggiungi ai preferiti"
quando compaiono in una visualizzazione "siti correlati" non deve esserci il comando "siti correlati"
quando compaiono nei preferiti devono comparire "cambia colore, rimuovi" e non devono comparire eventuali "siti correlati"

etc etc... le casistiche sono tante e verranno affrontate nello viluppo

##importante

ma chi dice all'elenco come configurarsi? la web api metterà un codice nell'header capo dell'elenco siti:

- (1) normale
- (2) siti w4
- (3) siti correlati
- (4) siti proprietari 
- (5) siti preferiti

