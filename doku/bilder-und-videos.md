# Bilder und Videos — die Bildsprache der Cover, in Bewegung

## Die Grundregel

Alle Visuals folgen der Bildsprache der Buchcover: **85–92 % der Fläche fast
schwarz**, kaltes, entsättigtes Blaugrau, genau **eine** warme Lichtquelle im
Bild. Das ist messbar (Anteil dunkler Pixel, Median-Farbwert) und wird
gemessen — ein Bild, das deutlich heller ausfällt, ist zu brav und fliegt.

## Warum kein Gesicht je lesbar ist

Die meisten der einunddreißig Figuren sind im Buch namenlos und ohne
Beschreibung. Ein generiertes Porträt mit erkennbarem Gesicht würde
**Kanon behaupten, den es nicht gibt** — dieselbe Fehlerklasse wie eine
erfundene Vorgeschichte, nur in Pixeln. Deshalb: Rückenansichten,
Silhouetten, Gegenlicht, angeschnittene Profile. Die Porträts zeigen
Haltung und Umgebung einer Figur, nie ein Gesicht, das man wiedererkennen
müsste.

## Der Stil steht im Prompt, nicht im Referenzbild

Getestet und verworfen: ein Cover als Stilreferenz mitzugeben. Die Referenz
überstimmt den Text so stark, dass jedes Motiv zur selben Komposition wird.
Stattdessen trägt jeder Prompt einen wörtlichen **Stilblock** (Nacht, fast
schwarz, eine warme Lichtquelle, nasser Boden, keine Menschen oder eine
ferne Silhouette, „bleak European crime film, no glamour") — dann bestimmt
die Ortsbeschreibung die Komposition, und die Bildsprache hält trotzdem.

## Video: die Bewegungsregel heißt „fast keine"

Loops entstehen mit `kling3_0`, 5–10 Sekunden, und zwei harten Regeln:

1. **Startbild ist immer das bestehende Standbild der Seite.** Das Video
   beginnt exakt dort, wo vorher das Foto stand — die Bildsprache kann
   nicht driften.
2. **Eine einzige minimale Bewegung.** Atem, ziehender Nebel, das Flackern
   einer Lampe, das Zittern einer Spiegelung. Prompt-Formeln: *„Continue
   this exact shot without changing the framing"*, *„face never revealed"*,
   *„camera locked, one unbroken shot"*. Die Bilder leben von Reglosigkeit;
   ein Video, das mehr tut, zerstört sie.

## Einbau als Konvention statt Verdrahtung

Die Website nutzt automatisch ein Video, wo eines liegt, und bleibt sonst
beim Bild: ein Titelvideo je Folge, ein Loop je Bezirk, ein atmendes
Porträt je Figur. Nur die vier Hauptfiguren atmen — die Nebenfiguren
bleiben bewusst Standbilder. Auch die Hierarchie erzählt.

## Ton

Der Vorspann ist die einzige Stelle mit Stimme (ElevenLabs, eine
österreichische Stimme für einen Wiener Text). Browser verbieten Autoplay
mit Ton, also startet der Film stumm in Schleife; die Stimme kommt erst
auf Klick. Alle Loops sind bewusst stumm.
