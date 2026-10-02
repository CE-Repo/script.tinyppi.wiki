# Translations

TinyPPI's settings, overlay labels, notifications and the web dashboard are
translated through Kodi's standard `strings.po` files.

---

## Available languages

| Language | Folder |
|---|---|
| English (source) | `resources/language/resource.language.en_gb/` |
| German | `resources/language/resource.language.de_de/` |
| Arabic | `resources/language/resource.language.ar_sa/` |
| Hungarian | `resources/language/resource.language.hu_hu/` |
| Simplified Chinese | `resources/language/resource.language.zh_cn/` |

Kodi picks the file matching **Settings → Interface → Regional → Language**,
falling back to English for anything missing. The dashboard receives its UI
strings from the box in the same language (via `/api/hello`), so a phone always
shows the language Kodi is set to, not the phone's own.

The add-on's summary and description in `addon.xml` are translated separately,
with one `<summary lang="…">` and `<description lang="…">` per language.

---

## The string files

Each file holds about 460 strings with IDs from **#32000** to **#32589**:

```po
msgctxt "#32000"
msgid "Display output"
msgstr "Displayausgabe"
```

- `msgid` is the English source text — identical in every file.
- `msgstr` is the translation; empty in `en_gb`.
- The files are maintained with POEditor (`X-Generator: POEditor.com`).

Some strings are not translated on purpose:

- format names in the VS10 dialog (*SDR → HDR10*, *Dolby Vision (Original)*),
- technical values (`HDR10`, `DV`, `CMv4.0`, codec names),
- Kodi's own strings, which TinyPPI reuses where they exist — for example
  *Player process info* (`$LOCALIZE[10116]`) and Yes/No.

Placeholders such as `%s` (in *Season %s* or *%s h %s min*) must stay in the
translation.

---

## Improving a translation

1. Open the file of your language and find the string by its English `msgid`.
2. Change its `msgstr`.
3. Test it: copy the file into
   `/storage/.kodi/addons/script.tinyppi/resources/language/…/strings.po` on
   your box and restart Kodi.
4. Open a pull request (or an issue with the corrected lines).

Keep translations short: the overlay's labels sit in a fixed-width column, and
the settings' help texts are shown in a small box.

---

## Adding a new language

1. Copy `resource.language.en_gb/strings.po` to a new folder named after Kodi's
   language code, e.g. `resource.language.fr_fr/strings.po`.
2. Set `"Language: fr\n"` in the header.
3. Fill in every `msgstr`.
4. Add `<summary lang="fr">` and `<description lang="fr">` to `addon.xml`.
5. Add the language to `LANGUAGES` in `tests/unit/test_settings_definition.py`.
   The test then checks that every setting label and help text exists and is
   translated in the new file.
6. Run `python3 -m pytest tests` and open a pull request.

---

## Adding a string (developers)

New user-visible text gets the next free ID and goes into **all five** files at
once — the English text as `msgid` everywhere, translations as far as
possible. Settings strings without a translation fail
`test_settings_definition.py`. In Python, read strings with the add-on's
`localized(<id>)` helper; in skin files use `$ADDON[script.tinyppi <id>]`;
for the dashboard, add the ID to `_UI_STRINGS` in
`resources/lib/web/strings.py`.
