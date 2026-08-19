# Kostenformel

Parametrisches Modell, solange Teilnehmenden- und Begleitzahl offen sind.
Ersetzt den Kostenplan nicht — es liefert die Struktur, in die er einrastet,
sobald die Eckdaten stehen.

> **Zum Rechnen: [`rechner.html`](rechner.html) im Browser öffnen.** Regler für
> `S`, `B`, `N` und alle Preisansätze, mit Positionsliste, Grenzkosten und
> Warnungen zu Betreuungsschlüssel, Zimmerkapazität und Mindestbelegung. Keine
> Abhängigkeiten, keine Internetverbindung nötig — Doppelklick genügt.

> **Zum Status der Zahlen:** Jede Position ist mit `belegt`, `geschätzt` oder
> `offen` gekennzeichnet. Nur `belegt` ist zitierfähig. Für den Förderantrag
> müssen die `offen`-Positionen ersetzt sein — Punkte 41 bis 43.

## Ausgangslage

Die Gruppe bleibt **unter 18 Personen**, alle Teilnehmenden sind **jünger als
26 Jahre**. Daraus folgen zwei Dinge, die das ganze Modell prägen:

1. **Die Mindestbelegung von 18 Personen greift immer.** Von März bis Oktober
   berechnet die Station mindestens 18 Personen. Die Unterkunft ist damit ein
   **Blockposten**, der nicht mit der Gruppengröße wächst.
2. **Der Fährgruppentarif ab 20 Personen ist außer Reichweite.** Es gelten
   Einzelfahrpreise. Die Bahn-Gruppenermäßigung ab 6 Personen greift dagegen.

## Variablen

| Symbol | Bedeutung |
| --- | --- |
| `S` | Anzahl Jugendliche |
| `B` | Anzahl Begleitpersonen |
| `P` | Gesamtpersonen, `P = S + B`, hier stets `< 18` |
| `N` | Anzahl Nächte |

## Preisansätze

| Position | Ansatz | Einheit | Status |
| --- | --- | --- | --- |
| Tagessatz Seminarhaus, ohne USt | 22,00 | Person/Nacht | **belegt** — Bildungsgruppe unter 26 J., vorbehaltlich Punkt 39 |
| Tagessatz Seminarhaus, mit 7 % USt | 24,00 | Person/Nacht | **belegt** — Rückfallvariante |
| Mindestbelegung März–Oktober | 18 | Personen | **belegt** |
| Kurtaxe Nebensaison, Jugendliche | 0,30 | Person/Tag | **belegt** — außerhalb 01.06.–30.09. |
| Kurtaxe Nebensaison, Erwachsene | 0,60 | Person/Tag | **belegt** |
| Bettwäsche, Leihe | 5,00 | Satz | **belegt** |
| Fahrradmiete | 7,00 | Rad/Tag | **belegt** (Stand 2026) — Gruppenkondition offen |
| Wattführung | 5,00 | Person | **geschätzt** — öffentlich 8,00 Erw. / 4,00 Kind; für Gruppen laut älterem BNE-Profilbogen 3,00–6,00 als Spende. Punkt 41 |
| Bahn Hamburg–Bredstedt, hin und zurück | 30,00 | Person **ohne** D-Ticket | **geschätzt** — Gruppen ab 6 Personen 50 % auf den SH-Tarif-Einzelpreis; Mechanik belegt, Betrag nicht |
| Fähre Schlüttsiel–Langeneß, hin und zurück | 18,20 | Person | **belegt** — Kinder 6–14: 9,10; Gruppentarif 15,10 erst ab 20 Personen |
| Bus Linie 195, hin und zurück | 7,00 | Person **ohne** D-Ticket | **offen** — Punkt 42 |
| Deutschlandticket | −37,00 | je Inhaber:in | **belegt** — deckt RE 6 und Bus 195 vollständig, **nicht** die Fähre |
| Verpflegung, Selbstversorgung | 10,00 | Person/Tag | **geschätzt** |
| Gruppenkasse | 4,00 | Jugendlicher | **gesetzt** |
| Erste Hilfe, Material, Grillkohle | 150,00 | pauschal | **geschätzt** |
| Versicherung | — | pauschal | **offen** — Punkte 6 und 7, blockierend |

## Die Formel

```
Unterkunft (BLOCK)  =  18 × N × 22,00   =  396,00 × N
Verpflegung         =   P × N × 10,00
Fahrräder           =   P × N ×  7,00
Kurtaxe             =  (S × 0,30 + B × 0,60) × N
Bahn                =   P × 30,00
Fähre               =   P × 22,00
Bus                 =   P ×  7,00
Bettwäsche          =   P ×  5,00
Wattführung         =   P ×  5,00
Gruppenkasse        =   S ×  4,00
Pauschalen          =        150,00
Versicherung        =  [OFFEN]

GESAMT              =  Zwischensumme × 1,10   (10 % Puffer)
```

Zusammengefasst, mit `D` = Zahl der Personen mit Deutschlandticket:

```
GESAMT ≈ 1,10 × [ 150 + 396×N + P×31 + (P−D)×37 + P×N×17 + S×4 + Kurtaxe ]
```

`P×31` sind Fähre, Bettwäsche und Wattführung — die zahlen alle.
`(P−D)×37` sind Bahn und Bus — die zahlt nur, wer kein Deutschlandticket hat.

> **Diese Kurzform glättet fünf Effekte.** Für belastbare Zahlen
> `rechner.html` im Browser öffnen — dort sind sie ausprogrammiert.
>
> | Geglättet | Tatsächlich |
> | --- | --- |
> | Unterkunft als `396 × N` | `max(P, Mindestbelegung) × N × Tagessatz`; Mindestbelegung 18 von März bis Oktober, sonst 10 |
> | Wattführung 5,00 EUR | Öffentlich **8,00 EUR ab 15 Jahren**, 4,00 nur für 4- bis 14-Jährige. Die meisten Teilnehmenden zahlen den vollen Satz |
> | Edeka-Lieferung kostenlos | Staffel: unter 40 EUR → 5,95 · unter 80 → 4,95 · unter 100 → 3,95 · ab 100 → frei, **je Lieferung** |
> | Bahnpreis linear | Gruppenermäßigung erst **ab 6 Personen**; darunter voller Einzelpreis |
> | `B` frei wählbar | `B` hängt an `S`. Der Wattgang ist freiwillig, also müssen zwei Gruppen gleichzeitig betreut werden — **B ≥ 3**. Jede weitere Begleitperson kostet fast so viel wie eine jugendliche Person und belegt zusätzlich eines der beiden Einzelzimmer |

Drei Blöcke, drei Verhaltensweisen:

| Block | Formel | Verhalten |
| --- | --- | --- |
| **Unterkunft** | `396 × N` | hängt **nur** an der Dauer, nicht an der Gruppe |
| **Kopfkosten einmalig** | `P × 69` | Bahn, Fähre, Bus, Bettwäsche, Wattführung |
| **Kopfkosten je Nacht** | `P × N × 17` | Verpflegung und Fahrrad |

## Die zentrale Konsequenz: leere Betten

Weil die Station 18 Personen berechnet, zahlt ihr für jeden nicht besetzten
Platz mit:

```
Kosten leerer Betten = (18 − P) × N × 22,00
```

Bei fünf Nächten:

| Gruppengröße `P` | Leere Betten | Dafür gezahlt |
| ---: | ---: | ---: |
| 13 | 5 | **550 EUR** |
| 15 | 3 | **330 EUR** |
| 17 | 1 | **110 EUR** |

**Jeder zusätzliche Platz bis 18 ist der billigste der ganzen Fahrt.** Eine
weitere jugendliche Person kostet — bei `N = 5`, inklusive Puffer — rund
**175 EUR**, weil ihr Bett längst bezahlt ist. Erst die neunzehnte Person würde
wieder rund 295 EUR kosten.

Wenn also die Frage aufkommt, ob noch jemand mitkann: Ja, und zwar günstiger
als alle davor.

## Was eine zusätzliche Nacht kostet

```
je Nacht = 1,10 × [ 396 + P × 17 + Kurtaxe je Tag ]
```

Bei `P = 15` sind das rund **720 EUR pro Nacht** — davon 396 EUR Unterkunft,
unabhängig davon, wie viele mitfahren. Die Dauer ist damit der stärkste
Kostenhebel, den ihr habt, deutlich stärker als die Gruppengröße.

## Rechenbeispiele

`N = 5` Nächte, Nebensaison-Kurtaxe, Bettwäsche für alle geliehen, alle gehen
ins Watt. **Ohne Versicherung.**

Aus `rechner.html`, `N = 5` Nächte, Nebensaison-Kurtaxe, Bettwäsche für alle
geliehen, alle gehen ins Watt. **Ohne Versicherung.**

| | S = 10, B = 3 | S = 12, B = 3 | S = 13, B = 4 |
| --- | ---: | ---: | ---: |
| Personen `P` | 13 | 15 | 17 |
| Unterkunft (Block für 18) | 1.980 | 1.980 | 1.980 |
| *davon leere Betten* | *550* | *330* | *110* |
| **Gesamt, niemand mit D-Ticket** | **≈ 4.604** | **≈ 4.953** | **≈ 5.300** |
| *je Jugendlichem* | *460* | *413* | *408* |
| **Gesamt, alle mit D-Ticket** | **≈ 4.075** | **≈ 4.343** | **≈ 4.608** |
| *je Jugendlichem* | *408* | *362* | *354* |
| **Ersparnis durch D-Tickets** | **529** | **610** | **692** |

Die Zahl für den Antrag ist **Gesamt**. Die Zahl, die im Gespräch überzeugt,
ist **je Jugendlichem** — sie fällt, je voller die Gruppe wird und je mehr
Deutschlandtickets vorhanden sind.

Die Einzelpositionen zu jeder Kombination stehen im Rechner; sie hier zu
duplizieren hieße nur, sie irgendwann veralten zu lassen.

## Der Ausweg, der keiner ist

In der **Nebensaison** beträgt die Mindestbelegung nur 10 Personen. Das würde
bei `P = 13` und `N = 5` rund 330 EUR sparen.

Die Nebensaison beginnt aber erst **nach Oktober**. Ein Termin dort bedeutet:
Winterfahrplan mit weniger Verbindungen, Fahrradverleih geschlossen — der Kiosk
Rixwarf hat von Ostern bis in die Herbstferien auf —, Landunter-Hauptsaison,
und keine Ringelgänse. Für 330 EUR gibt man damit den Kern der Exkursion auf.

**Empfehlung: Mindestbelegung akzeptieren, stattdessen die Gruppe füllen.**

## Das Deutschlandticket — der größte Hebel

Es gilt bundesweit im Nahverkehr und deckt damit **RE 6 und Bus 195
vollständig**. Je Inhaber:in entfallen rund **37 EUR**. Bei 15 Personen sind
das bis zu **610 EUR** — mehr als die Kosten für leere Betten.

| Wer | Lage |
| --- | --- |
| Jugendliche mit Hauptwohnsitz Hamburg | bekommen das hvv-Deutschlandticket **kostenlos** von der Stadt |
| Begleitpersonen mit hvv-ProfiTicket | Das ProfiTicket ist heute das hvv-Jobticket, also ein Deutschlandticket |
| Alle auf der Fähre | **gilt nicht** — separates Fährticket, 18,20 EUR |

**Nicht ungeprüft ansetzen.** Der kostenlose Anspruch setzt neben dem Hamburger
Hauptwohnsitz den Besuch einer *staatlich genehmigten oder anerkannten* Schule
voraus. Die Gangway-Schule ist Ergänzungsschule — angezeigt, nicht genehmigt.
Das ist zu klären, bevor die Ersparnis in den Antrag geschrieben wird.
→ offener Punkt 44

Rechnet der Anspruch sich nicht: Ein Deutschlandticket im Abo kostet 63 EUR im
Monat und ist monatlich kündbar. Für eine einzelne Fahrt lohnt sich das nicht —
die Bahn im Gruppentarif liegt darunter.

## Zwei Posten, die überraschen

**Die Fahrräder.** Bei 7 EUR pro Rad und Tag über fünf Tage rund **525 bis
595 EUR** — mehr als die Fähre und in der Größenordnung der Bahnfahrt.
Position drei der Kalkulation. Eine **Wochenpauschale** beim Kiosk Rixwarf zu
erfragen, ist die wirksamste Einzelmaßnahme in dieser Aufstellung. → Punkt 27

**Der Blockposten Unterkunft.** Er macht bei diesen Gruppengrößen rund
**40 Prozent** der Gesamtkosten aus und reagiert weder auf die Gruppengröße
noch auf Verhandlung — nur auf die Zahl der Nächte.

## Was noch fehlt

1. **Versicherung** (Punkte 6, 7) — blockiert den Antrag, nicht nur die Zahl
2. **Fährtarif und Bustarif** (Punkt 42)
3. **Preis der Wattführung für Gruppen** (Punkt 41)
4. **Bestätigung der Umsatzsteuerbefreiung** (Punkt 39) — 2,00 EUR je Person
   und Nacht Differenz, auf den 18er-Block bei 5 Nächten also **180 EUR**
5. **Gruppenkondition Fahrräder** (Punkt 27)
6. Verpflegungssatz durch einen echten Musterspeiseplan ersetzen

## Für den Förderantrag

Lions-Clubs fördern **konkrete Posten, nicht Betrieb**
(`docs/05_finanzierung.md`). Diese Struktur eignet sich dafür: Jede Zeile ist
einzeln benennbar und einzeln förderbar. Die Versicherung ausdrücklich
ausweisen — das wirkt seriös und ist hier tatsächlich der kritische Posten.

Die Unterkunft als Blockposten lässt sich gut erzählen: Ein fester Betrag
ermöglicht die Fahrt überhaupt, jeder weitere Platz kostet dann nur noch einen
Bruchteil. Das ist ein Argument für eine Zusage, die den Block trägt.
