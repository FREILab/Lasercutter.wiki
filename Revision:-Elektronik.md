Hier wird die Änderung der Elektronik des Laser Cutters dokumentiert

# Einleitung
Ausgangslage ist ein modifizierter lasersur:

<a href="https://github.com/user-attachments/assets/09b9b2c6-7833-4617-998c-ad98c0e6500f" target="_blank">
  <img src="https://github.com/user-attachments/assets/09b9b2c6-7833-4617-998c-ad98c0e6500f" width="800" alt="Lasersaur_alt">
</a>

Es wird im wesentlichen fast die ganze elektronik getauscht. Daher sollte als aller erstes ein sauberes Schaltbild von der neuen laser elektronik erstellt werden.

Als Ausgangspunkt kann ein typisches Schaltbild des neuen Controllers Ruida 6442 verwendet werden:
<a href="https://github.com/user-attachments/assets/2b3853b1-c2e9-47e8-8a52-639d8fde68d8" target="_blank">
  <img src="https://github.com/user-attachments/assets/2b3853b1-c2e9-47e8-8a52-639d8fde68d8" width="800" alt="Ruida_example">
</a>

# Änderungen:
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

## Laser Control
Der Ruida Controller empfiehlt für CO2 röhren die analoge steuern statt der PWM Steuerung. Daher wird hier die Steuerung etwas angepasst.
Es wird auch eine safety loop an dem WP implementiert

| Pin (Ruida) | Signal Name | Laser-PSU | Extern / Sicherheit | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| NC5-1 | GND | GND | Masse-Schiene | Gemeinsame Masse für alle Komponenten |
| NC5-2 | L-ON1 | TL | - | Laser-Aktivierung |
| NC5-3 | LPWM1 | - | - | PWM-Signal (optional) |
| NC5-4 | WP1 | - | Türschalter / Deckel | Ruida überwacht Gehäuse-Sicherheit |
| NC5-5 | L-AN1 | IN | - | Analoge Leistung (0-5V) |
| &nbsp; | &nbsp; | WP | Wasserkühlung / Chiller | PSU überwacht direkt den Durchfluss |
| &nbsp; | &nbsp; | TH | - | unbenutzt |
| &nbsp; | &nbsp; | 5V | - | Hilfsspannung |

## Geraeteliste nach Compartments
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
| Micro SPS | Steuerlogik fuer Relais/Peripherie |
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
| LCD HMI Panel | Bedienpanel am HMI-Port |
| Key_Switch | Schluesselschalter |
| Power_Switch | Ein-/Ausschalter |
| E-Stop | Not-Halt Taster |
| RFID Reader | Zugangskontrolle |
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
| Air-Assist Pfad (Quelle/Ventil/Duese) | Im Wiring nur als Pfad, Details offen |
| Abluftpfad (Kanal/Luefter/Ausgang) | Im Wiring nur als Pfad, Details offen |
| Laserroehre | Quelle des optischen Pfads |
| Spiegel 1 | Optische Umlenkung |
| Spiegel 2 | Optische Umlenkung |
| Spiegel 3 | Optische Umlenkung |
| Linse | Fokussierung auf Werkstueck |

---

## Redesign-Verbindungen (nach Geraeten)
Diese Uebersicht ist bewusst einfach aufgebaut: pro Geraet eine Anschlussliste.

### Kette X-Achse
Ruida -> Schrittmotor Treiber X -> Schrittmotor X

#### Geraet: Ruida RDC644G/S (relevant fuer X)
| Anschluss am Ruida | Verbunden mit | Funktion |
| :--- | :--- | :--- |
| AXISX Pin 1 (DIR_X) | DM860T_X DIR- | Richtung X |
| AXISX Pin 2 (PUL_X) | DM860T_X PUL- | Step/Puls X |
| AXISX Pin 3 (+5V_X) | DM860T_X PUL+ und DIR+ | Signal-Common X |

#### Geraet: Schrittmotor Treiber X (DM860T_X)
| Anschluss am Treiber | Verbunden mit | Hinweis |
| :--- | :--- | :--- |
| 48V (AC1) | Netzteil 48V (+48V) | Versorgung Plus |
| GND (AC2) | Netzteil 48V (0V) | Versorgung Minus |
| STEP- (PUL-) | Ruida AXISX Pin 2 (PUL_X) | Schritt-Signal |
| STEP+ (PUL+) | Ruida AXISX Pin 3 (+5V_X) | Common fuer STEP |
| DIR- | Ruida AXISX Pin 1 (DIR_X) | Richtungs-Signal |
| DIR+ | Ruida AXISX Pin 3 (+5V_X) | Common fuer DIR |
| A+ | Motor X A+ | Motorphase |
| A- | Motor X A- | Motorphase |
| B+ | Motor X B+ | Motorphase |
| B- | Motor X B- | Motorphase |
| ENA+/ENA- | nicht belegt | optional |
| BRK/ALM | nicht belegt | unbenutzt |

#### Geraet: Schrittmotor X
| Anschluss am Motor | Verbunden mit |
| :--- | :--- |
| A+ | DM860T_X A+ |
| A- | DM860T_X A- |
| B+ | DM860T_X B+ |
| B- | DM860T_X B- |

### Kette Y-Achse
Ruida -> Schrittmotor Treiber Y -> Schrittmotor Y

#### Geraet: Ruida RDC644G/S (relevant fuer Y)
| Anschluss am Ruida | Verbunden mit | Funktion |
| :--- | :--- | :--- |
| AXISY Pin 1 (DIR_Y) | DM860T_Y DIR- | Richtung Y |
| AXISY Pin 2 (PUL_Y) | DM860T_Y PUL- | Step/Puls Y |
| AXISY Pin 3 (+5V_Y) | DM860T_Y PUL+ und DIR+ | Signal-Common Y |

#### Geraet: Schrittmotor Treiber Y (DM860T_Y)
| Anschluss am Treiber | Verbunden mit | Hinweis |
| :--- | :--- | :--- |
| 48V (AC1) | Netzteil 48V (+48V) | Versorgung Plus |
| GND (AC2) | Netzteil 48V (0V) | Versorgung Minus |
| STEP- (PUL-) | Ruida AXISY Pin 2 (PUL_Y) | Schritt-Signal |
| STEP+ (PUL+) | Ruida AXISY Pin 3 (+5V_Y) | Common fuer STEP |
| DIR- | Ruida AXISY Pin 1 (DIR_Y) | Richtungs-Signal |
| DIR+ | Ruida AXISY Pin 3 (+5V_Y) | Common fuer DIR |
| A+ | Motor Y A+ | Motorphase |
| A- | Motor Y A- | Motorphase |
| B+ | Motor Y B+ | Motorphase |
| B- | Motor Y B- | Motorphase |
| ENA+/ENA- | nicht belegt | optional |
| BRK/ALM | nicht belegt | unbenutzt |

#### Geraet: Schrittmotor Y
| Anschluss am Motor | Verbunden mit |
| :--- | :--- |
| A+ | DM860T_Y A+ |
| A- | DM860T_Y A- |
| B+ | DM860T_Y B+ |
| B- | DM860T_Y B- |

### Weitere Geraete (kurz)

#### Geraet: Netzteil 48V
| Anschluss | Verbunden mit |
| :--- | :--- |
| +48V | DM860T_X AC1, DM860T_Y AC1 |
| 0V | DM860T_X AC2, DM860T_Y AC2 |

#### Geraet: Netzteil 24V
| Anschluss | Verbunden mit |
| :--- | :--- |
| 24V | Ruida CN1 Pin 6 (+24V), Water_Flow_Relais COM2 |
| 0V | Ruida CN1 Pin 1 (GND) |

#### Geraet: Laser PSU
| Anschluss | Verbunden mit | Hinweis |
| :--- | :--- | :--- |
| GND | Ruida CN5 Pin 1 (GND) | Masse |
| TL | Ruida CN5 Pin 2 (L-ON1) | Laser Fire |
| IN | Ruida CN5 Pin 5 (L-AN1) | Analogsteuerung |
| WP | Safety-Kette (DOOR1 -> DOOR2 -> Water_Flow_Relais -> Chiller_Alarm -> GND) | Schutzkreis |
| TH | nicht belegt | unbenutzt |

### Schalter (kurz)

#### Geraet: Endschalter X
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | Ruida CN4 Pin 1 (GND) |
| NO | Ruida CN4 Pin 4 (LMTX-) |

#### Geraet: Endschalter Y
| Anschluss | Verbunden mit |
| :--- | :--- |
| COM | Ruida CN4 Pin 1 (GND) |
| NO | Ruida CN4 Pin 2 (LMTY-) |

#### Geraet: E-Stop / Tuerkette
| Anschluss | Verbunden mit |
| :--- | :--- |
| Ruida CN2 Pin 3 (DRPROC) | E_Stop COM1 |
| E_Stop NC1 | DOOR3 COM |
| DOOR3 NC | DOOR4 COM |
| DOOR4 NC | Ruida CN2 Pin 1 (GND) |

### Luft und Optik (Kurzform)

#### Luftpfad
Kompressor/Zufuhr -> Air-Assist Ventil/Regelung -> Duese

#### Abluftpfad
Arbeitsraum -> Abluftleitung -> Luefter -> Abluftausgang

#### Optischer Pfad
Laserroehre -> Spiegel 1 -> Spiegel 2 -> Spiegel 3 -> Linse -> Werkstueck

### Offene Punkte
- Laser_Switch als eigener Block im d2 nachtragen
- PE-Fuehrung vollstaendig dokumentieren
- Luftkomponenten (Ventiltyp, Leitungswege, Luefterdaten) konkretisieren
- WP1 Fail-Safe Logik mit Ruida-Parametern final pruefen

