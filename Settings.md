# Settings

[Overview](English) · [Italiano](Impostazioni)

Open **Plugins → NppTranslator → Settings…**.

The file is:

`%APPDATA%\Notepad++\plugins\config\NppTranslator.ini`

```ini
[Translate]
provider=google_free
source_lang=auto
target_lang=it
deepl_api_key=
deepl_endpoint=free
csv_column=
```

| Field | Meaning |
|-------|---------|
| `provider` | `google_free` or `deepl` |
| `source_lang` | Source language code. `auto` lets the provider detect it. |
| `target_lang` | Target language code, for example `it`, `en`, `de`, `fr`, `es`. |
| `deepl_api_key` | DeepL key. Leave it empty when you use Google Free. |
| `deepl_endpoint` | `free` (`api-free.deepl.com`) or `pro` (`api.deepl.com`). The key and the endpoint must match. |
| `csv_column` | Optional. A header name or a column number starting at 1. Empty means the column named like `target_lang`. |

**Swap languages** exchanges source and target and saves the INI file. If the source is `auto`, the source becomes the old target and the new target becomes `en`, or `it` when the old target was already English.

## Google Free

Google Free is the default and does not need a key. It is not an official Google API. It can rate-limit the request, change, or show a captcha. For regular use, prefer DeepL.

## DeepL

1. Set the provider to DeepL.
2. Paste the API key.
3. Choose Free or Pro so it matches the key you created.

DeepL sends every selected phrase in one request. Google Free sends one request per phrase.
