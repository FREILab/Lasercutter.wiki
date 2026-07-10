# Verdrahtung — Power-Platte (Präfix `P`)

> Heimatdatei aller `P…`-Klemmen. Konventionen & Legende: [Verdrahtungsplan](Verdrahtungsplan.md#1-konventionen-kanonisch-für-alle-plattendateien).
> Rolle: **Netzeinspeisung hinten** — Hauptschalter, PE-Sammelschiene, Verteilung L1/L2 (230V A/B).

## Geräte auf dieser Platte

| Gerät | Rolle |
| :--- | :--- |
| Netzeinspeisung | 230V-Zuleitung L/N/PE |
| Hauptschalter (Drehgriff) | Netzfreischaltung, exponiert |
| PE-Sammelschiene | zentraler Schutzleiterknoten (`P0`) |
| 230V A (L1) | Versorgungszweig Laser-Freigabekette |
| 230V B (L2) | Versorgungszweig Schaltschrank/Schaltorgane |

## P0 — PE-Sammelschiene (grün-gelb)

Ein durchgehender PE-Knoten; Heimat des gesamten Schutzleiterkonzepts.

| Klemme | Netz | Farbe | Brücke | Abgriff / Ziel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| P0:1 | PE | gn-ge | Einspeisung | ← Netz-PE | 🔧 |
| P0:2..n | PE | gn-ge | durchgebrückt | Hauptschalter-Gehäuse; **PE-Feed** zu allen Platten (Main, Hintere, HMI) und deren Geräten (PSUs, Laser PSU, externe 230V-Verbraucher) | 🔧 |

> PE-Vollständigkeit ist offener Punkt (Konflikt 🔧7). Jedes Gerät mit Metallgehäuse/230V bekommt PE von P0.

## P1 — 230V Einspeisung & Verteilung

| Klemme | Netz | Farbe | Brücke | Schrankseite | Feldseite | Kabel | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| P1:1 | L (Netz) | schwarz | — | Hauptschalter:IN_L | ← Netz L | P1:1 | 🔧 |
| P1:2 | N (Netz) | blau | — | Hauptschalter:IN_N | ← Netz N | P1:2 | 🔧 |
| P1:3 | L (nach HS) | schwarz | →P1:5, P1:7 | Hauptschalter:OUT_L | — | P1:3 | ✅ |
| P1:4 | N (nach HS) | blau | →P1:6, P1:8 | Hauptschalter:OUT_N | — | P1:4 | ✅ |
| P1:5 | **L1** — 230V A | schwarz | Brücke P1:3 | — | → HMI `H2:1` (Freigabekette) | W-230-PH | 🔧 |
| P1:6 | N — 230V A | blau | Brücke P1:4 | — | → HMI `H2:2` | W-230-PH | 🔧 |
| P1:7 | **L2** — 230V B | schwarz | Brücke P1:3 | — | → Main `X0:1` (HSC-Eingang) | W-230-PM | ✅ |
| P1:8 | N — 230V B | blau | Brücke P1:4 | — | → Main `X0:2` | W-230-PM | ✅ |

> **L1 = 230V A** (Laser-Freigabekette, Richtung HMI) · **L2 = 230V B** (Schaltorgane/PSUs, Richtung Main-Platte).

## Schnittstellen (Referenzen)

| Nach Platte | Über | Betrifft |
| :--- | :--- | :--- |
| Main-Platte | W-230-PM → `X0:1/2` | 230V B speist HSC/LVR/PSUs |
| HMI-Panel | W-230-PH → `H2:1/2` | 230V A in die Laser-Freigabekette |
| alle Platten | PE-Feed von `P0` | Schutzleiter |

## Offene Punkte (Power-Platte)
- PE-Konzept: Führung P0 → alle Platten final dokumentieren (🔧7).
- Klärung, ob L1/L2 aus einem oder zwei Netz-Zuleitungen gespeist werden.
