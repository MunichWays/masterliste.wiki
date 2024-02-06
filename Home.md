# Masterliste als GeoJSON bereitstellen
## Manuell 
### Als CSV Datei speichern
* gehe zu Masterliste Blatt "RadlVorrangNetz_MunichWays": https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing
* Menü "Datei" > "Herunterladen" > "Kommagetrennte Werte (CSV)"
* lokal speichern

### mit QGIS CSV in geoJSON umwandeln
* Öffne QGIS: https://github.com/MunichWays/QGIS/wiki/getting-started
* QGIS (version 3.34.2-Prizren):
* Strg+Umschlt+T = Menü "Layer" > "Layer hinzufügen" > "Getrennte Textdatei als Layer hinzufügen"
* lokale csv Datei auswählen, Geometriedefinition: "Well-Known-Text (WKT)" Typ:"bestimmen"
* Button unten "Hinzufügen"
* importierten Layer mit **rechter Maustaste** anklicken
* "Export" > "Objekt speichern als" wählen
* Format "GeoJSON" ~~("GeoJSON - Umbruch getrennt" (.geojsonl) für BigQuery hat nicht funktioniert)~~
* "Dateiname" samt Speicherort wählen

# How to use App Masterliste
* to do

## Overview Dataflow
<img src="https://www.munichways.de/img/MunichWays-Overview.drawio.png">

geoJSON Dateien:

- Google Drive: [\MunichWays_Dateien_geteilt\RadlVorrang-Netz\Download ](https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing)

- Webspace: https://www.munichways.de/App/ (accessible only via API, not via browser)
