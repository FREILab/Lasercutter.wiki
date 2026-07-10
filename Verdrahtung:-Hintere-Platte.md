# Verdrahtung — Hintere Platte (Präfix `Y`)

> Heimatdatei aller `Y…`-Klemmen. Konventionen & Legende: [Verdrahtungsplan](Verdrahtungsplan.md#1-konventionen-kanonisch-für-alle-plattendateien).
> Rolle: **Schnittstelle nach außen** — geschaltete 230V-Ausgänge zu Chiller/Kompressor/Lüfter,
> Filterturm-Bus, Chiller-Alarm, Air-Assist-Ventil.

## Geräte / externe Endpunkte

| Gerät | Rolle |
| :--- | :--- |
| ACH / AVENT / AKOMP | 230V-Ausgangsklemmen (Chiller / Lüfter / Kompressor) |
| ACHSIG | Chiller-Alarm-Eingang (in WP-Kette) |
| AFTS | Filterturm-Anschluss (24V + RS485) |
| AAIRV | Air-Assist-Ventil-Ausgang (24V) |
| *(extern)* Chiller, Kompressor, Lüfter, Filterturm-Slave (ESP32-S3-RS485-CAN), Ventil | Feldgeräte |

Die **ABB-Schütze stehen auf der [Main-Platte](Verdrahtung:-Main-Platte.md)**; hier landen nur ihre geschalteten Ausgänge.

---

## Y1 — 230V geschaltet, Ausgänge (von Main-Platte)

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Y1:1 | L Kompressor | schwarz | ← Main `X1:5` | → Kompressor:L | W-KOMP | ✅ |
| Y1:2 | N Kompressor | blau | ← Main `X1:6` | → Kompressor:N | W-KOMP | ✅ |
| Y1:3 | L Ventilation | schwarz | ← Main `X1:7` | → Lüfter:L | W-VENT | ✅ |
| Y1:4 | N Ventilation | blau | ← Main `X1:8` | → Lüfter:N | W-VENT | ✅ |
| Y1:5 | L Chiller | schwarz | ← Main `X1:9` | → Chiller:L | W-CH | ✅ |
| Y1:6 | N Chiller | blau | ← Main `X1:10` | → Chiller:N | W-CH | ✅ |

## Y2 — Filterturm-Bus & Chiller-Alarm

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Y2:1 | 24V+ | rot | ← Main `X4:1` | → Filterturm-Slave:VCC | W-FT | ✅ |
| Y2:2 | 0V | grau | ← Main `X4:2` | → Filterturm-Slave:GND | W-FT | ✅ |
| Y2:3 | RS485 A | orange | ← Main `X8:1` | → Filterturm-Slave:A | W-FT | ✅ |
| Y2:4 | RS485 B | orange | ← Main `X8:2` | → Filterturm-Slave:B | W-FT | ✅ |
| Y2:5 | Chiller-Alarm COM | gelb | ← Main (Water_Flow_Relais:NO1) | → Chiller:Alarm-A | W-CH | ✅ |
| Y2:6 | Chiller-Alarm NC | gelb | → Main (Laser PSU:GND) | → Chiller:Alarm-B | W-CH | ✅ |

> Chiller-Alarm ist Reihenglied der WP-Kette (siehe [Main `X6`](Verdrahtung:-Main-Platte.md#x6--safety-wp-kette-laser-psu)).

## Y3 — Air-Assist-Ventil (24V)

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Y3:1 | Ventil + | rot | ← Main `X3:3` | → Ventil:+ | W-VENT24 | 🔧 |
| Y3:2 | Ventil − | grau | ← Main `X3:2` (0V A) | → Ventil:− | W-VENT24 | ✅ |

---

## Externe Feldgeräte (Referenzen)

| Gerät | Anschluss | Herkunft |
| :--- | :--- | :--- |
| Kompressor | L/N | `Y1:1/2` |
| Lüfter (Filterturm) | L/N | `Y1:3/4` |
| Chiller | L/N + Alarm | `Y1:5/6`, `Y2:5/6` |
| Filterturm-Slave | 24V + RS485 | `Y2:1–4` |
| Drucksensor 1 / 2 | **I2C lokal** am Filterturm-Slave (kein Feldkabel zum Schrank) | 🛒 Typ offen |
| Ventil (Air-Assist) | 24V | `Y3:1/2` |

## Offene Punkte (Hintere Platte)
- Air-Assist: Master-Relaisausgang für Ventil `+` festlegen (🔧, betrifft Main `X3:3`).
- Drucksensoren Filterturm: I2C-Typ wählen (Differenzdruck, Messbereich) (🛒5).
- PE der externen 230V-Geräte an Power `P0` führen (🔧7).
