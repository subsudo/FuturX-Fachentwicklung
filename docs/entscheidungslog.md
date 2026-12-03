# Entscheidungslog & Präferenzen

Kanonisches Log der Kuratierungs-Entscheide (der Mensch wählt, Claude schlägt vor).
Claude pflegt diese Datei bei jeder Ausgabe. Nur Redaktions-Entscheide – keine
Personen-, Teilnehmenden- oder Evaluationsdaten.

**Wichtig – Entscheide sind ein Trend, kein harter Filter:** Eine nicht gewählte
oder entfernte Weiterbildung heisst *nicht*, dass das Thema unerwünscht ist – oft
passt nur der konkrete Kurs nicht. Nur ein ausdrücklicher **Themen-Ausschluss**
ist bindend. Das Log dient dazu, künftige **Top-Empfehlungen** besser zu treffen.

Statuswerte je Angebot:
- `Gewählt` / `Veröffentlicht` – in einer Ausgabe erschienen → nicht erneut vorschlagen
  (Wiederholungsregel: frühestens nach 12 Monaten, siehe CLAUDE.md).
- `Kurs abgelehnt` – dieser konkrete Kurs überzeugte nicht; **Thema bleibt offen** und
  darf mit einem anderen Angebot wieder vorkommen.
- `Thema ausgeschlossen` – der Mensch will dieses Thema ausdrücklich nicht (bindend).


## Präferenzen (laufend, von Claude gepflegt)

Stand 2026-07-12:
- **Design:** Modulblock in Beere (Bereichsfarbe), kein separates Violett.
- **BI ↔ BE:** klar trennen – Berufsintegration = Berufsfindung/Didaktik/Arbeitsmarkt,
  Beratung = Coaching/persönliche Begleitung (auch Privates).
- **Gratis-Input erwünscht:** Forschungsberichte, Fachstellen, gute Podcasts/Videos
  (bei Podcast/Video nachweisbare Reputation/Reichweite).
- **Region:** Zentralschweiz/Luzern bevorzugt; bewusst über viele Anbieter streuen
  (nicht auf einen grossen klumpen).
- **Bildung:** thematische Breite (Didaktik/DaZ/Mathe/Allgemeinbildung), nicht doppeln.
- **Zeithorizont (neu):** Kurse bevorzugt in den nächsten ~6 Monaten. Weiter entfernte
  (fast ein Jahr) nur, wenn der Kurs erfahrungsgemäss beliebt ist und frühe Anmeldung
  nötig ist – sonst weglassen.
- **Keine Wiederholung:** bereits gewählte/veröffentlichte Kurse nicht erneut vorschlagen.
- **Module:** müssen für Jugendliche **lebensrelevant** sein (im Sinn der Evaluation).
  Abgleich mit der internen Themenliste (siehe unten), keine gebuchten Themen doppeln.


Stand 2026-12-03:
- **Zuteilung nach Teamaufgabe, strikt getrennt:** Beratung = Psychisches, Privates,
  schulische Probleme im Hintergrund, Kontakt zu zuweisenden Stellen (Jugend-RAV, Soziale
  Dienste). Bildung & Lehrbegleitung = Lernen, Motivation, Konzentration, Didaktik, auch bei
  ADHS oder Autismus. Berufsintegration = Berufswahl, Bewerbung, Schnupperlehre, Arbeitgebende.
- **Berufsintegration:** Es geht um Lehrstellen, nicht um allgemeine Stellensuche.
- **Menge:** Bildung & Lehrbegleitung darf sechs Kurse haben, weil es zwei Teams sind.
- **Budget:** Einzelne Kurse bis CHF 450 sind möglich, wenn der Mensch sie ausdrücklich wählt.


## Weiterbildungen

### Ausgabe 2026-07
| Kurs | Anbieter | Status | Bemerkung |
|---|---|---|---|
| Berufswahlvorbereitung – mit Freude und Erfolg! | HfH | Veröffentlicht | — |
| Recovery | ifa | Veröffentlicht | — |
| Kreatives Denken anregen und fördern | HfH | Veröffentlicht | — |
| Micro-Kurs: Methodenkoffer für das neue Schuljahr | PH Luzern | Veröffentlicht | kostenlos |
| Interkulturelle Kommunikation | ifa | Veröffentlicht | Datum 30.06.2027 – Grenzfall Zeithorizont, siehe Präferenzen |
| Micro-Kurs: Gemeinsam echt und authentisch | PH Luzern | Veröffentlicht | kostenlos |
| Beratungsgespräche üben mit KI | HfH | Veröffentlicht | — |
| Layout-Workshop für Bewerbungsunterlagen | CreaLengo | Kurs abgelehnt | Konkreter Kurs überzeugte nicht; **Thema Bewerbung/Bewerbungsdossier bleibt willkommen** |
| Classroom Management bei ADHS | HfH | Kurs abgelehnt | im Tausch raus; Thema ADHS/heterogene Klassen bleibt offen |
| Angst im Schulalltag | HfH | Kurs abgelehnt | im Tausch raus; Thema bleibt offen |


### Ausgabe 2026-12
| Kurs | Anbieter | Status | Bemerkung |
|---|---|---|---|
| Bewerbungen professionell begleiten | SDBB | Gewählt | — |
| Lösungsorientiertes Berufswahl-Coaching mit Jugendlichen | SDBB | Gewählt | — |
| Menschen mit ASS-Diagnose | ifa | Gewählt | — |
| Migrationssensibles Jobcoaching | Arbeitsintegration Schweiz | Gewählt | CHF 430, bewusste Ausnahme |
| ADHS im Jugendalter: Lerntraining LeJA | HfH | Gewählt | vier kurze Termine, bewusste Ausnahme |
| Entwicklung und Verhalten | PH Luzern | Gewählt | — |
| Erfolgreich Lernen: Motivation | HfH | Gewählt | — |
| Leistungsdefizite in der Lehre | WBZ Kanton Luzern | Gewählt | kostenlos |
| KI im Ausbildungsalltag | WBZ Kanton Luzern | Gewählt | kostenlos, einziges KI-Angebot |
| Welche Massnahmen wirken bei ADHS? | HfH | Gewählt | Schwerpunkt ist Literaturrecherche; vor dem Merge nochmals prüfen |
| Hürden überwinden, Bildungswege sichern | SDBB | Gewählt | — |
| Psychische und psychosoziale Probleme in der Lehre | WBZ Kanton Luzern | Gewählt | kostenlos |
| Wenn Denk- und Verhaltensmuster die Beratung beeinträchtigen | SDBB | Gewählt | — |
| Verständigung in Leichter Sprache | Arbeitsintegration Schweiz | Gewählt | CHF 430, bewusste Ausnahme; ersetzt den Nachteilsausgleich |
| Embodiment | SDBB | Gewählt | fünfter SDBB-Kurs, bewusste Ausnahme |
| Grundlagen und Praxis Nachteilsausgleich | HfH | Kurs abgelehnt | Thema bleibt offen |
| Sprachsensibilität | PH Luzern | Kurs abgelehnt | gegen LeJA getauscht; Thema bleibt offen |
| Webinar Path2Work | Arbeitsintegration Schweiz | Kurs abgelehnt | Stellensuche statt Lehrstelle; zudem ausgebucht |
| Psychische Belastungen von Teilnehmenden | Arbeitsintegration Schweiz | Ausgebucht | war gewählt; Thema bleibt offen |


## Ressourcen (Fachimpulse)

### Ausgabe 2026-07
| Ressource | Quelle | Status |
|---|---|---|
| Nahtstellenbarometer 2026 | SBFI / gfs.bern | Veröffentlicht |
| berufsberatung.ch | SDBB | Veröffentlicht |
| Bildungsbericht Schweiz 2026 | SKBF \| CSRE | Veröffentlicht |
| Kompetent?! Ein Bildungspodcast | Prof. Yves Karlen | Veröffentlicht |
| Nationaler Gesundheitsbericht 2025 | Obsan | Veröffentlicht |


### Ausgabe 2026-12
| Ressource | Quelle | Status |
|---|---|---|
| Lehrstellenmarkt im Wandel | EHB | Gewählt |
| Angst hat viele Farben | HfH | Gewählt |
| Junge Menschen mit psychischen Belastungen: Impulse für die IV | CHSS / BFH | Gewählt |
| Meine Lehre – Meine Rechte | Travail.Suisse | Gewählt |
| Podcast «in Arbeit» | ifa | Gewählt |


## Module – Themenabgleich

Die Modulthemen werden **nicht hier**, sondern in der internen Excel-Liste geführt:
`OneDrive - Genossenschaft FuturX/Schule/Desktop/2025_Liste Modul-Themen.xlsx`.

Regeln (siehe CLAUDE.md, Auswahlregeln Modulimpulse):
- Spalte **„Gebucht von"** gefüllt → Thema **verbindlich ausgeschlossen** …
- … **ausser** die Person hat FuturX verlassen (aktuell **AF**, **NB**) → Thema wieder frei.
- Spalte **„LP"** (wer es angedacht hat) schliesst **nicht** aus.
- Die Spalte „Jahr" ist nicht zuverlässig aktuell – keine harte Grenze. **Neue Themen
  bevorzugen**; sehr alte Module aufzugreifen ist erlaubt, aber nicht die erste Wahl.
- Bei neuen Modulvorschlägen die Excel-Liste aktualisieren (Wiederholung vermeiden).

Bekannte Weiterbildungs-Quellen: siehe `docs/quellen.md`.
