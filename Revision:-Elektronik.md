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

