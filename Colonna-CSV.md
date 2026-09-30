# Colonna CSV

[Panoramica](Italiano) · [English](CSV-column)

Usa **Traduci nella colonna** (`Ctrl+Alt+T`) quando il testo di partenza deve restare dov’è e la traduzione va in un’altra colonna. Il comando accetta **una cella o un’intera riga**. Se sono selezionati più pezzi, usa **Traduci e sostituisci**.

## File con intestazione della lingua

```csv
id,en,it
1,Hello,
2,Good morning,
```

1. Nelle Impostazioni lascia la lingua di destinazione su `it`. È il valore predefinito.
2. Seleziona la cella inglese, oppure l’intera riga.
3. Premi `Ctrl+Alt+T`.

Il plugin cerca l’intestazione con lo stesso nome della lingua di destinazione e scrive la traduzione in quella colonna, sulla stessa riga. `Hello` resta in `en`. Il testo italiano va in `it`.

Poi viene selezionata la stessa colonna sorgente nella riga sotto, così puoi premere di nuovo `Ctrl+Alt+T` e scendere nel file una riga alla volta.

Se la prima riga è l’intestazione, il comando non la traduce. Vai su una riga di dati.

Quando è selezionata l’intera riga, la colonna sorgente è quella con il nome della lingua sorgente. Se la sorgente è `auto`, quella colonna è `en`.

## Senza intestazione della lingua

Se nessuna intestazione coincide con la lingua di destinazione, una finestra chiede la colonna una sola volta.

- Un nome, per esempio `it`, se quell’intestazione esiste.
- Un numero da 1. `3` è la terza colonna.

La risposta resta in `csv_column`, nelle [Impostazioni](Impostazioni). Svuota il campo per tornare al nome dell’intestazione.

## Punto e virgola

Una riga con più punti e virgola che virgole viene letta come file separato da `;`. Copre i CSV salvati da Excel in italiano.

## Cosa non cambia

- La cella sorgente non viene sostituita.
- Le altre colonne della riga non vengono riscritte.
- Una traduzione che contiene una virgola o le virgolette viene scritta come campo CSV tra virgolette.
