# Messwerte und Lehren

## Die Zahlen

| Größe | Wert | Quelle |
|---|---|---|
| Kontext je Agentenaufruf, normal | ~25.800 Token | Messlauf 19.08. |
| Kontext je Aufruf, isolierter `CLAUDE_CONFIG_DIR` | ~500 Token | Messlauf 19.08. |
| Dauer je Zug | ~20 s | echter Lauf |
| Züge je Stadttakt (31 Figuren, 2 Szenen) | ~43 | echter Lauf |
| Dauer je Takt (6 parallel) | ~15 min | echter Lauf |
| Züge je Takt **vor** dem Szenen-Fix | 131 | der Fehler, gemessen |
| Kapitel je Folge | 2–3, ~1.700 Wörter | Folge 1 |

## Lehre 1: Erst messen, dann bauen

Vor der ersten Zeile Engine lief ein **Messlauf**: Wie lang dauert ein
toolloser Aufruf, was kostet er, wo liegen Ratenlimits, wie viel Kontext
schleppt er mit? Der Messlauf fand den Faktor 50 (Konfigordner) — eine
Stunde Messen, die das Projekt bezahlbar gemacht hat. Dieselbe Methode fand
später die Szenen-Explosion: Nicht „der Lauf ist halt langsam", sondern
Timing je Takt ins Protokoll, nachsehen, Ursache finden.

## Lehre 2: Werkzeuge nie gegen sich selbst messen

Ein Prüfwerkzeug, das aus demselben Material gebaut ist wie sein
Prüfgegenstand, bestätigt ihn nur. Grüne Werte über die ganze Linie sind
ein Verdachtsmoment, kein Erfolg. Konsequenz hier: Die Ausgangslage der
Welt wurde **gegen den Text** geprüft, nicht gegen die eigene Zusammenfassung
— und genau dabei fiel auf, dass die Weltbeschreibung in der falschen
Jahreszeit spielte. Dreißig Agenten wären eine Staffel lang durch das
falsche Wien gelaufen.

## Lehre 3: Die Lösung liegt fast immer im Material

Wiederholt gemessen an diesem Projekt:

- Der Erzähler brauchte **keine erfundene Stimme** — die Bücher haben keinen
  auktorialen Erzähler, also hat ihn die Simulation auch nicht.
- Die Farbpalette der Seite kommt **aus den Buchcovern**, vermessen statt
  entworfen.
- Die Fassade der Website **ist** das Cover des zweiten Bandes — die
  Fensterpositionen sind aus dem Bild gemessen, nicht gezeichnet.
- Die Zugzeiten für die Live-Uhr steckten längst in den Daten
  (`dauer_minuten`, Szenen-Beats) — niemand musste eine Choreografie
  erfinden.

## Lehre 4: Stille Fehler sind die teuersten

Drei Vorfälle an einem einzigen Tag: eine Reflexion, die bei Parse-Fehlern
leer zurückkam, ohne es zu sagen; ein Bildauftrag, bei dem 18 von 32 Jobs
nie abgeschickt wurden; ein Zählbefehl, der zu früh lief. Seitdem gilt:
**Jeder Ausfall meldet sich laut.** Ein Werkzeug, das bei Fehlern schweigt,
produziert keine Fehler — es versteckt sie.

## Lehre 5: Befund → lesen → entscheiden

Nie: Zahl → ändern. Ein Messwert sagt nur *schau hier hin*. Zweimal hätte
eine automatische „Reparatur" intakte Kapitel beschädigt, weil das Messwerkzeug
das falsche Feld maß. Beide Male hat das Lesen vor dem Ändern es verhindert.

## Weitere Lehren stehen bei ihren Kapiteln

- **Ein Wächter, der nur warnt, ist Dekoration** — und ein zu scharfer
  kostet stillschweigend Material → [kanon-waechter.md](kanon-waechter.md)
- **Eine Nebenfigur, die dauernd Bedeutsames tut, ist ein Dossier-Fehler**
  → [figuren.md](figuren.md)
- **Eine verworfene Welt wird nicht geflickt** — jede spätere Entscheidung
  fußt auf den falschen Takten → [parallelwelten.md](parallelwelten.md)
- **Der Stil steht im Prompt, nicht im Referenzbild**, und die
  Bewegungsregel heißt „fast keine" → [bilder-und-videos.md](bilder-und-videos.md)
- **Erfundene Vorgeschichte ist der hartnäckigste Modellfehler** — gegen
  ihn hilft keine Anweisung, nur die Verwerfen-Schleife
  → [beobachtungen.md](beobachtungen.md)
