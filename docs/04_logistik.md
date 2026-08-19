# Logistik

## Terminfindung — kritischster Parameter

Der Termin wird von drei Faktoren gleichzeitig bestimmt:

1. **Fährfahrplan** — begrenzt auf zwei Verbindungen je Richtung und Tag
2. **Gezeiten** — bestimmen, wann Feldarbeit im Watt möglich ist
3. **Vogelzug und Vegetationsstand** — bestimmen, was es zu beobachten gibt

Dazu tritt als vierter, oft unterschätzter Anker die **Entscheidungssitzung des
Spenders** (Lions-Jahr: 1. Juli bis 30. Juni). Rückwärts vom Termin planen.

### Fährfahrplan — der harte Rahmen

W.D.R. (Wyker Dampfschiffs-Reederei), MS Hilligenlei. Sommerfahrplan gültig
**27.03. bis 01.11.**; die Zeiten für 2027 sind noch nicht veröffentlicht, das
Muster ist aber über Jahre stabil. Stand der Saison 2026:

| Richtung | ab | über Hooge | an |
| --- | --- | --- | --- |
| Schlüttsiel → Langeneß | 10:00 | 11:15 | 11:45 |
| Schlüttsiel → Langeneß | 18:00 | 19:15 | 19:45 |
| Langeneß → Schlüttsiel | 07:15 | 08:00 | 09:35 |
| Langeneß → Schlüttsiel | 15:15 | 16:00 | 17:35 |

Zwei Verbindungen je Richtung und Tag. Die Abfahrtszeiten sind **fest, nicht
tidenabhängig** — anders als vielfach angenommen. Vorbehalt: Änderungen wegen
Witterung. Vor dem 27.03. und ab dem 01.11. gilt ein abweichender
Winterfahrplan; im Januar liegt die Fähre in der Werft.

**Folge für die Dauer.** An- und Abreisetag sind keine vollen Programmtage. Bei
der günstigsten Kombination — hin mit 10:00, zurück mit 15:15 — ergeben sich
bei `[ANZAHL_NAECHTE]` Nächten:

- Anreisetag: Nachmittag nutzbar (Ankunft 11:45)
- Abreisetag: Vormittag nutzbar (Abfahrt 15:15)
- dazwischen: `[ANZAHL_NAECHTE]` minus 1 volle Feldtage

Eine Fahrt über zwei Nächte liefert damit **einen** vollen Feldtag. Das trägt
den didaktischen Aufbau aus `docs/02_didaktisches-konzept.md` (Beobachtung →
Leitfrage → Methode → Produkt) nicht. Vier Nächte sind die realistische
Untergrenze. → Eckdatum 4.

**Zu verifizieren, sobald der Fahrplan 2027 vorliegt:** Die 10:00-Fähre setzt
voraus, in Bredstedt gegen 09:15 zu sein, also Abfahrt Hamburg-Altona gegen
06:00–06:30. Nach Fahrzeit plausibel, aber ungeprüft. Scheitert das, bleibt nur
die 18:00-Fähre — und damit ein vollständig verlorener Anreisetag.

### Gezeiten — bestimmen die Feldblöcke, nicht die Fähre

Niedrigwasser verschiebt sich täglich um rund **50 Minuten**. Über eine Fahrt
von vier bis fünf Tagen wandert das Wattfenster damit um drei bis vier Stunden.

Konsequenz: Die Tagesstruktur in `docs/02_didaktisches-konzept.md` kann **nicht
für alle Tage identisch** sein. Der Wattblock muss mitwandern; Auswertung und
Innenarbeit füllen den jeweils komplementären Block. Erst nach Terminfestlegung
mit dem Gezeitenkalender des BSH ausplanbar.

Landunter-Risiko konzentriert sich auf die Sturmsaison September bis März. Ein
Frühjahrstermin ab Ende März liegt außerhalb des Hauptrisikos und zugleich im
Sommerfahrplan — beides spricht für dasselbe Fenster.

## Anreise

Fernverkehr bis Hamburg-Altona → **RE 6** Richtung Westerland (Sylt) bis
Bredstedt (ca. 2:35–3:10) → Zubringerbus ab Bahnhofsvorplatz, Linie 195, ca.
20 Minuten bis Schlüttsiel/Anleger → Fähre.

> Korrektur zur Altfassung: Die Marschbahn-Verbindung ist der **RE 6**
> (Verstärker RB 62), nicht „RB6".

- **Die Fähre wartet die Ankunft des Busses ab; auf dem Rückweg wartet der Bus
  auf die Fähre.** Das entschärft die Umstiegszeit in Schlüttsiel — nicht aber
  die in Bredstedt.
- Die Linie 195 fährt **nur zweimal täglich** und ist teilweise als **Rufbus**
  ausgelegt. Für eine Gruppe zwingend vorab anmelden. Fällt der Bus aus, gibt es
  keine Alternative.
- Die DB-Reiseauskunft führt die W.D.R.-Schiffsfahrpläne ab Schlüttsiel mit.
  Durchbuchung inklusive Fähre ist damit möglich.
- Gruppenbuchung Fähre über das Formular der W.D.R., Bestätigung nach 1–2
  Werktagen.
- **Vergünstigte Gruppenpreise gibt es erst ab 20 Personen.** Bei
  `[ANZAHL_TN]` Jugendlichen plus `[ANZAHL_BEGLEITUNG]` Begleitpersonen ist zu
  prüfen, ob die Schwelle erreicht wird — sie kann die Gruppengröße
  wirtschaftlich mitbestimmen.
- Schülerkarten für den ÖPNV decken nur die Anreise zum Bahnhof ab.
- **Verträge nur im Namen des Trägers zeichnen** (`docs/01_rechtsrahmen.md`,
  Abschnitt 2.7).

## Unterkunft

Wattenschutzstation Peterswarft: Gemeinschafts- und Gruppenraum, Küche,
Seminarraum, Schlafzimmer mit eigenen Bädern. Selbstverpflegung.

Zu klären: Verfügbarkeit im Zielzeitraum, Bettenzahl, Stornobedingungen,
Kaution, Übergabeprotokoll, Endreinigungspflichten.

## Verpflegung

Selbstverpflegung in Kochgruppen. Einkauf vor Abreise bzw. Vorbestellung —
Einkaufsmöglichkeiten auf der Hallig sind begrenzt. Diäten und
Unverträglichkeiten aus dem Gesundheitsbogen in den Speiseplan überführen.

Zu bedenken: Bei Ankunft mit der 18:00-Fähre (an 19:45) muss die erste Mahlzeit
mitgebracht oder vorbestellt sein.

## Quellen

- Fährzeiten: [langeness.de/aktuelles/schiffsabfahrten](https://langeness.de/aktuelles/schiffsabfahrten)
- Anreisekette und Wartezusage: [langeness.de/halligurlaub/anreise/anreise-mit-bahn-bus](https://langeness.de/halligurlaub/anreise/anreise-mit-bahn-bus)
- Gruppen ab 20 Personen: [faehre.de — Gruppenbuchung](https://www.faehre.de/faehrverkehr/fahrkarten-kaufen/gruppenbuchung)
- Linie 195: [norddeutsche-verkehrsbetriebe.de](https://www.norddeutsche-verkehrsbetriebe.de/de/strecken/region-nordfriesland-mitte/linie/linie-195)
