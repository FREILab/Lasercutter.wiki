Hier wird die Aenderung der Elektronik des Laser Cutters dokumentiert.

# Zweck
Diese Seite beschreibt die geplante neue Elektronik des Lasercutters als Arbeitsgrundlage fuer den kompletten Umbau.

# Ausgangslage
Ausgangslage ist ein modifizierter lasersur:

<a href="https://github.com/user-attachments/assets/09b9b2c6-7833-4617-998c-ad98c0e6500f" target="_blank">
  <img src="https://github.com/user-attachments/assets/09b9b2c6-7833-4617-998c-ad98c0e6500f" width="800" alt="Lasersaur_alt">
</a>

Es wird im wesentlichen fast die ganze elektronik getauscht. Daher sollte als aller erstes ein sauberes Schaltbild von der neuen laser elektronik erstellt werden.

Als Ausgangspunkt kann ein typisches Schaltbild des neuen Controllers Ruida 6442 verwendet werden:
<a href="https://github.com/user-attachments/assets/2b3853b1-c2e9-47e8-8a52-639d8fde68d8" target="_blank">
  <img src="https://github.com/user-attachments/assets/2b3853b1-c2e9-47e8-8a52-639d8fde68d8" width="800" alt="Ruida_example">
</a>

## Aenderungen
## X-Schrittmotor + Treiber + Versorgungsspannung
Für eine deutlich schnelle Gravier Operation brauchen wir ein spürbares Upgrade der X-Achsen Kinematik.
Wir bleiben bei der open loop, gehen aber auf eine höhere Spannung (48V), mehr Strom (3A) und geringere Induktivität:
- Alt: ST4118M1206-A NEMA 17 39.6 Ncm 1.8 °/step 0.85 A
- Neu: **ST4118L3004-A** | NEMA 17 | 42 mm*48.5mm | 50 Ncm | 1.8 °/step | 3.0 A | 1.03 mH | € 33,50

Für den Treiber:
Hier braucht es genug Spannungsreserve, es bietet sich an der **DM860T**

Für die Y-Achse behalten wir den aktuellen **Vexta PKP266D28A2**, aber upgraden den Treiber auch auf den **DM860T** und 48V

## Switches
die Türschalter werden beibehalten. Es gibt je zwei von NO und zwei NC an der Türe. des weiteren Endschalter für die beiden Achsen getauscht von NC auf NO
* NO: [MK04-1A66B-500W](https://mou.sr/41sUYBq)
* NC: [MK04-1B90C-500W](https://mou.sr/41oe7V7)
* passende magnete: [876-2500000004](https://mou.sr/47XAVyF)

## Steuerung / Peripherie (RP2350-ETH-8DI-8RO)
Als Peripherie-Controller wird ein **RP2350-ETH-8DI-8RO** eingesetzt:
- RP2350-basiert, Ethernet + isoliertes RS485
- 8 digitale Eingaenge, 8 Relaisausgaenge
- Liest den RFID-Reader ueber RS485
- Schaltet alle 8 Status-/Anzeigelampen ueber die Relaisausgaenge
- Versorgung 24V

## Laser Control
Der Ruida Controller empfiehlt für CO2 röhren die analoge steuern statt der PWM Steuerung. Daher wird hier die Steuerung etwas angepasst.
Es wird auch eine safety loop an dem WP implementiert

| Pin (Ruida) | Signal Name | Laser-PSU | Extern / Sicherheit | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| NC5-1 | GND | GND | Masse-Schiene | Gemeinsame Masse für alle Komponenten |
| NC5-2 | L-ON1 | TL | - | Laser-Aktivierung |
| NC5-3 | LPWM1 | - | - | PWM-Signal (optional) |
| NC5-4 | WP1 | - | Türschalter / Deckel | Ruida: [überwacht Gehäuse-Sicherheit] |
| NC5-5 | L-AN1 | IN | - | Analoge Leistung (0-5V) |
| &nbsp; | &nbsp; | WP | Wasserkühlung / Chiller | PSU überwacht direkt den Durchfluss |
| &nbsp; | &nbsp; | TH | - | unbenutzt |
| &nbsp; | &nbsp; | 5V | - | Hilfsspannung |

## Komponenten / Systemuebersicht

### Systemdiagramm

```mermaid
graph TD
    subgraph Schaltschrank
        Steuerung["Steuerung\nRuida RDC644G/S\nWP 10k Pull-Down"]
        Leistung["Leistung & Versorgung\nPSU 48V · PSU 24V\nLaser PSU\nLV-Relais · Flow-Relais\nLaser Switch · Warnleuchte\nRelais Kompressor · Ventilation\nWater-Flow-Relais\nMicro SPS RP2350\nLaser Pullup 10k"]
        Antriebe["Motorantriebe\nDM860T X\nDM860T Y"]
    end
    subgraph HMI["HMI Panel"]
        HMIGer["LCD HMI Panel · LCD RFID Panel\nKey Switch · Power Switch · E-Stop\nRFID Reader · ESP Top\nStatus LED rot · gelb · gruen · blau\nDrucksensor 1 · Drucksensor 2"]
    end
    subgraph ExtA["Externe Anzeige"]
        ExtGer["Anzeige LED rot · gelb · gruen · blau"]
    end
    subgraph Maschine
        MaschFix["Laserroehre · Spiegel 1"]
        subgraph Safety["Safety & Interlocks"]
            SafeGer["DOOR1 NO · DOOR2 NO\nDOOR3 NC · DOOR4 NC\nChiller Alarm"]
        end
        subgraph YAchse["Bewegliche Y-Achse"]
            YGer["Stepper Y (PKP266D28A2)\nEndschalter Y · Spiegel 2"]
            subgraph XKopf["X-Kopf"]
                XGer["Stepper X (ST4118L3004-A)\nEndschalter X · Spiegel 3 · Linse"]
            end
        end
    end
    subgraph Infra["Infrastruktur & Einspeisung"]
        InfGer["Supply 1 · Supply 2"]
    end
    subgraph LuftFilter["Luft & Filterturm"]
        LuftGer["Filterturm"]
    end

    Antriebe ~~~ HMIGer
    HMIGer   ~~~ ExtGer
    ExtGer   ~~~ MaschFix
    XGer     ~~~ InfGer
    InfGer   ~~~ LuftGer
```

### Geraeteliste nach Compartments

Empfohlene Schnellreferenzen:

- [I/O-Matrix](I-O-Matrix.md)
Diese Liste ist der Gesamtbestand aller aktuell bekannten Geraete, gruppiert nach Einbauort/Funktionsbereich.

### Compartment-Gruppe: Schaltschrank

#### Unterkapitel: Steuerung
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| Ruida RDC644G/S | Hauptcontroller |
| WP_10k Pull-Down | Signalstabilisierung fuer WP1 |

#### Unterkapitel: Leistung und Versorgung
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| Netzteil 48V (PSU_48V) | Versorgung der Schrittmotor-Treiber |
| Netzteil 24V (PSU_24V) | Versorgung Ruida/Signalebene |
| Laser PSU | Versorgung und Ansteuerung der Laserroehre |
| LV_Relais | Schaltet Versorgungszweige fuer Netzteile |
| Flow_Relais | Freigabelogik im Einspeisepfad |
| Laser_Switch | Im Wiring verwendet, als d2-Block noch nachzutragen |
| Relais Kompressor | Schaltet Kompressor/Air-Assist |
| Relais Ventilation | Schaltet Abluftluefter |
| Water_Flow_Relais | Wasserfreigabe Signalkette |
| Micro SPS (RP2350-ETH-8DI-8RO) | Peripherie-Controller: RFID via RS485, 8 Relaisausgaenge fuer Lampen |
| Warnleuchte | Signalisierung Laser aktiv |
| Laser_Pullup_10k | Pull-Up auf Laser-PSU WP/IN |

#### Unterkapitel: Motorantriebe
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| DM860T_X | Schrittmotor-Treiber X-Achse |
| DM860T_Y | Schrittmotor-Treiber Y-Achse |

---

### Compartment: HMI PANEL
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| LCD HMI Panel | Bedienpanel am HMI-Port (Ruida) |
| LCD RFID Panel | Display des RFID-Moduls, gesteuert vom RFID Reader |
| Key_Switch | Schluesselschalter |
| Power_Switch | Ein-/Ausschalter |
| E-Stop | Not-Halt Taster |
| RFID Reader | Zugangskontrolle; liest Karten und misst Druck via SPI |
| ESP (Top) | WLAN/IoT Anbindung |
| Status LED rot | Statusanzeige |
| Status LED gelb | Statusanzeige |
| Status LED gruen | Statusanzeige |
| Status LED blau | Statusanzeige |

---

### Compartment: Externe Anzeige
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| Anzeige LED rot | Statusanzeige extern |
| Anzeige LED gelb | Statusanzeige extern |
| Anzeige LED gruen | Statusanzeige extern |
| Anzeige LED blau | Statusanzeige extern |

---

### Compartment: Maschine - Bewegungsachsen
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| Stepper_X (ST4118M1206-A / geplant ST4118L3004-A) | X-Achsenmotor |
| Stepper_Y (PKP266D28A2) | Y-Achsenmotor |
| Endschalter_X (NO) | Referenz/Limit X |
| Endschalter_Y (NO) | Referenz/Limit Y |

---

### Compartment: Maschine - Safety und Interlocks
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| DOOR1 (NO) | Tuerkontakt in WP-Kette |
| DOOR2 (NO) | Tuerkontakt in WP-Kette |
| DOOR3 (NC) | Tuerkontakt in DRPROC-Kette |
| DOOR4 (NC) | Tuerkontakt in DRPROC-Kette |
| Chiller_Alarm Eingang | Chiller-Interlock |

---

### Compartment: Infrastruktur und Einspeisung
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| Versorgung Phase 1 (Supply_1) | Einspeisung fuer Schluesselfreigabezweig |
| Versorgung Phase 2 (Supply_2) | Einspeisung fuer geschaltete Netzteile |

---

### Compartment: Luft und Optik
| Geraet | Rolle/Kommentar |
| :--- | :--- |
| Filterturm | Externe Einheit mit Kompressor und Ventilation; geschaltet ueber Relais Kompressor und Relais Ventilation |
| Drucksensor 1 | Druckmessung via SPI am RFID-Modul |
| Drucksensor 2 | Druckmessung via SPI am RFID-Modul |
| Air-Assist Pfad (Quelle/Ventil/Duese) | Im Wiring nur als Pfad, Details offen |
| Abluftpfad (Kanal/Luefter/Ausgang) | Im Wiring nur als Pfad, Details offen |
| Laserroehre | Quelle des optischen Pfads |
| Spiegel 1 | Optische Umlenkung |
| Spiegel 2 | Optische Umlenkung |
| Spiegel 3 | Optische Umlenkung |
| Linse | Fokussierung auf Werkstueck |

---

## Anschluesse und Verdrahtung

### Signalketten

Atomare Ketten von Quelle bis Last, nach Funktion gruppiert.

### Bewegungsachsen
```
Supply_2 -> LV_Relais -> Netzteil 48V -> DM860T_X -> Stepper_X
Supply_2 -> LV_Relais -> Netzteil 48V -> DM860T_Y -> Stepper_Y

Ruida (AXISX) -> DM860T_X -> Stepper_X
Ruida (AXISY) -> DM860T_Y -> Stepper_Y

Ruida (CN4) <- Endschalter_X
Ruida (CN4) <- Endschalter_Y
```

### Bedienpanel / HMI
```
Ruida (HMI) -> LCD HMI Panel

RFID Reader --(RS485)--> RP2350 -> Status LED rot/gelb/gruen/blau (HMI)
RFID Reader -> LCD RFID Panel
RFID Reader --(SPI)--> Drucksensor 1
RFID Reader --(SPI)--> Drucksensor 2
                                    -> Anzeige LED rot/gelb/gruen/blau (extern)
```

### Einspeisung und Freigabe
```
Supply_1 -> Key_Switch -> Flow_Relais -> Power_Switch -> Laser_Switch -> Laser PSU
                                                                       -> Warnleuchte
Supply_2 -> LV_Relais -> Netzteil 48V
                       -> Netzteil 24V -> Ruida
                                       -> RP2350
```

### Laser-Steuerung
```
Ruida (CN5-L-ON1)  -> Laser PSU (TL)
Ruida (CN5-L-AN1)  -> Laser PSU (IN)
Ruida (CN5-WP1)    <- Water_Flow_Relais (NC2)
```

### Safety – WP-Kette (Laser PSU)
```
Laser PSU (WP) -> DOOR1 (NO) -> DOOR2 (NO) -> Water_Flow_Relais (COM1/NO1) -> Chiller_Alarm (COM/NC) -> Laser PSU (GND)
```

### Safety – DRPROC-Kette (Ruida)
```
Ruida (CN2-DRPROC) -> E-Stop (NC) -> DOOR3 (NC) -> DOOR4 (NC) -> Ruida (CN2-GND)
```

### Luft und Filterturm
```
Supply_2 -> Relais Kompressor  -> Filterturm (Kompressor L/N)
Supply_2 -> Relais Ventilation -> Filterturm (Ventilation L/N)
```

---

### Redesign-Verbindungen (nach Geraeten)
Pro Geraet eine Anschlussliste. Unbekannte Verbindungen sind mit /TBD/ markiert.

---

### Schaltschrank – Steuerung

#### Geraet: Ruida RDC644G/S

**CN1 – Allgemeine Ausgaenge**
| Pin | Signal | Verbunden mit |
| :--- | :--- | :--- |
| CN1-1 | GND | Netzteil 24V: [0V] |
| CN1-2 | OUT2 | /TBD/ |
| CN1-3 | OUT1 | /TBD/ |
| CN1-4 | STATUS | /TBD/ |
| CN1-5 | WIND | /TBD/ |
| CN1-6 | +24V | Netzteil 24V: [24V] |

**CN2 – Allgemeine Eingaenge**
| Pin | Signal | Verbunden mit |
| :--- | :--- | :--- |
| CN2-1 | GND | DOOR4: [NC], WP_10k: [B] |
| CN2-2 | FOOTSW | /TBD/ |
| CN2-3 | DRPROC | E_Stop: [COM1] |
| CN2-4 | SHOT | /TBD/ |
| CN2-5 | IN1 | /TBD/ |
| CN2-6 | +24V | /TBD/ |

**CN3 – Limits U/Z**
| Pin | Signal | Verbunden mit |
| :--- | :--- | :--- |
| CN3-1 | GND | /TBD/ |
| CN3-2 | LMTU- | /TBD/ |
| CN3-3 | LMTU+ | /TBD/ |
| CN3-4 | LMTZ- | /TBD/ |
| CN3-5 | LMTZ+ | /TBD/ |
| CN3-6 | +5V | /TBD/ |

**CN4 – Limits X/Y**
| Pin | Signal | Verbunden mit |
| :--- | :--- | :--- |
| CN4-1 | GND | Endschalter_X: [COM], Endschalter_Y: [COM] |
| CN4-2 | LMTY- | Endschalter_Y: [NO] |
| CN4-3 | LMTY+ | /TBD/ |
| CN4-4 | LMTX- | Endschalter_X: [NO] |
| CN4-5 | LMTX+ | /TBD/ |
| CN4-6 | +5V | /TBD/ |

**CN5 – Laser 1**
| Pin | Signal | Verbunden mit |
| :--- | :--- | :--- |
| CN5-1 | GND | Laser PSU: [GND] |
| CN5-2 | L-ON1 | Laser PSU: [TL] |
| CN5-3 | LPWM1 | nicht belegt (optional) |
| CN5-4 | WP1 | Water_Flow_Relais: [NC2], WP_10k: [A] |
| CN5-5 | L-AN1 | Laser PSU: [IN] |

**CN6 – Laser 2 (unbenutzt)**
| Pin | Signal | Verbunden mit |
| :--- | :--- | :--- |
| CN6-1..5 | alle | /TBD/ |

**Achsausgaenge**
| Anschluss | Verbunden mit |
| :--- | :--- |
| AXISX Pin 1 (DIR_X) | DM860T_X: [DIR-] |
| AXISX Pin 2 (PUL_X) | DM860T_X: [PUL-] |
| AXISX Pin 3 (+5V_X) | DM860T_X: [PUL+], [DIR+] |
| AXISY Pin 1 (DIR_Y) | DM860T_Y: [DIR-] |
| AXISY Pin 2 (PUL_Y) | DM860T_Y: [PUL-] |
| AXISY Pin 3 (+5V_Y) | DM860T_Y: [PUL+], [DIR+] |
| AXISZ alle | /TBD/ |
| AXISU alle | /TBD/ |
| HMI | LCD HMI Panel |

---

#### Geraet: WP_10k Pull-Down (10k Widerstand)
| Anschluss | Verbunden mit |
| :--- | :--- |
| A | Ruida: [CN5-4 (WP1)] |
| B | Ruida: [CN2-1 (GND)] |

---

### Schaltschrank – Leistung und Versorgung

#### Geraet: Netzteil 48V
| Anschluss | Verbunden mit |
| :--- | :--- |
| L | LV_Relais: [NO1] |
| N | LV_Relais: [NO2] |
| PE | /TBD/ |
| +48V | DM860T_X: [AC1], DM860T_Y: [AC1] |
| 0V | DM860T_X: [AC2], DM860T_Y: [AC2] |

---

#### Geraet: Netzteil 24V
| Anschluss | Verbunden mit |
| :--- | :--- |
| L | LV_Relais: [NO1] |
| N | LV_Relais: [NO2] |
| PE | /TBD/ |
| 24V | Ruida: [CN1-6], Water_Flow_Relais: [COM2] |
| 0V | Ruida: [CN1-1 (GND)] |

---

#### Geraet: Laser PSU
| Anschluss | Verbunden mit |
| :--- | :--- |
| L (AC1) | Laser_Switch: [NO1] |
| N (AC2) | Laser_Switch: [NO2] |
| PE | /TBD/ |
| GND | Ruida: [CN5-1], Chiller_Alarm: [NC] |
| TL | Ruida: [CN5-2 (L-ON1)] |
| IN | Ruida: [CN5-5 (L-AN1)], Laser_Pullup_10k: [B] |
| WP | DOOR1: [COM], Laser_Pullup_10k: [A] |
| 5V | Laser_Pullup_10k: [B] |
| TH | nicht belegt |

---

#### Geraet: LV_Relais
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM1 | Versorgung Phase 2: [L2] |
| NO1 | Netzteil 48V: [L], Netzteil 24V: [L] |
| COM2 | Versorgung Phase 2: [N2] |
| NO2 | Netzteil 48V: [N], Netzteil 24V: [N] |
| COIL1 | /TBD/ |
| COIL2 | /TBD/ |

---

#### Geraet: Flow_Relais (Durchfluss Relais)
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM1 | Key_Switch: [OUT1] |
| NO1 | Power_Switch: [IN] |
| COM2 | Key_Switch: [OUT2] |
| NO2 | Power_Switch: [N_IN] |
| COIL1 | /TBD/ |
| COIL2 | /TBD/ |

---

#### Geraet: Laser_Switch
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM1 | Power_Switch: [OUT] |
| COM2 | Power_Switch: [N_OUT] |
| NO1 | Warnleuchte: [AC1], Laser PSU: [AC1] |
| NO2 | Warnleuchte: [AC2], Laser PSU: [AC2] |

---

#### Geraet: Relais Kompressor
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM1 | Versorgung Phase 2: [L2] |
| NO1 | Filterturm: [Kompressor L] |
| COM2 | Versorgung Phase 2: [N2] |
| NO2 | Filterturm: [Kompressor N] |
| COIL1 | /TBD/ |
| COIL2 | /TBD/ |

---

#### Geraet: Relais Ventilation
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM1 | Versorgung Phase 2: [L2] |
| NO1 | Filterturm: [Ventilation L] |
| COM2 | Versorgung Phase 2: [N2] |
| NO2 | Filterturm: [Ventilation N] |
| COIL1 | /TBD/ |
| COIL2 | /TBD/ |

---

#### Geraet: Water_Flow_Relais
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM1 | DOOR2: [NO] |
| NO1 | Chiller_Alarm: [COM] |
| NC1 | /TBD/ |
| COM2 | Netzteil 24V: [24V] |
| NO2 | /TBD/ |
| NC2 | Ruida: [CN5-4 (WP1)] |
| COIL1 | /TBD/ |
| COIL2 | /TBD/ |

---

#### Geraet: Micro SPS (RP2350-ETH-8DI-8RO)
| Anschluss | Verbunden mit |
| :--- | :--- |
| Versorgung + | Netzteil 24V: [24V] |
| Versorgung - | Netzteil 24V: [0V] |
| RS485 A | RFID Reader: [RS485 A] |
| RS485 B | RFID Reader: [RS485 B] |
| Ausgang 1 (LED rot HMI) | Status LED rot: [A] |
| Ausgang 2 (LED gelb HMI) | Status LED gelb: [A] |
| Ausgang 3 (LED gruen HMI) | Status LED gruen: [A] |
| Ausgang 4 (LED blau HMI) | Status LED blau: [A] |
| Ausgang 5 (LED rot extern) | Anzeige LED rot: [A] |
| Ausgang 6 (LED gelb extern) | Anzeige LED gelb: [A] |
| Ausgang 7 (LED gruen extern) | Anzeige LED gruen: [A] |
| Ausgang 8 (LED blau extern) | Anzeige LED blau: [A] |
| weitere Eingaenge | /TBD/ |

---

#### Geraet: Warnleuchte
| Anschluss | Verbunden mit |
| :--- | :--- |
| AC1 | Laser_Switch: [NO1] |
| AC2 | Laser_Switch: [NO2] |

---

#### Geraet: Laser_Pullup_10k (10k Widerstand)
| Anschluss | Verbunden mit |
| :--- | :--- |
| A | Laser PSU: [WP] |
| B | Laser PSU: [5V], Laser PSU: [IN] |

---

### Schaltschrank – Motorantriebe

#### Geraet: Schrittmotor Treiber X (DM860T_X)
| Anschluss | Verbunden mit |
| :--- | :--- |
| AC1 (48V) | Netzteil 48V: [+48V] |
| AC2 (0V) | Netzteil 48V: [0V] |
| PUL+ | Ruida: [AXISX Pin 3 (+5V_X)] |
| PUL- | Ruida: [AXISX Pin 2 (PUL_X)] |
| DIR+ | Ruida: [AXISX Pin 3 (+5V_X)] |
| DIR- | Ruida: [AXISX Pin 1 (DIR_X)] |
| ENA+ | nicht belegt |
| ENA- | nicht belegt |
| A+ | Stepper_X: [A+] |
| A- | Stepper_X: [A-] |
| B+ | Stepper_X: [B+] |
| B- | Stepper_X: [B-] |
| BRK+/BRK- | nicht belegt |
| ALM+/ALM- | nicht belegt |

---

#### Geraet: Schrittmotor Treiber Y (DM860T_Y)
| Anschluss | Verbunden mit |
| :--- | :--- |
| AC1 (48V) | Netzteil 48V: [+48V] |
| AC2 (0V) | Netzteil 48V: [0V] |
| PUL+ | Ruida: [AXISY Pin 3 (+5V_Y)] |
| PUL- | Ruida: [AXISY Pin 2 (PUL_Y)] |
| DIR+ | Ruida: [AXISY Pin 3 (+5V_Y)] |
| DIR- | Ruida: [AXISY Pin 1 (DIR_Y)] |
| ENA+ | nicht belegt |
| ENA- | nicht belegt |
| A+ | Stepper_Y: [A+] |
| A- | Stepper_Y: [A-] |
| B+ | Stepper_Y: [B+] |
| B- | Stepper_Y: [B-] |
| BRK+/BRK- | nicht belegt |
| ALM+/ALM- | nicht belegt |

---

### HMI Panel

#### Geraet: LCD HMI Panel
| Anschluss | Verbunden mit |
| :--- | :--- |
| HMI | Ruida: [HMI-Port] |

---

#### Geraet: Key_Switch (Schluesselschalter)
| Anschluss | Verbunden mit |
| :--- | :--- |
| IN1 | Versorgung Phase 1: [L1] |
| IN2 | Versorgung Phase 1: [N1] |
| OUT1 | Flow_Relais: [COM1] |
| OUT2 | Flow_Relais: [COM2] |

---

#### Geraet: Power_Switch (Ein-/Ausschalter)
| Anschluss | Verbunden mit |
| :--- | :--- |
| IN | Flow_Relais: [NO1] |
| N_IN | Flow_Relais: [NO2] |
| OUT | Laser_Switch: [COM1] |
| N_OUT | Laser_Switch: [COM2] |

---

#### Geraet: E-Stop (Not-Halt)
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM1 | Ruida: [CN2-3 (DRPROC)] |
| NC1 | DOOR3: [COM] |
| COM2 | /TBD/ |
| NC2 | /TBD/ |

---

#### Geraet: RFID Reader
| Anschluss | Verbunden mit |
| :--- | :--- |
| VCC | /TBD/ |
| GND | /TBD/ |
| RS485 A | RP2350: [RS485 A] |
| RS485 B | RP2350: [RS485 B] |
| Display | LCD RFID Panel: [Eingang] |
| SPI MOSI | Drucksensor 1: [MOSI], Drucksensor 2: [MOSI] |
| SPI MISO | Drucksensor 1: [MISO], Drucksensor 2: [MISO] |
| SPI SCK | Drucksensor 1: [SCK], Drucksensor 2: [SCK] |
| SPI CS1 | Drucksensor 1: [CS] |
| SPI CS2 | Drucksensor 2: [CS] |

---

#### Geraet: LCD RFID Panel
| Anschluss | Verbunden mit |
| :--- | :--- |
| Eingang | RFID Reader: [Display] |
| VCC | /TBD/ |
| GND | /TBD/ |

---

#### Geraet: ESP (Top)
| Anschluss | Verbunden mit |
| :--- | :--- |
| VCC | /TBD/ |
| GND | /TBD/ |
| I/O | /TBD/ |

---

#### Geraet: Status LEDs (HMI)
| Geraet | Anschluss + | Anschluss - | Verbunden mit |
| :--- | :--- | :--- | :--- |
| Status LED rot | A | K | RP2350: [Ausgang 1], K -> /TBD/ GND |
| Status LED gelb | A | K | RP2350: [Ausgang 2], K -> /TBD/ GND |
| Status LED gruen | A | K | RP2350: [Ausgang 3], K -> /TBD/ GND |
| Status LED blau | A | K | RP2350: [Ausgang 4], K -> /TBD/ GND |

---

### Externe Anzeige

#### Geraet: Anzeige LEDs (extern)
| Geraet | Anschluss + | Anschluss - | Verbunden mit |
| :--- | :--- | :--- | :--- |
| Anzeige LED rot | A | K | RP2350: [Ausgang 5], K -> /TBD/ GND |
| Anzeige LED gelb | A | K | RP2350: [Ausgang 6], K -> /TBD/ GND |
| Anzeige LED gruen | A | K | RP2350: [Ausgang 7], K -> /TBD/ GND |
| Anzeige LED blau | A | K | RP2350: [Ausgang 8], K -> /TBD/ GND |

---

### Maschine – Bewegungsachsen

#### Geraet: Schrittmotor X (ST4118M1206-A / geplant ST4118L3004-A)
| Anschluss | Verbunden mit |
| :--- | :--- |
| A+ | DM860T_X: [A+] |
| A- | DM860T_X: [A-] |
| B+ | DM860T_X: [B+] |
| B- | DM860T_X: [B-] |

---

#### Geraet: Schrittmotor Y (PKP266D28A2)
| Anschluss | Verbunden mit |
| :--- | :--- |
| A+ | DM860T_Y: [A+] |
| A- | DM860T_Y: [A-] |
| B+ | DM860T_Y: [B+] |
| B- | DM860T_Y: [B-] |

---

#### Geraet: Endschalter X (NO)
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | Ruida: [CN4-1 (GND)] |
| NO | Ruida: [CN4-4 (LMTX-)] |

---

#### Geraet: Endschalter Y (NO)
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | Ruida: [CN4-1 (GND)] |
| NO | Ruida: [CN4-2 (LMTY-)] |

---

### Maschine – Safety und Interlocks

#### Geraet: DOOR1 (NO – WP-Kette)
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | Laser PSU: [WP] |
| NO | DOOR2: [COM] |

---

#### Geraet: DOOR2 (NO – WP-Kette)
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | DOOR1: [NO] |
| NO | Water_Flow_Relais: [COM1] |

---

#### Geraet: DOOR3 (NC – DRPROC-Kette)
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | E_Stop: [NC1] |
| NC | DOOR4: [COM] |

---

#### Geraet: DOOR4 (NC – DRPROC-Kette)
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | DOOR3: [NC] |
| NC | Ruida: [CN2-1 (GND)] |

---

#### Geraet: Chiller_Alarm Eingang
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | Water_Flow_Relais: [NO1] |
| NC | Laser PSU: [GND] |

---

### Infrastruktur und Einspeisung

#### Geraet: Versorgung Phase 1 (Supply_1)
| Anschluss | Verbunden mit |
| :--- | :--- |
| L1 | Key_Switch: [IN1] |
| N1 | Key_Switch: [IN2] |
| PE1 | /TBD/ |

---

#### Geraet: Versorgung Phase 2 (Supply_2)
| Anschluss | Verbunden mit |
| :--- | :--- |
| L2 | LV_Relais: [COM1] |
| N2 | LV_Relais: [COM2] |
| PE2 | /TBD/ |

---

### Luft und Optik

#### Luftpfad (Air-Assist)
Kompressor/Zufuhr -> /TBD/ Ventil/Regelung -> Duese am Laserkopf

#### Abluftpfad
Arbeitsraum -> Abluftleitung -> /TBD/ Luefter -> Abluftausgang

#### Geraet: Filterturm
| Anschluss | Verbunden mit |
| :--- | :--- |
| Kompressor L | Relais Kompressor: [NO1] |
| Kompressor N | Relais Kompressor: [NO2] |
| Ventilation L | Relais Ventilation: [NO1] |
| Ventilation N | Relais Ventilation: [NO2] |

---

#### Geraet: Drucksensor 1
| Anschluss | Verbunden mit |
| :--- | :--- |
| VCC | /TBD/ |
| GND | /TBD/ |
| MOSI | RFID Reader: [SPI MOSI] |
| MISO | RFID Reader: [SPI MISO] |
| SCK | RFID Reader: [SPI SCK] |
| CS | RFID Reader: [SPI CS1] |

---

#### Geraet: Drucksensor 2
| Anschluss | Verbunden mit |
| :--- | :--- |
| VCC | /TBD/ |
| GND | /TBD/ |
| MOSI | RFID Reader: [SPI MOSI] |
| MISO | RFID Reader: [SPI MISO] |
| SCK | RFID Reader: [SPI SCK] |
| CS | RFID Reader: [SPI CS2] |

#### Optischer Pfad
Laserroehre -> Spiegel 1 -> Spiegel 2 -> Spiegel 3 -> Linse -> Werkstueck

---

### Offene Punkte
- PE-Fuehrung aller Geraete vollstaendig dokumentieren
- LV_Relais und Flow_Relais Spulenversorgung klaeren
- LED Kathoden: gemeinsame GND-Leitung oder Einzelwiderstaende klaeren
- ESP Pinout nachtragen
- Luftkomponenten (Ventiltyp, Schlauchdimensionen, Luefterdaten) konkretisieren
- WP1 Fail-Safe Logik mit Ruida-Parametern final pruefen

## Teststatus

- Gesamtverdrahtung: in Arbeit
- Safety-Kette: in Arbeit
- Laserfreigabe: offen
- Achsenverdrahtung: weitgehend beschrieben, Abnahme offen
- HMI / Peripherie: offene Versorgung und I/O-Zuordnung vorhanden

