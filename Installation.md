# Installation

[Overview](English) · [Italiano](Installazione)

NppTranslator is an x64 plugin. Use the 64-bit edition of Notepad++.

## From a release

1. Download `NppTranslator_1.0.0_x64.zip` from the [releases](https://github.com/AndyDL24/PluginTranslateNPP/releases).
2. Close Notepad++.
3. The zip contains `NppTranslator.dll` at the top level. Copy that file into a new folder:
   - `C:\Program Files\Notepad++\plugins\NppTranslator\`
   - or `%LOCALAPPDATA%\Notepad++\plugins\NppTranslator\` when you do not want to use an administrator account
4. If Windows marks the DLL as blocked, open its properties and choose **Unblock**.
5. Start Notepad++. The menu is **Plugins → NppTranslator**.

The folder name and the DLL name must both be `NppTranslator`.

## After an update

Close Notepad++, replace `NppTranslator.dll` in that same folder, and start Notepad++ again.

Settings already saved in the INI file stay in place. See [Settings](Settings).
