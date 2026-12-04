# knxvis-updates

Pachete de update over-the-air pentru vizualizarea KNX pe Raspberry Pi.
Generate automat de `deploy/publish-ota.ps1` din repository-ul (privat) cu sursele — **nu modifica manual**.

| Fișier | Ce e |
|---|---|
| `manifest.json` + `manifest.json.sig` | lista update-urilor, semnată Ed25519. Pi-urile refuză orice nu e semnat cu cheia proiectului |
| `knxvis-<versiune>.tgz` | programul: server, interfață, scripturi de întreținere |
| `configs/<id>.bin` | configurația fiecărei case, criptată AES-256 cu cheia casei; id-ul nu dezvăluie numele sau adresa |

Nu conține parole, chei sau date ale caselor în clar. Fiecare Pi verifică aici la fiecare oră, aplică update-ul
și revine singur la versiunea anterioară dacă noua versiune nu pornește.
