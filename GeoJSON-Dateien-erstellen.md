## **Jeden Sonntag** Basis - V20 geoJSON Datei erstellen und publizieren
**IST_RadlVorrangNetz_MunichWays_V20.geojson** erzeugen
### Github Action / workflow masterliste 
* offen / to-do: automatisieren per worlflow yaml script mit cron schedule eintrag
* gehe zu https://github.com/MunichWays/masterliste/actions/workflows/node.js.yml
  * einmal im Monat (z.B. am ersten Sonntag) den Cache löschen. Im Menü links "Caches" und dann rechts in der Zeile das Papierkorb-Symbol,
  * "Run workflow" rechts oben (läuft ca. 4-7 Minuten, nach Cache löschen ca. 10 Min.)
  * danach im abgeschlossenen workflow unter Artifacts die ZIP Datei **geojson** herunterladen und entpacken
    * die zuletzt erzeugte geojson.zip befindet sich unten in der Action selbst. 
* in der geojson.zip befinden sich 5 Dateien (stand August 2026)
  * 1 **happy_bike_level_munich_RV.geojson** --> 2 MB, nur Basisfelder ohne Details, nur RadlVorrangNetz in München > App im Speicher gehalten
  * 2 **happy_bike_level_munich.geojson** --> 7 MB, nur Basisfelder in München > nicht in App 
  * 3 **happy_bike_level_oberbayern.geojson** --> 10 MB, nur Basisfelder ohne Details, alle Strecken > App im Hintergrund nachgeladen  
  * 4 **IST_RadlVorrangNetz_MunichWays_V20.geojson** --> 27 MB, mit allen Details, nur München > App im Hintergrund nachgeladen  
  * 5 **IST_RadlVorrangNetz_Oberbayern_V20.geojson** --> 37 MB, Maximaldatei, alles mit allen Details > nicht in App aber in RadlNavi
		  
#### Alternativ mit lokaler Entwicklungsumgebung
* Aufruf in deiner lokalen Entwicklungsumgebung: **`node create_geojson.mjs <zugangstoken>`** 
  * Das Zugangstoken findest du in der WebApp unten in der Mitte vom Bildschirm, klicke auf "Zugangstoken anzeigen"
  * kopieren und nach `node create_geojson.mjs` mit einem Leerzeichen getrennt einfügen, Beispiel Token: ya29.a0AfB_byBgCeXXzM5OVdMV6N0rK1SpSGURRJ2HUT3OsynET6uGbamw8sIAHwuvVAoGusYMRN30LnhiQ9J_ogl_SkzrqUUk44Y_OnwyBHvDFd4_Z7ZvlMLBbMMQ0sGz94GQ5nb4gxW7gAw8UPlEhUIk2hd4OySuVzm4CgaCgYKAdESARASFQHGX2Mixh6YUaW1yLBWowOhogRFBw0169
* **IST_RadlVorrangNetz_MunichWays_V20.geojson** (und alle weiteren Dateien?) wird erzeugt, das dauert etwas
  * Ergebnis liegt in im lokalen Verzeichnis der Anwendung, siehe Terminal ausgaben, Beispiel: 
`building GeoJSON for combined data ...`
`writing output file IST_RadlVorrangNetz_MunichWays_V20.geojson ...`
`done!`
`PS C:\Users\Thomas\StudioProjects\masterliste>`

### Alle Dateien ins ftp-Verzeichnis hochladen
* per FTP-Client (Linux - Windows FileZilla?) an Server 92.205.96.52 anmelden
  * FTP Verzeichnis auswählen: **/munways/2/App** (= Webspace https://www.munichways.de/App)
  * die bestehende IST_RadlVorrangNetz_MunichWays_V20 in ***_YYYY-MM-DD.geojson** umbenennen - **YYYY-MM-DD ist das Datum der Erstellung!**
  * die neu erstellte Datei "**IST_RadlVorrangNetz_MunichWays_V20.geojson**" prüfen (sollte ähnlich groß sein!) und hochladen
* Webspace: https://www.munichways.de/App/ (= FTP Verzeichnis: /munways/2/App)
* ~~alt siehe Carto Beschreibung ["Upload auf Webserver und Download-Verzeichnis im Google-Drive"] (https://github.com/MunichWa(?)ys/Carto/wiki/Datasets-Update-Anleitung)~~

### Alle Dateien ins Google-Drive Download-Verzeichnis hochladen
* Google Drive: [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Download](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing) -> Anmeldund notwendig!
  * die neu erstellten Dateien ins Google-Drive Download-Verzeichnis hochladen 

~~### Datei in Carto neu importieren~~
* Carto 2 von 2024 bis 2026: https://pinea.app.carto.com/
~~* gehe zum Menü "Data Explorer und klicke auf "Import data"~~
~~* wähle lokale Datei "**IST_RadlVorrangNetz_MunichWays_V20.geojson**"~~
~~* Destination Verzeichnis "CARTO Data Warehouse -> Organization data -> shared". Bestehende Datei ersetzen~~
~~* Danach Karte testen (Aktualisierung kann einige Zeit dauern): IST-RadlVorrang-Netz: https://www.munichways.de/karte-radlvorrangnetz/~~
~~* oder [Karte OSM-Carto-Abgleich](https://pinea.app.carto.com/map/18d68cf1-e4cf-454d-8fcc-c24b37e2f438)~~

### Radlnavi OSM aktualisieren
Die Aktualisierung vom MunichWays-RadlNavi ist automatisiert. Diese kann über GitHub Actions optional manuell getriggert werden. 
* gehe zur Actions Seite: https://github.com/MunichWays/munichways-radlnavi
* siehe https://github.com/MunichWays/radlnavi/wiki

## Github Action / workflow radlvorrangnetz-export für uMap und Co
Automatisiert (ab 2026, optional manuell)
Der Workflow "Build RadlVorrangNetz App GeoJSON" liest die oben erstellte "V20 geoJSON Datei" vom Webspace: https://www.munichways.de/App/ (= FTP Verzeichnis: /munways/2/App) und erstellt daraus verschiedene weitere geojson Dateien für verschiedene Anwendungsfälle.
* läuft automatisch jeden Sonntag um 19:00 Uhr UTC ` - cron: "0 19 * * 0"       # wöchentlich jeden Sonntag um 19:00 UTC (20 MEZ / 21 MESZ)`
[export.yml](https://github.com/MunichWays/radlvorrangnetz-export/blob/main/.github/workflows/export.yml)

beachte: tatsächlich läuft es erst **Montag vormittags** aus ungeklärter Ursache (stand Oktober 2026)

* kopiert die Dateien automatisch ins ftp-Verzeichnis
* manuell erstellen: gehe zu https://github.com/MunichWays/radlvorrangnetz-export/actions/workflows/export.yml (workflow "Build RadlVorrangNetz App GeoJSON")
  * "Run workflow" rechts oben (läuft ca. 4-7 Minuten)
  * Danach im abgeschlossenen workflow unter Artifacts die ZIP Datei **geojson_exports** herunterladen und entpacken 
    * die zuletzt erzeugte geojson_exports.zip befindet sich unten in der Action selbst. 
    * in der geojson_exports.zip befinden sich die fünf *.geojson Dateien

#### Erzeugte Dateien im geojson_exports.zip
   * **NUR_RadlVorrangNetz_Ist.geojson**
   * **ALL_RadlVorrangNetz_Ist.geojson**
   * **Status_Umsetzung_Radentscheid.geojson**
   * **ZIEL_RadlVorrangNetz.geojson**
   * **Kategorie_Markierungen.geojson**
   * **Kategorie_Fussverkehr_Getrennt.geojson**

   ~~* **radlvorrangnetz_app_V07.geojson**~~


([ohne postgreSQL DB im Carto alt](https://github.com/MunichWays/Carto/wiki/Carto-alt:-Datasets-Update-Anleitung)).
~~* Repo **radlvorrangnetz-export** öffnen > Tab Actions > Workflow build **"RadlVorrangNetz App GeoJSON"**(?): https://github.com/MunichWays/radlvorrangnetz-export/actions/workflows/export.yml~~

### Manuell die weiteren erzeugten geojson Dateien ins ftp-Verzeichnis hochladen
Optional weil automatisiert
* Per FTP-Client (Linux - Windows FileZilla?) an Server 92.205.96.52 anmelden
* FTP Verzeichnis auswählen: **/munways/2/App** (= Webspace https://www.munichways.de/App)

  ~~* die **neu erstellte** radlvorrangnetz_app_V07.geojson Datei in ***_YYYY-MM-DD.geojson** umbenennen - **YYYY-MM-DD ist das Datum der Erstellung!**~~
  ~~* die Datei "**radlvorrangnetz_app_V07_YYYY-MM-DD.geojson**" auswählen (Dateigröße prüfen, sollte ähnlich groß sein) und hochladen~~
 sie wird später manuell durch umbenennen für die App aktiviert und getestet. **Wichtig: nie ohne App Test scharf schalten!**
  * alle Dateien aus **geojson_exports.zip** entpacken und ins Download (?) Verzeichnis hochladen (bestehende überschreiben oder in ***_YYYY-MM-DD.geojson** umbenennen): ALL_RadlVorrangNetz_Ist.geojson, NUR_RadlVorrangNetz_Ist.geojson, Status_Umsetzung_Radentscheid.geojson, ZIEL_RadlVorrangNetz.geojson, ...
* Webspace: https://www.munichways.de/App/ (= FTP Verzeichnis: /munways/2/App)

### Alle weiteren erzeugten geojson Dateien ins Google-Drive Download-Verzeichnis hochladen
Optional, früher jeden ersten Sonntag im Monat
* Google Drive: [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Download](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing) -> Anmeldund notwendig!

  ~~* die **bestehende** "**radlvorrangnetz_app_V07.geojson**" Datei im Google-Drive Download-Verzeichnis in ***_YYYY-MM-DD.geojson** umbenennen - **YYYY-MM-DD ist das Datum der Erstellung!**~~
  ~~* die **neu erstellte** "**radlvorrangnetz_app_V07.geojson**" Datei ins Google-Drive Download-Verzeichnis hochladen~~

  * alle **.geojson Dateien** aus der **geojson_exports.zip** ins "Google Download" Verzeichnis kopieren (bestehende überschreiben oder in ***_YYYY-MM-DD.geojson** umbenennen)
* Die Dateien ist frei zugänglich und kann von allen Interessierten für andere Anwendungen genutzt werden

## uMaps Karten aktualisieren (optional)
https://github.com/MunichWays/masterliste/wiki/uMap-Karten-aktualisieren
