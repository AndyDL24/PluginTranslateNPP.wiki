# Installazione

[Panoramica](Italiano) · [English](Installation)

NppTranslator è compilato per x86, x64 e ARM64. Usa lo zip dell’edizione di Notepad++ che hai installato.

## Da una release

1. Scarica lo zip corrispondente dalle [release](https://github.com/AndyDL24/PluginTranslateNPP/releases):
   - `NppTranslator_1.0.0_x64.zip` per Notepad++ a 64 bit
   - `NppTranslator_1.0.0_Win32.zip` per Notepad++ a 32 bit
   - `NppTranslator_1.0.0_ARM64.zip` per Notepad++ ARM64
2. Chiudi Notepad++.
3. Lo zip contiene `NppTranslator.dll` al primo livello. Copia quel file in una cartella nuova:
   - `C:\Program Files\Notepad++\plugins\NppTranslator\`
   - oppure `%LOCALAPPDATA%\Notepad++\plugins\NppTranslator\` se non vuoi usare un account amministratore
4. Se Windows segna la DLL come bloccata, apri le proprietà e scegli **Sblocca**.
5. Avvia Notepad++. Il menu è **Plugins → NppTranslator**.

Il nome della cartella e il nome della DLL devono essere entrambi `NppTranslator`.

## Dopo un aggiornamento

Chiudi Notepad++, sostituisci `NppTranslator.dll` nella stessa cartella e riapri Notepad++.

Le impostazioni già salvate nel file INI restano. Vedi [Impostazioni](Impostazioni).
