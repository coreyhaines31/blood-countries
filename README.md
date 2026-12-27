# blood-countries

Blood library and CLI for ISO 3166 countries and subdivisions: normalize names and codes, list states and provinces.

`blood-countries` turns whatever a user typed ("USA", "United States", "us", "840", "Deutschland") into one ISO 3166-1 country, and lists or looks up the ISO 3166-2 subdivisions (states, provinces, regions) of a country. It is a library other Blood code imports, plus a small `countries` command. Everything runs offline from tables compiled into the binary: no network calls, accounts, or analytics.

> **Blood is pre-alpha.** The language, standard library, and toolchain change without backward compatibility before 1.0, so expect this library to need updates when you move to a newer Blood.

## Build

You need the Blood toolchain and Clang 16 or newer. This repository pins **Blood 0.0.24** in `workspace.blood` (`toolchain: "0.0.24"`), and it was tested with that version.

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

blood pkg fetch
blood check
blood test
blood build countries_cli.main -o ./countries
```

The workspace has two packages: `countries/` is the library (namespace `countries`, no host capabilities) and `cli/` is the command (namespace `countries_cli`).

## Library

Add the library to your package as a dependency, for example from Git:

```blood
Dep { name: "countries", source: .Git { url: "https://github.com/coreyhaines31/blood-countries.git", branch: "main", path: "countries" } }
```

Then call it by its namespace:

```blood
let us = countries.resolve("United States of America")?   // fails { countries.UnknownCountry }
assert us.alpha2 == "US" && us.alpha3 == "USA" && us.numeric == "840"
assert us.name == "United States"

assert countries.resolve(" uk ")?.alpha2 == "GB"
assert countries.find("Atlantis").is_none()               // Option instead of a failure

let ca = countries.subdivision("US-CA")?                  // fails { countries.UnknownSubdivision }
assert ca.name == "California" && ca.country == "US" && ca.parent == ""

let qc = countries.find_subdivision("Canada", "Quebec")?  // by name, suffix "QC" or code "CA-QC"
assert countries.subdivisions("CA")?.len() == 13
```

| Function | Returns |
|---|---|
| `resolve(input) -> Country fails { UnknownCountry }` | the country for a code, name, or alias |
| `find(input) -> Option<Country>` | the same, as an `Option` |
| `list() -> Vec<Country>`, `count() -> u64` | all 249 countries, ordered by alpha-2 code |
| `aliases(alpha2) -> Vec<str>` | the names `resolve` accepts for a country |
| `subdivisions(country) -> Vec<Subdivision> fails { UnknownCountry }` | a country's subdivisions, ordered by code |
| `subdivision(code) -> Subdivision fails { UnknownSubdivision }` | one subdivision by ISO 3166-2 code |
| `find_subdivision(country, query) -> Subdivision fails { UnknownCountry, UnknownSubdivision, AmbiguousSubdivision }` | one subdivision by name or code within a country |
| `normalize(text) -> str` | the matching key described below |
| `DATA_VERSION` | `"CLDR 49.1"` |

A `Country` has `alpha2`, `alpha3`, `numeric` (three digits with leading zeros) and `name` (the English short name). A `Subdivision` has `code` ("US-CA"), `country` ("US"), `name`, and `parent`, the code of the subdivision it sits inside ("GB-KEN" has parent "GB-ENG") or "" for a top-level one. Every failure carries the trimmed `input`. `UnknownSubdivision.replaced_by` names the replacement for a retired code (CN-11 is now CN-BJ, US-PR is now the country PR), and `AmbiguousSubdivision.codes` lists the matches when one country has two subdivisions with the same name.

### How input is matched

`resolve` never guesses. It answers only for an exact code or an exact name after normalization, and fails otherwise ("Unitd States" and "United" both fail).

1. The input is normalized: surrounding whitespace is dropped and ASCII letters are lowercased. Latin letters with accents from U+00C0 to U+017F fold to ASCII ("Côte d’Ivoire" matches "cote divoire", "ß" matches "ss", "Ø" matches "o"). Periods and apostrophes, straight or curly, are removed ("U.S.A." is "usa"). "&" reads as "and", and other punctuation such as hyphens, commas, and parentheses separates words. Runs of spaces collapse, and a leading "the" is dropped ("The Bahamas" matches "Bahamas"). Other scripts, such as Greek or Cyrillic, are kept unchanged and are not case-folded.
2. One to three digits match the numeric code, so "4", "04" and "004" are Afghanistan.
3. Two or three letters match the alpha-2 or alpha-3 code.
4. Anything else, and codes that match nothing (such as "UK"), are looked up in the name table: the CLDR English name and its CLDR short and variant forms, "Saint" for every "St.", and a short list of extra names written for this project (such as "United States of America", "Great Britain", "Holland", and endonyms like "Deutschland", "España", "Österreich"). The extras are in `EXTRA_NAMES` in `tools/gen_data.py`.

Subdivision codes are matched case-insensitively after trimming. Subdivision names in `find_subdivision` are matched with the same normalization.

## CLI

```sh
countries resolve "United States"      # US	USA	840	United States
countries resolve USA --json           # {"alpha2":"US","alpha3":"USA","numeric":"840","name":"United States"}
countries info DE                      # record, aliases, and subdivision count
countries subdivisions US              # US-AK	Alaska ... (51 lines)
countries subdivision US-CA            # code, name, country, parent
countries subdivision Canada Quebec    # by name within a country
countries list --json                  # all 249 countries as a JSON array
countries --help
```

Text output is tab-separated, one record per line; `--json` prints one JSON value. Multi-word names can be quoted or passed as separate words. The exit status is 0 when found, 1 when the input matches nothing (a message goes to stderr, or `{"error":"unknown_country","input":"..."}` to stdout with `--json`), and 2 for bad usage such as an unknown command or option.

## Data source and license

The tables in `countries/data/` are generated from **Unicode CLDR 49.1** (tag `release-49-1`, December 2026), which is distributed under the **Unicode License v3**, a permissive license that allows redistribution. `countries/data/DATA-LICENSE` keeps the license text and records which CLDR files are used. No ISO 3166 standard text is copied; the codes and English names come from CLDR.

- Countries: CLDR's regular two-letter regions with alpha-3 and numeric codes from `supplementalData.xml`, and English names from `main/en.xml`. CLDR regions that have no ISO 3166-1 assignment of their own are left out: Ascension (AC), Clipperton (CP), Sark (CQ), Diego Garcia (DG), Ceuta and Melilla (EA), Canary Islands (IC), Tristan da Cunha (TA), and Kosovo (XK, a user-assigned code). That leaves 249 countries.
- Subdivisions: the 5,027 regular codes in CLDR's `validity/subdivision.xml`, with English names from `subdivisions/en.xml` and parents from `supplemental/subdivisions.xml`. Retired codes and their replacements come from `supplementalMetadata.xml`.

To regenerate the tables (maintainers only; builds and tests never use the network):

```sh
sh tools/fetch-cldr.sh /tmp/cldr
python3 -I tools/gen_data.py /tmp/cldr
```

The generator, the extra names, and the accent-folding table are part of this project and are MIT licensed.

## Coverage and limits of v1

- **Subdivision coverage:** 200 of the 249 countries have subdivisions, 5,027 in all, including the US (50 states plus DC), Canada (13), Australia (8), Germany (16), the United Kingdom (221: England, Scotland, Wales, Northern Ireland and the council areas under them), France (116), Italy (126), Spain (69), Mexico (32), India (36), Brazil (27), China (34), and Japan (47). The 49 with none are mostly small territories, such as Hong Kong, Puerto Rico, the Faroe Islands, Gibraltar, and Antarctica; CLDR lists US territories like Puerto Rico and Guam as countries of their own, not as US subdivisions.
- Subdivisions are returned for every level CLDR has, so a country with nested levels (the UK, France, Spain, Italy) mixes regions and the provinces or counties inside them. Use `parent` to tell them apart.
- Only English names, plus a few Latin-script endonyms. There are no official long names ("Federal Republic of Germany" is accepted as an alias but not returned as a field), no translations, and no fuzzy matching.
- Non-Latin input is compared as written, without case folding or Unicode normalization.
- Historic country codes (such as SU or YU) are not accepted.
- The data is a snapshot of CLDR 49.1 compiled into the binary; it changes only when the tables are regenerated.

## License

MIT, Copyright (c) 2026 Corey Haines; see `LICENSE`. The bundled CLDR data keeps its Unicode License v3; see `countries/data/DATA-LICENSE`.

## Other Blood base libraries

- [blood-currency](https://github.com/coreyhaines31/blood-currency): looks up ISO 4217 currencies and their minor units, and rounds and formats an amount for a locale
- [blood-language-tags](https://github.com/coreyhaines31/blood-language-tags): parses and canonicalizes BCP 47 language tags and reports the language and script
- [blood-units](https://github.com/coreyhaines31/blood-units): converts and formats length, mass, volume, temperature, and data sizes
- [blood-holidays](https://github.com/coreyhaines31/blood-holidays): checks public holidays and business days for a country and adds a number of business days
- [blood-recurrence](https://github.com/coreyhaines31/blood-recurrence): parses an iCalendar RRULE and lists the dates it produces
- [blood-file-types](https://github.com/coreyhaines31/blood-file-types): identifies a file from its leading bytes and extension and returns the MIME type
- [blood-slugs](https://github.com/coreyhaines31/blood-slugs): turns a title into a URL slug, including accents and non-Latin scripts
- [blood-cron](https://github.com/coreyhaines31/blood-cron): parses a cron expression and returns the next run times
- [blood-test-data](https://github.com/coreyhaines31/blood-test-data): generates fake names, emails, addresses, and dates from a seed
