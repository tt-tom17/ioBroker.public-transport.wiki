# VIS Widgets

The adapter includes two ready-made widgets for [ioBroker VIS](https://github.com/ioBroker/ioBroker.vis) that display departure data and journey data directly on a dashboard. The widgets read the adapter's JSON datapoint and present the information as a clear table.

<img alt='Widget-Palette in VIS 1' src='Pictures/widget/vis1-widget-palette.png' width="30%"><img alt='Widget-Palette in VIS 2' src='Pictures/widget/vis2-widget-palette.png' width="40%">

---

## Prerequisites

- ioBroker VIS adapter (VIS 1.x or VIS 2)
- At least one configured stop or journey in the public-transport adapter

---

## Widget 1: Departure Table

**Name in VIS:** `Departure Table`
**Widget identifier:** `tplpublic-transportDepTt`
**Minimum size:** 620 × 600 px

The widget displays departures from a stop as a tabular timetable display. The JSON datapoint of the stop serves as the data source.

<img alt='Abfahrtstafel-Widget' src='Pictures/widget/widget-deptt-preview.png' width="50%">

### Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `headerText` | Text | `Abfahrten` | Widget headline |
| `oidDepartures` | Object ID | — | JSON datapoint of the stop, e.g. `public-transport.0.Stations.{id}.json` |
| `maxDepartures` | Number (1–50) | `10` | Maximum number of departures to display |
| `showClock` | Checkbox | `off` | Show current time in the header |
| `remarkHint` | Checkbox | `off` | Show hints (yellow triangle) in the info column |
| `remarkWarning` | Checkbox | `off` | Show warnings (red circle) in the info column |
| `remarkStatus` | Checkbox | `off` | Show status messages (blue circle) in the info column |
| `useFilter` | Checkbox | `off` | Apply transport mode filter from the adapter configuration |

<img alt='Abfahrtstafel-Widget-Einstellungen' src='Pictures/widget/widget-deptt-setting.png' width="30%">

### Displayed Columns

| Column | Content |
|--------|---------|
| Time | Actual departure time (real-time) |
| Line / Direction | Line name with coloured icon + direction |
| Delay | Deviation in minutes; "on time" when no delay |
| Platform | Departure platform or stop; highlighted when platform changes |
| Info | Only when remarks are enabled: icon for hint, warning, or status |

> Clicking an icon in the Info column opens a popup with the full hint text.

<img alt='Abfahrtstafel-Widget-Remarks' src='Pictures/widget/widget-deptt-remarks.png' width="30%">

### Remarks (Info Column)

When at least one of the three remark options is enabled, the Info column appears. The icons show the full text on click:

| Icon | Colour | Meaning |
|------|--------|---------|
| `!` (circle) | Red | Warning (`type: warning`) |
| `!` (triangle) | Yellow | Hint (`type: hint`) |
| `i` (circle) | Blue | Status message (`type: status`) |

---

## Widget 2: Connections Table

**Name in VIS:** `Connections Table`
**Widget identifier:** `tplpublic-transportConnections`
**Minimum size:** 800 × 600 px

The widget displays connection options between two stops as a tabular overview. The JSON datapoint of the journey serves as the data source.

<img alt='Verbindungstabelle-Widget' src='Pictures/widget/widget-connections-preview.png' width="50%" height="50%">

### Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `headerTextConn` | Text | `Verbindungen` | Widget headline |
| `oidConnections` | Object ID | — | JSON datapoint of the journey, e.g. `public-transport.0.Journeys.{id}.json` |
| `maxConnections` | Number (1–50) | `10` | Maximum number of connections to display |
| `showClockConn` | Checkbox | `off` | Show current time in the header |

<img alt='Verbindungstabelle-Widget-Einstellungen' src='Pictures/widget/widget-connections-setting.png' width="30%">

### Displayed Columns

| Column | Content |
|--------|---------|
| Departure | Departure time at the origin stop (real-time) |
| Delay (Dep) | Departure delay in minutes |
| Platform (Dep) | Departure platform; highlighted when changed |
| Arrival | Arrival time at the destination stop (real-time) |
| Delay (Arr) | Arrival delay in minutes |
| Platform (Arr) | Arrival platform; highlighted when changed |
| Transfers | Number of transfers |
| Info | Icons for hints, warnings, and status messages |

> Clicking a table row opens a popup with the individual journey legs, including intermediate stops, platform information, and walking distances.

<img alt='Verbindungstabelle-Widget-Modal' src='Pictures/widget/widget-connections-modal.png' width="50%">

### Journey Detail Popup

The popup shows per leg:
- Transport mode icon with line name and direction
- Departure time and platform (including delay)
- Arrival time and platform (including delay)
- For walking legs: distance in metres

---

## Installing the Widgets in VIS

The widgets are automatically available once the public-transport adapter is installed. They appear in VIS under the widget set **"public-transport"**.

1. Open the VIS editor
2. Select or create a view
3. In the widget panel, click **"public-transport"**
4. Drag the desired widget into the view
5. In the widget settings, enter the Object ID of the JSON datapoint

---

## Object IDs for the Widgets

### Departure Table

Object ID of the JSON datapoint for a stop:

```
public-transport.0.Stations.{StationID}.json
```

Example: `public-transport.0.Stations.900350163.json`

### Connections Table

Object ID of the JSON datapoint for a journey:

```
public-transport.0.Journeys.{JourneyID}.json
```

Example: `public-transport.0.Journeys.home_work.json`

---

## Enabling Diagnostic Output

Both widgets can log in detail what they are doing — in particular **why a departure is shown or hidden**. This output is **off by default** so that the browser console stays quiet during normal operation: the table is rebuilt on every update, which would otherwise mean dozens of lines continuously.

**How to turn it on:**

1. Open the VIS view containing the widget in your browser.
2. Open the developer tools — **F12** (Chrome, Edge, Firefox) or ⌥⌘I (Safari, needs to be enabled in the settings first).
3. Switch to the **Console** tab, type the following line and press Enter:

   ```js
   publicTransportDebug = true
   ```

4. **Reload the page** (F5). The diagnostic lines appear from now on.

**To turn it off again:** enter the same line with `false` and reload. The setting only applies to the current tab anyway and is gone once you close it.

> **Note:** Actual error messages (red) are shown **at all times**, even with diagnostics off. So if something appears there, it is relevant in any case.

On load each widget writes its own version to the console, for example:

```
Version public-transportDepTt: 0.0.7
Version public-transportConnections: 0.0.10
```

Those lines always appear and are independent of the adapter version. Please include them when reporting a problem — they show which build of the widget is actually running in the browser. That is not a given: VIS can hold on to widget files quite stubbornly, so an old version may still be served after an adapter update. If the version does not match what you expect, force a reload with **Ctrl+F5** (macOS: ⇧⌘R).

### What the output tells you

Lines are prefixed with `[DepTt]` (departure table) or `[Connections]` (connections table); the product filter reports as `[DepTt Filter]`. For each departure it states:

| Field | Meaning |
|---|---|
| `roh` | product name exactly as the transport network reports it (e.g. `regional-express`) |
| `Config-Schlüssel` | the same name in the spelling used by the adapter configuration (`regionalExpress`) |
| `Config-Wert` | what the station configuration holds: `true`, `false` — or `KEIN SOLCHER SCHLÜSSEL` (no such key) |
| `angezeigt` | whether the departure makes it into the table |

### When departures are missing

If a departure shows **`KEIN SOLCHER SCHLÜSSEL`**, the station configuration does not know the reported means of transport — the departure disappears **even though you never deselected it**. This is always a bug in the adapter, not a configuration issue.

In that case a yellow warning is shown as well, listing every affected product and the known keys. It appears **even with diagnostics turned off**. Please copy that warning verbatim into an [issue](https://github.com/tt-tom17/ioBroker.public-transport/issues) — it already contains everything needed for a fix: the reported product, how many departures are affected, and the list of expected keys.

If all values are `false` instead, it is simply the configuration: those means of transport are deselected for this station (see [Configure Departures](en-Departures)).

---

## See Also

- [Configure Departures](en-Departures)
- [Configure Journeys](en-Journeys)
- [Datapoints Reference](en-Datapoints)

---

[Home](en-Home)
