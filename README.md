# IFC MODELL EDU · AR-Blatt (Prototyp)

Gedrucktes A4-Blatt + QR-Code → IFC-Modell in Augmented Reality auf dem Blatt, direkt im Handy-Browser (iPhone und Android), ohne App.

- **Am PC öffnen:** zeigt das druckfertige Blatt (Sohle M 1:50, 4 ArUco-Marken, QR, 100-mm-Kontrollmaß). Der QR zeigt automatisch auf die Adresse dieser Seite.
- **QR mit dem Handy scannen → „Kamera starten“:** Modell steht auf der Sohle, Schnitte Alles / OG / EG / Sohle, Element antippen → IFC-Daten (GlobalId, Geschoss, OZ).

Druckfertiges Blatt: [AR-Blatt_Cubo2G_A4.pdf](AR-Blatt_Cubo2G_A4.pdf) – QR öffnet https://gomeze-1.github.io/Edu-QR/#ar

Testmodell: `Cubo_Prueba_360_2G.ifc` (EG + OG, 17 Elemente).
Druck: A4 quer, Skalierung 100 %. Kamera benötigt HTTPS (GitHub Pages erfüllt das).

Drittsoftware (MIT): three.js r149, js-aruco2, qrcode-generator – siehe `THIRD_PARTY_LICENSES.txt`.
