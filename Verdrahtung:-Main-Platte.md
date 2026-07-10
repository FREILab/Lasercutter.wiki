# Verdrahtung — Main-Platte (Präfix `X`)

> Heimatdatei aller `X…`-Klemmen. Konventionen & Legende: [Verdrahtungsplan](Verdrahtungsplan.md#1-konventionen-kanonisch-für-alle-plattendateien).
> Rolle: **Herzstück des Schaltschranks** — Netzteile, Ruida, Schrittmotor-Treiber, Master-ESP,
> DC-Monitor und **alle Schaltorgane** (HSC, LVR, 3× ABB, Flow-/Water-Flow-Relais).

## Geräte auf dieser Platte

| Gerät | Rolle |
| :--- | :--- |
| Hauptschütz (HSC) | schaltet Hauptlast 230V B |
| LV-Relais (LVR) | schaltet 230V zu den Netzteilen |
| ABB ESB20-20N-01 (3×) | Leistungsschütze Kompressor/Ventilation/Chiller (Spule 24V) |
| PSU 48V | Versorgung Schrittmotor-Treiber |
| PSU 24V A | Versorgung Ruida / Air-Assist |
| PSU 24V B | Versorgung Master-ESP / HMI / Filterturm |
| Ruida RDC644G/S | Haupt-CNC-Controller |
| DM860T X / Y | Schrittmotor-Treiber (48V) |
| Master (Waveshare ESP32-S3-ETH-8DI-8RO) | RS485-Bus, Relais-I/O |
| Waveshare 4-Ch DC Monitor (SKU 33931) | Analog→Modbus RTU |
| Laser PSU | Ansteuerung CO2-Röhre |
| Flow-Relais | Freigabe nach Schlüssel (in 230V-A-Kette) |
| Water-Flow-Relais | Wasserfluss-Interlock (WP-Kette) |
| WP_10k / Laser_Pullup_10k | Signalstabilisierung |
| Optische Barriere | galvanisch getrennte Sensorik-Eingänge |

**Master-Relaisausgänge:** RO1 ABB-Komp · RO2 ABB-Vent · RO3 ABB-Chiller · RO4 Safety-Relais (DRPROC) · RO5–8 ⚠️ Signalampel (Konflikt 1).
**Master-Digitaleingänge:** DI1 Chiller-OK · DI2 Türstatus · DI3 Durchfluss · DI4 Regen · DI5–8 Reserve.

---

## Klemmen

### X0 — 230V-Eingang von Power-Platte

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X0:1 | L (230V B) | schwarz | HSC:IN_L | ← Power `P1:7` | W-230-PM | ✅ |
| X0:2 | N (230V B) | blau | HSC:IN_N | ← Power `P1:8` | W-230-PM | ✅ |

### X1 — 230V geschaltet (HSC / LVR / ABB, intern)

| Klemme | Netz | Farbe | Brücke | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X1:1 | L (HSC-out) | schwarz | →Verbraucher | HSC:OUT_L → LVR:COM1, ABB×3:COM1 | — | X1:1 | ✅ |
| X1:2 | N (HSC-out) | blau | →Verbraucher | HSC:OUT_N → LVR:COM2, ABB×3:COM2 | — | X1:2 | ✅ |
| X1:3 | L (LVR-out) | schwarz | →PSU L | LVR:NO1 → PSU 48V/24VA/24VB:L | — | X1:3 | ✅ |
| X1:4 | N (LVR-out) | blau | →PSU N | LVR:NO2 → PSU 48V/24VA/24VB:N | — | X1:4 | ✅ |
| X1:5 | L Komp (ABB-NO) | schwarz | — | ABB-Komp:NO1 | → Hintere `Y1:1` | W-230-MR | ✅ |
| X1:6 | N Komp (ABB-NO) | blau | — | ABB-Komp:NO2 | → Hintere `Y1:2` | W-230-MR | ✅ |
| X1:7 | L Vent (ABB-NO) | schwarz | — | ABB-Vent:NO1 | → Hintere `Y1:3` | W-230-MR | ✅ |
| X1:8 | N Vent (ABB-NO) | blau | — | ABB-Vent:NO2 | → Hintere `Y1:4` | W-230-MR | ✅ |
| X1:9 | L Chiller (ABB-NO) | schwarz | — | ABB-Chiller:NO1 | → Hintere `Y1:5` | W-230-MR | ✅ |
| X1:10 | N Chiller (ABB-NO) | blau | — | ABB-Chiller:NO2 | → Hintere `Y1:6` | W-230-MR | ✅ |

> ABB-Spulen (24V): ABB-Komp ← Master RO1, ABB-Vent ← RO2, ABB-Chiller ← RO3 (aus `X4`). ✅
> HSC-Spule, LVR-Spule: 🔧 offen (Konflikt 6).

### X2 — 48V (Schrittmotor-Treiber)

| Klemme | Netz | Farbe | Brücke | Schrankseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X2:1 | +48V | 281 | →Treiber | PSU 48V:+48V → DM860T_X:AC1, DM860T_Y:AC1 | X2:1 | ✅ |
| X2:2 | 0V (48V) | 281 | →Treiber | PSU 48V:0V → DM860T_X:AC2, DM860T_Y:AC2 | X2:2 | ✅ |

### X3 — 24V A (Ruida / Air-Assist)

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X3:1 | 24V+ A | rot | PSU 24V A:24V → Ruida:CN1-6, Water_Flow_Relais:COM2 | — | X3:1 | ✅ |
| X3:2 | 0V A | grau | PSU 24V A:0V → Ruida:CN1-1 | → Ventil:− (Hintere `Y3:2`) | X3:2 | ✅ |
| X3:3 | 24V+ (Ventil) | rot | Master:RO (Air-Assist) | → Ventil:+ (Hintere `Y3:1`) | X3:3 | 🔧 |

### X4 — 24V B (Master / HMI / Filterturm)

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X4:1 | 24V+ B | rot | PSU 24V B:24V → Master:V+, Optische Barriere:VCC | → HMI `H1:1`, Hintere `Y2:1` | X4:1 | ✅ |
| X4:2 | 0V B | grau | PSU 24V B:0V → Master:V−, Optische Barriere:GND | → HMI `H1:2`, Hintere `Y2:2` | X4:2 | ✅ |

### X5 — Signale & Sensoren (gelb)

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X5:1 | GND Endschalter | gelb | Ruida:CN4-1 | → Internes `I` (Endschalter_X/Y:COM) | W-END | ✅ |
| X5:2 | LMTX− | gelb | Ruida:CN4-4 | → Internes `I` (Endschalter_X:NO) | W-END | ✅ |
| X5:3 | LMTY− | gelb | Ruida:CN4-2 | → Internes `I` (Endschalter_Y:NO) | W-END | ✅ |
| X5:4 | Durchfluss Signal | gelb | Master:DI3 | → Laser `L` (Durchflusssensor:Signal) | W-SENS | 🛒 |
| X5:5 | Durchfluss 0V | grau | X3:2 (0V A) | → Laser `L` (Durchflusssensor:GND) | W-SENS | 🔧 |
| X5:6 | Regen Signal | gelb | Master:DI4 | → Laser `L` (Regensensor:Signal) | W-SENS | 🛒 |
| X5:7 | Regen VCC/GND | — | /TBD/ | → Laser `L` (Regensensor) | W-SENS | 🛒 |
| X5:8 | Temp-Eingang analog | gelb | DC Monitor:CH1 | → Laser `L` (Temp-Sensor Eingang) | W-TEMP | 🛒 |
| X5:9 | Temp-Ausgang analog | gelb | DC Monitor:CH2 | → Laser `L` (Temp-Sensor Ausgang) | W-TEMP | 🛒 |
| X5:10 | Temp VCC/GND | — | /TBD/ (lt. Modul) | → Laser `L` (Temp-Sensoren) | W-TEMP | 🛒 |

### X6 — Safety WP-Kette (Laser PSU)

```
Laser PSU(WP) → X6:1 → DOOR1 → DOOR2 → X6:2 → Water_Flow_Relais(COM1)
Water_Flow_Relais(NO1) → Chiller_Alarm (Hintere Y2/Y1) → Laser PSU(GND)
Water_Flow_Relais(NC2) → X6:3 → Ruida(CN5-4 WP1) ‖ WP_10k
```

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X6:1 | WP (Türkreis hin) | gelb | Laser PSU:WP, Laser_Pullup_10k:A | → Laser `L` (DOOR1:COM) | W-DOOR | ✅ |
| X6:2 | WP (Türkreis zurück) | gelb | Water_Flow_Relais:COM1 | → Laser `L` (DOOR2:NO) | W-DOOR | ✅ |
| X6:3 | WP1 (Ruida) | gelb | Ruida:CN5-4, WP_10k:A | (schrankintern) | — | ✅ |

> Water_Flow_Relais-Spule: 🔧 offen. Chiller-Alarm (ACHSIG) sitzt auf der Hintere Platte (`Y2`).

### X7 — Safety DRPROC-Kette (Ruida)

```
Ruida(CN2-3 DRPROC) → X7:1 → HMI(E-Stop) → X7:2 → DOOR3 → DOOR4 → X7:3 → Ruida(CN2-1 GND) ‖ WP_10k:B
```

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X7:1 | DRPROC (zur E-Stop) | gelb | Ruida:CN2-3 | → HMI `H1:7` (E-Stop:COM1) | W-HMI | ✅ |
| X7:2 | E-Stop-Rückkehr | gelb | ← HMI `H1:8` (E-Stop:NC1) | → Laser `L` (DOOR3:COM) | W-DOOR | ✅ |
| X7:3 | DRPROC GND | gelb | Ruida:CN2-1, WP_10k:B | → Laser `L` (DOOR4:NC) | W-DOOR | ✅ |

> Master **RO4** = zusätzliches Safety-Relais in der DRPROC-Kette (RFID/Druck/Chiller-Freigabe).

### X8 — RS485-Multidrop-Bus (orange)

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X8:1 | RS485 A | orange | Master:RS485 A, DC Monitor:RS485 A | → HMI `H1:3`, Hintere `Y2:3` | X8:1 | ✅ |
| X8:2 | RS485 B | orange | Master:RS485 B, DC Monitor:RS485 B | → HMI `H1:4`, Hintere `Y2:4` | X8:2 | ✅ |

> Teilnehmer: Master, HMI-Slave (über `H1`), Filterturm-Slave (über `Y2`), DC Monitor. Bus-Terminierung an den Enden festlegen (🔧).

### X9 — 230V Laser-PSU-Speisung (von HMI)

| Klemme | Netz | Farbe | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| X9:1 | L (Laser PSU) | schwarz | Laser PSU:AC1 | ← HMI `H2:5` (Laser_Switch:NO1) | W-230-HM | 🔧 |
| X9:2 | N (Laser PSU) | blau | Laser PSU:AC2 | ← HMI `H2:6` (Laser_Switch:NO2) | W-230-HM | 🔧 |

---

## Direktverbindungen (schrankintern, ohne Klemme)

**Achsen — Steuersignale (Ruida-Achsheader → Treiber)**

| Von | Nach | Status |
| :--- | :--- | :--- |
| Ruida:AXISX DIR/PUL/+5V | DM860T_X:DIR−/PUL−/(PUL+&DIR+) | ✅ |
| Ruida:AXISY DIR/PUL/+5V | DM860T_Y:DIR−/PUL−/(PUL+&DIR+) | ✅ |

**Laser-Steuerung (Ruida CN5 ↔ Laser PSU)**

| Von | Nach | Status |
| :--- | :--- | :--- |
| Ruida:CN5-1 (GND) | Laser PSU:GND (‖ Chiller_Alarm:NC) | ✅ |
| Ruida:CN5-2 (L-ON1) | Laser PSU:TL | ✅ |
| Ruida:CN5-5 (L-AN1) | Laser PSU:IN (‖ Laser_Pullup_10k:B) | ✅ |
| Laser_Pullup_10k:B | Laser PSU:5V, Laser PSU:IN | ✅ |

**Schaltorgane intern**

| Von | Nach | Status |
| :--- | :--- | :--- |
| HSC:OUT_L/N | LVR:COM1/COM2 (‖ X1:1/2) | ✅ |
| Master:RO1/RO2/RO3 | ABB-Komp/Vent/Chiller:Spule (24V) | ✅ |

**Motorleitungen (→ Internes Compartment)**

| Kabel | Von | Nach | Status |
| :--- | :--- | :--- | :--- |
| W-MX | DM860T_X:A+/A−/B+/B− | Internes `I` (Stepper_X) | ✅ |
| W-MY | DM860T_Y:A+/A−/B+/B− | Internes `I` (Stepper_Y) | ✅ |

**Ruida-Display**

| Kabel | Von | Nach | Status |
| :--- | :--- | :--- | :--- |
| W-RUI-LCD | Ruida:HMI-Port | HMI (Ruida LCD, LCD-Panel) | ✅ |

---

## Schnittstellen (Referenzen)

| Nach Platte | Über | Betrifft |
| :--- | :--- | :--- |
| Power-Platte | `X0` ← W-230-PM | 230V-B-Speisung |
| Hintere Platte | `X1:5–10` → W-230-MR; `X3:3/X3:2` → Ventil; `X4`/`X8` → `Y2` | geschaltete 230V, Ventil, Filterturm 24V+RS485 |
| HMI-Panel | `X4`/`X8`/`X7` → W-HMI (`H1`); `X9` ← W-230-HM | 24V+RS485+E-Stop, Laser-PSU-230V |
| Internes Compartment | `X5:1–3` → W-END; W-MX/W-MY | Endschalter, Motoren |
| Laser Compartment | `X5:4–10` → W-SENS/W-TEMP; `X6`/`X7` → W-DOOR | Sensoren, Türkreise |

## Offene Punkte (Main-Platte)
- Spulensteuerungen HSC / LVR / Water_Flow_Relais final verdrahten (🔧6).
- Sensorauswahl Durchfluss/Regen/Temperatur (🛒).
- Optische Barriere: genaue I/O-Zuordnung (🔧8).
- Bus-Terminierung RS485 an Busenden.
