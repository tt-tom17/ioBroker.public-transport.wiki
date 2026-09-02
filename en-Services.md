# Transport Services

The adapter supports five different transport service backends, selected via the profile dropdown in [Configuration](en-Configuration). All services implement the same internal interface and provide the same datapoints.

---

## Overview

| Service | Profile selection | npm package | Region |
|---------|------------------|-------------|--------|
| HAFAS – VBB | `hafas:vbb` | `hafas-client` | Berlin/Brandenburg |
| HAFAS – ÖBB | `hafas:oebb` | `hafas-client` | Austria |
| HAFAS – VBN | `hafas:vbn` | `hafas-client` | Bremen/Lower Saxony |
| HAFAS – RMV | `hafas:rmv` | `hafas-client` | Rhine-Main/Mainz |
| HAFAS – VMT | `hafas:vmt` | `hafas-client` | Thuringia |
| Deutsche Bahn (Vendo) — **currently disabled** | `vendo:db` | `db-vendo-client` | Germany |
| MOTIS/Transitous | `motis:compat` | `@motis-project/motis-fptf-client` | Germany & Europe |
| EFA – VRR | `efa:vrr` | — (built-in client) | Rhine-Ruhr |
| TRIAS – MobiData BW | `trias:bw` | — (built-in client) | Baden-Württemberg |

---

## HAFAS (`hafas:vbb`, `hafas:oebb`, `hafas:vbn`, `hafas:rmv`, `hafas:vmt`)

[HAFAS](https://www.hacon.de/en/portfolio/hafas/) is the widely-used timetable information system of many European transport associations. The adapter uses the open-source [`hafas-client`](https://github.com/public-transport/hafas-client) package, which provides HAFAS profiles for numerous operators.

The adapter includes five pre-configured profiles:

### VBB – Verkehrsverbund Berlin-Brandenburg (`hafas:vbb`)

Covers public transport in Berlin and Brandenburg (S-Bahn, U-Bahn, tram, bus, ferry, regional/express rail).

**Available products:** suburban, subway, tram, bus, ferry, express, regional

### ÖBB – Austrian Federal Railways (`hafas:oebb`)

Covers public transport in Austria (ICE/Railjet, IC/EC, Interregio, regional trains, S-Bahn, bus, ferry, subway, tram, on-call services).

**Available products:** nationalExpress, national, interregional, regional, suburban, bus, ferry, subway, tram, onCall

### VBN – Verkehrsverbund Bremen/Niedersachsen (`hafas:vbn`)

Covers public transport in Bremen and Lower Saxony.

**Available products:** expressTrain, nationalTrain, localTrain, suburban, bus, watercraft, subway, tram, dialARide

### RMV – Rhein-Main-Verkehrsverbund (`hafas:rmv`)

Covers public transport in the Rhine-Main region (Frankfurt, Wiesbaden, Mainz, Hesse).

**Available products:** expressTrain, longDistanceTrain, regionaTrain, sBahn, uBahn, tram, bus, watercraft, ast, cableCar

> **Note:** RMV uses its own product IDs (`s-bahn`, `u-bahn`, `long-distance-train`, `regiona-train`, `cable-car`) instead of the ones known from VBB/ÖBB. The adapter maps them to the camelCase keys above — `regionaTrain` is not a typo but matches the HAFAS product ID `regiona-train`.

### VMT – Verkehrsverbund Mittelthüringen (`hafas:vmt`)

Covers public transport in Thuringia.

**Available products:** longDistanceTrain, regionalTrain, tram, bus

### Throttling

All HAFAS clients are initialised with throttling enabled (`withThrottling`) to limit the rate of API requests and avoid being blocked by the service.

### Client Name

The client name is used in the HTTP User-Agent of API requests. It is composed of:
```
{clientName}-{random number 0–1000}
```
The `clientName` can optionally be configured in [Settings](en-Configuration#settings). Default: `iobroker-public-transport`.

---

## Deutsche Bahn – Vendo (`vendo:db`) — currently disabled

> **This profile has been disabled since adapter version 0.10.0 and cannot be selected in the profile dropdown.** Deutsche Bahn's db-vendo endpoint answers the adapter's requests with `OPS_BLOCKED` (server-side block), so no data arrives any more. The implementation stays in the adapter; the profile will be re-enabled once the API is usable again. Until then, `motis:compat` (Transitous) is the alternative for Germany-wide queries.

For Deutsche Bahn long-distance services, the adapter uses the [`db-vendo-client`](https://github.com/public-transport/db-vendo-client) package. This communicates with the DB Vendo system (official DB API) and covers the entire Deutsche Bahn network.

**Profile:** `db` (from `db-vendo-client/p/db`)

**Available products:** nationalExpress, national, regionalExpress, regional, suburban, bus, ferry, subway, tram, taxi

> **Note:** The `vendo:db` profile is specifically optimised for the DB network and used to provide more detailed platform information than HAFAS — but it cannot be used while the block is in place.

### Throttling

This client is also initialised with throttling enabled.

---

## MOTIS / Transitous (`motis:compat`)

[Transitous](https://transitous.org/) is a community-operated, open-source project for international timetable information based on the [MOTIS](https://motis-project.de/) server. The adapter uses the [`@motis-project/motis-fptf-client`](https://github.com/motis-project/motis-fptf-client) package with the `compat` profile.

**Special feature:** `enrichStations` is disabled to avoid automatically loading the DB stop database.

This client is also initialised with throttling enabled (`withThrottling`) to limit the rate of API requests.

**Available products:** nationalExpress, national, regionalExpress, regional, suburban, bus, ferry, subway, tram

> **Note:** Transitous is a community service. Availability and data quality may vary by region. Within the covered transport associations and in Austria, the dedicated HAFAS profiles generally provide more reliable results. Since `vendo:db` is currently disabled, `motis:compat` is the only Germany-wide option.

---

## EFA – VRR (`efa:vrr`)

EFA (*Elektronische Fahrplanauskunft*) is the journey planning system by Mentz, used by many German transport associations. Unlike HAFAS, Vendo and MOTIS there is no ready-made npm package in the hafas-client format — the adapter talks to the interface directly and converts the responses internally into the same format as the other services.

**Network:** Verkehrsverbund Rhein-Ruhr (VRR) — one of Germany's largest transport associations, covering the Ruhr area, Düsseldorf and the Lower Rhine.

**Available products:** national, regional, suburban, subway, tram, bus, ferry, cableCar

> **Note:** The interface address is **not configurable** — it is a fixed part of the selected network. The reason is the terms of use: The VRR grants access to its interface under conditions (see [Data Sources and Attribution](#data-sources-and-attribution)) which the adapter fulfils on behalf of its users. A freely enterable third-party server would undermine that agreement. Additional EFA networks therefore arrive with an adapter update, not through a setting.

### Differences from the other services

- **Footpaths** between two transfers are delivered by EFA as a separate leg — the adapter detects and marks them.
- **Product filters** are applied by the adapter after fetching, because the associations implement server-side filtering differently. The result is the same, only slightly more data is retrieved.
- **Night lines** occasionally report a scheduled departure at 00:00 with an actual time hours later. The adapter therefore sorts departures by the actual time; the displayed values remain exactly those of the association.

---

## TRIAS – MobiData BW (`trias:bw`)

TRIAS (*Travellers Realtime Information and Advisory Standard*, VDV specification 431-2) is an XML standard several German transport authorities use to publish their journey planning data. As with EFA there is no ready-made npm package in the hafas-client format — the adapter talks to the interface directly and converts the responses internally into the same format as the other services.

**Network:** MobiData BW, run by the [Nahverkehrsgesellschaft Baden-Württemberg (NVBW)](https://www.nvbw.de) — a state-wide service covering all of Baden-Württemberg, including VVS (Stuttgart), KVV (Karlsruhe), naldo and DING.

**Available products:** national, regional, suburban, subway, tram, bus, ferry, cableCar

### ⚠️ Your own access key is required

Unlike every other service this backend needs a **personal access key** (`RequestorRef`). MobiData BW issues it per user; a shared key shipped with the adapter is not permitted there. Other TRIAS providers may handle this differently.

How to obtain one for MobiData BW:

1. Send an informal e-mail to **mobidata-bw@nvbw.de**
2. State your full name, your address, a contact e-mail address and a short description of what you intend to do with the data
3. Enter the key you receive in the [settings](en-Configuration) under **"TRIAS access key"**

The key is stored encrypted in the instance configuration and appears masked even in the debug log. **Without a key the adapter deliberately refuses to start** — the server would answer every request with HTTP 403, and noticing that only at the first poll would be unnecessarily late.

### Differences from the other services

- **Product filters and the time window** are sent with the request, unlike in the EFA backend. Both limits are soft on the server side, so the adapter filters the result again afterwards.
- **Footpaths** are delivered as separate legs, including the walk to the first and from the last stop. The adapter takes over their times and the distance in metres.
- **Transfers** are not a leg of their own but follow from consecutive rides; the number comes from the `Interchanges` field of the journey.
- **Journeys that have already departed** are part of the answer as well, even for a request starting "now". The adapter drops them before cutting the list to the requested count.
- **There is no empty answer:** if nothing runs within the time window, TRIAS reports an error code instead of an empty list. The adapter treats this as an empty result and writes an info line to the log — at night, or at a stop with little service, this is normal and not a defect.

---

## Data Sources and Attribution

The adapter does not hold any timetable data of its own — it queries the interface of whichever network is configured. The terms of use of the respective operator apply.

<a href="https://www.vrr.de"><img src="vrr-logo.svg" alt="Verkehrsverbund Rhein-Ruhr" height="70" align="left" hspace="12"></a>

**EFA – VRR:** Timetable data for the Rhine-Ruhr region is provided by the [Verkehrsverbund Rhein-Ruhr (VRR)](https://www.vrr.de) through its Open Service API. The VRR asks applications using this interface to link to www.vrr.de and to display its logo — the adapter therefore shows both in the instance settings.

<br clear="left">

**TRIAS – MobiData BW:** Timetable data for Baden-Württemberg is provided by the [Nahverkehrsgesellschaft Baden-Württemberg (NVBW)](https://www.nvbw.de) via MobiData BW. The NVBW asks applications to credit the source as "Daten der NVBW" with a link to its website — the adapter shows both in the instance settings. Unlike the VRR, no logo is required.

---

## Choosing the Right Service

| Use case | Recommendation |
|----------|----------------|
| Berlin/Brandenburg (incl. S-Bahn/U-Bahn/Tram) | `hafas:vbb` |
| Austria (ÖBB, Wiener Linien, etc.) | `hafas:oebb` |
| Bremen and Lower Saxony | `hafas:vbn` |
| Rhine-Main region (Frankfurt, Wiesbaden, Mainz) | `hafas:rmv` |
| Thuringia | `hafas:vmt` |
| Germany-wide long-distance (ICE/IC/RE/RB) | `motis:compat` — `vendo:db` is currently disabled |
| Rhine-Ruhr (Ruhr area, Düsseldorf, Lower Rhine) | `efa:vrr` |
| Baden-Württemberg (Stuttgart, Karlsruhe, Freiburg …) | `trias:bw` — access key required |
| Germany & Europe / other countries | `motis:compat` |

---

## Related Pages

- [Configuration](en-Configuration) — Select service and profile
- [Departures](en-Departures) — Available products per profile
- [Datapoints](en-Datapoints) — What data the adapter stores

---

[Home](en-Home)
