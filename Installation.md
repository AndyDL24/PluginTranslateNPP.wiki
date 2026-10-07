# Installation

[Overview](English) · [Italiano](Installazione)

NppTranslator is built for x86, x64, and ARM64. Use the zip that matches your Notepad++ edition.

## From a release

1. Download the matching zip from the [releases](https://github.com/AndyDL24/PluginTranslateNPP/releases):
   - `NppTranslator_1.0.0_x64.zip` for 64-bit Notepad++
   - `NppTranslator_1.0.0_Win32.zip` for 32-bit Notepad++
   - `NppTranslator_1.0.0_ARM64.zip` for ARM64 Notepad++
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
