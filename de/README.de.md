# pksR: Polizeiliche Kriminalstatistik auf Kreisebene

[English](https://ofurkancoban.github.io/pksR/de/README.md) \|
**Deutsch**

[![R-CMD-check](https://github.com/ofurkancoban/pksR/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/ofurkancoban/pksR/actions/workflows/R-CMD-check.yaml)
[![CRAN
status](https://www.r-pkg.org/badges/version/pksR)](https://CRAN.R-project.org/package=pksR)
[![CRAN
checks](https://badges.cranchecks.info/summary/pksR.svg)](https://cran.r-project.org/web/checks/check_results_pksR.html)
[![test-coverage](https://github.com/ofurkancoban/pksR/actions/workflows/test-coverage.yaml/badge.svg)](https://github.com/ofurkancoban/pksR/actions/workflows/test-coverage.yaml)
[![Lifecycle:
experimental](https://img.shields.io/badge/lifecycle-experimental-orange.svg)](https://lifecycle.r-lib.org/articles/stages.html#experimental)
[![Project Status:
Active](https://www.repostatus.org/badges/latest/active.svg)](https://www.repostatus.org/#active)
[![License:
MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Minimum R
Version](https://img.shields.io/badge/R-%3E%3D%204.1.0-blue.svg)](https://www.r-project.org/)
[![CRAN
Downloads](https://cranlogs.r-pkg.org/badges/pksR)](https://CRAN.R-project.org/package=pksR)
[![CRAN Weekly
Downloads](https://cranlogs.r-pkg.org/badges/last-week/pksR)](https://CRAN.R-project.org/package=pksR)
[![CRAN Daily
Downloads](https://cranlogs.r-pkg.org/badges/last-day/pksR)](https://CRAN.R-project.org/package=pksR)
[![CRAN Total
Downloads](https://cranlogs.r-pkg.org/badges/grand-total/pksR)](https://CRAN.R-project.org/package=pksR)
[![GitHub
issues](https://img.shields.io/github/issues/ofurkancoban/pksR)](https://github.com/ofurkancoban/pksR/issues)
[![Repo
Size](https://img.shields.io/github/repo-size/ofurkancoban/pksR)](https://github.com/ofurkancoban/pksR)
[![DOI (data
releases)](https://zenodo.org/badge/DOI/10.5281/zenodo.23858428.svg)](https://doi.org/10.5281/zenodo.23858428)

`pksR` stellt in R die Kreistabellen der Polizeilichen Kriminalstatistik
(PKS) des Bundeskriminalamts (BKA) ab 2003 bereit: wie veröffentlicht
oder harmonisiert auf einen Gebietsstand und eine Straftatenzuordnung,
sodass sich Kreise über die Zeit vergleichen lassen.

Nicht zu verwechseln mit dem CRAN-Paket `pks` (probabilistische
Wissensstrukturen).

## Warum pksR

Das BKA veröffentlicht die Kreistabellen einmal im Jahr: bis 2012 als
PDF-Jahrbücher, ab 2013 als Tabellen, jeweils mit eigenem Aufbau und
eigenem Gebietsstand. Kreise wurden mehrfach zusammengelegt und geteilt
(Sachsen-Anhalt 2007, Sachsen 2008, Mecklenburg-Vorpommern 2011,
Göttingen 2016, Eisenach 2021), und Straftatenschlüssel ändern sich.
`pksR` erledigt diese Arbeit einmal, offen und reproduzierbar:

- **Eine Tabelle für alle Jahre.** Eine Zeile je Jahr, Kreis und
  Straftatenschlüssel, mit denselben Spalten und Datentypen in jedem
  Jahr.
- **Harmonisierte Gebietsstände.** Fallzahlen werden mit den
  Umsteigeschlüsseln des BBSR (Bevölkerungs- oder Flächengewichte) auf
  einen Gebietsstand übertragen; Quoten werden danach neu berechnet, nie
  gemittelt.
- **Geprüfte Veröffentlichungen.** Jede Datenveröffentlichung besteht
  vor der Veröffentlichung Konsistenzprüfungen (Bundessummen, Erhalt der
  Summen, Abdeckung, Plausibilität).
- **Herkunft.** Jede Datei hat eine Version und eine SHA-256-Prüfsumme,
  und jede Zeile lässt sich auf die BKA-Datei zurückführen, aus der sie
  stammt.
- **Deutsch und Englisch.** Meldungen, Bezeichnungen der Straftaten und
  Dokumentation in beiden Sprachen.

## Stand

pksR ist seit dem 21. November 2026 auf
[CRAN](https://CRAN.R-project.org/package=pksR). Die erste
Datenveröffentlichung,
[`v2026.1`](https://github.com/ofurkancoban/pksR-data/releases/tag/v2026.1)
(Berichtsjahre 2003 bis 2025, Gebietsstand 2025), ist am 1. November
2026 erschienen
([doi:10.5281/zenodo.23858429](https://doi.org/10.5281/zenodo.23858429)).

## Installation

``` r

# Veröffentlichte Version von CRAN
install.packages("pksR")

# Entwicklungsversion von GitHub
# install.packages("remotes")
remotes::install_github("ofurkancoban/pksR")
```

## Erste Schritte

``` r

library(pksR)
options(pksR.lang = "de")   # Meldungen und Bezeichnungen auf Deutsch

# Straftaten insgesamt in allen Kreisen und Jahren, auf den neuesten Gebietsstand harmonisiert
insgesamt <- pks_get(offence = "insgesamt")

# Mehrere Straftaten auf einmal: per Kurzname, Straftatenschlüssel oder Bezeichnung
d <- pks_get(years = 2015:2025, offence = c("wohnungseinbruch", "730000", "Gewaltkriminalität"))

# Wie vom BKA veröffentlicht: jedes Jahr mit seinen eigenen Kreisen
veroeffentlicht <- pks_get(years = 2024:2025, harmonize_to = NULL)

# Auf den Gebietsstand 2016 harmonisiert, Flächengewichte für geteilte Kreise
d2016 <- pks_get(years = 2010:2015, harmonize_to = 2016, weights = "area")

# Eine feste Datenversion, für reproduzierbare Arbeiten
d <- pks_get(version = "2026.1", offence = "insgesamt")
```

Ohne Internet hilft das kleine Beispielpanel, das mit dem Paket
ausgeliefert wird:

``` r

d <- pks_example()
pks_rates(d, per = 1000)   # Quoten je 1.000 Einwohner
pks_validate(d)            # Konsistenzprüfungen
```

## Straftaten auswählen

`offence` nimmt für jedes Element eine der folgenden Formen:

| Form | Beispiel | Ergebnis |
|----|----|----|
| Straftatenschlüssel | `"435*00"` | dieser Schlüssel |
| Kurzname, deutsch oder englisch | `"wohnungseinbruch"`, `"residential_burglary"` | dieser Schlüssel |
| Vollständige Bezeichnung, in einer der beiden Sprachen | `"Wohnungseinbruchdiebstahl"` | dieser Schlüssel |
| Teil einer Bezeichnung | `"einbruch"` | alle passenden Schlüssel, mit einer Meldung, welche |

Groß- und Kleinschreibung, Leerzeichen und Umlaute spielen keine Rolle,
und ein genauer Schlüssel, Name oder eine genaue Bezeichnung hat immer
Vorrang vor einem Teil.
[`pks_offences()`](https://ofurkancoban.github.io/pksR/de/reference/pks_offences.md)
listet alle Schlüssel:

``` r

pks_offences("diebstahl")          # Suche nach Name oder Bezeichnung
pks_offences(lang = "en")          # englische Namen und Bezeichnungen
```

Einige häufige Kurznamen:

| Schlüssel | Deutsch                 | Englisch               |
|-----------|-------------------------|------------------------|
| `------`  | `insgesamt`             | `total`                |
| `****00`  | `diebstahl`             | `theft`                |
| `435*00`  | `wohnungseinbruch`      | `residential_burglary` |
| `210000`  | `raub`                  | `robbery`              |
| `892000`  | `gewaltkriminalitaet`   | `violent_crime`        |
| `674000`  | `sachbeschaedigung`     | `criminal_damage`      |
| `730000`  | `rauschgiftdelikte`     | `drug_offences`        |
| `899000`  | `strassenkriminalitaet` | `street_crime`         |

## Was die Daten enthalten

- **Jahre:** 2003 bis 2025; neue Jahre fügt die Pipeline hinzu, sobald
  das BKA sie veröffentlicht.
- **Kreise:** alle Landkreise und kreisfreien Städte, 400 im neuesten
  Gebietsstand; Berlin und Hamburg in jedem Jahr.
- **Straftaten:** die 46 Straftatenschlüssel der Kreistabellen. Die
  Tabellen enthalten eine Auswahl von Schlüsseln, die sich über die Zeit
  ändert: 6 Schlüssel umfassen alle Jahre 2003 bis 2025, 37 Schlüssel
  die Jahre 2014 bis 2025.
- **Größen:** Fälle, Versuche, Häufigkeitszahl (HZ, Fälle je 100.000
  Einwohner), aufgeklärte Fälle, Aufklärungsquote und Tatverdächtige.

Alle Spalten beschreibt
[`vignette("pksR-de")`](https://ofurkancoban.github.io/pksR/de/articles/pksR-de.md);
die Detailspalten (Kreisart, Fälle mit Schusswaffe, Tatverdächtige nach
Geschlecht und Staatsangehörigkeit) und typische Auswertungen
[`vignette("variables-de")`](https://ofurkancoban.github.io/pksR/de/articles/variables-de.md).

## Was zu beachten ist

- **2003 bis 2012** stammen aus PDF-Jahrbüchern, die Quoten und
  Einwohnerzahlen, aber keine Fallzahlen enthalten. Die Fallzahlen
  dieser Jahre sind abgeleitet (`hz * population / 1e5`) und mit
  `estimated = TRUE` gekennzeichnet.
- **Geteilte Kreise** sind Schätzungen: Die Gewichte unterstellen, dass
  sich die Fälle wie die Einwohner (oder wie die Fläche) verteilen.
  Solche Zeilen tragen `estimated = TRUE`; Zusammenlegungen sind exakt.
  [`pks_compare_weights()`](https://ofurkancoban.github.io/pksR/de/reference/pks_compare_weights.md)
  zeigt, wie stark sich ein Panel zwischen Bevölkerungs- und
  Flächengewichten ändert.
- **Brüche:** Straftatendefinitionen, Gesetze und Erfassungspraxis
  ändern sich. Vor jeder Zeitreihe
  [`pks_breaks()`](https://ofurkancoban.github.io/pksR/de/reference/pks_breaks.md)
  prüfen.
- **Harmonisierte Daten sind veränderte Daten**, keine amtlichen Zahlen
  des BKA.

## Sprachen

`options(pksR.lang = "de")` stellt Meldungen und Bezeichnungen der
Straftaten auf Deutsch um, `options(pksR.lang = "en")` auf Englisch;
sonst gilt die Sprache der R-Sitzung.
[`pks_get()`](https://ofurkancoban.github.io/pksR/de/reference/pks_get.md)
und
[`pks_offences()`](https://ofurkancoban.github.io/pksR/de/reference/pks_offences.md)
nehmen außerdem `lang = "de"` oder `lang = "en"`. Jede Hilfeseite hat
einen Abschnitt „Deutsch“.

## Dokumentation

Die [Website des Pakets](https://ofurkancoban.github.io/pksR/) enthält
die Referenz und drei Artikel, jeweils auf Deutsch und Englisch:

| Artikel | Deutsch | Englisch |
|----|----|----|
| Erste Schritte | [pksR-de](https://ofurkancoban.github.io/pksR/articles/pksR-de.html) | [pksR](https://ofurkancoban.github.io/pksR/articles/pksR.html) |
| Harmonisierung: Methoden, Annahmen und Sensitivität | [harmonization-de](https://ofurkancoban.github.io/pksR/articles/harmonization-de.html) | [harmonization](https://ofurkancoban.github.io/pksR/articles/harmonization.html) |
| Herkunft und Prüfung der Daten | [provenance-de](https://ofurkancoban.github.io/pksR/articles/provenance-de.html) | [provenance](https://ofurkancoban.github.io/pksR/articles/provenance.html) |
| Detailspalten und Anwendungsfälle | [variables-de](https://ofurkancoban.github.io/pksR/articles/variables-de.html) | [variables](https://ofurkancoban.github.io/pksR/articles/variables.html) |

## Datenveröffentlichungen und Cache

Die Daten erstellt
[pksR-data](https://github.com/ofurkancoban/pksR-data), eine Pipeline,
die die Originaldateien des BKA herunterlädt, auswertet, harmonisiert
und prüft und jedes Ergebnis als GitHub-Veröffentlichung bereitstellt.

- Jede Veröffentlichung hat eine Version (`2026.1`, `2026.2`, …) und
  ändert sich nie; Korrekturen erscheinen als neue Version.
  [`pks_versions()`](https://ofurkancoban.github.io/pksR/de/reference/pks_versions.md)
  listet sie,
  [`pks_manifest()`](https://ofurkancoban.github.io/pksR/de/reference/pks_manifest.md)
  zeigt die Dateien einer Veröffentlichung.
- [`pks_get()`](https://ofurkancoban.github.io/pksR/de/reference/pks_get.md)
  lädt nur die gewünschten Jahre und prüft jede Datei gegen die
  SHA-256-Prüfsumme im Manifest der Veröffentlichung.
- Downloads liegen im Cache unter `tools::R_user_dir("pksR", "cache")`;
  [`pks_cache_info()`](https://ofurkancoban.github.io/pksR/de/reference/pks_cache_info.md)
  und
  [`pks_cache_clear()`](https://ofurkancoban.github.io/pksR/de/reference/pks_cache_clear.md)
  verwalten ihn.
- Jedes Ergebnis trägt seine Herkunft als Attribute: `data_version`,
  `retrieved_at`, `boundary_year`, `weights` und `source_urls`.

## Zitieren

Bitte zitieren Sie das Paket, die Datenversion und die Quellen.
[`pks_cite()`](https://ofurkancoban.github.io/pksR/de/reference/pks_cite.md)
liefert alle Einträge, auch als BibTeX:

``` r

pks_cite()
pks_cite(version = "2026.1")
```

Jede Datenveröffentlichung ist auf Zenodo archiviert. Die Konzept-DOI
[10.5281/zenodo.23858428](https://doi.org/10.5281/zenodo.23858428) führt
immer zur neuesten Version; zitieren Sie die DOI der verwendeten
Version, für `2026.1`
[10.5281/zenodo.23858429](https://doi.org/10.5281/zenodo.23858429).

## Quellen und Nutzungsbedingungen

Der Code des Pakets steht unter der MIT-Lizenz. Für die Daten gelten die
Bedingungen ihrer Quellen:

- **PKS-Tabellen:** Bundeskriminalamt, [Datenlizenz Deutschland,
  Namensnennung, Version 2.0](https://www.govdata.de/dl-de/by-2-0).
  Quellenvermerk: „PKS Bundeskriminalamt“, Berichtsjahr, Version.
- **Umsteigeschlüssel:** [Bundesinstitut für Bau-, Stadt- und
  Raumforschung](https://www.bbsr.bund.de) (BBSR), Datenlizenz
  Deutschland, Namensnennung, Version 2.0. Quellenvermerk: „BBSR Bonn“.
- **Gebietsänderungen der Gemeinden:** Statistisches Bundesamt
  (Destatis), Gemeindeverzeichnis.
- **Logo:** Deutschland als Fingerabdruck, gezeichnet von den PKS-Daten
  2025 (PKS Bundeskriminalamt 2025). Die Linien sind Höhenlinien der
  Häufigkeitszahl der Straftaten insgesamt, über etwa 45 km geglättet;
  jede Linie liegt etwa 1,7 Prozent über der vorherigen und ist von Gelb
  (niedrig) bis Rot (hoch) eingefärbt. Es ist ein Porträt des regionalen
  Musters, keine Kreiskarte. Kreisgeometrien: ©
  [BKG](https://gdz.bkg.bund.de) (2025)
  [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0),
  [Datenquellen](https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/datenquellen_vg_nuts.pdf);
  VG250 zum 1. Januar 2020, verändert: Eisenach mit dem Wartburgkreis
  zusammengelegt (2021), geglättet und als Höhenlinien gezeichnet.
  Erstellt mit `data-raw/logo.R`.

## Verwandte Pakete

- [`inkaR`](https://CRAN.R-project.org/package=inkaR):
  Regionalindikatoren des BBSR (INKAR), etwa Bevölkerung und
  wirtschaftliche Kovariaten für dieselben Kreise.
- [`ags`](https://CRAN.R-project.org/package=ags): Umsteigeschlüssel des
  BBSR für deutsche Kreisschlüssel.

## Mitwirken

Fehlermeldungen und Vorschläge sind im
[Issue-Tracker](https://github.com/ofurkancoban/pksR/issues) willkommen.
Probleme mit den Daten selbst (ein falscher Wert, ein fehlender Kreis)
gehören am besten in die [Issues von
pksR-data](https://github.com/ofurkancoban/pksR-data/issues). Hinweise
für Pull Requests stehen im
[Leitfaden](https://ofurkancoban.github.io/pksR/de/CONTRIBUTING.html#deutsch),
geplante Arbeiten in der
[Roadmap](https://ofurkancoban.github.io/pksR/de/ROADMAP.md) (Englisch).

## Autor

Ömer Furkan Çoban
