# EDU-QR · AR-Plattform für BIM-LG / IFC MODELL EDU

**EDU-AR Viewer 7.0** – Projekte aus **BIM-LG / IFC MODELL EDU** (Reiter «AR · QR», Parche 07) in AR und 3D, ohne App.

Je Projekt ein QR-Code → drei Wege: **Auf dem QR-Blatt** (maßstäblicher Grundriss, 12 ArUco-Marken) · **Im Raum** (Android WebXR, iPhone Apple AR – bis 1:1 begehbar) · **Rundgang** (jedes Gerät).

## Private Projekte
- Modelle werden in IFC-EDU **vor dem Hochladen verschlüsselt** (AES-256-GCM; Schlüssel aus dem Passwort über PBKDF2-SHA256, 600 000 Runden). Im Repository liegen nur unlesbare Daten – ohne Namen, Pläne oder Vorschaubilder.
- Wer den QR-Code scannt, gibt das **Passwort** ein; entschlüsselt wird erst auf dem Gerät. Das Passwort erzeugt die App (16 Zeichen) – es steht nie im Repository.
- Optional enthält der QR-Code das Passwort (`#p=<id>&k=…`, wird nicht an den Server gesendet) – nur für vertrauliche Dokumente.
- Passwort ändern, öffentliche Projekte privat machen, Zugänge sichern und den Git-Verlauf bereinigen: IFC-EDU › **AR · QR**.

Aufbau: `index.html` (Viewer) · `viewer.json` · `projects/index.json` · privat: `projects/<id>/project.json` (Kopf, Format edu-ar-enc/1) + `data.bin` · öffentlich: `projects/<name>/project.json · geo.json · thumb.jpg` (edu-ar/1).
Adressen: `https://gomeze-1.github.io/Edu-QR/#p=<id>` · öffentliche Projekte: `#projekte` · ältere QR-Blätter (`#ar`) öffnen das private Demo-Projekt.

Drittsoftware (MIT): three.js r149, js-aruco2, qrcode-generator, USDZExporter/fflate – siehe `THIRD_PARTY_LICENSES.txt`.
