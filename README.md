# Alchemic

Ein Action-Roguelike im Pixelstil für das Handy. Ein Alchemist zieht aus seinem Wüstenzelt in die Tiefe, um seinen verschwundenen Meister Nasir in der versunkenen Stadt Iram zu finden. Begleitet wird er vom Djinn Zahir aus der Lampe.

## Spielen
- Hochformat: Bildschirm oben, Joystick und Tasten darunter.
- Querformat: Joystick links, Tasten rechts neben dem Bildschirm.
- Tastatur: WASD/Pfeile bewegen, J/Leertaste angreifen, 1–4 Fähigkeiten, Q Heiltrank, Enter Menü.

## Aufbau
- `index.html` – das ganze Spiel (keine Abhängigkeiten, keine Bilddateien; alle Sprites sind im Code gezeichnet)
- `manifest.json`, `sw.js`, `icon-*.png` – damit es sich als App installieren lässt und offline läuft

## Stand v0.2
- Zelt als Hub: Kessel (Elemente kombinieren → Zauber/Beschwörungen), Gewänder (Klassen), Zahir (Geschichte, Segnungen)
- 3 Klassen: Beschwörer, Elementarist, Derwisch
- 10 Fähigkeiten aus 4 Elementen: 6 Zauber, 4 Beschwörungen (Diener folgen dir)
- Echtzeitkämpfe, Gegnergruppen, Elite-Gegner, Urnen, Truhen, Oasen
- Stufenaufstieg mit Auswahl aus 3 Gaben
- 15 Ebenen in 3 Gebieten (Wüste, Ruinen, Iram), Boss auf Ebene 5, 10 und 15

## Stand v0.3
- Ausrüstung: 5 Plätze (Kopf, Brust, Waffe, Amulett, Ring), jeder Gegenstand mit einem Vorteil und einem Nachteil, 4 Seltenheiten
- Rundes Zelt mit Stoffbahnen; 9 freischaltbare Bereiche (Wandtuch, Bannstandarte, Regal, Terrarium, Waffenständer, Schatulle, Falkenkäfig, Wasserpfeife, Goldene Lampe)
- Fluchzelt mit Paktaltar: 8 Pakte mit starkem Vorteil und starkem Nachteil (max. 3), dazu Fluchschreine in der Tiefe
