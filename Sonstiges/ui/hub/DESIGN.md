# VAR Hub – Redesign-Spezifikation

Leitidee: **Leitstelle statt Spielhalle.** Ruhiges Navy, ein einziger Signalakzent (Rescue Yellow), Zahlen und Kennungen in Monospace. Kein Neon, keine Glow-Effekte, keine dekorativen Farbpunkte.

Referenzen in diesem Ordner:
- `tokens.css` – alle Farben, Schriften, Radien (verbindlich)
- `referenz-dashboard.html` – Dashboard-Entwurf (Markup + Inline-Styles; Format eines Design-Tools, `{{…}}` sind Platzhalter, `<sc-for>`/`<sc-if>` = Schleife/Bedingung, Logik im `<script type="text/x-dc">` am Ende)
- `referenz-styleguide.html` – Farben, Typo, Bausteine, Do/Don't

Die Referenz-HTMLs sind **Vorlage für Optik und Struktur, kein Code zum Kopieren.**

## Globale Regeln
- Schriften: Inter (UI), JetBrains Mono (Zahlen, VAR-Nummern, Rufnamen/Stationen, UTC-Zeit, Versionsnummern, Zähler). Zahlen mit `font-variant-numeric: tabular-nums`.
- Akzentfarbe nur für: Primär-Button, aktiver Navigations-Icon, Zähler/Badges, Fortschritt in der Diashow, Admin-Markierung. Nie für Fließtext oder Flächen.
- Grün/Rot ausschließlich für Status (online, Alarm).
- Kontrast mind. 4,5:1 – kein Text heller/dunkler als `--var-text-subtle` auf Panel-Flächen.
- Icons: Lucide (Stroke 1.75), 16 px in Navigation, 18 px in Topbar.
- Klickflächen ≥ 40 px Höhe; Icon-Buttons mit `aria-label`.
- Kein Vollbild-Hintergrundfoto hinter dem Interface mehr.

## Layout
- Topbar (volle Breite) · darunter Sidebar (~248 px) + Content (max. ~1240 px, Padding 32/40 px) · Footer.
- Mobil: Sidebar bricht über den Content (flex-wrap), Topbar-Elemente umbrechen.

## Topbar
1. Logo + „Virtual Air Rescue“ / darunter „HUB“ in Mono.
2. **OPS-Linkgruppe**: Label „OPS“ (Mono, klein) + Links „Leitstelle“, „Pilot“, „Jet“ mit ↗-Icon. Das sind **Links in die separate OPS-App, kein Umschalter** – kein aktiver Zustand.
3. Rechts: Live-UTC-Uhr (Mono, grüner Statuspunkt, sekündlich), Kalender-Button, Radar-Button, Nutzer-Chip (Initialen, Vorname, VAR-Nummer in Mono, Logout-Icon).

## Sidebar (normale Nutzer)
Gruppen mit kleinen Überschriften (11 px, Versalien, letter-spacing .1em, `--var-text-subtle`):
- **Übersicht**: Dashboard, Flugbuch, Statistiken
- **Ausbildung**: Kurse & Fortbildungen, Szenarien einreichen
- **Community**: Community-Events, NOTAMs, Downloads & Links
- **Hilfe**: Dokumentation (neu, prominent), Tickets (Zähler gefüllt gelb), Feedback, Einstellungen

Aktiver Punkt: Hintergrund `--var-active`, weißer Text, Icon in Akzentfarbe. Unten: Ko-fi-Box „VAR unterstützen“ (Link https://ko-fi.com/virtualairrescue), darunter Changelog mit Versionsnummer.

## Sidebar – Admin-Bereich „Verwaltung“ (nur mit Rechten sichtbar)
Muss sich klar von Nutzerfunktionen abheben:
- Eigene Box: Rahmen `--var-line-admin`, Fläche `--var-panel`, Radius 10 px.
- Oben 4 px Sperrflächen-Streifen: `repeating-linear-gradient(135deg, var(--var-accent) 0 8px, var(--var-bg) 8px 16px)`.
- Kopfzeile: Schild-Icon (Akzent) · „Verwaltung“ · Tag „ADMIN“ (Mono, umrandet).
- Aufklappbare Gruppen ohne Icons/Farbpunkte, Chevron dreht sich; Unterpunkte 13 px eingerückt an einer 1-px-Linie.
- Zähler im Admin-Bereich **umrandet** (Gruppe) bzw. nur Zahl in Akzentfarbe (Unterpunkt) – Nutzer-Zähler sind **gefüllt**.
- Gruppen: Community (Benutzer, Tickets, Reports & Feedback, Audit-Log, Account-Log), Ausbildung (Kurse & Events, Badges), Einsatzdaten (Stationen, Kliniken, Heliports, Flughäfen, Stichworte, Szenarien), Plattform (Statistik, Config, NOTAMs, Changelog).
- Aufklappzustand pro Admin in localStorage merken.

## Dashboard
1. **Hero-Banner** (min. 240 px, Radius 14): rotierende Community-Screenshots als Hintergrund, Überblendung 900 ms, Intervall konfigurierbar (Standard 8 s). Abdunkelnder Verlauf von links für Lesbarkeit. Inhalt: Eyebrow „DASHBOARD · PILOT“ (Mono), H1 „Hallo, {Vorname}“, Buttons „Alle Statistiken“ (sekundär) + „Einsatz buchen“ (primär). Rechts unten: Bildnachweis (Kamera-Icon, „{Pilot} · {Station}“), Punkte zum Springen (aktiver Punkt breit, Akzent), Pause/Play-Button. Bei `prefers-reduced-motion` pausiert. Nur aktuelles + nächstes Bild laden, Startbild zufällig. Bildquelle: freigegebene Community-Einreichungen (API-Endpunkt nötig, falls noch nicht vorhanden).
2. **KPI-Leiste**: eine Karte, 3 Spalten mit Trennlinien: Einsätze geflogen (Zahl 40 px Mono + grünes Label „Top X %“), Pilot-Login-Zeit („32 h 58 min“, Einheiten klein und gedämpft), Rettungsmittel der Wahl (Kennung in Akzentfarbe, „N Stationen noch nicht angeflogen“).
3. **Zwei Karten**: „Zukünftige Buchungen“ (Leerzustand mit gestricheltem Rahmen, Erklärtext, Button) · „Offene Punkte“ (verlinkte Zeilen: offene Tickets, Admin-Vorgänge – nur für Admins –, NOTAMs).
4. **Verdiente Abzeichen**: Raster aus Kacheln; Medaillen rund mit Goldrand, Ordensspangen als Streifen; nächstes Abzeichen gestrichelt mit Schloss.

## Footer
Links: Impressum, Datenschutz, Version (Mono). Mitte: © Jahr Virtual Air Rescue. Rechts: Discord, YouTube, Instagram, Docs als Textlinks.
