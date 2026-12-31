# TrackAuto

Applicazione web (PWA) e wrapper Android per il monitoraggio dei tragitti (Auto, A piedi, Mezzo pubblico), con report settimanali/mensili, stima carburante ed esportazione CSV.

## Contenuto del repository
- `trackauto.html` — App completa con mappa OpenStreetMap (Leaflet), fallback GPS, Wake Lock e Auto-Start/Auto-Stop.
- `manifest.json` — Manifest PWA.
- `sw.js` — Service Worker per cache e supporto offline.
- `capacitor.config.json` — Configurazione Capacitor.
- `android/app/src/main/AndroidManifest.xml` — Permessi GPS e Wake Lock.
- `android/app/src/main/java/com/trackauto/app/MainActivity.java` — WebView Android con supporto geolocalizzazione.
- `.github/workflows/main.yml` — Workflow GitHub Actions per generare `app-debug.apk`.

## Come generare l'APK
1. Carica i file mantenendo i percorsi indicati.
2. Vai su **Actions** → **Build TrackAuto Android APK** → **Run workflow**.
3. Al termine, scarica l'artifact **`TrackAuto-Android-APK`** ed estrai `app-debug.apk`.