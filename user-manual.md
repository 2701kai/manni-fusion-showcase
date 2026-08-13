# Manni-Fusion - Benutzerhandbuch

Skizzieren, extrudieren, drucken. Dieses Handbuch erklärt alles, was die
App kann - vom ersten Strich bis zum Teil auf dem Drucker.

![Übersicht](docs/manual/uebersicht.png)

## 1. Installation

**Mit dem Installationsprogramm (empfohlen):** `manni-fusion-setup.exe`
doppelklicken. Die App wird nach `C:\manni-fusion` installiert, richtet
sich einmalig ein (braucht Internet, ein paar Minuten) und legt
Verknüpfungen ins Startmenü und auf den Desktop. Tipp: Rechtsklick auf
den Startmenü-Eintrag und "An Taskleiste anheften" wählen.

**Aus dem ZIP:** Archiv entpacken, `run.bat` doppelklicken. Der erste
Start richtet die Technik ein, danach läuft alles offline.

**Falls sich kein Fenster öffnet:** `run.bat --browser` startet die App
im normalen Internet-Browser. Alles funktioniert dort genauso.

## 2. Der Bildschirm

- **Werkzeugleiste (oben):** Zeichenwerkzeuge, Raster und Fang, Höhe und
  Extrudieren, An Slicer, Export, DXF, Drucker, Öffnen/Speichern, Sprache.
- **Skizze (links):** hier wird gezeichnet. Millimeterraster, rote
  X-Achse, grüne Y-Achse.
- **Feature-Leiste (links oben):** der Bauplan des Teils, Schritt für
  Schritt von unten nach oben.
- **3D-Ansicht (rechts):** das fertige Teil. Drehen mit gedrückter
  Maustaste, zoomen mit dem Rad.
- **Statusleiste (unten):** Mausposition in mm, Hinweise zum aktiven
  Werkzeug, Volumen des Teils.

Schwenken der Skizze: mittlere Maustaste ziehen, oder Leertaste halten
und mit links ziehen. Zoomen: Mausrad. Taste **F** passt die Ansicht ein.

## 3. Skizzieren

| Werkzeug | Bedienung |
|---|---|
| Auswählen | Form anklicken, ziehen verschiebt, Entf löscht |
| Rechteck (R) | von Ecke zu Ecke ziehen |
| Kreis (K) | vom Mittelpunkt nach außen ziehen |
| Linie/Kontur (P) | Punkte klicken (gerade Linien), **B** macht das nächste Segment zum Bogen, Enter oder Klick auf den ersten Punkt schließt, Esc bricht ab |
| Spline (S) | Punkte klicken, es entsteht eine glatte Kurve durch alle - ideal zum Nachzeichnen; Enter oder Klick auf den ersten Punkt schließt |
| Messen (M) | zwei Punkte klicken, der Abstand steht unten |

- **Raster und Fang:** oben umschaltbar (1 / 5 / 10 mm). Mit Fang landen
  alle Punkte sauber auf dem Raster.
- **Löcher:** einfach eine Form *in* eine andere zeichnen, sie wird
  automatisch zum Loch. Eine Form im Loch wird wieder zu Material (Insel).
- **Erst grob, dann genau:** zeichne ungefähr, stelle die Maße danach
  exakt ein - mit den Griffen oder im Eigenschaften-Feld rechts.

### Griffe: Maße direkt an der Form

![Griffe](docs/manual/griffe.png)

Eine angewählte Form zeigt orange Griffe mit gestrichelten Maßhilfen:

- **Ziehen** ändert das Maß direkt, mit Fang aufs Raster.
- **Klicken** öffnet ein kleines Eingabefeld direkt am Griff - Zahl
  eintippen, Enter, fertig.
- Zieht man einen **Kreis** nur an einer Achse, wird er zur **Ellipse**.
- Bei Polygonen und Konturen lässt sich jeder Eckpunkt einzeln ziehen.

### Eigenschaften-Feld

Rechts erscheinen die exakten Maße der angewählten Form: Position,
Breite und Höhe, Radien, Eckenradius (Rechtecke), Radius je Ecke
(Polygone), sogar der Bogenwert je Punkt (Konturen). Zahl ändern,
Enter drücken, die Skizze folgt.

### Rechtsklick

- **Auf einer Form:** Duplizieren, gespiegelt kopieren (X- oder
  Y-Achse), Löschen.
- **Auf leerer Fläche:** Einfügen, Ansicht einpassen, Neues Projekt.
- **Auf einer Feature-Zeile:** Umbenennen, Duplizieren, Löschen.

Außerdem: Strg+C kopiert, Strg+V fügt ein (auch in ein anderes
Feature), Strg+D dupliziert, Strg+Z / Strg+Y macht rückgängig / wieder her.

## 4. Features: der Bauplan des Teils

![Feature-Leiste](docs/manual/features.png)

Ein Teil entsteht Schritt für Schritt. Jede Zeile in der Feature-Leiste
ist ein Schritt, von oben nach unten ausgeführt. Die aktive Zeile wird
bearbeitet, die anderen erscheinen gestrichelt in der Skizze. Reihenfolge
ändern: Pfeile. Umbenennen: Doppelklick auf den Namen. Das Zeichen vorn
(Klick wechselt die Art):

- **+ Hinzufügen:** Skizze wird von der Ebene `ab z` um die Höhe nach
  oben zu Material.
- **- Ausschneiden:** Skizze fräst von `ab z` nach unten ins Teil
  (Taschen, Durchbrüche).
- **◠ Kanten:** rundet oder fast die Kanten des bisherigen Teils.
  Auswahl einfach nach Bereich: oben, unten, senkrecht oder alle.
- **⌀ Bohrungen:** siehe unten.
- **◆ Grundkörper:** Quader, Zylinder, Kegel, Kugel, Torus oder
  **Zahnrad** (Modul, Zähnezahl, Breite, Bohrung - echte
  Evolventenverzahnung) mit Maßen statt Skizze - als Material oder als
  Ausschnitt (eine ausgeschnittene Kugel ergibt eine Schale).
- **T Text:** prägt Beschriftungen erhaben auf oder vertieft ein.
  Größe, Drehung und Höhe/Tiefe im Eigenschaften-Feld.
- **⟳ Drehen:** ein Profil neben der grünen Achse wird um sie
  herumgedreht - Vasen, Knöpfe, Riemenscheiben. Der Winkel ist
  einstellbar (360 = voll), als Ausschnitt entsteht eine Rille.
- **∿ Feder:** Wicklungs- und Drahtdurchmesser, Steigung und Windungen
  angeben - fertig ist die Schraubenfeder.
- **⬢ STEP-Teil:** fertige CAD-Teile (Schrauben, Lager, Downloads aus
  dem Netz) einfügen - als Material oder Ausschnitt, drehbar und
  verschiebbar.

### Bohrungen

![Bohrungen](docs/manual/bohrungen.png)

Im Bohrungs-Feature setzt jeder Klick eine Bohrung, Ziehen verschiebt
sie, Entf löscht die angewählte. Rechts stehen die Parameter:

- **Art:** Durchgang, Zylindersenkung, Kegelsenkung oder **Gewinde
  (Kernloch)** - bei M3 bis M12 bohrt die App automatisch den richtigen
  Kernlochdurchmesser zum Gewindeschneiden oder für Einpressmuttern.
- **Tiefe:** 0 bedeutet durch alles, sonst Sacklochtiefe in mm.
- **Neigung und Richtung:** schräge Bohrungen bis 84 Grad, die kleine
  Linie an der Markierung zeigt die Richtung.
- **Lochkreis:** Anzahl und Durchmesser angeben, Knopf drücken, fertig
  ist der Schraubenkreis.
- **Schrauben-Preset:** DIN 912 (M3 bis M12) auswählen setzt
  Durchgangsloch und Kopfsenkung in einem Schritt.

### Parameter: einmal ändern, alles folgt

Links unten lassen sich benannte Werte anlegen (zum Beispiel `L = 60`).
In jedem Maßfeld darf statt einer Zahl eine Formel stehen: `L`, `L/2`,
`L/2 - 5`. Ändert man den Parameter, rechnen alle Felder nach, die ihn
benutzen - die Skizze folgt sofort. Praktisch für Teile, die es in
mehreren Größen gibt.

### Bild als Unterlage

**Bild** lädt ein Foto oder einen Scan als halbtransparente Unterlage
unter die Skizze - ideal, um ein altes Teil nachzuzeichnen. Zum
Nachzeichnen runder Formen eignet sich das **Spline-Werkzeug (S)**:
Punkte auf der Kontur anklicken, die Kurve läuft glatt hindurch. Danach
fragt die App nach zwei bekannten Punkten im Bild und dem echten
Abstand in mm und rechnet den Maßstab selbst aus. Rechtsklick auf
leere Fläche: Bild neu kalibrieren oder entfernen.

## 5. Projekte

- **Speichern / Öffnen:** sichert alles als kleine `.json`-Datei,
  beliebig viele, für immer wieder editierbar. Strg+S geht immer.
- **Zuletzt geöffnet:** das ▾ neben Öffnen.
- **Automatische Sicherung:** die App sichert jede Minute im
  Hintergrund. Nach einem Absturz bietet sie beim nächsten Start die
  letzte Sitzung zum Wiederherstellen an.
- **Neu:** leert Skizze und 3D-Ansicht komplett.

## 6. Exportieren und Drucken

- **An Slicer:** ein Klick exportiert das Teil und öffnet es direkt im
  Slicer. Bambu Studio oder OrcaSlicer wird automatisch gefunden, sonst
  öffnet das Standardprogramm für STL.
- **STL exportieren:** für Drucker und Slicer.
- **STEP exportieren:** echtes CAD-Format für andere Programme.

### Technische Zeichnung

![Zeichnung](docs/manual/zeichnung.png)

**Zeichnung** erstellt ein PDF im A4-Querformat: Draufsicht,
Vorderansicht und Seitenansicht mit verdeckten Kanten, Gesamtmaßen und
Schriftfeld (Datum, Maßstab, Volumen). Bohrungs-Features beschriften
sich selbst - "2x M6 (Kernloch Ø5)" steht automatisch an der richtigen
Stelle, weil die App weiß, was sie gebohrt hat.

### Schnittansicht und Überhang-Prüfung

![Schnitt](docs/manual/schnitt.png)

Oben rechts in der 3D-Ansicht: **Schnitt** schneidet das Teil mit einer
verschiebbaren Ebene auf - so sieht man Wandstärken und innere
Bohrungen. **Überhänge** färbt Flächen orange, die steiler als 45 Grad
nach unten zeigen und beim Drucken Stützen bräuchten.

### Drucker verbinden (Beta)

![Drucker](docs/manual/drucker.png)

Der Knopf **Drucker** sucht Bambu-Drucker im eigenen Netzwerk und
listet sie auf - einfach anklicken. Nur der **Zugangscode** muss einmal
vom Druckerdisplay abgetippt werden (Einstellungen → WLAN). Bei neuerer
Firmware dort auch den LAN-Modus aktivieren. "Verbindung testen" prüft
alles und speichert. Gedruckt wird weiterhin am Gerät bestätigt.

## 7. DXF-Import

**DXF importieren** holt Konturen aus alten Zeichnungen (AutoCAD und
Co.) direkt ins aktive Feature - Bögen inklusive, Zoll wird automatisch
in Millimeter umgerechnet. Nicht verwertbare Elemente (Texte,
Bemaßungen, offene Linienzüge) meldet die App als Hinweis.

## 8. Tastenkürzel

| Taste | Wirkung |
|---|---|
| R / K / P / S / M | Rechteck / Kreis / Kontur / Spline / Messen |
| B | im Konturwerkzeug: nächstes Segment als Bogen |
| Enter | Kontur schließen |
| Esc | abbrechen / Auswahl aufheben |
| Entf | Auswahl löschen |
| F | Ansicht einpassen |
| Leertaste halten | Skizze schwenken |
| Strg+S | Projekt speichern |
| Strg+Z / Strg+Y | rückgängig / wiederherstellen |
| Strg+C / V / D | kopieren / einfügen / duplizieren |

## 9. Wenn etwas klemmt

- **Kein Fenster beim Start:** `run.bat --browser` nutzen.
- **Meldung "Der Dateidialog konnte nicht geöffnet werden":** das
  App-Fenster in den Vordergrund holen und noch einmal versuchen.
- **Extrudieren meldet einen Fehler:** die Meldung nennt das betroffene
  Feature beim Namen - dort Konturen und Maße prüfen (überschneidet
  sich etwas? Radius zu groß? Höhe 0?).
- **Erster Start dauert lange:** einmalig lädt die App ihre Komponenten
  (braucht Internet). Danach läuft alles offline.
- **Drucker wird nicht gefunden:** Drucker eingeschaltet? Gleiches
  WLAN? Zugangscode korrekt? LAN-Modus am Gerät aktiv?
- **Bei Problemmeldungen:** unten rechts in der App steht die
  Versionsnummer - bitte immer mit angeben. Und die Datei
  `%USERPROFILE%\.manni-fusion\protokoll.txt` mitschicken, dort
  protokolliert die App, was schiefging.
