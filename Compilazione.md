# Compilazione

[Panoramica](Italiano) · [English](Building)

NppTranslator si compila su Windows 10 o 11 con i Build Tools di Visual Studio 2022 o 2026, incluso il carico di lavoro **Sviluppo di applicazioni desktop con C++**. Per una prova manuale basta Notepad++ x64.

1. Apri `NppTranslate.sln`. Il progetto dentro si chiama NppTranslator.
2. Seleziona **Release | x64**.
3. Compila. La DLL è `x64\Release\NppTranslator.dll`.

Il progetto usa il toolset v143 con Visual Studio 2022 e v145 con Visual Studio 2026. Il runtime è collegato in modo statico.

Copia quella DLL nella cartella descritta in [Installazione](Installazione). Chiudi Notepad++ prima di sostituire una DLL già caricata.

Codice sorgente e licenza GPL-3: [AndyDL24/PluginTranslateNPP](https://github.com/AndyDL24/PluginTranslateNPP).
