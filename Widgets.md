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

### Angezeigte Spalten

| Spalte | Inhalt |
|--------|--------|
| Abfahrt | Abfahrtszeit am Startbahnhof (Echtzeit) |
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
Version public-transportDepTt: 0.0.7
Version public-transportConnections: 0.0.10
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
