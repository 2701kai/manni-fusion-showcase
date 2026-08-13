# Manni-Fusion

**Yes, we CAD.**

Skizzieren, extrudieren, drucken. Ein kleines CAD für den
Hausgebrauch: 2D-Skizze zeichnen, Features stapeln, als STL an den
Slicer geben oder als STEP exportieren. Keine Cloud, kein Konto, kein
Abo, keine Dokumentgrenze - die Dateien liegen bei dir.

![Manni-Fusion](docs/manual/uebersicht.png)

## Was es kann

- **Skizzieren:** Rechteck, Kreis, Kontur mit Bögen, Spline, Ellipse
  per Griff - Maße direkt an den orangen Griffen ändern, exakte Werte
  im Eigenschaften-Feld.
- **Features stapeln:** Hinzufügen, Ausschneiden, Kanten runden und
  fasen, Bohrungen inkl. Gewinde-Kernloch, DIN-912-Preset und
  Lochkreis, Grundkörper inkl. Zahnrad (echte Evolventenverzahnung),
  Text, Drehen, Feder, STEP-Teile einfügen.
- **Parameter mit Formeln:** `L = 60` anlegen, in jedem Maßfeld `L/2 - 5`
  rechnen lassen - ein Wert ändert sich, das ganze Teil folgt.
- **Foto als Zeichenunterlage:** altes Teil fotografieren, nachzeichnen,
  zwei Punkte kalibrieren - den Maßstab rechnet die App selbst.
- **Technische Zeichnung:** bemaßtes PDF in Dreitafelprojektion mit
  Schriftfeld - Bohrungen beschriften sich selbst.
- **Schnittansicht und Überhang-Prüfung** direkt in der 3D-Ansicht.
- **DXF-Import, STL/STEP-Export,** Ein-Klick-Übergabe an den Slicer.
- **Offline:** Projekte sind kleine JSON-Dateien, automatisch minütlich
  gesichert. Deutsch und Englisch.

Echter CAD-Kern (OpenCASCADE B-rep): Exporte sind echte CAD-Geometrie,
keine Mesh-Näherung.

## Technische Zeichnung auf Knopfdruck

![Technische Zeichnung als bemaßtes PDF](docs/manual/zeichnung.png)

Draufsicht, Vorderansicht und Seitenansicht mit verdeckten Kanten,
Gesamtmaßen und Schriftfeld - "2x M6 (Kernloch Ø5)" steht automatisch
an der richtigen Stelle, weil die App weiß, was sie gebohrt hat.

## Schnittansicht

![Schnittansicht mit verschiebbarer Ebene](docs/manual/schnitt.png)

Eine verschiebbare Ebene schneidet das Teil auf - Wandstärken und
innere Bohrungen auf einen Blick. Die Überhang-Prüfung färbt Flächen
orange, die beim Drucken Stützen bräuchten.

## Benutzerhandbuch

Das komplette **[Benutzerhandbuch](user-manual.md)** erklärt alles mit
Bildern - vom ersten Strich bis zum Teil auf dem Drucker.

## Quellcode und Installer

Die Entwicklung ist privat (aktuelle Iteration: v9). Windows-Installer
und Testversionen auf Anfrage.
