# CSV column

[Overview](English) · [Italiano](Colonna-CSV)

Use **Translate into column** (`Ctrl+Alt+T`) when the source text must stay where it is and the translation belongs in another column. This command accepts **one cell or one whole line**. If several pieces are selected, use **Translate and replace** instead.

## A file with a language header

```csv
id,en,it
1,Hello,
2,Good morning,
```

1. In Settings, set the target language to `it`. That is the default.
2. Select the English cell, or select the whole line.
3. Press `Ctrl+Alt+T`.

The plugin looks for a header whose name matches the target language and writes the translation in that column on the same row. `Hello` stays in `en`. The Italian text goes into `it`.

The same source column on the next row is then selected, so you can press `Ctrl+Alt+T` again and walk down the file one row at a time.

If the first row is the header, the command does not translate it. Move to a data row.

When the whole line is selected, the source column is the one named like the source language. With source set to `auto`, that column is `en`.

## No language header

If no header matches the target language, a dialog asks for the column once.

- A name, such as `it`, when that header exists.
- A number starting at 1. `3` means the third column.

The answer is saved as `csv_column` in [Settings](Settings). Clear that field to go back to the header name.

## Semicolons

A row that contains more semicolons than commas is treated as semicolon-separated. That covers CSV files saved by Excel in Italian locales.

## What stays unchanged

- The source cell is not replaced.
- Other columns on the row are not rewritten.
- A translation that contains a comma or a quote is written as a quoted CSV field.
