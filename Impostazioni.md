# Impostazioni

[Panoramica](Italiano) · [English](Settings)

Apri **Plugins → NppTranslator → Impostazioni…**.

Il file è:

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

| Campo | Significato |
|-------|-------------|
| `provider` | `google_free` oppure `deepl` |
| `source_lang` | Codice della lingua sorgente. `auto` lascia il riconoscimento al provider. |
| `target_lang` | Codice della lingua di destinazione, per esempio `it`, `en`, `de`, `fr`, `es`. |
| `deepl_api_key` | Chiave DeepL. Lasciala vuota se usi Google Free. |
| `deepl_endpoint` | `free` (`api-free.deepl.com`) oppure `pro` (`api.deepl.com`). Chiave ed endpoint devono corrispondere. |
| `csv_column` | Facoltativo. Nome di un’intestazione o numero di colonna da 1. Vuoto significa la colonna con il nome di `target_lang`. |

**Scambia lingue** inverte sorgente e destinazione e salva il file INI. Se la sorgente è `auto`, la sorgente diventa la vecchia destinazione e la nuova destinazione diventa `en`, oppure `it` se la vecchia destinazione era già l’inglese.

## Google Free

Google Free è il provider predefinito e non richiede una chiave. Non è un’API ufficiale Google. Può limitare le richieste, cambiare o mostrare un captcha. Per un uso regolare preferisci DeepL.

## DeepL

1. Imposta il provider su DeepL.
2. Incolla la chiave API.
3. Scegli Free o Pro in modo che coincida con la chiave che hai creato.

DeepL invia tutte le frasi selezionate in una sola richiesta. Google Free invia una richiesta per frase.
