## Manuell 
### GoogleDrive Masterliste als CSV Datei speichern
* gehe zu Masterliste Blatt "RadlVorrangNetz_MunichWays": https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing
* Menü "Datei" > "Herunterladen" > "Kommagetrennte Werte (CSV)"
* lokal speichern

### mit uMap
* öffne eine Karte zum Beispiel https://umap.openstreetmap.de/de/map/radlvorrang-netz_112134 
* linkes Menü Ebenen-Symbol ("Browser öffnen")
+ herunterladen als csv (kommagetrennte Werte)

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