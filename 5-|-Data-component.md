## Data Model


![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/uml_final.png)
![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/uml_final.png)

## Data Input

The following layers must be inserted as shapefiles (*.shp) in QGIS:
* Police Stations: Point
* Buildings: Point
* Road Network: Polyline
* Basemap: OpenStreetMap 

The police stations were extracted from the places of interest layer (OSM_2016_Rotterdam_POI.shp), which also includes  fire stations, supermarkets, restaurants, schools etc. The original buildings layer (BAG_2016_Rotterdam_buildings.shp) was customized for the purposes of the EvaQ8 SDSS. First, the x, y coordinates (RD) and the building type were assigned and extracted for each building. Then, the height of the buildings was obtained from the actual height model of the Netherlands (AHN2), which was necessary in order to estimate the number of floors and the total area of the buildings. The total population per building was computed by using the neighborhoods layer (CBS_2015_Rotterdam_buurt.shp), containing the number of inhabitants per neighborhood, along with the total area of the buildings. After having obtained the amount of people living in the buildings and the number of floors, the population per floor was computed. Another important parameter for the EvaQ8 SDSS is the priority of the buildings, which was designed to take into account wind direction, building type and the total number of people per building. 

## Data Output

After activating the plugin, the following files will be created:
* Routes: Polyline
* Report: csv file (*.csv)

The navigation computes the shortest route from a police station to a building, represented as a polyline. In addition, the shortest route can be computed from one building to another. After having finished the evacuation of a building, the policeman has to send a report to the police station which includes the number of evacuated and injured people in a building as well as the number of ambulances and police officers present at the scene. This report is saved as a .csv file, which is updated after sending the information report for each building.