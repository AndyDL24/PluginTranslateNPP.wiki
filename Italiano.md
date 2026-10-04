# Panoramica

[Home](Home) · [English](English)

NppTranslator traduce il testo selezionato in Notepad++. Se non c’è una selezione, usa la riga del cursore. Più selezioni vengono sostituite insieme, e la modifica è **un solo undo**.

Si apre da **Plugins → NppTranslator**.

| Voce di menu | Cosa fa |
|--------------|---------|
| Traduci e sostituisci | Sostituisce la selezione con la traduzione. Scorciatoia: `Ctrl+Shift+T`. Vale per una selezione o per molte. |
| Anteprima traduzione… | Mostra ogni frase, permette di modificare la traduzione e la scrive con Applica. |
| Traduci nella colonna | Scrive la traduzione in una colonna CSV e lascia la cella originale. Scorciatoia: `Ctrl+Alt+T`. Solo una cella o una riga. |
| Scambia lingue | Inverte sorgente e destinazione. |
| Impostazioni… | Provider, lingue, chiave DeepL, colonna CSV. |
| About | Versione, crediti e pulsante Ko-fi. |

## Traduci e sostituisci

1. Seleziona il testo. Puoi selezionare più pezzi insieme.
2. Premi `Ctrl+Shift+T`, oppure usa **Traduci e sostituisci**.

Il testo originale viene sostituito dov’è. Con più selezioni, tutte le sostituzioni fanno parte di un unico undo.

Se il cursore è su una riga e non c’è selezione, viene tradotta quella riga.

## Anteprima

**Anteprima traduzione…** serve quando vuoi leggere o correggere il risultato prima di toccare il file.

1. Scegli una frase nella lista a sinistra.
2. Leggi l’originale. Quella casella è di sola lettura.
3. Modifica la traduzione se serve.
4. Clicca **Applica** per scrivere tutte le frasi nel documento.

Annulla lascia il documento com’è.

## Traduci nella colonna

Vedi [Colonna CSV](Colonna-CSV). Quel comando non sostituisce il testo di partenza. Usa **Traduci e sostituisci** quando la traduzione deve stare nello stesso punto, anche con più celle selezionate.

## Lingue e provider

Lingua sorgente e destinazione si impostano in [Impostazioni](Impostazioni). La destinazione predefinita è l’italiano (`it`). Il provider predefinito è Google Free, senza chiave. DeepL è disponibile con una chiave API.

Avanti: [Installazione](Installazione) · [Impostazioni](Impostazioni) · [Compilazione](Compilazione)
