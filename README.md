# knochenweiss-welt — der Maschinenraum

Dreißig Romanfiguren aus der Wien-Trilogie *Knochenweiß* / *Aschgrau* von
Martin Meinhold leben in einer Simulation weiter: jede als eigenständiger
Agent mit eigener Stimme, eigenem Wissen und eigenem Willen. Auf der
Begleitseite **Nachtdienst** kann man ihnen zusehen — dieses Repo erklärt,
wie das funktioniert.

> **Regel Nr. 1: Ein Lauf ist nie Kanon.**
> Was in der Simulation geschieht, steht in keinem Buch und wird in keinem
> stehen. Die Figuren dürfen scheitern, sich irren und Dinge tun, die der
> Autor nie schreiben würde. Genau dafür sind sie frei.

---

## Die Dokumentation

| Kapitel | Inhalt |
|---|---|
| [Architektur](doku/architektur.md) | was worauf läuft: Komponenten, Datenfluss, der Faktor-50-Trick, warum kein Framework |
| [Die Figuren](doku/figuren.md) | das Dossier-Format, die egozentrische Projektion, das Wissensmodell — und warum Nebenfiguren klein bleiben müssen |
| [Weltuhr und Schiedsrichter](doku/weltuhr-und-schiedsrichter.md) | die Zwei-Ebenen-Uhr, die Szenenregeln, die Drama-Engine |
| [Parallelwelten](doku/parallelwelten.md) | jeder Lauf ist eine eigene Wirklichkeit: warum ein Archiv nie zwei Welten mischt, verworfene Welten nicht geflickt werden — und was Vergleichsläufe hergeben |
| [Der Kanon-Wächter](doku/kanon-waechter.md) | die Regelklassen, das zweistufige Verwerfen, echte Fänge — und die zwei Fehlarten eines Wächters |
| [Erzähler und Folgen](doku/erzaehler-und-folgen.md) | das tägliche Serienformat, die Stimm-Disziplin, die Qualitätsschleife |
| [Messwerte und Lehren](doku/messwerte-und-lehren.md) | die Zahlen — und fünf Lehren, die teuer genug waren, um sie aufzuschreiben |
| [Beobachtungen](doku/beobachtungen.md) | wie sich die Agenten **wirklich** verhalten: was wir uns anschauen und was sich zeigt |
| [Bilder und Videos](doku/bilder-und-videos.md) | die Bildsprache der Cover, warum kein Gesicht lesbar ist, die Bewegungsregel „fast keine" |

## Die Architektur in fünf Sätzen

1. **Jede Figur ist ein eigener, werkzeugloser LLM-Aufruf** (`claude -p`,
   ohne Tools), dessen System-Prompt ihr Dossier ist: Stimme, Wissen,
   Grenzen, ein Abschnitt „Was du nicht weißt" und einer „Dein Zug".
2. **Niemand sieht die Welt von außen.** Eine Figur bekommt nie Rohdaten,
   sondern nur egozentrische Projektion: *„Du hast gesehen, dass …"* Was sie
   nicht erlebt hat, existiert für sie nicht.
3. **Die Uhr läuft auf zwei Ebenen:** die Stadt in adaptiven Takten von
   120–480 Minuten, Szenen — wo Figuren aufeinandertreffen — sequenziell in
   15-Minuten-Beats, Zug um Zug.
4. **Ein Schiedsrichter entscheidet über das Gelingen** jedes Vorhabens und
   ist absichtlich großzügig mit dem Scheitern: Misslingen ist Drama, keine
   Fehlfunktion.
5. **Ein Kanon-Wächter prüft jeden erzählten Text** gegen die Regeln der
   Bücher. Beanstandete Kapitel gehen mit der Beanstandung zurück an den
   Erzähler; wer den Kanon auch im zweiten Anlauf bricht, fällt weg.

## Der Erzähler und das Folgenformat

Aus den Rohzügen eines Tages schreibt ein eigener Erzähl-Agent eine **Folge**:
zwei bis drei Kapitel aus verschiedenen Strängen, jedes in der Stimme der
Figur, aus deren Sicht erzählt wird — dem Formprinzip der Bücher. Der
Erzähler hat keine eigene Stimme und darf nichts erfinden; Verstärkerwörter
werden deterministisch geprüft (eine Zählung braucht kein Sprachmodell),
erfundene Kulisse verwirft der Wächter.

## Zahlen aus dem Messlauf

| Größe | Wert |
|---|---|
| Kontext-Overhead je Agentenaufruf | ~25.800 Token mit normaler Konfiguration, **~500 mit isoliertem `CLAUDE_CONFIG_DIR`** (Faktor 50) |
| Dauer je Zug | ~20 s |
| Züge je Stadttakt (31 Figuren) | ~43 |
| Dauer je Takt | ~15 min |
| Szenengröße | max. 4 Figuren — mehr ist eine Menschenmenge, keine Szene |

## Die Bilder und Videos

Alle Visuals folgen der Bildsprache der Buchcover: fast schwarzes Bild,
kaltes Blaugrau, genau **eine** warme Lichtquelle. Porträts zeigen Gesichter
nie voll lesbar — die meisten Figuren sind im Buch namenlos, und ein
erzeugtes Gesicht würde Kanon behaupten, den es nicht gibt. Videos
(Higgsfield, `kling3_0`) starten immer vom bestehenden Standbild der Seite
und dürfen fast nichts bewegen: Atem, Nebel, das Flackern einer Lampe.
Die Bilder leben von Reglosigkeit.

## Warum der Quellcode schrittweise einzieht

Die Simulation lebt im selben privaten Repo wie die **unveröffentlichten
Manuskripte** der Trilogie — und ein Git-Verlauf vergisst nicht. Deshalb
entsteht dieses öffentliche Repo als Einbahnstraße: geprüfte Teile werden
herüberkopiert, nie das Ganze verschoben. Was hier liegt, ist frei von
Manuskript- und Bibel-Material.

---

*Ein Experiment von Martin Meinhold. Werkzeuge: Claude (Agenten & Erzähler),
Higgsfield kling3_0 (Video), ElevenLabs (Stimme).*
