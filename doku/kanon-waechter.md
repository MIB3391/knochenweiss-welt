# Der Kanon-Wächter

Der Wächter ist ein eigener Prüf-Agent, der jeden erzählten Text gegen die
Regeln der Bücher hält. Er ist die Antwort auf die teuerste Fehlerklasse des
ganzen Projekts: **eine Behauptung, die nie gezeigt wurde, wird durch bloßes
Aufschreiben zum Fakt** — und ist danach per Konstruktion konsistent.

## Die Regelklassen

1. **Harte Fakten.** Wer lebt, wer tot ist, wer wen kennt, wer was weiß.
   Die Welt führt dafür eine Faktenliste mit Trägern; schon der Weltbau
   bricht mit Fehler ab, wenn ein Fakt einen falschen Träger hätte.
2. **Lebende-Personen-Liste.** Eine Figur darf niemanden zum Opfer erklären,
   der im Kanon lebt. Diese Regel existiert, weil genau dieser Fehler in
   einem frühen Lauf passiert ist — reproduziert aus derselben blinden
   Stelle, die schon im Buchprojekt einmal teuer war.
3. **Stimm-Disziplin.** Verbotene Verstärkerwörter („plötzlich" und
   Verwandte), Perspektivbrüche, Erzählerwissen im Mund einer Figur.
4. **Keine erfundene Kulisse.** Woher ein Schlüssel stammt, wem Räume
   gehören, seit wann etwas leersteht — was niemand festgelegt hat, darf
   auch nebenbei nicht festgelegt werden.

## Ein Wächter, der nur warnt, ist Dekoration

Die erste Fassung meldete Verstöße — und sie gingen trotzdem in die Folge.
Seitdem gilt ein zweistufiges Verfahren:

```
Kapitel ──► Wächter beanstandet ──► Erzähler bekommt die Beanstandung
        ◄── schreibt neu ─────────┘
Kapitel hält den Kanon auch im zweiten Anlauf nicht ──► VERWORFEN
```

Lieber fehlt ein Kapitel, als dass ein falsches erscheint.

## Die zwei Fehlarten eines Wächters

**Zu lasch** ist offensichtlich — Brüche erscheinen im Text. **Zu scharf**
ist tückischer: Eine frühe Regelfassung beanstandete, dass eine Figur sich
an ihr eigenes Leben erinnert („erfundene Vorgeschichte!") — und verwarf
damit kanonisch einwandfreie Kapitel. Ein zu scharfer Wächter kostet
**stillschweigend** Material: er meldet nichts, es fehlt nur etwas. Die
Regel wurde daraufhin auf *physische* Kulisse eingegrenzt; die Erinnerung
einer Figur an Erlebtes ist kein Bruch.

## Was deterministisch prüfbar ist, prüft kein Modell

Verstärkerwörter sind eine Zählung — das Referenzwerk enthält auf 34.000
Wörter kein einziges „plötzlich". Dafür braucht es kein Sprachmodell,
sondern eine Wortliste. Der Grundsatz: **ein Agent prüft nur, was Urteil
verlangt; alles Zählbare prüft Code.**

## Echte Fänge aus den Läufen

- Eine Nachbarin nannte einen Mann beim vollen Namen, den ihre Figur nur als
  „den Pfleger" kennen kann — gefangen, neu geschrieben.
- Ein Kapitel erfand Begräbnisdetails samt Datum — nirgends festgelegt,
  verworfen.
- Ein „plötzlich" überlebte den ersten Anlauf — die deterministische
  Prüfung fing es, der zweite Anlauf kam ohne aus.
