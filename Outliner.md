## Szenariobeschreibung:

Anschluss einer LED-Matrix an ein Arduino welches über ein Handy angesprochen wird.
Auf dieser Matrix wird entweder ein Bild oder eine Zeichenkette dargestellt.
Diese Daten werden vom Handy via Bluetooth bereitgestellt.
Die App bietet die Möglichkeit ein Bild aufzunehmen oder ein bereits vorhandenes aus der Galerie auszuwählen.
Die Bilder werden auf der Handyapp in 16x16 Binärbilder konvertiert und können vorher angepasst werden. Hierfür öffnet sich ein zusätzliches Fenster in dem ein quadratischer Auschnitt aus dem gewählten Bild ausgeschnitten werden kann.
Das Binärbild wird erstellt durch Umwandlung in ein Grauwertbild, anschließender Reduktion auf 16x16 Pixel und einer abschließenden Schwellwertreduktion.
Es wird die Möglichkeit zu Lauftext und Diashow geben.
Das Arduino übernimmt anschließend diese Darstellung auf einer 16x16 Matrix.
Erweiterung:
Anzeige von Terminen / Benachrichtigungen der Apps (Whatsapp u.co.)

## Hardware:
   * Komponenten:
        * Arduino Board
        * MAX7219 4 in 1 Dot Matrix
        * Bluetooth Modul (bsp. tinxi HC-05 6 Pin Wireless Transceiver Modul Serial)
        * Breadboard + Kabel
   * Technologien:
        * Bluetooth
   * Architektur (System/Software):
        * maxMatrix (max7219) für Arduino
        * Android Studio (IntelliJ) in Java für App

## Risiken:
   * Matrizen lassen sich nicht vernünftig zusammenfassen/bedienen
   * Bluetoothverbindung kann nicht aufgebaut werden

## Komplexität:
   * Mittlere Komplexität, da keine Kenntnisse von Bluetooth und Androidprogrammierung vorhanden.

## Zeitplan:
   * 08.11.18: Hardware zusammengebaut, Handyemulator und erste Testversuche
   * 22.11.18: Miniaturistische GUI für Testzwecke und erste Buchstaben darstellbar
   * 06.11.18: Kommunikation über Bluetooth funktioniert
   * 20.11.18: Bilderkonvertierung und Übertragung der Bilder funktioniert.
   * 10.01.19: GUI 
   * 16.01.19: Paperabgabe
   * 24.01.19: Präsentationen

### Optionale Erweiterungen
   * Verschiedene Filter zum anpassen
   * Icons anzeigen, bei Benachrichtigung der Apps

