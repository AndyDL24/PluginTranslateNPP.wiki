# Overview

[Home](Home) · [Italiano](Italiano)

NppTranslator works on the text you select in Notepad++. If nothing is selected, it uses the current line. Several selections are replaced together, and that change is **one undo**.

Open it from **Plugins → NppTranslator**.

| Menu item | What it does |
|-----------|----------------|
| Translate and replace | Replaces the selection with the translation. Shortcut: `Ctrl+Shift+T`. Works with one selection or many. |
| Preview translation… | Shows each phrase, lets you edit the translation, then writes it when you click Apply. |
| Translate into column | Writes the translation into a CSV column and leaves the original cell in place. Shortcut: `Ctrl+Alt+T`. One cell or one line only. |
| Swap languages | Swaps source and target. |
| Settings… | Provider, languages, DeepL API key, CSV column. |
| About | Version, credits, and the Ko-fi button. |

## Translate and replace

1. Select the text. You can select several pieces at once.
2. Press `Ctrl+Shift+T`, or use **Translate and replace**.

The original text is replaced where it was. With more than one selection, every replacement belongs to a single undo.

If the caret is on a line and nothing is selected, that line is translated.

## Preview

**Preview translation…** is useful when you want to read or correct the result before it touches the file.

1. Pick a phrase in the list on the left.
2. Read the original. That box is read-only.
3. Edit the translation if you need to.
4. Click **Apply** to write every phrase into the document.

Cancel leaves the document unchanged.

## Translate into a column

See [CSV column](CSV-column). That command does not replace the source text. Use **Translate and replace** when you want the translation in the same place, including when several cells are selected.

## Languages and providers

Source and target languages are set in [Settings](Settings). The default target is Italian (`it`). The default provider is Google Free, which needs no API key. DeepL is available when you add a key.

Next: [Installation](Installation) · [Settings](Settings) · [Building](Building)
