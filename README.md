# IFC MODELL EDU · AR-Blatt (Prototyp)

Ein QR-Code → **drei Wege**, das IFC-Modell zu erleben, direkt im Handy-Browser (iPhone und Android), ohne App:

1. **Auf dem QR-Blatt** – Kamera auf das gedruckte Blatt richten, das Modell steht genau auf der Sohle (1:50). 12 ArUco-Marken, synchrone Anzeige von Bild und Modell.
2. **Im Raum abstellen** – Boden/Tisch erkennen, Gebäude abstellen, mit zwei Fingern skalieren bis 1:1 und hineingehen. Android: WebXR (ARCore); iPhone: Apple AR Quick Look (`usdz/*.usdz`); sonst Google Scene Viewer (`usdz/Cubo_1zu1.glb`).
3. **Rundgang** – virtuell in Originalgröße um und durch das Gebäude gehen (Joystick/WASD), umsehen per Wischen oder durch Drehen des Handys, Drohnenblick, Geschosswechsel.

Alle Modi: Ebenen-Panel (Geschosse Dach/OG/EG/Sohle, Bauteile, Grundriss-Schnitt, Gelände), Element antippen → IFC-Daten (GlobalId, Geschoss, OZ).

- **Am PC öffnen:** zeigt das druckfertige Blatt; der QR zeigt automatisch auf `#ar` (Auswahl der drei Wege).

Druckfertiges Blatt: [AR-Blatt_Cubo2G_A4.pdf](AR-Blatt_Cubo2G_A4.pdf) – QR öffnet https://gomeze-1.github.io/Edu-QR/#ar

Testmodell: `Cubo_Prueba_360_2G.ifc` (EG + OG, 17 Elemente).

**Tracking v4:** Blatt v2 mit 12 Marken (alte Blätter mit 4 Marken funktionieren weiter, aber unruhiger) · Erkennung in zwei Web Workern (halbe Auflösung, volle nur bei Bedarf) · Lage robust per Gauss-Newton über alle Ecken, auffällige Marken werden verworfen · angezeigt wird genau das analysierte Kamerabild mit seiner Lage (Modell klebt am Papier) · Gyroskop-Fusion mit Selbstkalibrierung (24 Achsen-Zuordnungen, Zeitversatz) · Filter mit Rausch-Totband.
Druck: A4 quer, Skalierung 100 %. Kamera benötigt HTTPS (GitHub Pages erfüllt das).

Drittsoftware (MIT): three.js r149, js-aruco2, qrcode-generator – siehe `THIRD_PARTY_LICENSES.txt`.
