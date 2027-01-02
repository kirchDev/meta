# Hochkant-Video aus den GPX-Dateien eines Wanderurlaubs

hike-recap erstellt aus mehreren GPX-Dateien ein Video im Format 1080 × 1920. Darin werden die Touren nacheinander auf einer gemeinsamen Karte eingezeichnet.

## why

Die kostenlosen Angebote vieler Kartendienste blenden ein Logo ein oder schränken die Verwendung in Videos ein. Für ein kurzes Urlaubsvideo ist das unpraktisch.

hike-recap zeichnet die Karte deshalb selbst. Das Relief und die Höhenlinien berechnet es aus öffentlichen Höhendaten, Landflächen und Beschriftungen stammen aus OpenStreetMap. Im Bild steht nur eine kurze Zeile mit den Datenquellen, weil deren Lizenzen das verlangen.

## quickstart

```bash
pnpm fetch:geodata && pnpm ingest && pnpm render
```

Die Befehle laden die Geodaten, lesen die Touren ein und erzeugen eine MP4-Datei. Im Repository liegt eine Beispielwanderung mit acht Etappen, mit der du das direkt ausprobieren kannst.

## features

- **Kein Kartendienst nötig** — Du brauchst weder ein Konto noch einen API-Schlüssel.
- **Passender Ausschnitt** — Das Video beginnt nah an der ersten Tour. Vor jeder weiteren wird der Ausschnitt so weit vergrößert, dass alle bisherigen Touren sichtbar bleiben.
- **Gleichmäßiges Tempo** — Längere Touren bekommen mehr Zeit, damit sich der Punkt auf der Karte immer gleich schnell bewegt.
- **Bestiegene Gipfel** — Beschriftet werden die Gipfel, an denen eine Tour tatsächlich vorbeiführt.
- **Andere Regionen und Sprachen** — Zoom und Farben richten sich nach den Daten. Die Texte im Video stehen in einer Sprachdatei.

## scope

hike-recap erzeugt nur diese eine Art von Video. Schnitt, Musik und Titelbilder gehören nicht dazu. Distanz, Höhenmeter und Dauer trägst du selbst in eine Datei neben den GPX-Dateien ein, weil viele Exporte dafür keine verlässlichen Werte enthalten.

## install

```bash
git clone https://github.com/TitusKirch/hike-recap.git
cd hike-recap
pnpm install
pnpm exec playwright install --with-deps chromium
```

Vorausgesetzt werden Node 24 und pnpm 12.
