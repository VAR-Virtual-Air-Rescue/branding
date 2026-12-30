# branding

Zentrales Repository für die Marke von Virtual Air Rescue, Stand **Brand v3**.
Alles echte Vektoren: Die SVG ist immer der Master, die PNGs werden daraus erzeugt.

    brandbook/     Brandbook als HTML (Farben, Kante, Typografie, Anwendung, Token)
    logo/          Hauptfassung, Signet, Zweitfassung, Zweifeld, hell, einfarbig,
                   dazu fünf Rotorfassungen R1–R5
    lockup/        waagerecht und senkrecht, je positiv und negativ
    icon/          App-Icons für alles unter 32 px
    png/           Rasterfassungen in 512 · 256 · 128 · 64 · 32 · 16 px
    profilbilder/  Grundfassung, 12 Sondereditionen, 5 davon animiert, Vorlage
    reel/          6 Overlays für das Einsatz-Tagebuch plus leere Vorlage
    vorlagen/      15 Formate für Social Media, Video und Veranstaltungen
    karte/         Lagebild und Livekarte
    schrift/       Uniform (Regular, Medium, Bold, Black)
    ui/hub/        Oberfläche des Hubs: Spezifikation, Tokens (Dunkel, Blau, Hell),
                   Referenzen ("Leitstelle statt Spielhalle", Nov. 2026)
    archiv/v1/     der frühere Stand (Logos, Lettering, Splash-Screen, Animation,
                   Quelldateien des Designers, Styleguide)

## Farben

| Name     | Wert      | Verwendung                         |
| -------- | --------- | ---------------------------------- |
| Stratos  | `#00113a` | Grundfläche der Marke              |
| Galliano | `#d5a507` | Akzent, "die Kante", Primärfarbe   |
| Ivory    | `#fffffc` | Schrift auf dunklem Grund          |
| Signal   | `#2b6eff` | Hinweise und Links                 |

Einsatzstatus (kritisch, Warnung, bereit, aktiv) sind bewusst von den Markenfarben
getrennt. Alle Werte als Token stehen im Brandbook, Abschnitt "Die Marke als Token".

### Oberfläche des Hubs

Der Hub hat seit November 2026 eigene Oberflächenfarben und Schriften. Die
Markenfarben oben gelten dort nicht, sie bleiben für Logo, Vorlagen und Video.

| Name          | Wert      | Verwendung                                        |
| ------------- | --------- | ------------------------------------------------- |
| Night         | `#0a111d` | Grundfläche und Navigation                        |
| Panel         | `#0e1727` | Karten                                            |
| Line          | `#1c2638` | Linien                                            |
| Rescue Yellow | `#f2b705` | einziger Akzent (Primärknopf, Zähler, aktiv)      |
| Status OK     | `#3dd68c` | nur Status                                        |
| Alarm         | `#e5484d` | nur Alarm                                         |

Schrift: Inter für die Oberfläche, JetBrains Mono für Zahlen und Kennungen.
Details, die Schemata Blau und Hell und alle Tokens: `ui/hub/`.

## Größen

Hauptfassung ab 96 px bzw. 22 mm im Druck. Signet ab 40 px. Darunter gilt
ausschließlich das App-Icon: Der Hubschrauber ist 3,1 : 1 breit und im runden
Beschnitt unter 100 px kaum noch zu erkennen. Schutzraum rundherum: ein Viertel
des Durchmessers.

## Lizenz

Siehe `LICENSE` (GPL-3.0).
