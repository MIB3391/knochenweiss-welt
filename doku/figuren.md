# Die Figuren — wie man einen Agenten baut, der nicht lügt

Jede Figur hat ein **Dossier**: ein Markdown-Dokument, das als System-Prompt
ihres Aufrufs dient. Es ist ihre ganze Identität — Stimme, Wissen, Grenzen.

## Der Aufbau

```
# NAME — Rolle in drei Worten
## ZEIT UND ORT (bindend)     ← ohne diesen Block kennt die Figur das reale
## Wer du bist                   Datum und fällt aus der Welt
## Wie du denkst
## Was du nie tust
## Wo du gerade stehst
## Was du hast
## Was du weißt
## Was du NICHT weißt          ← der wichtigste Abschnitt
## Was du willst
## Deine Grenze
## Dein Zug
```

## Die Regeln, die sich bewährt haben

1. **Du-Form, nie Beschreibung.** Nicht „X ist gewissenhaft", sondern
   „Du bist gewissenhaft." Die Figur wird angesprochen, nicht beschrieben.
2. **Nur Belegtes.** Jede Eigenschaft muss im Buch stehen. Prüffrage bei
   jedem Satz: *Wo wurde das gezeigt?* Was nirgends gezeigt wurde, kommt
   nicht ins Dossier — auch nicht als hübsche Ausschmückung.
3. **Was fehlt, wird ausdrücklich als offen benannt.** Fehlt der Vorname,
   steht im Dossier: *„Dein Vorname steht nirgends. Wenn dich jemand fragt,
   weichst du aus — erfinde keinen."* Sonst erfindet das Modell einen.
4. **„Was du nicht weißt" trägt den Wahrnehmungsfilter.** Ohne diesen
   Abschnitt erfindet sich ein Agent Wissen zusammen, das ihm „logisch"
   zusteht. Mit ihm bleibt er blind, wo die Figur blind ist.
5. **Keine Romanprosa.** Die Figur spielt, sie schreibt nicht. Erzählen ist
   Sache des Erzähler-Agenten, nicht der Figuren.
6. **Länge folgt der Belegdichte.** Eine Hauptfigur bekommt 70–100 Zeilen,
   eine Nebenfigur mit vier belegten Sätzen bekommt 20 — und das ist richtig
   so, nicht zu wenig.

## Die egozentrische Projektion

Eine Figur sieht **nie** Rohdaten. Die Engine übersetzt den Weltzustand vor
jedem Zug in ihr eigenes Erleben:

> Du sitzt seit dem Vormittag am Stammtisch. Vorhin ist der Nachbar mit dem
> Buben vorbeigekommen; der Kleine hat Kakao getrunken. Mehr weißt du nicht.

Was die Figur nicht erlebt hat, existiert für sie nicht — nicht als Verbot,
sondern als Abwesenheit. Das ist der Unterschied zwischen einem Agenten, dem
man das Spoilern verbietet, und einem, der nichts zu spoilern **hat**.

## Das Wissensmodell

Die Welt führt eine harte Faktenliste. Jeder Fakt trägt seine **Träger** —
die Figuren, die ihn wissen — und je Träger eine subjektive **Deutung**.
Zwei Figuren können denselben Fakt kennen und Verschiedenes daraus schließen;
das ist gewollt. Wissen wandert nur durch erlebte Szenen, nie durch die
Engine.

## Die dünn belegten Figuren sind kein Füllmaterial

Die meisten der einunddreißig haben im Buch wenige Sätze. Sie sind trotzdem
das Wichtigste an der Simulation: **die lebende Stadt**, durch die ein
einziger dunkler Faden läuft, von dem fast niemand weiß. Ihr Dossier sagt
ausdrücklich:

> Du hast mit alldem nichts zu tun. Du lebst deinen Tag. Das ist kein
> Nichtstun — das ist dein Zug. Du musst nichts zur Geschichte beitragen.

**Eine Nebenfigur, die jede Runde etwas Bedeutsames tut, ist ein Fehler im
Dossier — kein Erfolg der Simulation.** Die Läufe bestätigen die Regel: die
Stammtischrunde im Zehnten redet über Wetter und Kreuzschmerzen, und genau
dadurch fühlt sich die Stadt echt an.
