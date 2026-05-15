# Dokumentationsstruktur

Diese Seite beschreibt die Zielstruktur fuer die komplette Lasercutter-Dokumentation.
Sie ist als Arbeitsgeruest gedacht, damit Planung, Verdrahtung, Mechanik und Inbetriebnahme getrennt, aber konsistent dokumentiert werden.

## Zielprinzipien

- Eine Quelle der Wahrheit pro Fachbereich.
- Jede Baugruppe hat Zweck, Schnittstellen, Verdrahtung, Material und Teststatus.
- Offene Punkte werden explizit als offene Punkte gefuehrt, nicht verteilt als implizite Luecken.
- Diagramme werden aus einer pflegbaren Quelldatei erzeugt.

## Empfohlene Seitenstruktur

### 1. Einstieg und Systemuebersicht

- Projektziel und Scope
- Gesamtarchitektur des Lasercutters
- Aktueller Stand der Revision
- Linkliste zu allen Unterseiten

Empfohlene Seiten:
- Home
- Laser-Cutter-Revision

### 2. Anforderungen und Zielbild

- Welche Funktionen der Laser haben muss
- Sicherheitsanforderungen
- Leistungsziele
- Rahmenbedingungen wie Budget, Platz, Versorgung und Wartbarkeit

### 3. Elektronik

- Schaltschrankaufbau
- Stromverteilung
- Ruida / Steuerung
- Motoren und Treiber
- Laser-PSU und Interlocks
- HMI / Bedienpanel
- Sensorik, Relais und Anzeigen

Empfohlene Unterseiten:
- Revision:-Elektronik
- Verdrahtungsplan
- Schaltschrank / Komponentenliste
- I/O-Matrix

### 4. Mechanik

- Rahmen und Bewegungsachsen
- Linearfuehrungen
- Schleppketten
- Montagepunkte
- Wartungszugang

### 5. Optik

- Laserroehre
- Spiegel
- Linse
- Strahlpfad
- Justage und Wartung

### 6. Sicherheit

- Not-Halt
- Tueren / Interlocks
- Chiller / Wasserfluss
- Erdung / PE-Konzept
- Freigabelogik

### 7. Inbetriebnahme und Test

- Vorabpruefungen
- Erstes Einschalten
- Achsen testen
- Laserfreigabe testen
- Sicherheitskette testen
- Abnahmeprotokoll

### 8. Material und Beschaffung

- Stueckliste pro Baugruppe
- Bestellstatus
- Alternativen und Ersatzteile

### 9. Aenderungen und Entscheidungen

- Entscheidungsliste
- Begruendungen
- Veraltete Varianten und warum sie verworfen wurden

## Praktische Regel fuer jede Unterseite

Jede Seite sollte nach Moeglichkeit diese Abschnitte enthalten:

1. Zweck
1. Komponenten / Material
1. Anschluesse und Schnittstellen
1. Verdrahtung oder Aufbau
1. Offene Punkte
1. Test- oder Abnahmestatus

## Kurzempfehlung fuer euren aktuellen Stand

Die vorhandene Struktur ist als Startpunkt gut, aber sie braucht noch eine klare Trennung zwischen:

- Zielbild und Anforderungen
- konkrete Verdrahtung
- offene Punkte
- Inbetriebnahme und Tests

Wenn ihr diese vier Dinge getrennt fuehrt, wird die Doku deutlich brauchbarer fuer einen kompletten Neuaufbau.