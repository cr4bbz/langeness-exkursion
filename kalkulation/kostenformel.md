# Kostenformel

Parametrisches Modell, solange Teilnehmenden- und Begleitzahl offen sind.
Ersetzt den Kostenplan nicht — es liefert die Struktur, in die er einrastet,
sobald die Eckdaten stehen.

> **Zum Status der Zahlen:** Jede Position ist mit `belegt`, `geschätzt` oder
> `offen` gekennzeichnet. Nur `belegt` ist zitierfähig. Für den Förderantrag
> müssen die `offen`-Positionen ersetzt sein — Punkte 41 bis 43.

## Variablen

| Symbol | Bedeutung |
| --- | --- |
| `S` | Anzahl Jugendliche |
| `B` | Anzahl Begleitpersonen |
| `P` | Gesamtpersonen, `P = S + B` |
| `N` | Anzahl Nächte |
| `M` | Abrechnungspersonen Unterkunft, `M = max(P, 18)` |
| `W` | Teilnehmende an der Wattführung, `W ≤ P` |
| `L` | Anzahl geliehener Bettwäschesätze |

## Preisansätze

| Position | Ansatz | Einheit | Status |
| --- | --- | --- | --- |
| Tagessatz Seminarhaus, ohne USt | 22,00 | Person/Nacht | **belegt** — Bildungsgruppe unter 26 J., vorbehaltlich Punkt 39 |
| Tagessatz Seminarhaus, mit 7 % USt | 24,00 | Person/Nacht | **belegt** — Rückfallvariante |
| Kurtaxe Nebensaison, Erwachsene | 0,60 | Person/Tag | **belegt** — außerhalb 01.06.–30.09. |
| Kurtaxe Nebensaison, Kinder | 0,30 | Person/Tag | **belegt** — Altersgrenze offen |
| Bettwäsche, Leihe | 5,00 | Satz | **belegt** |
| Fahrradmiete | 7,00 | Rad/Tag | **belegt** (Stand 2026) — Gruppenkondition offen |
| Wattführung | 5,00 | Person | **geschätzt** — öffentlich 8,00 Erw. / 4,00 Kind; für Gruppen laut älterem BNE-Profilbogen 3,00–6,00 als Spende. Punkt 41 |
| Bahn Hamburg–Bredstedt, hin und zurück | 30,00 | Person | **geschätzt** — Gruppen ab 6 Personen erhalten 50 % auf den SH-Tarif-Einzelpreis; Mechanik belegt, Betrag nicht |
| Fähre Schlüttsiel–Langeneß, hin und zurück | 22,00 | Person | **offen** — Tarif 2027 liegt als PDF auf faehre.de. Punkt 42 |
| Bus Linie 195, hin und zurück | 7,00 | Person | **offen** — Punkt 42 |
| Verpflegung, Selbstversorgung | 10,00 | Person/Tag | **geschätzt** — Festlandpreise, Lieferung ab 100 EUR frei |
| Gruppenkasse | 4,00 | Jugendlicher | **gesetzt** — Eis und Postkarten |
| Erste Hilfe, Material, Grillkohle | 150,00 | pauschal | **geschätzt** |
| Versicherung | — | pauschal | **offen** — Punkte 6 und 7, blockierend |

## Die Formel

```
Unterkunft      =  M × N × 22,00
Verpflegung     =  P × N × 10,00
Kurtaxe         =  (S × 0,30 + B × 0,60) × N
Fahrräder       =  P × N × 7,00
Bahn            =  P × 30,00
Fähre           =  P × 22,00
Bus             =  P ×  7,00
Bettwäsche      =  L ×  5,00
Wattführung     =  W ×  5,00
Gruppenkasse    =  S ×  4,00
Pauschalen      =        150,00
Versicherung    =  [OFFEN]

ZWISCHENSUMME   =  Summe der Zeilen
PUFFER          =  ZWISCHENSUMME × 0,10
GESAMT          =  ZWISCHENSUMME × 1,10
```

Zusammengefasst, mit `L = P` und `W = P`:

```
GESAMT ≈ 1,10 × [ 150 + P × 64 + P × N × 39 + S × 4,30 + B × 3,00 + (M − P) × N × 22 ]
```

Der letzte Term ist der **Mindestbelegungsaufschlag**. Er ist null, sobald
`P ≥ 18`.

## Der Knick bei 18 Personen

Von März bis Oktober berechnet die Station **mindestens 18 Personen**. Darunter
zahlt man für leere Betten. Das erzeugt einen Sprung in den Grenzkosten:

| Situation | Was eine zusätzliche jugendliche Person kostet |
| --- | --- |
| Gruppe noch unter 18 Personen | **rund 175 EUR** — Unterkunft ist bereits bezahlt |
| Gruppe ab 18 Personen | **rund 295 EUR** — Unterkunft kommt hinzu |

*(bei `N = 5`, inklusive Puffer)*

**Praktische Folge:** Solange die Gruppe unter 18 Personen liegt, ist jeder
weitere Platz vergleichsweise billig. Wer die Fahrt für möglichst viele öffnen
will, tut das hier am günstigsten. Ab 20 Personen greift zusätzlich der
Fährgruppentarif.

## Rechenbeispiele

Alle mit `N = 5` Nächten, Nebensaison, Bettwäsche für alle geliehen, alle bis
auf zwei gehen ins Watt. **Ohne Versicherung.**

| | S = 12, B = 3 | S = 14, B = 4 | S = 16, B = 4 |
| --- | ---: | ---: | ---: |
| Personen `P` | 15 | 18 | 20 |
| Abrechnung Unterkunft `M` | **18** | 18 | 20 |
| Unterkunft | 1.980 | 1.980 | 2.200 |
| Verpflegung | 750 | 900 | 1.000 |
| Kurtaxe | 27 | 33 | 36 |
| Fahrräder | 525 | 630 | 700 |
| Bahn | 450 | 540 | 600 |
| Fähre | 330 | 396 | 440 |
| Bus | 105 | 126 | 140 |
| Bettwäsche | 75 | 90 | 100 |
| Wattführung | 65 | 80 | 90 |
| Gruppenkasse | 48 | 56 | 64 |
| Pauschalen | 150 | 150 | 150 |
| **Zwischensumme** | **4.505** | **4.981** | **5.520** |
| Puffer 10 % | 451 | 498 | 552 |
| **Gesamt** | **≈ 4.956** | **≈ 5.479** | **≈ 6.072** |
| **je Jugendlichem** | **413** | **391** | **380** |

Die Zahl, die im Antrag steht, ist **Gesamt**. Die Zahl, die im Gespräch
überzeugt, ist **je Jugendlichem** — sie sinkt mit der Gruppengröße, weil die
Mindestbelegung sich verteilt.

## Zwei Posten, die überraschen

**Die Fahrräder.** Bei 7 EUR pro Rad und Tag kosten sie über fünf Tage rund
**700 EUR** — mehr als die Fähre und in der Größenordnung der Bahnfahrt. Sie
sind kein Nebenposten, sondern Position drei. Eine **Wochenpauschale** beim
Kiosk Rixwarf zu erfragen, ist die wirksamste Einzelmaßnahme in dieser
Kalkulation. → Punkt 27

**Die Mindestbelegung.** Bei 15 Personen zahlt man rund 660 EUR für Betten, in
denen niemand schläft. Das ist kein Fehler im Angebot — es ist der Grund, warum
sich die Gruppe lohnt, größer zu denken.

## Was noch fehlt

1. **Versicherung** (Punkte 6, 7) — blockiert den Antrag, nicht nur die Zahl
2. **Fährtarif und Bustarif** (Punkt 42)
3. **Preis der Wattführung für Gruppen** (Punkt 41)
4. **Bestätigung der Umsatzsteuerbefreiung** (Punkt 39) — Differenz 2,00 EUR
   je Person und Nacht, bei 18 Personen und 5 Nächten also 180 EUR
5. **Gruppenkondition Fahrräder** (Punkt 27)
6. Verpflegungssatz durch einen echten Musterspeiseplan ersetzen

## Für den Förderantrag

Lions-Clubs fördern **konkrete Posten, nicht Betrieb**
(`docs/05_finanzierung.md`). Diese Struktur eignet sich dafür: Jede Zeile ist
einzeln benennbar und einzeln förderbar. Die Versicherung ausdrücklich
ausweisen — das wirkt seriös und ist hier tatsächlich der kritische Posten.
