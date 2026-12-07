**English** · [Español](Languages-and-Localization-es)

# Languages and localization in CyberViewer

CyberViewer ships six interface languages: English, Spanish, German, French, Italian and Portuguese (Brazil). This page explains how to switch and what the translations cover.

English is the reference locale and the fallback. German, French, Italian and Portuguese (Brazil) have complete catalogs but no native-speaker review yet. Every app in the suite with a language catalog ships the same six.

---

## Change the interface language

1. Open Settings in CyberViewer.
2. On the General tab, choose Language.
3. Select Automatic (system) to follow Windows, or pick one of the six languages. The change applies immediately; no restart is needed.

The chosen language is stored in the app settings and stays active after the app closes.

---

## What translations cover

- Menus, buttons, dialogs, tooltips and status messages.
- Tray menu entries and installer text when the installer offers a language selector.
- Shortcut labels and help text that are part of the interface.

User content is not translated. Article titles, notes, file names and clipboard items keep the language they were created in.

---

## Fallback and limitations

- English is used when a translation is missing.
- Dates and numbers follow the formatting rules of the selected language where the app supports them.
- Screenshots in the README and wiki stay in English and Spanish. They are documentation assets, not a claim that the interface only supports two languages.

## Help translate

Corrections go to the language catalog in the app repository, not to this wiki. This page explains the feature; the catalog feeds the app and is checked in CI.

- Edit one catalog: `i18n/locales/<language>.json`. Brazilian Portuguese uses `pt.json` here.
- Change only the translated value. Keep every key and placeholder untouched.
- Leave product names, shortcut chips and code identifiers as they are.
- Run `npm run i18n:check` before opening the pull request.
- For a side-by-side review, run `curl -O https://raw.githubusercontent.com/CyberGems/.github/main/scripts/phrasebook.py` then `python phrasebook.py --locale de`, and open the generated HTML.
- Send one pull request per language and explain which string changed and why.

If the text you want to fix is not in a catalog, for example installer text, open an issue in the app repository.

A new language needs more than a catalog: the language registry, all catalogs, the installer and the localization guards. Open an issue first so the change can be planned.

---

Learn more: [How Do You Use CyberViewer?](How-Do-You-Use)
