# Transportdienste

Der Adapter unterstützt fünf verschiedene Transportdienste (Backends), die über das Profil-Dropdown in der [Konfiguration](Konfiguration) ausgewählt werden. Alle Dienste implementieren dieselbe interne Schnittstelle und liefern die gleichen Datenpunkte.

---

## Übersicht

| Dienst | Profil-Auswahl | npm-Paket | Region |
|--------|---------------|-----------|--------|
| HAFAS – VBB | `hafas:vbb` | `hafas-client` | Berlin/Brandenburg |
| HAFAS – ÖBB | `hafas:oebb` | `hafas-client` | Österreich |
| HAFAS – VBN | `hafas:vbn` | `hafas-client` | Bremen/Niedersachsen |
| HAFAS – RMV | `hafas:rmv` | `hafas-client` | Rhein-Main/Mainz |
| HAFAS – VMT | `hafas:vmt` | `hafas-client` | Thüringen |
| Deutsche Bahn (Vendo) — **derzeit deaktiviert** | `vendo:db` | `db-vendo-client` | Deutschland |
| MOTIS/Transitous | `motis:compat` | `@motis-project/motis-fptf-client` | DE & Europa |
| EFA – VRR | `efa:vrr` | — (eigene Anbindung) | Rhein-Ruhr |
| TRIAS – MobiData BW | `trias:bw` | — (eigene Anbindung) | Baden-Württemberg |

---

## HAFAS (`hafas:vbb`, `hafas:oebb`, `hafas:vbn`, `hafas:rmv`, `hafas:vmt`)

[HAFAS](https://www.hacon.de/en/portfolio/hafas/) ist das weit verbreitete Fahrplanauskunftssystem vieler europäischer Verkehrsverbünde. Der Adapter nutzt das Open-Source-Paket [`hafas-client`](https://github.com/public-transport/hafas-client), das HAFAS-Profile für zahlreiche Betreiber bereitstellt.

Der Adapter enthält fünf vorkonfigurierte Profile:

### VBB – Verkehrsverbund Berlin-Brandenburg (`hafas:vbb`)

Deckt den öffentlichen Nahverkehr in Berlin und Brandenburg ab (S-Bahn, U-Bahn, Straßenbahn, Bus, Fähre, Regionalbahn/express).

**Verfügbare Verkehrsmittel:** suburban, subway, tram, bus, ferry, express, regional

### ÖBB – Österreichische Bundesbahnen (`hafas:oebb`)

Deckt den öffentlichen Verkehr in Österreich ab (ICE/Railjet, IC/EC, Interregio, Regionalzüge, S-Bahn, Bus, Fähre, U-Bahn, Straßenbahn, Rufbus).

**Verfügbare Verkehrsmittel:** nationalExpress, national, interregional, regional, suburban, bus, ferry, subway, tram, onCall

### VBN – Verkehrsverbund Bremen/Niedersachsen (`hafas:vbn`)

Deckt den öffentlichen Nahverkehr in Bremen und Niedersachsen ab.

**Verfügbare Verkehrsmittel:** expressTrain, nationalTrain, localTrain, suburban, bus, watercraft, subway, tram, dialARide

### RMV – Rhein-Main-Verkehrsverbund (`hafas:rmv`)

Deckt den öffentlichen Verkehr im Rhein-Main-Gebiet (Frankfurt, Wiesbaden, Mainz, Hessen) ab.

**Verfügbare Verkehrsmittel:** expressTrain, longDistanceTrain, regionaTrain, sBahn, uBahn, tram, bus, watercraft, ast, cableCar

> **Hinweis:** RMV verwendet eigene Produkt-IDs (`s-bahn`, `u-bahn`, `long-distance-train`, `regiona-train`, `cable-car`) statt der von VBB/ÖBB bekannten. Der Adapter bildet sie auf die camelCase-Schlüssel oben ab — `regionaTrain` ist dabei kein Tippfehler, sondern entspricht der HAFAS-Produkt-ID `regiona-train`.

### VMT – Verkehrsverbund Mittelthüringen (`hafas:vmt`)

Deckt den öffentlichen Verkehr in Thüringen ab.

**Verfügbare Verkehrsmittel:** longDistanceTrain, regionalTrain, tram, bus

### Throttling

Alle HAFAS-Clients werden mit aktiviertem Throttling (`withThrottling`) initialisiert, um die Rate der API-Anfragen zu begrenzen und eine Sperrung durch den Dienst zu vermeiden.

### Client-Name

Der Client-Name wird im HTTP-User-Agent der API-Anfragen verwendet. Er setzt sich zusammen aus:
```
{clientName}-{zufällige Zahl 0–1000}
```
Der `clientName` kann optional in den [Einstellungen](Konfiguration#einstellungen) konfiguriert werden. Standard: `iobroker-public-transport`.

---

## Deutsche Bahn – Vendo (`vendo:db`) — derzeit deaktiviert

> **Dieses Profil ist seit Adapter-Version 0.10.0 deaktiviert und im Profil-Dropdown nicht auswählbar.** Der db-vendo-Endpoint der Deutschen Bahn beantwortet die Anfragen des Adapters mit `OPS_BLOCKED` (serverseitige Sperre), es kommen also keine Daten mehr an. Die Implementierung bleibt im Adapter erhalten; sobald die API wieder nutzbar ist, wird das Profil erneut freigeschaltet. Für deutschlandweite Abfragen ist bis dahin `motis:compat` (Transitous) die Alternative.

Für den Fernverkehr der Deutschen Bahn nutzt der Adapter das Paket [`db-vendo-client`](https://github.com/public-transport/db-vendo-client). Dieses kommuniziert mit dem DB Vendo-System (offizielle DB-API) und deckt das gesamte Streckennetz der Deutschen Bahn ab.

**Profil:** `db` (aus `db-vendo-client/p/db`)

**Verfügbare Verkehrsmittel:** nationalExpress, national, regionalExpress, regional, suburban, bus, ferry, subway, tram, taxi

> **Hinweis:** Das `vendo:db`-Profil ist speziell für das DB-Netz optimiert und lieferte häufig detailliertere Gleisangaben als HAFAS — solange die Sperre besteht, lässt es sich jedoch nicht nutzen.

### Throttling

Auch dieser Client wird mit aktiviertem Throttling initialisiert.

---

## MOTIS / Transitous (`motis:compat`)

[Transitous](https://transitous.org/) ist ein community-betriebenes, Open-Source-Projekt für internationale Fahrplaninformationen basierend auf dem [MOTIS](https://motis-project.de/)-Server. Der Adapter nutzt das Paket [`@motis-project/motis-fptf-client`](https://github.com/motis-project/motis-fptf-client) mit dem `compat`-Profil.

**Besonderheit:** `enrichStations` ist deaktiviert, um das automatische Nachladen der DB-Haltestellendatenbank zu vermeiden.

Auch dieser Client wird mit aktiviertem Throttling (`withThrottling`) initialisiert, um die Rate der API-Anfragen zu begrenzen.

**Verfügbare Verkehrsmittel:** nationalExpress, national, regionalExpress, regional, suburban, bus, ferry, subway, tram

> **Hinweis:** Transitous ist ein community-Dienst. Verfügbarkeit und Datenqualität können je nach Region variieren. In den abgedeckten Verbundgebieten und in Österreich liefern die dedizierten HAFAS-Profile in der Regel zuverlässigere Ergebnisse. Da `vendo:db` derzeit deaktiviert ist, ist `motis:compat` die einzige deutschlandweite Option.

---

## EFA – VRR (`efa:vrr`)

EFA (*Elektronische Fahrplanauskunft*) ist das Auskunftssystem der Firma Mentz, das viele deutsche Verkehrsverbünde einsetzen. Anders als bei HAFAS, Vendo und MOTIS gibt es dafür kein fertiges npm-Paket im hafas-client-Format — der Adapter spricht die Schnittstelle direkt an und übersetzt die Antworten intern ins gleiche Format wie bei den übrigen Diensten.

**Verbund:** Verkehrsverbund Rhein-Ruhr (VRR) — einer der größten deutschen Verkehrsverbünde, deckt das Ruhrgebiet, Düsseldorf und den Niederrhein ab.

**Verfügbare Verkehrsmittel:** national, regional, suburban, subway, tram, bus, ferry, cableCar

> **Hinweis:** Die Adresse der Schnittstelle ist **nicht einstellbar** — sie gehört fest zum gewählten Verbund. Grund ist die Nutzungsvereinbarung: Der VRR gibt seine Schnittstelle unter Auflagen frei (s. [Datenquellen und Attribution](#datenquellen-und-attribution)), die der Adapter für seine Anwender miterfüllt. Ein frei eintragbarer Fremdserver würde dieses Einvernehmen aushebeln. Ein weiterer EFA-Verbund kommt deshalb über ein Adapter-Update hinzu, nicht über eine Einstellung.

### Besonderheiten gegenüber den anderen Diensten

- **Fußwege** zwischen zwei Umstiegen liefert EFA als eigenen Abschnitt mit — der Adapter erkennt und kennzeichnet sie.
- **Produktfilter** wirken beim EFA-Backend erst nach dem Abruf (adapterseitig), weil die Verbünde die serverseitige Filterung unterschiedlich umsetzen. Das Ergebnis ist dasselbe, es werden nur etwas mehr Daten geholt.
- **Nachtlinien** melden vereinzelt eine Soll-Abfahrt um 00:00 mit einer Ist-Zeit Stunden später. Der Adapter sortiert Abfahrten deshalb nach der tatsächlichen Zeit; die angezeigten Werte bleiben unverändert die des Verbunds.

---

## TRIAS – MobiData BW (`trias:bw`)

TRIAS (*Travellers Realtime Information and Advisory Standard*, VDV-Schrift 431-2) ist ein XML-Standard, über den mehrere deutsche Aufgabenträger ihre Fahrplanauskunft anbieten. Wie bei EFA gibt es dafür kein fertiges npm-Paket im hafas-client-Format — der Adapter spricht die Schnittstelle direkt an und übersetzt die Antworten intern ins gleiche Format wie bei den übrigen Diensten.

**Verbund:** MobiData BW der [Nahverkehrsgesellschaft Baden-Württemberg (NVBW)](https://www.nvbw.de) — eine landesweite Auskunft für ganz Baden-Württemberg, einschließlich VVS (Stuttgart), KVV (Karlsruhe), naldo und DING.

**Verfügbare Verkehrsmittel:** national, regional, suburban, subway, tram, bus, ferry, cableCar

### ⚠️ Eigener Zugangsschlüssel nötig

Anders als bei allen anderen Diensten braucht dieses Backend einen **persönlichen Zugangsschlüssel** (`RequestorRef`). MobiData BW vergibt ihn je Anwender; ein mit dem Adapter mitgelieferter Sammelschlüssel ist dort nicht zulässig. Andere TRIAS-Anbieter können das anders handhaben.

So bekommst du ihn für MobiData BW:

1. Formlose E-Mail an **mobidata-bw@nvbw.de**
2. Inhalt: vollständiger Name, Anschrift, Kontakt-E-Mail-Adresse und eine kurze Beschreibung, wofür du die Daten nutzen möchtest
3. Den zugesandten Schlüssel in den [Einstellungen](Konfiguration) unter **„TRIAS-Zugangsschlüssel"** eintragen

Der Schlüssel wird verschlüsselt in der Instanz-Konfiguration abgelegt und erscheint auch im Debug-Log nur maskiert. **Ohne Schlüssel startet der Adapter bewusst nicht** — der Server würde jede Anfrage mit HTTP 403 beantworten, und das erst beim ersten Abruf zu bemerken wäre unnötig spät.

### Besonderheiten gegenüber den anderen Diensten

- **Produktfilter und Zeitfenster** gehen bereits mit der Anfrage an den Server, anders als beim EFA-Backend. Beide Grenzen sind serverseitig weich, deshalb filtert der Adapter das Ergebnis zusätzlich nach.
- **Fußwege** liefert TRIAS als eigene Abschnitte — auch als Zu- und Abgang am Anfang oder Ende einer Verbindung. Der Adapter übernimmt Zeiten und Weglänge.
- **Umstiege** stehen nicht als eigener Abschnitt in der Antwort, sondern ergeben sich aus aufeinanderfolgenden Fahrten; die Anzahl kommt aus dem Feld `Interchanges` der Verbindung.
- **Bereits abgefahrene Verbindungen** liefert der Server mit — auch bei einer Anfrage ab „jetzt". Der Adapter sortiert sie aus, bevor er die Liste auf die gewünschte Anzahl kürzt.
- **Keine leere Antwort:** Gibt es im Zeitfenster nichts, meldet TRIAS das als Fehlercode statt mit einer leeren Liste. Der Adapter wertet das als leeres Ergebnis und schreibt eine Info-Zeile ins Log — nachts an einer schwach bedienten Haltestelle ist das der Normalfall und kein Defekt.

---

## Datenquellen und Attribution

Der Adapter hält keine eigenen Fahrplandaten vor, sondern fragt die Schnittstelle des jeweils eingestellten Verbunds ab. Es gelten die Nutzungsbedingungen des jeweiligen Betreibers.

<a href="https://www.vrr.de"><img src="vrr-logo.svg" alt="Verkehrsverbund Rhein-Ruhr" height="70" align="left" hspace="12"></a>

**EFA – VRR:** Die Fahrplandaten für das Verbundgebiet Rhein-Ruhr stammen vom [Verkehrsverbund Rhein-Ruhr (VRR)](https://www.vrr.de) und werden über dessen Open Service API bezogen. Der VRR bittet Anwendungen, die diese Schnittstelle nutzen, auf www.vrr.de zu verweisen und das Logo zu führen — der Adapter zeigt daher beides in den Instanz-Einstellungen an.

<br clear="left">

**TRIAS – MobiData BW:** Die Fahrplandaten für Baden-Württemberg stammen von der [Nahverkehrsgesellschaft Baden-Württemberg (NVBW)](https://www.nvbw.de) und werden über MobiData BW bezogen. Die NVBW bittet Anwendungen, die Quelle als „Daten der NVBW" mit einem Verweis auf ihre Webseite anzugeben — der Adapter zeigt beides in den Instanz-Einstellungen an. Ein Logo wird, anders als beim VRR, nicht verlangt.

---

## Auswahl des richtigen Dienstes

| Anwendungsfall | Empfehlung |
|---------------|------------|
| Berlin/Brandenburg (inkl. S-Bahn/U-Bahn/Tram) | `hafas:vbb` |
| Österreich (ÖBB, Wiener Linien, etc.) | `hafas:oebb` |
| Bremen und Niedersachsen | `hafas:vbn` |
| Rhein-Main-Gebiet (Frankfurt, Wiesbaden, Mainz) | `hafas:rmv` |
| Thüringen | `hafas:vmt` |
| Deutschlandweiter Fernverkehr (ICE/IC/RE/RB) | `motis:compat` — `vendo:db` ist derzeit deaktiviert |
| Rhein-Ruhr (Ruhrgebiet, Düsseldorf, Niederrhein) | `efa:vrr` |
| Baden-Württemberg (Stuttgart, Karlsruhe, Freiburg …) | `trias:bw` — Zugangsschlüssel nötig |
| DE & Europa / andere Länder | `motis:compat` |

---

## Weiterführende Seiten

- [Konfiguration](Konfiguration) — Dienst und Profil auswählen
- [Abfahrten](Abfahrten) — Verfügbare Verkehrsmittel je Profil
- [Datenpunkte](Datenpunkte) — Welche Daten der Adapter speichert
