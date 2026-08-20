# Weltuhr und Schiedsrichter

## Die Uhr läuft auf zwei Ebenen

**Stadttakt:** Die Welt rückt in großen Blöcken weiter — adaptiv 120 bis 480
Minuten, je nachdem, wie viel gerade in Bewegung ist. In einem Takt handeln
alle Figuren *gleichzeitig*, aber unterschiedlich lang: Wer nur einen Kaffee
austrinkt, ist nach Minuten fertig; wer einen Vormittag im Wirtshaus sitzt,
braucht den Block.

**Szenentakt:** Wo Figuren aufeinandertreffen, wechselt die Simulation in
**15-Minuten-Beats** — sequenziell, Zug um Zug, wie am Brett. Jede Figur
sieht vor ihrem Beat, was die anderen gerade getan und gesagt haben, und
antwortet darauf. So entstehen echte Dialoge statt parallel aneinander
vorbeiredender Monologe.

## Die Grenzen, die eine Explosion verhindern

| Regel | Wert | Warum |
|---|---|---|
| Figuren je Szene | max. 4 | mehr ist eine Menschenmenge, keine Szene |
| Szenen je Takt | max. 2 | Hauptfiguren-Szenen haben Vorrang |
| Beats je Szene | max. 4 | eine Stunde Brettspiel reicht für jede Begegnung |

Diese Zahlen sind keine Theorie, sondern eine Narbe: Die erste Fassung der
Szenenerkennung erklärte ganze Bezirke zu Szenen und produzierte **131 Züge
pro Takt statt 43** — dreifache Kosten, dreifache Dauer, kein erzählerischer
Gewinn. Erst eine Messung (nicht eine Vermutung) fand die Ursache.

## Der Schiedsrichter ist eine Drama-Engine, kein Validator

Jedes Vorhaben einer Figur geht durch einen Schiedsrichter, der entscheidet:
Gelingt das? Was folgt daraus? Seine Anweisung ist, **großzügig mit dem
Scheitern** zu sein — Misslingen ist Drama, keine Fehlfunktion.

Beispiel aus einem Lauf: Ein Jurist versucht zwei Stunden lang, den Absender
einer anonymen Sendung zu ermitteln — und scheitert. Der Schiedsrichter hätte
ihm den Erfolg schenken können; die Geschichte ist besser, weil er es nicht
tat. Auf der Website brennen gescheiterte Züge **rot**.

## Warum Gleichzeitigkeit dargestellt werden kann

Weil jeder Zug seine Dauer in Minuten protokolliert, lässt sich der Takt
nachträglich auf eine echte Uhr legen: Alle Fenster gehen gemeinsam an und
**einzeln wieder aus**, Szenen flackern in Viertelstunden schneller als die
Stadt. Die Zwei-Ebenen-Uhr erklärt sich damit von selbst — ohne ein Wort
Dokumentation auf der Seite.
