# I/O-Matrix

Diese Seite fasst die relevanten Ein- und Ausgaenge der neuen Lasercutter-Elektronik zusammen.
Sie ist als Schnellreferenz gedacht und verweist auf die detaillierte Verdrahtung in [Revision:-Elektronik](Revision:-Elektronik.md).

## Legende

- IN: Eingang
- OUT: Ausgang
- I/O: bidirektional oder logisch gekoppelt
- TBD: noch nicht final festgelegt

## Steuerung: Ruida RDC644G/S

### Ausgaenge der Ruida

| Signal | Typ | Ziel / Funktion | Status |
| :--- | :--- | :--- | :--- |
| CN1-2 OUT2 | OUT | offen / noch nicht belegt | TBD |
| CN1-3 OUT1 | OUT | offen / noch nicht belegt | TBD |
| CN1-4 STATUS | OUT | offen / noch nicht belegt | TBD |
| CN1-5 WIND | OUT | offen / noch nicht belegt | TBD |
| CN4-4 LMTX- | IN | Endschalter X (NO) | ok |
| CN4-2 LMTY- | IN | Endschalter Y (NO) | ok |
| CN5-2 L-ON1 | OUT | Laser PSU TL | ok |
| CN5-3 LPWM1 | OUT | optional / unbenutzt | offen |
| CN5-4 WP1 | IN | Wasser- / Tuerkette ueber Water_Flow_Relais und WP_10k | ok |
| CN5-5 L-AN1 | OUT | Laser PSU IN | ok |
| HMI | I/O | LCD HMI Panel | ok |

### Eingaenge der Ruida

| Signal | Typ | Quelle / Funktion | Status |
| :--- | :--- | :--- | :--- |
| CN2-3 DRPROC | IN | E-Stop / DRPROC-Sicherheitskette | ok |
| CN2-2 FOOTSW | IN | nicht belegt | TBD |
| CN2-4 SHOT | IN | nicht belegt | TBD |
| CN2-5 IN1 | IN | nicht belegt | TBD |
| CN4-1 GND | REF | gemeinsame Masse fuer Endschalter X/Y | ok |
| CN5-1 GND | REF | Masse Laser PSU / WP-Kette | ok |

## Achsen

| Signal | Typ | Quelle | Ziel | Status |
| :--- | :--- | :--- | :--- | :--- |
| AXISX DIR_X | OUT | Ruida | DM860T_X DIR- | ok |
| AXISX PUL_X | OUT | Ruida | DM860T_X PUL- | ok |
| AXISX +5V_X | REF | Ruida | DM860T_X DIR+/PUL+ | ok |
| AXISY DIR_Y | OUT | Ruida | DM860T_Y DIR- | ok |
| AXISY PUL_Y | OUT | Ruida | DM860T_Y PUL- | ok |
| AXISY +5V_Y | REF | Ruida | DM860T_Y DIR+/PUL+ | ok |

## Laser und Leistung

| Signal | Typ | Quelle | Ziel | Status |
| :--- | :--- | :--- | :--- | :--- |
| CN5-2 L-ON1 | OUT | Ruida | Laser PSU TL | ok |
| CN5-5 L-AN1 | OUT | Ruida | Laser PSU IN | ok |
| Laser PSU WP | IN | DOOR1 / DOOR2 / Water_Flow_Relais / WP_10k | Sicherheitskette | ok |
| Laser PSU GND | REF | Ruida CN5-1 | gemeinsame Masse | ok |
| Laser PSU AC1/AC2 | I/O | Laser_Switch | Netzfreigabe Laser | ok |

## Safety-Kette

| Kette | Typ | Signalfluss | Status |
| :--- | :--- | :--- | :--- |
| DRPROC | IN | Ruida CN2-3 <- E-Stop <- DOOR3 <- DOOR4 | ok |
| WP | IN | Laser PSU WP <- DOOR1 <- DOOR2 <- Water_Flow_Relais <- Chiller_Alarm | ok |
| Chiller Alarm | IN | Water_Flow_Relais NO1 -> Chiller_Alarm -> Laser PSU GND | offen |

## Peripherie: RP2350-ETH-8DI-8RO

| Signal | Typ | Quelle / Ziel | Status |
| :--- | :--- | :--- | :--- |
| Versorgung + | IN | Netzteil 24V | ok |
| Versorgung - | REF | Netzteil 24V 0V | ok |
| RS485 A/B | I/O | RFID Reader | ok |
| Ausgang 1 | OUT | Status LED rot HMI | ok |
| Ausgang 2 | OUT | Status LED gelb HMI | ok |
| Ausgang 3 | OUT | Status LED gruen HMI | ok |
| Ausgang 4 | OUT | Status LED blau HMI | ok |
| Ausgang 5 | OUT | Anzeige LED rot extern | ok |
| Ausgang 6 | OUT | Anzeige LED gelb extern | ok |
| Ausgang 7 | OUT | Anzeige LED gruen extern | ok |
| Ausgang 8 | OUT | Anzeige LED blau extern | ok |
| weitere Eingaenge | IN | offen fuer spaetere Sensorik | TBD |

## Offene Punkte

- CN1-2 bis CN1-5 der Ruida sind noch nicht final belegt.
- Die Versorgung von RFID Reader, LCD RFID Panel und ESP (Top) fehlt noch in der Matrix.
- COIL-Ansteuerungen der Relais sind noch nicht dokumentiert.
- PE-Fuehrung und Schutzleiter-Konzept sind noch offen.

## Verweise

- [Revision:-Elektronik](Revision:-Elektronik.md)
- [Dokumentationsstruktur](Dokumentationsstruktur.md)