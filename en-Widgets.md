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

### Appearance: Font Size and Colours

> **From adapter version 1.5.0.** Earlier versions did not have these fields — the font size depended solely on the widget width.

The **"Appearance"** attribute group in the VIS editor changes font size and colours without writing any CSS. Every field left empty (or `0` for sizes) keeps the default value.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fontSizeBase` | Number (0–40) | `0` | Base font size in px; `0` = automatic, derived from the widget width |
| `headerFontSize` | Number (0–60) | `0` | Headline font size in px; `0` = follows the base font size |
| `timeFontSize` | Number (0–60) | `0` | Font size of the time column in px; `0` = standard (1.15× the base size) |
| `lineFontSize` | Number (0–60) | `0` | Font size of the line/destination column in px (badge and destination together); `0` = standard |
| `delayFontSize` | Number (0–60) | `0` | Font size of the delay column in px; `0` = standard (same as the row) |
| `ptHeaderColor` | Colour | — | Headline text colour |
| `ptColHeadColor` | Colour | — | Column header text colour |
| `ptTimeColor` | Colour | — | Departure time colour |
| `ptDestColor` | Colour | — | Destination colour |
| `ptPlatformColor` | Colour | — | Platform colour |
| `ptOntimeColor` | Colour | — | Colour when on time |
| `ptDelayedColor` | Colour | — | Colour when delayed |

Everything else — line badges per mode of transport, the remark popup, links, scrollbars — can be set through CSS variables, see [Customising the appearance](#customising-the-appearance).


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

### Appearance: Font Size and Colours

> **From adapter version 1.5.0.** Earlier versions did not have these fields — the font size depended solely on the widget width.

The same **"Appearance"** attribute group as for the departure table, just with its own field names (suffix `Conn`) and two extra colours for the *Line* and *Transfers* columns — but without a field for the destination colour, which only exists in the departure table. Every field left empty (or `0` for sizes) keeps the default value.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fontSizeBaseConn` | Number (0–40) | `0` | Base font size in px; `0` = automatic, derived from the widget width |
| `headerFontSizeConn` | Number (0–60) | `0` | Headline font size in px; `0` = follows the base font size |
| `timeFontSizeConn` | Number (0–60) | `0` | Font size of the time columns in px (departure and arrival); `0` = standard |
| `lineFontSizeConn` | Number (0–60) | `0` | Font size of the line column in px; `0` = standard (1.15× the base size) |
| `delayFontSizeConn` | Number (0–60) | `0` | Font size of the delay columns in px; `0` = standard (same as the row) |
| `ptHeaderColorConn` | Colour | — | Headline text colour |
| `ptColHeadColorConn` | Colour | — | Column header text colour |
| `ptTimeColorConn` | Colour | — | Colour of the departure and arrival times |
| `ptLineColorConn` | Colour | — | Colour of the line column |
| `ptTransfersColorConn` | Colour | — | Colour of the transfers column |
| `ptPlatformColorConn` | Colour | — | Colour of the platform columns |
| `ptOntimeColorConn` | Colour | — | Colour when on time |
| `ptDelayedColorConn` | Colour | — | Colour when delayed |

The colours inside the journey detail popup (legs, walking sections, remarks) are set through CSS variables, see [Customising the appearance](#customising-the-appearance).


### Displayed Columns

| Column | Content |
|--------|---------|
| Departure | Departure time at the origin stop (real-time) |
| Line | Line name of the first leg |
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

## Customising the Appearance

> **From adapter version 1.5.0.** Earlier versions had all colours and most font sizes hard-coded in the stylesheet.

Both widgets take **all** font sizes and colours from CSS variables. The defaults live in `widgets/public-transport/css/style-vars.css` inside the adapter directory; every rule also names the previous fixed value as a fallback, so nothing can disappear.

### Font Size: Automatic or Fixed

Without any setting the font scales **with the widget width**: the departure table uses 2 %, the journey table 1.75 % of the width — capped at **10 to 14 px**. Making the widget wider therefore makes the table bigger, up to that cap.

If that is not enough, enter a value in px in the **Font size** field. This turns the automatic scaling off for that widget and the value is used as it is. All other sizes are given in `em` and scale along: headline, column header, time, platform, line badge and the texts in the popup.

### Individual Columns

**Time**, **Line** and **Delay** have their own fields in the "Appearance" group — as variables `--pt-time-size`, `--pt-line-size` and `--pt-delay-size`. In the departure table "Line" covers the line badge **and** the destination text; to change only one of them use `--pt-badge-size` or `--pt-dest-size`. Platform and transfers have `--pt-platform-size` and `--pt-transfers-size`, every other cell follows `--pt-row-size`.

In the journey table departure and arrival share one size, and so do the two platform columns. To change one of them only, address its position in the row:

```css
.pub-trans-conn-row > div:nth-child(4) { font-size: 1.3em; }   /* the arrival only */
```

**Column widths do not grow along.** If you make a column noticeably bigger, its content wraps — so adjust its width as well. Every column has its own variable, and the column header uses the same one as the data rows, so heading and content stay together:

```css
.pub-trans-deptt-container { --pt-deptt-col-time: 90px; }
```

The defaults are computed from the base font size, for example `calc(var(--pt-base-size) * 5.5)`. To keep that scaling and only change the factor, write it the same way:

```css
.pub-trans-deptt-container { --pt-deptt-col-time: calc(var(--pt-base-size) * 7); }
```

| Widget | Variables (in column order) |
|---|---|
| Departure table | `--pt-deptt-col-time`, `--pt-deptt-col-line-min` (minimum width of the flexible column), `--pt-deptt-col-delay`, `--pt-deptt-col-platform`, `--pt-deptt-col-info` |
| Journeys | `--pt-conn-col-dep-time`, `--pt-conn-col-line`, `--pt-conn-col-dep-delay`, `--pt-conn-col-dep-platform`, `--pt-conn-col-arr-time`, `--pt-conn-col-arr-delay`, `--pt-conn-col-arr-platform`, `--pt-conn-col-transfers`, `--pt-conn-col-info` |

Both tables additionally use `--pt-grid-gap` (space between the columns), `--pt-grid-pad-x` / `--pt-grid-pad-y` (inner spacing of the rows) and `--pt-colhead-pad-y` (height of the column header).

> **Why the grid is computed in px and not in `em`:** `em` always refers to the font size of the element it appears in. The column header is set smaller than the data rows — in `em` its columns would therefore be narrower, and the headings would end up offset from their columns (which is what happened up to **1.4.2**: at a 14 px base font and 700 px width, "Verspätung" stood 23 px beside its column). Since **1.5.0** all grid measures come from `--pt-base-size` and are thus the same absolute value for header and rows.

> **The font setting in the CSS group of the VIS editor has no effect.** It is applied to the outer widget frame, while the table takes its size from `--pt-base-size` on the inner container. Use the "Font size" field of the "Appearance" group, or the variable.

> **There is deliberately no field for background colours in the "Appearance" group.** The background of a table is made up of several surfaces that have to be changed together: the row area (`--pt-list-bg`), **every second** row (`--pt-row-alt-bg`), the column header (`--pt-colhead-bg`), the row under the mouse (`--pt-row-hover-bg`) and the row text (`--pt-row-color`). Setting only one of them leaves you with a striped table. `--pt-bg` (the container area) has **no visible effect** at all: the headline and the table area cover it completely.

A light table, project-wide for both widgets:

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

You will usually want to adjust the column text colours as well (`--pt-time-color`, `--pt-line-color`, `--pt-dest-color`, `--pt-platform-color`, `--pt-delay-ontime-color`) — those do have their own fields in the "Appearance" group.

### Three Ways to Change a Value

| Scope | How |
|---|---|
| a single widget, without CSS | the **"Appearance"** attribute group in the editor (see the widgets above) |
| all public-transport widgets in the project | set the variables in the project CSS or in `vis-user.css` |
| a single widget, including values without an editor field | set the variables through the widget ID |

Project-wide, affects both widgets:

```css
.pub-trans-deptt-container,
.pub-trans-conn-container {
    --pt-base-size: 20px;
    --pt-time-color: #00ccff;
}
```

One particular widget only — the `wid` is shown in the widget list of the VIS editor:

```css
#w00042 .pub-trans-deptt-container {
    --pt-header-size: 1.8em;
    --pt-row-alt-bg: #101010;
    --pt-badge-bus-bg: #005a9e;
}
```

**You do not need `!important` for this.** You only override the value of a variable, not the rule itself. The fields of the "Appearance" group set their variables directly on the widget and therefore win over the project CSS; leave a field empty and the CSS applies again.

### All Variables

Sizes in `em` refer to `--pt-base-size` and scale with it. Some variables concern one widget only: `--pt-transfers-*` the journey table, `--pt-dest-*` the departure table, and the leg variables the journey popup. For `--pt-line-size` the departure table uses a different default — see the last table.

**Basics**

| Variable | Default |
|---|---|
| `--pt-font-family` | `'Courier New', 'Lucida Console', monospace` |
| `--pt-base-size` | `14px` |
| `--pt-bg` | `#1a1a1a` |
| `--pt-border-color` | `#333` |
| `--pt-list-bg` | `#000000` |

**Headline and clock**

| Variable | Default |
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

**Column header**

| Variable | Default |
|---|---|
| `--pt-colhead-bg` | `#2c2c2c` |
| `--pt-colhead-color` | `#ffcc00` |
| `--pt-colhead-size` | `0.93em` |
| `--pt-colhead-border-color` | `#444` |

**Table rows**

| Variable | Default |
|---|---|
| `--pt-row-color` | `#ffcc00` |
| `--pt-row-size` | `1em` |
| `--pt-row-hover-bg` | `#1a1a1a` |
| `--pt-row-alt-bg` | `#0a0a0a` |
| `--pt-row-border-color` | `#333` |

**Columns**

| Variable | Default |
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

**Line badge per mode of transport**

| Variable | Default |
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

| Variable | Default |
|---|---|
| `--pt-overlay-bg` | `rgba(0, 0, 0, 0.8)` |
| `--pt-modal-bg` | `#1a1a1a` |
| `--pt-modal-header-size` | `1.3em` |
| `--pt-modal-close-size` | `2em` |

**Remarks**

| Variable | Default |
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

**Legs in the connection popup**

| Variable | Default |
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

**Miscellaneous**

| Variable | Default |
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

**Departure table only: column widths and one different default**

| Variable | Default |
|---|---|
| `--pt-line-size` | `1em` |
| `--pt-deptt-col-time` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-deptt-col-line-min` | `calc(var(--pt-base-size) * 10)` |
| `--pt-deptt-col-delay` | `calc(var(--pt-base-size) * 7)` |
| `--pt-deptt-col-platform` | `calc(var(--pt-base-size) * 5.5)` |
| `--pt-deptt-col-info` | `calc(var(--pt-base-size) * 9)` |

**Journey table only: column widths**

| Variable | Default |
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
Version public-transportDepTt: 0.0.11
Version public-transportConnections: 0.0.16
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
