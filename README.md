# AnkiMedRef — Medical Quick Reference for Anki

An Anki add-on (v8.26) that shows a quick-reference tooltip when you hover over a medical term on a card during review. It covers abbreviations, drugs and drug classes, lab ranges, diseases, microbiology, scoring systems, anatomy, ECG, genetics, radiology, pathology, signs and symptoms, OB/GYN, primary care, and more.

Lookups are tried in this order:

1. Built-in dictionaries (`data/*.py`): instant and offline.
2. A local MeSH/UMLS database (`med_terms.db`) with 1.2M+ terms: about 5 ms and offline.
3. Optional online sources: RxNorm, openFDA, MedlinePlus, Wikipedia, and UMLS/OMIM if you add an API key.

## Installation

**Easiest: AnkiWeb.** In Anki, go to **Tools → Add-ons → Get Add-ons**, paste code `122836299`, and restart Anki.

**Or from GitHub:** download `AnkiMedRef-v….ankiaddon` from the [latest release](https://github.com/vishaljjohn/AnkiMedRef/releases/latest) and double-click it (or use **Tools → Add-ons → Install from file**), then restart Anki.

**Optional offline database (1.2M+ terms, about 5 ms per lookup):** the add-on works without it, using the built-in dictionaries and online lookups.
1. Download `med_terms.db.zip` from the [latest release](https://github.com/vishaljjohn/AnkiMedRef/releases/latest) and unzip it to get `med_terms.db` (about 458 MB).
2. In Anki, go to **Tools → Add-ons**, select AnkiMedRef, and click **View Files**.
3. Put `med_terms.db` in that folder, next to `__init__.py`, and restart Anki.

**Manual install from source:** clone the repo, run `gunzip -k med_terms.db.gz` (the database is stored compressed because GitHub doesn't allow files over 100 MB), and copy the folder into your add-ons folder (**Tools → Add-ons → View Files**) under a simple name such as `AnkiMedRef`.

## Usage

- Start reviewing and hover over a medical term. A tooltip pops up after a short delay, which you can change.
- To change settings, go to **Tools → Medical Quick Reference Settings…**. You can turn each source on or off, change the hover delay, the tooltip size and theme, and the search engine, and add an optional UMLS or OMIM API key.

## API keys (optional)

None are needed. The UMLS and OMIM fields in `config.json` are empty by default. If you want those lookups, enter your own keys in the Settings dialog. Don't commit your keys to this repo.

## Reference guide

`Medical_Quick_Reference_Guide.docx` gives an overview of the add-on and what it covers.

## Authors

- **Vishal John** ([@vishaljjohn](https://github.com/vishaljjohn))
- **Agboade Sobowale** ([@a0so99](https://github.com/a0so99))

AnkiMedRef was built together by both authors.

## License

MIT. See [LICENSE](LICENSE).

## Support

If this saved you time, you can [buy me a coffee ☕](https://ko-fi.com/vishaljjohn). It is always free to use.
