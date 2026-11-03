# VIS-Widgets

Der Adapter enthält zwei fertige Widgets für [ioBroker VIS](https://github.com/ioBroker/ioBroker.vis), die Abfahrtsdaten und Verbindungsdaten direkt auf einem Dashboard anzeigen. Die Widgets lesen den jeweiligen JSON-Datenpunkt des Adapters und stellen die Informationen als übersichtliche Tabelle dar.

<img alt='Widget-Palette in VIS 1' src='Pictures/widget/vis1-widget-palette.png' width="30%"><img alt='Widget-Palette in VIS 2' src='Pictures/widget/vis2-widget-palette.png' width="40%">

---

## Voraussetzungen

- ioBroker VIS-Adapter (VIS 1.x oder VIS 2)
- Mindestens eine konfigurierte Station oder Verbindung im public-transport-Adapter

---

## Widget 1: Abfahrtstafel

**Name in VIS:** `Departure Table`
**Widget-Kennung:** `tplpublic-transportDepTt`
**Mindestgröße:** 620 × 600 px

Das Widget zeigt Abfahrten einer Station als tabellarische Fahrplananzeige. Als Datenquelle dient der JSON-Datenpunkt der Station.

<img alt='Abfahrtstafel-Widget' src='Pictures/widget/widget-deptt-preview.png' width="50%">

### Konfigurationsparameter

| Parameter | Typ | Standard | Beschreibung |
|-----------|-----|----------|--------------|
| `headerText` | Text | `Abfahrten` | Überschrift des Widgets |
| `oidDepartures` | Objekt-ID | — | JSON-Datenpunkt der Station, z.B. `public-transport.0.Stations.{id}.json` |
| `maxDepartures` | Zahl (1–50) | `10` | Maximale Anzahl angezeigter Abfahrten |
| `showClock` | Checkbox | `aus` | Aktuelle Uhrzeit im Header anzeigen |
| `remarkHint` | Checkbox | `aus` | Hinweise (gelbes Dreieck) in der Info-Spalte anzeigen |
| `remarkWarning` | Checkbox | `aus` | Warnungen (roter Kreis) in der Info-Spalte anzeigen |
| `remarkStatus` | Checkbox | `aus` | Statusmeldungen (blauer Kreis) in der Info-Spalte anzeigen |
| `useFilter` | Checkbox | `aus` | Verkehrsmittelfilter aus der Adapter-Konfiguration übernehmen |

<img alt='Abfahrtstafel-Widget-Einstellungen' src='Pictures/widget/widget-deptt-setting.png' width="30%">

### Darstellung: Schriftgröße und Farben

> **Ab Adapter-Version 1.5.0.** In älteren Versionen gab es diese Felder nicht — die Schriftgröße richtete sich allein nach der Widget-Breite.

Die Attributgruppe **„Darstellung"** im VIS-Editor ändert Schriftgröße und Farben, ohne dass du CSS schreiben musst. Jedes Feld, das leer bleibt (bei Größen: `0`), behält den Standardwert.

| Parameter | Typ | Standard | Beschreibung |
|-----------|-----|----------|--------------|
| `fontSizeBase` | Zahl (0–40) | `0` | Grundschriftgröße in px; `0` = automatisch nach Widget-Breite |
| `headerFontSize` | Zahl (0–60) | `0` | Schriftgröße der Überschrift in px; `0` = folgt der Grundschrift |
| `timeFontSize` | Zahl (0–60) | `0` | Schriftgröße der Zeitspalte in px; `0` = Standard (1,15× Grundschrift) |
| `lineFontSize` | Zahl (0–60) | `0` | Schriftgröße der Spalte Linie/Ziel in px (Liniensymbol und Ziel zusammen); `0` = Standard |
| `delayFontSize` | Zahl (0–60) | `0` | Schriftgröße der Verspätungsspalte in px; `0` = Standard (wie Zeile) |
| `ptHeaderColor` | Farbe | — | Textfarbe der Überschrift |
| `ptColHeadColor` | Farbe | — | Textfarbe des Spaltenkopfs |
| `ptTimeColor` | Farbe | — | Textfarbe der Abfahrtszeit |
| `ptDestColor` | Farbe | — | Textfarbe des Fahrtziels |
| `ptPlatformColor` | Farbe | — | Textfarbe des Gleises |
| `ptOntimeColor` | Farbe | — | Textfarbe bei Pünktlichkeit |
| `ptDelayedColor` | Farbe | — | Textfarbe bei Verspätung |

Alles Weitere — **Hintergrundfarben**, Linien-Symbole je Verkehrsmittel, Hinweis-Popup, Links, Scrollbalken — lässt sich über CSS-Variablen einstellen, siehe [Aussehen anpassen](#aussehen-anpassen).


### Angezeigte Spalten

| Spalte | Inhalt |
|--------|--------|
| Zeit | Tatsächliche Abfahrtszeit (Echtzeit) |
| Linie / Ziel | Linienname mit farbigem Icon + Fahrtrichtung |
| Verspätung | Abweichung in Minuten; „pünktlich" wenn kein Verzug |
| Gleis | Abfahrtsgleis oder -steig; bei Änderung farblich hervorgehoben |
| Info | Nur bei aktivierten Remarks: Icon für Hinweis, Warnung oder Status |

> Klick auf ein Icon in der Info-Spalte öffnet ein Popup mit dem vollständigen Hinweistext.

<img alt='Abfahrtstafel-Widget-Remarks' src='Pictures/widget/widget-deptt-remarks.png' width="30%">

### Remarks (Info-Spalte)

Wenn mindestens eine der drei Remark-Optionen aktiviert ist, erscheint die Info-Spalte. Die Icons zeigen per Klick den vollständigen Text:

| Icon | Farbe | Bedeutung |
|------|-------|-----------|
| `!` (Kreis) | Rot | Warnung (`type: warning`) |
| `!` (Dreieck) | Gelb | Hinweis (`type: hint`) |
| `i` (Kreis) | Blau | Statusmeldung (`type: status`) |

---

## Widget 2: Verbindungstabelle

**Name in VIS:** `Connections Table`
**Widget-Kennung:** `tplpublic-transportConnections`
**Mindestgröße:** 800 × 600 px

Das Widget zeigt Verbindungsoptionen zwischen zwei Stationen als tabellarische Übersicht. Als Datenquelle dient der JSON-Datenpunkt der Verbindung.

<img alt='Verbindungstabelle-Widget' src='Pictures/widget/widget-connections-preview.png' width="50%" height="50%">

### Konfigurationsparameter

| Parameter | Typ | Standard | Beschreibung |
|-----------|-----|----------|--------------|
| `headerTextConn` | Text | `Verbindungen` | Überschrift des Widgets |
| `oidConnections` | Objekt-ID | — | JSON-Datenpunkt der Verbindung, z.B. `public-transport.0.Journeys.{id}.json` |
| `maxConnections` | Zahl (1–50) | `10` | Maximale Anzahl angezeigter Verbindungen |
| `showClockConn` | Checkbox | `aus` | Aktuelle Uhrzeit im Header anzeigen |

<img alt='Verbindungstabelle-Widget-Einstellungen' src='Pictures/widget/widget-connections-setting.png' width="30%">

### Darstellung: Schriftgröße und Farben

> **Ab Adapter-Version 1.5.0.** In älteren Versionen gab es diese Felder nicht — die Schriftgröße richtete sich allein nach der Widget-Breite.

Dieselbe Attributgruppe **„Darstellung"** wie bei der Abfahrtstafel, nur mit eigenen Feldnamen (Endung `Conn`) und zwei zusätzlichen Farben für die Spalten *Linie* und *Umstiege* — dafür ohne eigenes Feld für die Farbe des Fahrtziels, das es nur in der Abfahrtstafel gibt. Jedes Feld, das leer bleibt (bei Größen: `0`), behält den Standardwert.

| Parameter | Typ | Standard | Beschreibung |
|-----------|-----|----------|--------------|
| `fontSizeBaseConn` | Zahl (0–40) | `0` | Grundschriftgröße in px; `0` = automatisch nach Widget-Breite |
| `headerFontSizeConn` | Zahl (0–60) | `0` | Schriftgröße der Überschrift in px; `0` = folgt der Grundschrift |
| `timeFontSizeConn` | Zahl (0–60) | `0` | Schriftgröße der Zeitspalten in px (Abfahrt und Ankunft); `0` = Standard |
| `lineFontSizeConn` | Zahl (0–60) | `0` | Schriftgröße der Linienspalte in px; `0` = Standard (1,15× Grundschrift) |
| `delayFontSizeConn` | Zahl (0–60) | `0` | Schriftgröße der Verspätungsspalten in px; `0` = Standard (wie Zeile) |
| `ptHeaderColorConn` | Farbe | — | Textfarbe der Überschrift |
| `ptColHeadColorConn` | Farbe | — | Textfarbe des Spaltenkopfs |
| `ptTimeColorConn` | Farbe | — | Textfarbe der Abfahrts- und Ankunftszeit |
| `ptLineColorConn` | Farbe | — | Textfarbe der Linienspalte |
| `ptTransfersColorConn` | Farbe | — | Textfarbe der Umstiegsspalte |
| `ptPlatformColorConn` | Farbe | — | Textfarbe der Gleisspalten |
| `ptOntimeColorConn` | Farbe | — | Textfarbe bei Pünktlichkeit |
| `ptDelayedColorConn` | Farbe | — | Textfarbe bei Verspätung |

Die Farben im Verbindungsdetail-Popup (Teilstrecken, Fußwege, Hinweise) stellst du über CSS-Variablen ein, siehe [Aussehen anpassen](#aussehen-anpassen).


### Angezeigte Spalten

| Spalte | Inhalt |
|--------|--------|
| Abfahrt | Abfahrtszeit am Startbahnhof (Echtzeit) |
| Linie | Linienname der ersten Teilstrecke |
| Verspätung (Ab) | Verspätung Abfahrt in Minuten |
| Gleis Ab | Abfahrtsgleis; bei Gleisänderung hervorgehoben |
| Ankunft | Ankunftszeit am Zielbahnhof (Echtzeit) |
| Verspätung (An) | Verspätung Ankunft in Minuten |
| Gleis An | Ankunftsgleis; bei Gleisänderung hervorgehoben |
| Umstiege | Anzahl der Umstiege |
| Info | Icons für Hinweise, Warnungen und Statusmeldungen |

> Klick auf eine Tabellenzeile öffnet ein Popup mit den einzelnen Fahrtabschnitten (Legs), inklusive Zwischenstopps, Gleisinformationen und Fußwegdistanzen.

<img alt='Verbindungstabelle-Widget-Modal' src='Pictures/widget/widget-connections-modal.png' width="50%">

### Verbindungsdetail-Popup

Das Popup zeigt pro Fahrtabschnitt:
- Verkehrsmittel-Icon mit Linienname und Fahrtrichtung
- Abfahrtszeit und -gleis (inkl. Verspätung)
- Ankunftszeit und -gleis (inkl. Verspätung)
- Bei Fußwegen: Distanz in Metern

---

## Installation der Widgets in VIS

Die Widgets sind automatisch verfügbar, sobald der public-transport-Adapter installiert ist. Sie erscheinen in VIS unter dem Widget-Set **„public-transport"**.

1. VIS-Editor öffnen
2. Einen View auswählen oder neu erstellen
3. Im Widget-Bereich auf **„public-transport"** klicken
4. Das gewünschte Widget per Drag & Drop in den View ziehen
5. In den Widget-Einstellungen die Objekt-ID des JSON-Datenpunkts eintragen

---

## Objekt-IDs für die Widgets

### Abfahrtstafel

Objekt-ID des JSON-Datenpunkts für eine Station:

```
public-transport.0.Stations.{StationsID}.json
```

Beispiel: `public-transport.0.Stations.900350163.json`

### Verbindungstabelle

Objekt-ID des JSON-Datenpunkts für eine Verbindung:

```
public-transport.0.Journeys.{VerbindungsID}.json
```

Beispiel: `public-transport.0.Journeys.home_work.json`

---

## Aussehen anpassen

> **Ab Adapter-Version 1.5.0.** Ältere Fassungen hatten alle Farben und die meisten Schriftgrößen fest im Stylesheet.

Beide Widgets holen **alle** Schriftgrößen und Farben aus CSS-Variablen. Die Standardwerte stehen in `widgets/public-transport/css/style-vars.css` im Adapterverzeichnis; jede Regel nennt zusätzlich den bisherigen Festwert als Rückfallwert, es kann also nichts „verschwinden".

### Schriftgröße: Automatik oder fester Wert

Ohne eigene Angabe skaliert die Schrift **mit der Widget-Breite**: die Abfahrtstafel nimmt 2 %, die Verbindungstabelle 1,75 % der Breite — begrenzt auf **10 bis 14 px**. Das Widget breiter zu ziehen macht die Tabelle also größer, bis der obere Anschlag erreicht ist.

Reicht das nicht, trage im Feld **Schriftgröße** einen Wert in px ein. Damit ist die Automatik für dieses Widget abgeschaltet und der Wert gilt unverändert. Alle übrigen Größen sind in `em` angegeben und wachsen mit: Überschrift, Spaltenkopf, Zeit, Gleis, Linien-Symbol und die Texte im Popup.

### Einzelne Spalten

Für **Zeit**, **Linie** und **Verspätung** gibt es eigene Felder in der Gruppe „Darstellung" — als Variablen `--pt-time-size`, `--pt-line-size` und `--pt-delay-size`. In der Abfahrtstafel umfasst „Linie" dabei das Liniensymbol **und** den Zieltext; wer nur eines von beiden ändern will, nimmt `--pt-badge-size` bzw. `--pt-dest-size`. Für Gleis und Umstiege gibt es `--pt-platform-size` und `--pt-transfers-size`, alle übrigen Zellen folgen `--pt-row-size`.

In der Verbindungstabelle teilen sich Abfahrt und Ankunft eine Größe, ebenso die beiden Gleisspalten. Einzeln geht es über die Position in der Tabellenzeile:

```css
.pub-trans-conn-row > div:nth-child(4) { font-size: 1.3em; }   /* nur die Ankunft */
```

**Spaltenbreiten wachsen nicht automatisch mit.** Wird eine Spalte deutlich größer gesetzt, bricht ihr Inhalt um — dann die Breite nachziehen. Dafür gibt es je Spalte eine Variable; Spaltenkopf und Datenzeilen benutzen dieselbe, Überschrift und Inhalt bleiben also zusammen:

```css
.pub-trans-deptt-container { --pt-deptt-col-time: 90px; }
```

Die Standardwerte rechnen aus der Grundschriftgröße, zum Beispiel `calc(var(--pt-base-size) * 5.5)`. Wer dieses Mitwachsen behalten und nur den Faktor ändern will, schreibt es genauso:

```css
.pub-trans-deptt-container { --pt-deptt-col-time: calc(var(--pt-base-size) * 7); }
```

| Widget | Variablen (in Spaltenreihenfolge) |
|---|---|
| Abfahrtstafel | `--pt-deptt-col-time`, `--pt-deptt-col-line-min` (Mindestbreite der mitwachsenden Spalte), `--pt-deptt-col-delay`, `--pt-deptt-col-platform`, `--pt-deptt-col-info` |
| Verbindungen | `--pt-conn-col-dep-time`, `--pt-conn-col-line`, `--pt-conn-col-dep-delay`, `--pt-conn-col-dep-platform`, `--pt-conn-col-arr-time`, `--pt-conn-col-arr-delay`, `--pt-conn-col-arr-platform`, `--pt-conn-col-transfers`, `--pt-conn-col-info` |

Dazu gelten für beide Tabellen `--pt-grid-gap` (Abstand zwischen den Spalten), `--pt-grid-pad-x` / `--pt-grid-pad-y` (Innenabstand der Zeilen) und `--pt-colhead-pad-y` (Höhe des Spaltenkopfs).

> **Warum die Rastermaße in px rechnen und nicht in `em`:** `em` bezieht sich immer auf die Schriftgröße **des Elements**, in dem es steht. Der Spaltenkopf ist kleiner geschrieben als die Datenzeilen — in `em` wären seine Spalten deshalb schmaler, und die Überschriften würden gegenüber ihren Spalten verrutschen (bis **1.4.2** war das so: bei 14 px Grundschrift und 700 px Breite stand „Verspätung" 23 px neben seiner Spalte). Seit **1.5.0** kommen alle Rastermaße aus `--pt-base-size` und sind damit für Kopf und Zeile derselbe absolute Wert.

> **Die Schrifteinstellung in der CSS-Gruppe des VIS-Editors wirkt nicht.** Sie landet am äußeren Rahmen des Widgets, während die Tabelle ihre Größe aus `--pt-base-size` am inneren Container bezieht. Nimm das Feld „Schriftgröße" aus der Gruppe „Darstellung" oder die Variable.

> **Für Hintergrundfarben gibt es bewusst kein Feld in der Gruppe „Darstellung".** Der Hintergrund einer Tabelle besteht aus mehreren Flächen, die zusammen geändert werden müssen: die Zeilenfläche (`--pt-list-bg`), **jede zweite** Zeile (`--pt-row-alt-bg`), der Spaltenkopf (`--pt-colhead-bg`), die Zeile unter der Maus (`--pt-row-hover-bg`) und der Zeilentext (`--pt-row-color`). Wer nur eine davon setzt, bekommt ein gestreiftes Bild. `--pt-bg` (Fläche des Containers) ist dabei **ohne sichtbare Wirkung**: Überschrift und Tabellenfläche decken sie vollständig ab.

Helle Tabelle, projektweit für beide Widgets:

```css
.pub-trans-deptt-container,
.pub-trans-conn-container {
    --pt-list-bg: #f5f5f5;
    --pt-row-alt-bg: #e9e9e9;
    --pt-colhead-bg: #dcdcdc;
    --pt-row-hover-bg: #cfe3ff;
    --pt-row-color: #222222;
    --pt-colhead-color: #222222;
}
```

Dazu passen meist noch die Textfarben der Spalten (`--pt-time-color`, `--pt-line-color`, `--pt-dest-color`, `--pt-platform-color`, `--pt-delay-ontime-color`) — die haben eigene Felder in der Gruppe „Darstellung".

### Drei Wege, Werte zu ändern

| Reichweite | Weg |
|---|---|
| ein einzelnes Widget, ohne CSS | Attributgruppe **„Darstellung"** im Editor (siehe bei den Widgets oben) |
| alle public-transport-Widgets im Projekt | Variablen im Projekt-CSS bzw. in `vis-user.css` setzen |
| ein einzelnes Widget, auch für Werte ohne Editor-Feld | Variablen über die Widget-ID setzen |

Projektweit, wirkt auf beide Widgets:

```css
.pub-trans-deptt-container,
.pub-trans-conn-container {
    --pt-base-size: 20px;
    --pt-time-color: #00ccff;
}
```

Nur ein bestimmtes Widget — die `wid` steht im VIS-Editor in der Widget-Liste:

```css
#w00042 .pub-trans-deptt-container {
    --pt-header-size: 1.8em;
    --pt-row-alt-bg: #101010;
    --pt-badge-bus-bg: #005a9e;
}
```

**`!important` brauchst du dafür nicht.** Du überschreibst nur den Wert der Variablen, nicht die Regel selbst. Die Felder der Gruppe „Darstellung" setzen ihre Variablen direkt am Widget und haben deshalb Vorrang vor dem Projekt-CSS; lässt du ein Feld leer, greift wieder das CSS.

### Alle Variablen

Größen in `em` beziehen sich auf `--pt-base-size` und skalieren damit mit. Einige Variablen betreffen nur ein Widget: `--pt-transfers-*` nur die Verbindungstabelle, `--pt-dest-*` nur die Abfahrtstafel, die Teilstrecken-Variablen nur das Verbindungs-Popup. Für `--pt-line-size` gilt in der Abfahrtstafel ein anderer Standardwert — siehe die letzte Tabelle.

**Grundgerüst**

| Variable | Standardwert |
|---|---|
| `--pt-font-family` | `'Courier New', 'Lucida Console', monospace` |
| `--pt-base-size` | `14px` |
| `--pt-bg` | `#1a1a1a` |
| `--pt-border-color` | `#333` |
| `--pt-list-bg` | `#000000` |

**Kopfzeile und Uhr**

| Variable | Standardwert |
|---|---|
| `--pt-header-bg` | `linear-gradient(180deg, #2c5aa0 0%, #1e3a6e 100%)` |
| `--pt-header-color` | `#ffffff` |
| `--pt-header-size` | `1.3em` |
| `--pt-header-accent` | `#ffcc00` |
| `--pt-clock-color` | `#00ff00` |
| `--pt-clock-size` | `1.15em` |
| `--pt-grid-gap` | `calc(var(--pt-base-size) * 0.7)` |
| `--pt-grid-pad-x` | `calc(var(--pt-base-size) * 0.7)` |
| `--pt-grid-pad-y` | `calc(var(--pt-base-size) * 0.7)` |
| `--pt-colhead-pad-y` | `calc(var(--pt-base-size) * 0.6)` |

**Spaltenkopf**

| Variable | Standardwert |
|---|---|
| `--pt-colhead-bg` | `#2c2c2c` |
| `--pt-colhead-color` | `#ffcc00` |
| `--pt-colhead-size` | `0.93em` |
| `--pt-colhead-border-color` | `#444` |

**Datenzeilen**

| Variable | Standardwert |
|---|---|
| `--pt-row-color` | `#ffcc00` |
| `--pt-row-size` | `1em` |
| `--pt-row-hover-bg` | `#1a1a1a` |
| `--pt-row-alt-bg` | `#0a0a0a` |
| `--pt-row-border-color` | `#333` |

**Spalten**

| Variable | Standardwert |
|---|---|
| `--pt-time-color` | `#00ff00` |
| `--pt-time-size` | `1.15em` |
| `--pt-line-color` | `#00ff00` |
| `--pt-line-size` | `1.15em` |
| `--pt-dest-color` | `#ffffff` |
| `--pt-dest-size` | `1em` |
| `--pt-delay-size` | `1em` |
| `--pt-delay-ontime-color` | `#00ff00` |
| `--pt-delay-delayed-color` | `#ff0000` |
| `--pt-delay-cancelled-color` | `#ff0000` |
| `--pt-platform-color` | `#ffcc00` |
| `--pt-platform-size` | `1em` |
| `--pt-platform-changed-color` | `#ff0000` |
| `--pt-transfers-color` | `#ffffff` |
| `--pt-transfers-size` | `1em` |

**Linien-Symbol je Verkehrsmittel**

| Variable | Standardwert |
|---|---|
| `--pt-badge-size` | `0.85em` |
| `--pt-leg-badge-size` | `1em` |
| `--pt-badge-bg` | `#ffcc00` |
| `--pt-badge-fg` | `#000000` |
| `--pt-badge-bus-bg` | `#9d1b4c` |
| `--pt-badge-bus-fg` | `#ffffff` |
| `--pt-badge-tram-bg` | `#d4000b` |
| `--pt-badge-tram-fg` | `#ffffff` |
| `--pt-badge-subway-bg` | `#0066b3` |
| `--pt-badge-subway-fg` | `#ffffff` |
| `--pt-badge-train-bg` | `#ffffff` |
| `--pt-badge-train-fg` | `#d4000b` |
| `--pt-badge-train-border-color` | `#d4000b` |
| `--pt-badge-sbahn-bg` | `#006e34` |
| `--pt-badge-sbahn-fg` | `#ffffff` |
| `--pt-badge-walk-bg` | `#888888` |
| `--pt-badge-walk-fg` | `#ffffff` |

**Popup**

| Variable | Standardwert |
|---|---|
| `--pt-overlay-bg` | `rgba(0, 0, 0, 0.8)` |
| `--pt-modal-bg` | `#1a1a1a` |
| `--pt-modal-header-size` | `1.3em` |
| `--pt-modal-close-size` | `2em` |

**Hinweise (Remarks)**

| Variable | Standardwert |
|---|---|
| `--pt-remark-color` | `#dddddd` |
| `--pt-remark-size` | `0.93em` |
| `--pt-warning-bg` | `rgba(204, 0, 0, 0.2)` |
| `--pt-warning-accent` | `#cc0000` |
| `--pt-hint-bg` | `rgba(255, 204, 0, 0.1)` |
| `--pt-hint-accent` | `#ffcc00` |
| `--pt-status-bg` | `rgba(0, 102, 179, 0.15)` |
| `--pt-status-accent` | `#0066b3` |
| `--pt-icon-warning-bg` | `#cc0000` |
| `--pt-icon-warning-fg` | `#ffffff` |
| `--pt-icon-hint-bg` | `#ffcc00` |
| `--pt-icon-hint-fg` | `#000000` |
| `--pt-icon-status-bg` | `#0066b3` |
| `--pt-icon-status-fg` | `#ffffff` |

**Teilstrecken im Verbindungs-Popup**

| Variable | Standardwert |
|---|---|
| `--pt-leg-bg` | `#0a0a0a` |
| `--pt-leg-border-color` | `#333` |
| `--pt-leg-direction-color` | `#ffcc00` |
| `--pt-leg-direction-size` | `1.15em` |
| `--pt-leg-detail-color` | `#ffffff` |
| `--pt-leg-detail-size` | `1em` |
| `--pt-leg-label-color` | `#ffcc00` |
| `--pt-leg-walking-bg` | `#151515` |
| `--pt-walking-color` | `#888888` |

**Sonstiges**

| Variable | Standardwert |
|---|---|
| `--pt-nodata-color` | `#888` |
| `--pt-nodata-size` | `1.15em` |
| `--pt-loading-color` | `#ffcc00` |
| `--pt-loading-size` | `1em` |
| `--pt-scrollbar-track` | `#1a1a1a` |
| `--pt-scrollbar-thumb` | `#444` |
| `--pt-scrollbar-thumb-hover` | `#a2a2a2` |
| `--pt-link-color` | `#00ccff` |
| `--pt-link-hover-color` | `#ffcc00` |
| `--pt-link-visited-color` | `#0099cc` |

**Nur Abfahrtstafel: Spaltenbreiten und abweichender Standard**

| Variable | Standardwert |
|---|---|
| `--pt-line-size` | `1em` |
| `--pt-deptt-col-time` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-deptt-col-line-min` | `calc(var(--pt-base-size) * 10)` |
| `--pt-deptt-col-delay` | `calc(var(--pt-base-size) * 7)` |
| `--pt-deptt-col-platform` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-deptt-col-info` | `calc(var(--pt-base-size) * 9)` |

**Nur Verbindungstabelle: Spaltenbreiten**

| Variable | Standardwert |
|---|---|
| `--pt-conn-col-dep-time` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-conn-col-line` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-conn-col-dep-delay` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-conn-col-dep-platform` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-conn-col-arr-time` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-conn-col-arr-delay` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-conn-col-arr-platform` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-conn-col-transfers` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-conn-col-info` | `calc(var(--pt-base-size) * 3.5)` |

---

## Diagnose-Ausgaben einschalten

> **Ab Adapter-Version 1.1.0.** In älteren Versionen protokollieren die Widgets ununterbrochen in die Browser-Konsole; einen Schalter dafür gibt es dort nicht.

Beide Widgets können ausführlich protokollieren, was sie tun — insbesondere, **warum eine Abfahrt angezeigt oder ausgeblendet wird**. Diese Ausgaben sind normalerweise **abgeschaltet**, damit die Browser-Konsole im Betrieb ruhig bleibt: Die Tafel wird bei jeder Aktualisierung neu aufgebaut, das wären sonst dauerhaft Dutzende Zeilen.

**So schaltest du sie ein:**

1. Die VIS-Ansicht mit dem Widget im Browser öffnen.
2. Entwicklerwerkzeuge öffnen — **F12** (Chrome, Edge, Firefox) bzw. ⌥⌘I (Safari, muss vorher in den Einstellungen freigeschaltet werden).
3. Auf den Reiter **Konsole** wechseln, folgende Zeile eintippen und mit Enter bestätigen:

   ```js
   publicTransportDebug = true
   ```

4. **Die Seite neu laden** (F5). Ab jetzt erscheinen die Diagnosezeilen.

**Wieder ausschalten:** dieselbe Zeile mit `false` eingeben und neu laden. Die Einstellung gilt ohnehin nur für den aktuellen Tab und ist nach dem Schließen weg.

> **Hinweis:** Echte Fehlermeldungen (rot) erscheinen **immer**, auch bei ausgeschalteter Diagnose. Wenn dort etwas steht, ist es also in jedem Fall relevant.

Gleich beim Laden schreibt jedes Widget seine eigene Version in die Konsole, etwa:

```
Version public-transportDepTt: 0.0.11
Version public-transportConnections: 0.0.16
```

Diese Zeilen erscheinen **immer** und sind unabhängig von der Adapter-Version. Bitte gib sie bei einer Fehlermeldung mit an — daran ist erkennbar, welcher Stand des Widgets tatsächlich im Browser läuft. Das ist nicht selbstverständlich: VIS hält Widget-Dateien mitunter hartnäckig im Cache, sodass nach einem Adapter-Update noch die alte Fassung ausgeliefert wird. Passt die Version nicht zur erwarteten, hilft ein erzwungenes Neuladen mit **Strg+F5** (macOS: ⇧⌘R).

### Was in den Ausgaben steht

Die Zeilen sind mit `[DepTt]` (Abfahrtstafel) bzw. `[Connections]` (Verbindungstabelle) gekennzeichnet; der Produktfilter meldet sich als `[DepTt Filter]`. Je Abfahrt wird ausgewiesen:

| Angabe | Bedeutung |
|---|---|
| `roh` | Produktname, wie ihn der Verkehrsverbund liefert (z. B. `regional-express`) |
| `Config-Schlüssel` | derselbe Name in der Schreibweise der Adapter-Konfiguration (`regionalExpress`) |
| `Config-Wert` | was in der Stationskonfiguration steht: `true`, `false` — oder `KEIN SOLCHER SCHLÜSSEL` |
| `angezeigt` | ob die Abfahrt in der Tafel landet |

### Wenn Abfahrten fehlen

Steht bei einer Abfahrt **`KEIN SOLCHER SCHLÜSSEL`**, dann kennt die Stationskonfiguration das gemeldete Verkehrsmittel nicht — die Abfahrt verschwindet, **ohne dass du sie je abgewählt hast**. Das ist immer ein Fehler im Adapter und keine Einstellungssache.

In diesem Fall erscheint zusätzlich eine gelbe Warnung, die alle betroffenen Produkte und die bekannten Schlüssel auflistet. Sie wird **auch ohne eingeschaltete Diagnose** angezeigt. Bitte diese Warnung im Wortlaut in ein [Issue](https://github.com/tt-tom17/ioBroker.public-transport/issues) kopieren — sie enthält bereits alles, was zur Behebung nötig ist: das gemeldete Produkt, die Anzahl der betroffenen Fahrten und die Liste der erwarteten Schlüssel.

Sind dagegen alle Werte `false`, ist es schlicht die Konfiguration: Die betreffenden Verkehrsmittel sind bei dieser Station abgewählt (siehe [Abfahrten konfigurieren](Abfahrten)).

---

## Weiterführende Links

- [Abfahrten konfigurieren](Abfahrten)
- [Verbindungen konfigurieren](Verbindungen)
- [Datenpunkte-Referenz](Datenpunkte)
