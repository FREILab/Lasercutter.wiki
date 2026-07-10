# Verdrahtung — Laser Compartment (Präfix `L`)

> Feldseite von Röhre, Türen, Kühl-/Temp-Sensorik und Optik. Konventionen & Legende:
> [Verdrahtungsplan](Verdrahtungsplan.md#1-konventionen-kanonisch-für-alle-plattendateien).
> Die zugehörigen Klemmen leben auf der [Main-Platte](Verdrahtung:-Main-Platte.md)
> (`X5` Sensoren, `X6` WP-Türkreis, `X7` DRPROC-Türkreis); Verdrahtung über Feldkabel.

## Geräte

| Gerät | Rolle |
| :--- | :--- |
| Laserröhre | CO2-Glasröhre 80–100W |
| Spiegel 1 / 2 / 3, Linse | Strahlpfad (keine elektrische Verbindung) |
| DOOR1 / DOOR2 (NO) | Türkontakte WP-Kette |
| DOOR3 / DOOR4 (NC) | Türkontakte DRPROC-Kette |
| Durchflusssensor | Kühlwasser-Durchfluss |
| Regensensor (Wanne) | Leck-Erkennung |
| Temp-Sensor Eingang / Ausgang | Kühlwasser-Temperatur vor/nach Röhre (analog) |

---

## Safety-Türen — WP-Kette (Feldkabel W-DOOR → Main `X6`)

Reihenschaltung; beginnt und endet auf der Main-Platte.

| Feldgerät | Anschluss | Verbunden mit | Status |
| :--- | :--- | :--- | :--- |
| DOOR1 (NO) | COM | ← Main `X6:1` (Laser PSU WP) | ✅ |
| DOOR1 (NO) | NO | DOOR2:COM (Feldbrücke) | ✅ |
| DOOR2 (NO) | COM | DOOR1:NO | ✅ |
| DOOR2 (NO) | NO | → Main `X6:2` (Water_Flow_Relais COM1) | ✅ |

## Safety-Türen — DRPROC-Kette (Feldkabel W-DOOR → Main `X7`)

| Feldgerät | Anschluss | Verbunden mit | Status |
| :--- | :--- | :--- | :--- |
| DOOR3 (NC) | COM | ← Main `X7:2` (E-Stop-Rückkehr) | ✅ |
| DOOR3 (NC) | NC | DOOR4:COM (Feldbrücke) | ✅ |
| DOOR4 (NC) | COM | DOOR3:NC | ✅ |
| DOOR4 (NC) | NC | → Main `X7:3` (Ruida CN2-1 GND) | ✅ |

## Sensoren (Feldkabel W-SENS / W-TEMP → Main `X5`)

| Feldgerät | Anschluss | Ziel (Main) | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- |
| Durchflusssensor | Signal | `X5:4` (Master DI3) | W-SENS | 🛒 |
| Durchflusssensor | GND | `X5:5` (0V) | W-SENS | 🔧 |
| Durchflusssensor | VCC | /TBD/ (24V oder 5V je Sensortyp) | W-SENS | 🛒 |
| Regensensor | Signal | `X5:6` (Master DI4) | W-SENS | 🛒 |
| Regensensor | VCC/GND | `X5:7` | W-SENS | 🛒 |
| Temp-Sensor Eingang | Signal (analog) | `X5:8` (DC Monitor CH1) | W-TEMP | 🛒 |
| Temp-Sensor Ausgang | Signal (analog) | `X5:9` (DC Monitor CH2) | W-TEMP | 🛒 |
| Temp-Sensoren | VCC/GND | `X5:10` | W-TEMP | 🛒 |

---

## Optischer Pfad (keine Verdrahtung)

```
Laserröhre → Spiegel 1 → Spiegel 2 → Spiegel 3 → Linse → Werkstück
```

Kühlwasser: Chiller → Röhre (Wasser IN) → Röhre (Wasser OUT) → Chiller *(siehe [Hintere Platte](Verdrahtung:-Hintere-Platte.md))*.

---

## Schnittstellen (Referenzen)

| Nach Platte | Über | Betrifft |
| :--- | :--- | :--- |
| Main-Platte | W-DOOR → `X6`/`X7`; W-SENS → `X5:4–7`; W-TEMP → `X5:8–10` | Türkreise, Sensoren, Temperatur |

## Offene Punkte (Laser Compartment)
- Sensorauswahl Durchfluss / Regen / Temperatur (🛒 2/3/4).
- Kabelführung Röhren-Compartment → Schaltschrank (Analog + Versorgung) planen.
- WP1 Fail-Safe-Logik mit Ruida-Parametern prüfen (🔧).
