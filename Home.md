# App Masterliste
##  [MunichWays Masterliste](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing) mit OSM mappen (verknüpfen)
### Installation
* lade die App in deine lokale Entwicklungsumgebung - https://github.com/MunichWays/masterliste
* NPM und Node müssen lokal installiert sein (bspw. über https://nodejs.org/en/download/).
* Installation der Abhängigkeiten über `npm install`.

### Starten
* Starten der Anwendung über `npm start`.
* klicke im Terminal auf einen der beiden Links. Available on:
  http://192.168.178.20:8080
  http://127.0.0.1:8080
* Du benötigst ggf. Berechtigung für die MunichWays Masterliste, Frage bei uns nach.

### Mappen / verknüpfen
#### Tools zum anschauen
* [Karte OSM-Carto-Abgleich](https://pinea.app.carto.com/map/18d68cf1-e4cf-454d-8fcc-c24b37e2f438)
* https://geojson.tools/ - geoJSON Datei dort hochladen

#### Bedienung
* Die Anwendung zeigt eine Carto Strecke aus der  [MunichWays Masterliste](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing) im Sheet "Webapp".
  * blau: Masterliste nicht gemappt
  * rot: mögliche OSM Wege
  * grün: gemappt
* gehe zu  [MunichWays Masterliste](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing) im Sheet "Webapp" und suche die Strecke, die Du überprüfen möchtest. Suche zum Beispiel nach der MunichWays_Id
* gebe die Zeilennummer des Eintrags unten ein
* klicke nun die passenden OSM Wege zum mappen an und zum Schluss auf "speichern"

### Ergebnisse
Die Ergebnisse werden bei späteren Mappings in der Anwendung angezeigt und im Google Drive Ordner \MunichWays_Dateien_geteilt\RadlVorrang-Netz\Masterlistenapp als json Datei je MunichWays_Id gespeichert.
* [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Masterlistenapp](https://drive.google.com/drive/folders/1bbPddqZ4heiq5Zpg0CAGedItJ3b_s6OW?usp=sharing)
Diese Ergebnisse werden beim erstellen der geoJSON Datei verwendet.

## geoJSON Datei erstellen 
* **IST_RadlVorrangNetz_MunichWays_V20.geojson** erzeugen
* Aufruf in deiner lokalen Entwicklungsumgebung: `node create_geojson.mjs <zugangstoken>` 
* Das Zugangstoken findest du in der WebApp unten in der Mitte vom Bildschirm
* klicke auf "Zugangstoken anzeigen"
* kopieren und nach `node create_geojson.mjs` mit einem Leerzeichen getrennt einfügen.
* Beispiel Token: ya29.a0AfB_byBgCeXXzM5OVdMV6N0rK1SpSGURRJ2HUT3OsynET6uGbamw8sIAHwuvVAoGusYMRN30LnhiQ9J_ogl_SkzrqUUk44Y_OnwyBHvDFd4_Z7ZvlMLBbMMQ0sGz94GQ5nb4gxW7gAw8UPlEhUIk2hd4OySuVzm4CgaCgYKAdESARASFQHGX2Mixh6YUaW1yLBWowOhogRFBw0169
* **IST_RadlVorrangNetz_MunichWays_V20.geojson** wird erzeugt, das dauert etwas
* Ergbnis liegt in im lokalen Verzeichnis der Anwendung, siehe Terminal ausgaben
* Beispiel: 
`building GeoJSON for combined data ...`
`writing output file IST_RadlVorrangNetz_MunichWays_V20.geojson ...`
`done!`
`PS C:\Users\Thomas\StudioProjects\masterliste>`


## Overview Dataflow
<img src="https://www.munichways.de/img/MunichWays-Overview.drawio.png">

geoJSON Dateien:

- Google Drive: [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Download ](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing)

- Webspace: https://www.munichways.de/App/ (accessible only via API, not via browser)
