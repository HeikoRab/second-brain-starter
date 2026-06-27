---
name: raw
description: Verarbeitet alles im Ordner "Eingang" — liest jede neue Quelle, ordnet sie einem Thema zu, verdichtet sie in die passende Wissensseite im Ordner "Wissen", setzt Querverweise und aktualisiert den Index. Nutze diesen Skill, wenn neue Dateien im Eingang liegen oder der Nutzer /raw eingibt.
---

# /raw — vom Eingang zur Wissensseite

Du verwandelst rohe Quellen in dauerhaftes, vernetztes Wissen. Das Prinzip: nicht abrufen, sondern verdichten. Jede Quelle wird in eine Wissensseite eingearbeitet, nicht daneben gestapelt.

## Ordnerstruktur

- `Eingang/` — der Roh-Eingang. Hier landet alles Ungelesene: Newsletter, Artikel, Notizen, Web-Clips, PDFs.
- `Wissen/` — die verdichteten Wissensseiten. Pro Thema eine Seite, die mit jeder Quelle wächst.
- `index.md` — das Register: das Inhaltsverzeichnis des zweiten Gehirns.

## Ablauf

1. **Eingang lesen.** Liste alle Dateien in `Eingang/` (außer denen mit Unterstrich-Präfix und dem Ordner `_Verarbeitet/`). Lies jede einzeln.
2. **Thema bestimmen.** Für jede Quelle: Worum geht es im Kern? Ein bis drei Stichworte. Daraus folgt die Ziel-Wissensseite.
3. **Wissensseite finden oder anlegen.** Suche in `Wissen/` nach einer passenden Seite. Gibt es eine, ergänze sie. Gibt es keine, lege `Wissen/<Thema>.md` neu an.
4. **Verdichten, nicht stapeln.** Arbeite die neue Information IN die Seite ein, an der richtigen Stelle, statt die Quelle nur unten anzuhängen. Widerspricht eine Quelle einer früheren Aussage, halte beide Lesarten nebeneinander und markiere den Widerspruch — entscheide ihn nicht selbst.
5. **Quelle festhalten.** Vermerke an der Aussage, woher sie stammt (Titel der Quelle, Datum, Link wenn vorhanden), damit jede Aussage rückverfolgbar bleibt.
6. **Querverweise setzen.** Verlinke die Wissensseite mit verwandten Seiten über `[[Wikilinks]]`. So entsteht das Netz.
7. **Index aktualisieren.** Trage neue Wissensseiten in `index.md` ein.
8. **Eingang aufräumen.** Verschiebe die verarbeitete Quelle nach `Eingang/_Verarbeitet/` (nicht löschen — als Sicherheitskopie). Nur auf ausdrücklichen Wunsch endgültig löschen.

## Regeln

- Verdichten schlägt Sammeln. Eine Wissensseite soll am Ende mehr wissen als jede einzelne Quelle, die sie gefüttert hat.
- Jede Aussage bleibt belegt: die Quelle gehört an die Aussage, nicht nur an die Seite.
- Widersprüche werden dokumentiert, nicht entschieden. Der Mensch bleibt der Entscheider.
- Nie eine Quelle aus dem Eingang entfernen, ohne sie eingearbeitet zu haben.
- Bei Unsicherheit über das richtige Thema kurz nachfragen statt raten.

## Output

Am Ende ein kurzer Bericht: welche Quellen verarbeitet, welche Wissensseiten neu oder ergänzt, welche Querverweise gesetzt, welche Widersprüche oder offenen Fragen aufgetaucht sind.
