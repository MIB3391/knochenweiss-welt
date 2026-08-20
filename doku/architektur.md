# Architektur — was worauf läuft

## Der Kern in einem Satz

Einunddreißig Romanfiguren sind einunddreißig **werkzeuglose LLM-Aufrufe**
(`claude -p`, keine Tools, keine Websuche, kein Dateizugriff), die reihum
gefragt werden: *Hier ist, was du erlebt hast — was tust du?*

## Die Komponenten

| Komponente | Aufgabe |
|---|---|
| **Weltzustand** (`welt.json`) | Figuren, Orte, Uhr, Faktenliste mit Trägern — der einzige Ort der Wahrheit |
| **Engine** | dreht die Uhr, baut jeder Figur ihre Sicht, sammelt die Züge ein, führt Szenen Beat für Beat |
| **Schiedsrichter** | entscheidet, ob ein Vorhaben gelingt — großzügig mit dem Scheitern |
| **Kanon-Wächter** | prüft Text gegen die Regeln der Bücher, verwirft im Wiederholungsfall |
| **Erzähler** | schreibt aus den Rohzügen die tägliche Folge (2–3 Kapitel, wechselnde Stimmen) |
| **Seitenbauer** | erzeugt aus einem Lauf die komplette statische Website — kein Server, kein Backend |

## Worauf es läuft

Auf einem gewöhnlichen Laptop. Ein Lauf ist ein einzelner Python-Prozess, der
die Agenten als Unterprozesse startet (bis zu sechs parallel). Ergebnis ist
eine **JSONL-Datei mit allen Zügen** — die Simulation ist damit vollständig
nachlesbar und reproduzierbar dokumentiert. Die Website liest diese Datei und
wird als statisches HTML gebaut; die „Live"-Uhr im Browser ist eine Wiedergabe
der protokollierten Weltzeit, kein Server-Push.

## Der Faktor-50-Trick

Jeder `claude -p`-Aufruf lädt normalerweise die volle Nutzerkonfiguration —
gemessen ~25.800 Token Ballast pro Aufruf (Skills, Plugins, Projektkontext).
Ein isolierter `CLAUDE_CONFIG_DIR`, der **nur die Anmeldung** enthält (als
Symlink, nie als Kopie), senkt das auf ~500 Token. Bei ~43 Zügen je Takt und
20 Takten entscheidet dieser eine Handgriff darüber, ob ein Lauf bezahlbar
ist.

## Der Datenfluss eines Zuges

```
welt.json ──► egozentrische Projektion („Du hast gesehen, dass …")
          ──► Figur (claude -p, toolless, Dossier als System-Prompt)
          ──► JSON-Zug: handlung · rede · innen · absicht · dauer_minuten
          ──► Schiedsrichter: gelingt? was folgt daraus?
          ──► zuege.jsonl (Protokoll) + Weltzustand-Update
```

Die Figur sieht nie JSON der Welt, nie andere Dossiers, nie das Protokoll.
Sie bekommt Prosa über ihr eigenes Erleben und antwortet mit ihrem Zug.

## Warum kein Framework

Kein Agenten-Framework, keine Message-Queue, keine Datenbank. Die Simulation
ist bewusst so gebaut, dass jedes Zwischenergebnis eine lesbare Textdatei ist
und jeder Schritt einzeln von Hand wiederholbar bleibt. Bei einem Projekt,
dessen Kern **Kanon-Treue** ist, schlägt Nachvollziehbarkeit jede Eleganz.
