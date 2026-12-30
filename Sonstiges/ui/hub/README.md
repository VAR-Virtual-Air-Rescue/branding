# Hub-Oberfläche: „Leitstelle statt Spielhalle“

Stand der Oberfläche des VAR Hubs seit dem Redesign im November 2026
(Monorepo PR #446). Die Marke (Logo, Vorlagen, Social Media) bleibt bei
Stratos, Galliano, Ivory und Uniform; dieser Ordner beschreibt nur die
Bedienoberfläche des Hubs.

| Datei | Inhalt |
| --- | --- |
| `DESIGN.md` | Spezifikation: Regeln, Layout, Kopfleiste, Seitenleiste, Verwaltung, Dashboard, Fußzeile |
| `tokens.css` | die Tokens, wie der Hub sie nutzt (Dunkel, Blau, Hell), Kopie von `apps/hub/app/hub-tokens.css` |
| `tokens-entwurf.css` | die ursprünglichen Entwurfswerte (nur Dunkel), aus denen `tokens.css` entstanden ist |
| `referenz-styleguide.html` | Farben, Schrift, Bausteine, So / Nicht so |
| `referenz-dashboard.html` | Entwurf des Dashboards |

Die Referenz-HTMLs stammen aus einem Design-Werkzeug (`{{…}}` sind Platzhalter,
das eingebundene `support.js` fehlt). Sie sind Vorlage für Optik und Struktur,
kein Code zum Kopieren.

## Kurzfassung

- **Farben:** Night `#0A111D` (Grund), Panel `#0E1727` (Karten), Line `#1C2638`,
  ein Akzent Rescue Yellow `#F2B705`, Status OK `#3DD68C` und Alarm `#E5484D`
  nur für Status.
- **Schriften:** Inter für die Oberfläche, JetBrains Mono für Zahlen, VAR-Nummern,
  Rufnamen, UTC-Zeit und Versionen (immer `tabular-nums`).
- **Rundungen:** 6 px Badges, 8 px Knöpfe, 12 px Karten, 14 px Hero.
- **Farbschemata:** Dunkel (Standard), Blau (Navigation und Karten `#101C3D`),
  Hell (Gelb als Schrift `#8A6400`). Kontrast in allen mindestens 4,5 : 1.

## Umsetzung im Hub, wo sie von `DESIGN.md` abweicht

- Seitenleiste: Übersicht (mit Downloads & Links), Community (Kurse,
  Community-Events, Slot-Buchung, NOTAMs, Szenarien), Hilfe; die Verwaltung als
  eigene Box nur mit Admin-Rechten.
- Dashboard: Hintergrundbild hinter der ganzen Seite (nur auf dem Dashboard) mit „Hallo, {Vorname}“ und
  den Knöpfen „Alle Statistiken“ und „Buchung hinzufügen“; darunter Lage,
  Kennzahlen mit Umschalter Pilot/Disponent, Dienstplan, Abzeichen, Events.
- Auf dem Dashboard stehen die OPS-Links im Banner statt in der Kopfleiste.
- NOTAM ab 1536 px in der Mitte der Kopfleiste, darunter als Streifen.

Quelle der Wahrheit für die Werte ist das Monorepo. Ändert sich dort
`hub-tokens.css`, hier nachziehen.
