# GoFar

Eigene Fahrplanauskunft fürs Handy (Berlin/Brandenburg, deutschlandweit über Ersatzquelle). Eine Web-App ohne Build-Schritt.

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App |
| `manifest.webmanifest`, `icon-*.png` | Installation als App-Icon |
| `sw.js` | App startet auch ohne Netz, Updates kommen sofort |

**Datenquellen:** BVG/VBB über `v6.bvg.transport.rest`, Ersatz und Deutschland über `api.transitous.org`, Räder über Nextbike GBFS, Karten von OpenFreeMap © OpenMapTiles, Daten © OpenStreetMap.

**Regel:** Keine Adressen, eigenen Orte oder Exportdateien ins Repo. Sie liegen nur auf dem Gerät (Einstellungen → Importieren/Exportieren).

## Funktionen
Mehrere Startbahnhöfe gleichzeitig, Nextbike in der Route, „Von dieser Linie aus weiter“, Fahrtverlauf mit Karte, eigene Orte, Früher/Später.

## Offen
- [ ] GitHub Pages einschalten
- [ ] Test am echten Android-Gerät
