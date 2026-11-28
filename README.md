# IFC MODELL EDU · AR-Blatt (Prototyp)

Gedrucktes A4-Blatt + QR-Code → IFC-Modell in Augmented Reality auf dem Blatt, direkt im Handy-Browser (iPhone und Android), ohne App.

- **Am PC öffnen:** zeigt das druckfertige Blatt (Sohle M 1:50, 12 ArUco-Marken à 28 mm rund um den Rand, QR, 100-mm-Kontrollmaß). Der QR zeigt automatisch auf die Adresse dieser Seite.
- **QR mit dem Handy scannen → „Kamera starten“:** Modell steht auf der Sohle, Schnitte Alles / OG / EG / Sohle, Element antippen → IFC-Daten (GlobalId, Geschoss, OZ).

Druckfertiges Blatt: [AR-Blatt_Cubo2G_A4.pdf](AR-Blatt_Cubo2G_A4.pdf) – QR öffnet https://gomeze-1.github.io/Edu-QR/#ar

Testmodell: `Cubo_Prueba_360_2G.ifc` (EG + OG, 17 Elemente).

**Tracking v4:** Blatt v2 mit 12 Marken (alte Blätter mit 4 Marken funktionieren weiter, aber unruhiger) · Erkennung in zwei Web Workern (halbe Auflösung, volle nur bei Bedarf) · Lage robust per Gauss-Newton über alle Ecken, auffällige Marken werden verworfen · angezeigt wird genau das analysierte Kamerabild mit seiner Lage (Modell klebt am Papier) · Gyroskop-Fusion mit Selbstkalibrierung (24 Achsen-Zuordnungen, Zeitversatz) · Filter mit Rausch-Totband.
Druck: A4 quer, Skalierung 100 %. Kamera benötigt HTTPS (GitHub Pages erfüllt das).

Drittsoftware (MIT): three.js r149, js-aruco2, qrcode-generator – siehe `THIRD_PARTY_LICENSES.txt`.
