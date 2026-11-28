# IFC MODELL EDU · AR-Blatt (Prototyp)

**EDU-AR Viewer 6.0** – Plattform für AR-Projekte aus **BIM-LG / IFC MODELL EDU** (Parche 06, Reiter «AR · QR»).

Je Projekt ein QR-Code → drei Wege ohne App: **Auf dem QR-Blatt** (maßstäblicher Grundriss, 12 ArUco-Marken) · **Im Raum** (Android WebXR, iPhone Apple AR – bis 1:1 begehbar) · **Rundgang** (jedes Gerät, Gyro-Blick, Treppen begehbar). Darstellungen: Architektur, Rohbau, Weißmodell, IFC-Farben; Ebenen nach Geschoss und Bauteil; Element antippen → GlobalId, Geschoss, OZ und LV-Positionen.

- Adresse eines Projekts: `https://gomeze-1.github.io/Edu-QR/#p=<kurzname>` · alle Projekte: `#projekte` · Demo-Würfel (alte QR-Blätter): `#ar`
- Veröffentlichen, Aktualisieren, Entfernen und Drucken (AR-Blatt A4, QR-Karte A6, Aushang A4) geschieht in IFC-EDU › Reiter **AR · QR**.

Aufbau: `index.html` (Viewer) · `viewer.json` · `projects/index.json` · `projects/<kurzname>/project.json · geo.json · thumb.jpg` (Format edu-ar/1).

Druckfertiges Blatt: [AR-Blatt_Cubo2G_A4.pdf](AR-Blatt_Cubo2G_A4.pdf) – QR öffnet https://gomeze-1.github.io/Edu-QR/#ar

Testmodell: `Cubo_Prueba_360_2G.ifc` (EG + OG, 17 Elemente).

**Tracking v4:** Blatt v2 mit 12 Marken (alte Blätter mit 4 Marken funktionieren weiter, aber unruhiger) · Erkennung in zwei Web Workern (halbe Auflösung, volle nur bei Bedarf) · Lage robust per Gauss-Newton über alle Ecken, auffällige Marken werden verworfen · angezeigt wird genau das analysierte Kamerabild mit seiner Lage (Modell klebt am Papier) · Gyroskop-Fusion mit Selbstkalibrierung (24 Achsen-Zuordnungen, Zeitversatz) · Filter mit Rausch-Totband.
Druck: A4 quer, Skalierung 100 %. Kamera benötigt HTTPS (GitHub Pages erfüllt das).

Drittsoftware (MIT): three.js r149, js-aruco2, qrcode-generator – siehe `THIRD_PARTY_LICENSES.txt`.
