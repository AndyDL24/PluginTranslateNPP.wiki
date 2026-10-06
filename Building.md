# Building

[Overview](English) · [Italiano](Compilazione)

Build NppTranslator on Windows 10 or 11 with Visual Studio 2022 or 2026 Build Tools, including the **Desktop development with C++** workload. Notepad++ x64 is enough for a manual test.

1. Open `NppTranslate.sln`. The project inside is named NppTranslator.
2. Select **Release | x64**.
3. Build. The DLL is `x64\Release\NppTranslator.dll`.

The project uses the v143 toolset with Visual Studio 2022 and v145 with Visual Studio 2026. The runtime is linked statically.

Copy that DLL into the plugin folder described in [Installation](Installation). Close Notepad++ before you replace a DLL that is already loaded.

Source code and the GPL-3 license: [AndyDL24/PluginTranslateNPP](https://github.com/AndyDL24/PluginTranslateNPP).
