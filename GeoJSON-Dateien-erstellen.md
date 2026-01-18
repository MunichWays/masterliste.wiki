## Basis: V20 geoJSON Datei erstellen und publizieren
**IST_RadlVorrangNetz_MunichWays_V20.geojson** erzeugen
### Github Action
* gehe zu https://github.com/MunichWays/masterliste/actions/workflows/node.js.yml
  * Run workflow
  * Danach im abgeschlossenen workflow unter Artifacts die ZIP Datei **geojson** herunterladen und entpacken 
* einmal im Monat, z.B. am ersten Sonntag vorher den Cache löschen. Menü rechts "Caches" und dann rechts in der Zeile das Papierkorb-Symbol,
* klicke auf "run workflow" - Build MunichWays geoJSON startet, läuft ca. 4-7 Minuten (mit Cache löschen ca. 10 Min.)
* das zuletzt erzeugte geoJSON findet ihr als "Artifact" an der Action selbst
* auf das "geojson" klicken, herunterladen und die zip entpacken. Darin findet ihr dann die ca. 40Mb große Datei **IST_RadlVorrangNetz_MunichWays_V20.geojson**

#### Alternativ mit lokaler Entwicklungsumgebung
* Aufruf in deiner lokalen Entwicklungsumgebung: **`node create_geojson.mjs <zugangstoken>`** 
  * Das Zugangstoken findest du in der WebApp unten in der Mitte vom Bildschirm, klicke auf "Zugangstoken anzeigen"
  * kopieren und nach `node create_geojson.mjs` mit einem Leerzeichen getrennt einfügen, Beispiel Token: ya29.a0AfB_byBgCeXXzM5OVdMV6N0rK1SpSGURRJ2HUT3OsynET6uGbamw8sIAHwuvVAoGusYMRN30LnhiQ9J_ogl_SkzrqUUk44Y_OnwyBHvDFd4_Z7ZvlMLBbMMQ0sGz94GQ5nb4gxW7gAw8UPlEhUIk2hd4OySuVzm4CgaCgYKAdESARASFQHGX2Mixh6YUaW1yLBWowOhogRFBw0169
* **IST_RadlVorrangNetz_MunichWays_V20.geojson** wird erzeugt, das dauert etwas
  * Ergebnis liegt in im lokalen Verzeichnis der Anwendung, siehe Terminal ausgaben, Beispiel: 
`building GeoJSON for combined data ...`
`writing output file IST_RadlVorrangNetz_MunichWays_V20.geojson ...`
`done!`
`PS C:\Users\Thomas\StudioProjects\masterliste>`

### IST_RadlVorrangNetz_MunichWays_V20.geojson ins ftp-Verzeichnis hochladen
* per FTP-Client (Linux - Windows FileZilla?) an Server 92.205.96.52 anmelden
* FTP Webspace Verzeichnis auswählen:  **/munways/2/App**
* bestehende IST_RadlVorrangNetz_MunichWays_V20 Datei in **_YYYYMMDD.geojson**
* Datei "**IST_RadlVorrangNetz_MunichWays_V20.geojson**" prüfen (sollte ähnlich groß sein!) und hochladen.
* Webspace (?): https://www.munichways.de/App/
* ~~alt siehe Carto Beschreibung ["Upload auf Webserver und Download-Verzeichnis im Google-Drive"](https://github.com/MunichWa(?)ys/Carto/wiki/Datasets-Update-Anleitung)~~

## Weitere geojson Dateien erstellen
Liest die oben erstellte "V20 geoJSON Datei" vom Webspace (?) und erstellt daraus verschiedene weitere geojson Dateien für verschiedene Anwendungsfälle.
 - 
Neu: ab 2026 jeden ersten Sonntag im Monat(?) per github workflow aus der "V20 geoJSON Datei" (source pfad?) die Dateien **radlvorrangnetz_app_V07.geojson**, **ALL_RadlVorrangNetz_Ist.geojson**, **NUR_RadlVorrangNetz_Ist.geojson**, **Status_Umsetzung_Radentscheid.geojson** und **ZIEL_RadlVorrangNetz.geojson** erstellen ([ohne postgreSQL DB im Carto alt](https://github.com/MunichWays/Carto/wiki/Carto-alt:-Datasets-Update-Anleitung)).
* Repo **radlvorrangnetz-export** öffnen > Tab Actions > Workflow build **"RadlVorrangNetz App GeoJSON"**(?): https://github.com/MunichWays/radlvorrangnetz-export/actions/workflows/export.yml
  * Run workflow
  * Danach im abgeschlossenen workflow unter Artifacts die ZIP Datei **geojson_exports** herunterladen und entpacken 

### Die weiteren geoJSON Dateien ins ftp-Verzeichnis hochladen
* Per FTP-Client (Linux - Windows FileZilla?) an Server 92.205.96.52 anmelden
* FTP Webspace Verzeichnis auswählen:  **/munways/2/App**
  * bestehende IST_RadlVorrangNetz_MunichWays_V20.geojson Datei in *_YYYYMMDD.geojson umbenennen
  * Datei "**IST_RadlVorrangNetz_MunichWays_V20.geojson**" auswählen (Dateigröße prüfen, sollte ähnlich groß sein). GEO-JSON-Dateien übertragen
  * Datei **radlvorrangnetz_app_V07_YYYY-MM-DD** hochladen, wird später manuell durch umbenennen für die App aktiviert und getestet. Wichtig: nie ohne App Test scharf schalten!
  * Alle weiteren Datein aus der ZIP-Datei **geojson_exports** entpacken und ins Download (?) Verzeichnis kopieren (bestehende überschreiben oder in *_YYYY-MM-DD.geojson umbenennen): ALL_RadlVorrangNetz_Ist.geojson, NUR_RadlVorrangNetz_Ist.geojson, Status_Umsetzung_Radentscheid.geojson,, ZIEL_RadlVorrangNetz.geojson
* Webspace: https://www.munichways.de/App/

## Alle geoJSON Dateien in Google-Drive publizieren
### Im Google-Drive Download-Verzeichnis ablegen
* "**IST_RadlVorrangNetz_MunichWays_V20.geojson**"  (bestehende überschreiben oder in *_YYYY-MM-DD.geojson umbenennen)
* Alle Datein aus der ZIP-Datei **geojson_exports** entpacken und ins Download Verzeichnis kopieren  (bestehende überschreiben oder in *_YYYY-MM-DD.geojson umbenennen): ALL_RadlVorrangNetz_Ist.geojson, NUR_RadlVorrangNetz_Ist.geojson, Status_Umsetzung_Radentscheid.geojson,, ZIEL_RadlVorrangNetz.geojson, ...
* Google Drive: [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Download](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing)
* Die Datei ist frei zugänglich und kann von allen Interessierten für andere Anwendungen genutzt werden

## Radlnavi OSM aktualisieren
Die Aktualisierung der OSM Daten vom RadlNavi kann über GitHub getriggert werden. Dazu muss ein neues Release erstellt werden.
* siehe https://github.com/MunichWays/radlnavi/wiki

## uMaps Karten aktualisieren (optional)
https://github.com/MunichWays/masterliste/wiki/uMap-Karten-aktualisieren

## Datei in Carto neu importieren (ab 2026 optional monatlich)
* neues Carto ab 2024: https://pinea.app.carto.com/
* gehe zum Menü "Data Explorer und klicke auf "Import data"
* wähle lokale Datei "**IST_RadlVorrangNetz_MunichWays_V20.geojson**"
* Destination Verzeichnis "CARTO Data Warehouse -> Organization data -> shared". Bestehende Datei ersetzen
* Danach Karte testen (Aktualisierung kann einige Zeit dauern): IST-RadlVorrang-Netz: https://www.munichways.de/karte-radlvorrangnetz/
* oder [Karte OSM-Carto-Abgleich](https://pinea.app.carto.com/map/18d68cf1-e4cf-454d-8fcc-c24b37e2f438)