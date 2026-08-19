# Exkursion Hallig Langeneß

Planungs- und Umsetzungsrepository für eine freiwillige, spendenfinanzierte
Exkursion der Gangway-Schule (Hamburg) zur Hallig Langeneß.

**Status:** Konzeptphase — fünf Eckdaten stehen aus, siehe
[`checklisten/offene-punkte.md`](checklisten/offene-punkte.md).

---

## Rahmen in einem Absatz

Träger ist ein Hamburger Jugendträger; die Gangway-Schule gilt als
Ergänzungsschule. Es handelt sich **nicht** um eine Schulfahrt im Sinne der
Richtlinie der Behörde für Schule und Berufsbildung. Die Fahrt ist ein
**freiwilliges Angebot** für interessierte Jugendliche, finanziert aus
**Spenden** (angefragt: Hilfswerk des Hamburger Lions Clubs), nicht aus
Elternbeiträgen. Didaktisches Ziel ist die **praktische Einübung
wissenschaftspropädeutischen Denkens** — ausdrücklich keine
Prüfungsvorbereitung.

Daraus folgt die gesamte Rechtssystematik: Aufsichtspflicht entsteht rein
rechtsgeschäftlich, Teilnahmebedingungen unterliegen dem AGB-Recht,
Jugendhilferecht (SGB VIII) tritt an die Stelle des Schulrechts. Details in
[`docs/01_rechtsrahmen.md`](docs/01_rechtsrahmen.md).

## Aufbau

| Pfad | Inhalt |
| --- | --- |
| `docs/` | Konzeptdokumente — der inhaltliche Kern |
| `antrag/` | Förderantrag / Projektskizze für Spender |
| `vorlagen/` | Dokumente, die tatsächlich an Eltern und Jugendliche gehen |
| `checklisten/` | Zeitschiene und offene Klärungen |
| `kalkulation/` | Kostenplan |

## Arbeitsweise

Sechs Stränge, in dieser Reihenfolge:

- **A Genehmigung & Budget** — interne Beschlusslage, Spendenakquise, Kostenplan
- **B Didaktisches Konzept** — Leitfragen, Methoden, Produkte
- **C Logistik** — Termin gegen Gezeiten, Anreise, Unterkunft, Verpflegung
- **D Recht & Sicherheit** — Aufsicht, Notfall, Versicherung, Datenschutz
- **E Kommunikation** — Infoblatt, Einverständnis, Elternabend, Vorbereitung
- **F Durchführung & Evaluation** — Tagesstruktur, Doku, Nachbereitung

Jeder Strang bekommt ein Issue-Label. Offene Punkte, die eine Entscheidung
Dritter brauchen (Versicherung, Betreuungsschlüssel, Beschlusslage), werden in
`checklisten/offene-punkte.md` geführt und **nicht** in den Konzepttexten
versteckt.

## Konventionen

- Dokumentensprache: Deutsch.
- Platzhalter durchgängig in Großbuchstaben in eckigen Klammern: `[ANZAHL_TN]`.
  Vor Versand an Dritte: `grep -rn "\[[A-Z_]*\]" .` muss leer laufen.
- Rechtsnormen werden mit Paragraf und Gesetz zitiert, nicht paraphrasiert.
- Nichts, was an Eltern geht, verlässt `vorlagen/` ohne Gegenlesen durch die
  Leitung.
