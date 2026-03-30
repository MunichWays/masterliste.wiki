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
* Du benötigst ggf. Berechtigung für die MunichWays [Masterliste ](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing), Frage bei uns nach.
* Daten [Masterliste ](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing) werden aus Reiter "webapp" gelesen

### Mappen / verknüpfen
* [Karte OSM-Carto-Abgleich](https://pinea.app.carto.com/map/18d68cf1-e4cf-454d-8fcc-c24b37e2f438)
  * blau: Masterliste nicht gemappt
  * rot: mögliche OSM Wege
  * grün: gemappt

Alle Details: [Tools zum anschauen und Bedienung](https://github.com/MunichWays/masterliste/wiki/Mappen%E2%80%90Masterliste%E2%80%90OSM)

### Ergebnisse
Die Ergebnisse werden bei späteren Mappings in der Anwendung angezeigt.
* bereits gemappte Ergebnisse: Google Drive Ordner als json Datei je MunichWays_Id
  * [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Masterlistenapp](https://drive.google.com/drive/folders/1bbPddqZ4heiq5Zpg0CAGedItJ3b_s6OW?usp=sharing)

Diese Ergebnisse werden beim erstellen der geoJSON Datei verwendet.

## geoJSON Dateien erstellen 
* siehe https://github.com/MunichWays/masterliste/wiki/GeoJSON-Dateien-erstellen


## Overview Dataflow
<img src="https://www.munichways.de/img/MunichWays-Overview.drawio.png">

geoJSON Dateien:

- Google Drive: [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Download ](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing)

- Webspace: https://www.munichways.de/App/
