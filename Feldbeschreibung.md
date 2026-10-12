# Feldbeschreibung V20.geojson

Beispiel aus **IST_RadlVorrangNetz_MunichWays_V20.geojson**

``
{"type":"Feature","geometry":{"type":"LineString","coordinates":[[11.4082319,48.1754389],[11.4082248,48.1752599],[11.4081789,48.1750815],[11.4080943,48.1748656],[11.4078605,48.1742748],[11.4075922,48.1736733],[11.4073544,48.1731729],[11.4072599,48.1729741],[11.4072107,48.172877],[11.4070826,48.1726078],[11.4069699,48.1723252],[11.4069636,48.1721879],[11.4069707,48.1720702],[11.4069852,48.1720149],[11.407024,48.1719204],[11.4070723,48.1718298]]},"properties":{"osm_id":"2080702","osm_name":"Altostraße","osm_class_bicycle":"-2","osm_smoothness":"good","osm_surface":"asphalt","osm_highway":"secondary","osm_lit":"yes","munichways_id":"LHM-West.BA22_13104","munichways_name":"Altostraße (Schrimpfstr. bis Sigererstr)","munichways_happy_bike_level":"sehr stressig","munichways_color":"schwarz","munichways_mapillary_link":"https://www.mapillary.com/app/?pKey=147463230717937","munichways_route_link":"<a href=\"https://www.munichways.de/unsere-radlvorrang-strecken/\" target=\"_blank\">-n/a-Alle-Wege </a>","munichways_net_type_plan":"5_Anbindung-Alle-Wege","munichways_net_type_target":"5_Anbindung-Alle-Wege","munichways_current":"Viel befahrene Verbindungsstraße Aubing-Lochhausen-Münchner Westen.\n Einseitiger Fußweg - Fahrräder frei","munichways_target":"Fußweg mit 2-Richtungs Radweg","munichways_measure_category_link":"<a href=\"https://github.com/MunichWays/bike-infrastructure/wiki/breiter-Radweg\" target=\"_blank\">geschützter Radweg </a>","munichways_description":"Querstraßen. zu Fuß Gehende.","munichways_status_implementation":"offen","munichways_district_link":"<a href=\"https://www.munichways.de/bezirksausschuesse/\" target=\"_blank\"> BA22 Aubing-Lochhausen-Langwied</a>","munichways_neuralgic_point":"-","munichways_links":"<p><p><a href=\"https://www.munichways.de/unsere-radlvorrang-strecken/\" target=\"_blank\">MunichWays Strecken</a></p> <p><a href=\"https://www.komoot.de/user/munichways/collections\" target=\"_blank\">komoot Navigation</a></p> <p>_____ </p><br> </br>","munichways_mw_rv_route":"-","color":"black"}}
``

* geometry --> type LineString coordinates

properties:
* osm_id
* osm_name
* osm_class_bicycle
* osm_smoothness
* osm_surface
* osm_bicycle
* osm_highway
* osm_lit
* osm_width
* osm_access
* munichways_id
* munichways_name
* munichways_happy_bike_level
* munichways_color
* munichways_mapillary_link
* munichways_route_link
* munichways_net_type_plan
* munichways_net_type_target
* munichways_current
* munichways_target
* munichways_measure_category_link
* munichways_description
* munichways_status_implementation
* munichways_district_link
* munichways_neuralgic_point
* munichways_links
* munichways_mw_rv_route
* color (immer gefüllt aus osm_class:bicycle oder munichways_color)

--> 10 OSM + 17 munichways + color = 28 Felder

## Code app masterliste

```Java
properties: {
            osm_id: way.id,
            osm_name: way.tags["name"],
            osm_class_bicycle: way.tags["class:bicycle"],
            osm_smoothness: way.tags["cycleway:smoothness"] ?? way.tags["smoothness"],
            osm_surface: way.tags["cycleway:surface"] ?? way.tags["surface"],
            osm_bicycle: way.tags["bicycle"],
            osm_highway: way.tags["highway"],
            osm_lit: way.tags["lit"],
            osm_width: way.tags["cycleway:width"] ?? way.tags["width"],
            osm_access: way.tags["access"],
            ...way.munichways.length > 0 ? {
                munichways_id: mwInfos.map(info => info.id).join(","),
                munichways_name: mwInfos.map(info => info.name).join(","),
                munichways_happy_bike_level: mwInfos.map(info => info.happy_bike_level).join(","),
                munichways_color: mwInfos.map(info => info.farbe).join(","),
                munichways_mapillary_link: mwInfos.map(info => info.mapillary_link).join(","),
                munichways_route_link: mwInfos.map(info => info.strecken_link).join(","),
                munichways_net_type_plan: mwInfos.map(info => info.netztyp_plan).join(","),
                munichways_net_type_target: mwInfos.map(info => info.netztyp_ziel).join(","),
                munichways_current: mwInfos.map(info => info.ist_situation).join(","),
                munichways_target: mwInfos.map(info => info.soll_massnahmen).join(","),
                munichways_measure_category_link: mwInfos.map(info => info.massnahmen_kategorie_link).join(","),
                munichways_description: mwInfos.map(info => info.beschreibung).join(","),
                munichways_status_implementation: mwInfos.map(info => info.status_umsetzung).join(","),
                munichways_district_link: mwInfos.map(info => info.bezirk_link).join(","),
                munichways_neuralgic_point: mwInfos.map(info => info.neuralgischer_punkt).join(","),
                munichways_links: mwInfos.map(info => info.links).join(","),
                munichways_mw_rv_route: mwInfos.map(info => info.mw_rv_strecke).join(","),
            } : {},
            color: way.tags["class:bicycle"] ? translateClassBicycle(way.tags["class:bicycle"]) : way.munichways.length > 0 ? translateMunichwaysColor(way.munichways[0].properties.munichways_color) : undefined,
        }
```

# Reihenfolge und Namen der Felder für Anwendungen
## RadlVorrang-Netz Standard
* color oder mappen in Happy_Bike_Level

* 1 osm_id
* 2 osm_class_bicycle
* 3 osm_name
* 4 osm_smoothness as 'osm_smoothness (Ebenheit)'	
* 5 osm_surface as 'osm_surface (Oberfläche)'
* 6 osm_bicycle	(Erlaubnis)
* 7 osm_highway as 'osm_highway (Straßentyp)'	
* 8 osm_lit as 'osm_lit (beleuchtet)'	
* 9 osm_width	as 'osm_width (Breite)'
* 10 osm_access as 'osm_access (Zugang)'

* 1  MunichWays_Id	
* 2  MunichWays_Name	
* 3  munichways_route_link as Strecken_Link
* 4  munichways_mw_rv_route as Ist_Radlvorrang_Netz
* 5  munichways_current as Ist_Situation	
* 6  munichways_mapillary_link as Mapillary_Link
* 7  munichways_description as Beschreibung  	
* 8  munichways_target as Soll_Massnahmen	
* 9  munichways_measure_category_link as Massnahmen_Kategorie_Link
* 10 munichways_status_implementation as Status_Umsetzung
* 11 munichways_net_type_target	
* 12 munichways_district_link as Bezirk_Link	
* 13 munichways_neuralgic_point as Neuralgischer_Punkt	
* 14 munichways_links as Links

--> color + 10 OSM + 14 MunichWays: 25 Felder
--> 3 nicht verwendet: munichways_happy_bike_level, munichways_color, munichways_net_type_target

## App MunichWays V07
[build_radlvorrangnetz_app_v07.py](https://github.com/MunichWays/radlvorrangnetz-export/blob/main/scripts/build_radlvorrangnetz_app_v07.py) - V20 nach app_v07:

* *"cartodb_id": 0,*
* "name": name,
* *"strecke": None,*
* "mw_rv_strecke": MW_RV_Strecke,
* "ist_situation": ist_situation,
* "happy_bike_level": happy_bike_level,
* "soll_massnahmen": munichways_target,
* "massnahmen_kategorie_link": massnahmen_kategorie_link,
* "beschreibung": mw_description,
* "munichways_id": mw_id,
* "status_umsetzung": status_impl,
* "links": mw_links,
* "farbe": farbe,
* "mapillary_img_id": mapillary_img_id,
* *"bezirk_nummer": None,*
* *"bezirk_name": None,*
* *"netztyp_id": 4,*
* "strecken_link": strecken_link,
* "last_updated": last_updated,

--> 19 Felder, davon 13 gefüllt

davon im Detailfenster benutzt:

* 1 Name
* 2 Mapillary Vorschaubild
* 3 streckenLink label: "Strecke"
* 4 Ist-Situation
* 4 Happy Bike Level
* 5 Soll-Maßnahmen
* 6 Maßnahmen-Kategorie
* 7 Beschreibung
* 8 Munichways-Id
* 9 Status-Umsetzung
* 10 Bezirk (immer leer)
* 11 Link

**MW_RV_Strecke** as IST_RadlVorrangNetz (ungleich '-' = Filter IST RadlVorrang-Netz)

# Masterlisten App
[Masterliste ](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing) Reiter **Webapp** für Masterlisten App zum mappen OSM/Masterliste
- Spaltenreihenfolge nicht ändern, ohne Überschrift, nicht ändern!

Feste Spaltenreihenfolge:
* 1 A MunichWays_Id, Index 0
* 2 B Name, Index 1
* 3 C IST_Situation
* 4 D Farbe
* 5 E SOLL_Maßnahmen
* 6 F Beschreibung
* 7 G Mapillary_Link
* 8 H carto_geom
* 9 I OSM weg ids (nicht wirklich genutzt? OSM wird aus OSM direkt geladen)
* 10 J Zeile in osm_class_bicycle (kommt direkt aus OSM?)
* 11 K Happy_Bike_Level
* 12 L Links, Index 11
* 13 M MW_RV_Strecke, Index 12
* 14 N Netztyp_Plan, Index 13
* 15 O Netztyp_Ziel, Index 14
* 16 P Status_Umsetzung, Index 15
* 17 Q Neuralgischer_Punkt, Index 16
* 18 R Strassenansicht_klick_mich
* 19 S Massnahmen_Kategorie_Link, Index 18
* 20 T Strecken_Link, Index 19
* 21 U Bezirk_link, Index 20
* 22 V unique_id (in App index 21?)
