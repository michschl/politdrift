# 0010 – Offizielles nginx-Image statt nginx-unprivileged

- Status: angenommen
- Datum: 2026-11-29
- Bezug: KONZEPT 8.3 (Dockerfile), KONZEPT 10 (Leitplanken), ADR 0004

## Kontext

KONZEPT 8.3 sieht `nginxinc/nginx-unprivileged:<version>-alpine` vor. Am 28. November 2026 meldete
Trivy im Web-Image Folgendes. Seither scheitert `build-image` in jeder CI, und ein Deploy wäre
blockiert.

- **nginx 1.30.6:** 4 CRITICAL und 2 HIGH, darunter «NGINX2Root» (CVE-2026-123007 u. a.,
  Remote Code Execution ohne Anmeldung). Behoben in nginx 1.30.7 und 1.31.9 vom
  18. November 2026.
- **libxml2 und libxslt:** zusammen 10 HIGH.

Stand am 29. November 2026:

| Image | neueste Version | letzte Aktualisierung |
|---|---|---|
| `nginxinc/nginx-unprivileged` | 1.30.6 (stable), 1.31.7 (mainline) | 19. Oktober 2026 |
| `nginx` (offiziell) | 1.30.8 (stable), 1.31.10 (mainline) | 26. November 2026 |

Zwei weitere Ursachen:

1. **Veralteter Cache:** `RUN apk upgrade` sollte Alpine-Korrekturen nachziehen. Die CI übernahm
   diese Schicht aber aus dem Build-Cache, weil sich Basis-Digest und Befehl nicht änderten. Die
   Pakete stammten deshalb vom 7. November.
2. **Unnötige Abhängigkeiten:** `libxml2` und `libxslt` kommen nur über nginx-Module ins Image,
   die wir nicht laden (xslt, image-filter, njs, geoip, acme).

## Entscheid

1. **Basis:** offizielles `nginx:<stable>-alpine`, auf Digest gepinnt.
2. **Ohne Root:** gleich eingerichtet wie nginx-unprivileged.
   - `infra/nginx-main.conf` ersetzt `/etc/nginx/nginx.conf`: keine `user`-Direktive, PID-Datei
     und Temp-Verzeichnisse unter `/tmp`.
   - Der Container läuft als uid 101, sonst unverändert: read-only, tmpfs `/tmp`,
     `cap_drop: ALL`, Port 8080.
3. **Ungenutzte Module entfernen:** `apk del` für die dynamischen Module, die wir nicht laden.
   Damit verschwinden `libxml2`, `libxslt`, `gd` und `njs`.
4. **`apk upgrade` immer frisch:** Die CI übergibt pro Lauf einen neuen Build-Arg `APK_REFRESH`.
   Scan- und Push-Schritt erhalten denselben Wert, so wird das geprüfte Image gepusht.
5. **Stable-Zweig:** Dependabot schlägt für nginx nur Patch-Updates vor. Einen neuen Stable-Zweig
   (z. B. 1.32) übernehmen wir von Hand.

## Konsequenzen

- Lokal geprüft mit `nginx:1.30.8-alpine` und den Einstellungen aus `infra/compose.yml`:
  - Healthcheck «healthy», Master und Worker laufen als uid 101.
  - `/`, `/healthz`, `/version.json`, `/methodik`, `/datenschutz` und `/impressum` liefern dieselben
    Statuscodes wie die Live-Seite.
  - Trivy findet 0 behebbare HIGH/CRITICAL-Funde.
- Wir pflegen die unprivilegierte Konfiguration selbst. Sie umfasst 5 Zeilen gegenüber der
  Vorlage aus dem offiziellen Image. Ändert das offizielle Image seine `nginx.conf`, ist
  `infra/nginx-main.conf` nachzuziehen.
- Kehrt nginx-unprivileged zu zeitnahen Sicherheits-Releases zurück, kann dieser Entscheid
  überprüft werden. Massgebend ist, welches Image Korrekturen schneller liefert.
- Abweichung von KONZEPT 8.3, mit diesem ADR begründet.
