# App Masterliste
## MunichWays Masterliste nach OSM mappen 
* lade die App in deine lokale Entwicklungsumgebung - https://github.com/MunichWays/masterliste
* NPM und Node müssen lokal installiert sein (bspw. über https://nodejs.org/en/download/).
* Installation der Abhängigkeiten über `npm install`.
* Starten der Anwendung über `npm start`.
* klicke im Terminal auf einen der beiden Links. Available on:
  http://192.168.178.20:8080
  http://127.0.0.1:8080
* Du benötigst ggf. Berechtigung für die MunichWays Masterliste, Frage bei uns nach.


## geoJSON Datei erstellen 
* IST_RadlVorrangNetz_MunichWays_V20.geojson erzeugen
* Aufruf `node create_geojson.mjs <zugangstoken>` 
Das Zugangstoken findest du in der WebApp unten in der Mitte vom Bildschirm. Einfach kopieren und nach `node create_geojson.mjs` mit einem Leerzeichen getrennt einfügen.
Beispiel Token: ya29.a0AfB_byBgCeXXzM5OVdMV6N0rK1SpSGURRJ2HUT3OsynET6uGbamw8sIAHwuvVAoGusYMRN30LnhiQ9J_ogl_SkzrqUUk44Y_OnwyBHvDFd4_Z7ZvlMLBbMMQ0sGz94GQ5nb4gxW7gAw8UPlEhUIk2hd4OySuVzm4CgaCgYKAdESARASFQHGX2Mixh6YUaW1yLBWowOhogRFBw0169

tools zum anschauen:  
* [Karte OSM-Carto-Abgleich](https://pinea.app.carto.com/map/18d68cf1-e4cf-454d-8fcc-c24b37e2f438)
* https://geojson.tools/ - geoJSON Datei dort hochladen

## Overview Dataflow
<img src="https://www.munichways.de/img/MunichWays-Overview.drawio.png">

geoJSON Dateien:

- Google Drive: [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Download ](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing)

- Webspace: https://www.munichways.de/App/ (accessible only via API, not via browser)
