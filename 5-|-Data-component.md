## Data Model


![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/uml_final.png)


## Data Input

The following layers must be inserted as shapefiles (*.shp) in QGIS:
* Police stations: Point
* Buildings: Point
* Road Network: Polyline
* Basemap: OpenStreetMap 

The police stations were extracted from the places of interest layer (OSM_2016_Rotterdam_POI.shp), which includes also fire stations, supermarkets, restaurants, schools, etc. The original buildings layer (BAG_2016_Rotterdam_buildings.shp) was customised for the purposes of the EvaQ8 SDSS. First, the x, y coordinates and the building type were extracted for each building. Then, the height of the buildings was obtained from the actual height model of the Netherlands (AHN2), which was necessary in order to estimate the number of floors and the total area of the buildings. The total population per building was computed by using the neighborhoods layer (CBS_2015_Rotterdam_buurt.shp), containing the number of inhabitants per neighborhood, along with the total area of the buildings. After having obtained the amount of people living in the buildings and the number of floors, the population per floor was computed. Another important parameter for the EvaQ8 SDSS is the priority of the buildings, which is pre-defined by taking into account the wind direction, building type and total number of people per building. 

## Data Output

After activating the plugin, the following files will be created:
* Shortest route: Polyline
* Report: csv file (*.csv)

The navigation computes the shortest route from a police station to a building, represented as a polyline. In addition, the shortest route can be created from one building to another. After having finished the evacuation of a building, the policeman has to send a report to the police station, which includes the number of evacuated and injured people in a building and the number of ambulances and police officers present at place. This report will be saved as a csv file, which will be updated after sending the information for each building.