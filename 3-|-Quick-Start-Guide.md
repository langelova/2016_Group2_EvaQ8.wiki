## **Donwload the plugin in QGIS**

Go to menu Manage and Insall Plugins - Type in EvaQ8 - Install plugin.

![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/download.PNG)


Then the plugin icon will appear on the QGIS bar. Just click it and the plugin is started.

![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/bar.PNG)

## GUI

When the plugin is started it automatically loads the sample data and the project which you have downloaded with it.
The main window of the plugin contains one table, two tabs, and four buttons.

![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/plugin.PNG)

The main table represents buildings which have to be evacuated along with their locations, priorities and officers at the scene. **In order to activate the functionality of the plugin, a building has to be selected** (by selecting a row in the main table). Following selection of a row, all buttons are activated along with additional information.

![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/plugin%20selection.PNG)

## Buttons

**Start Navigation** - activates the shortest route from the nearest police station to the building selected in the main table. Upon selecting another row denoting a separate building and pressing the navigation button again, the shortest path algorithm can be used to guide the police officer from building to building. The routes are shown on the map.

**Send Location** - is used when the policeman is on the location of the building to be evacuated. The officer sends his location to the control centre. The field officer at place in the main table is updated as well.

**Police** -  is used from the policeman to call another police team if needed.
           
**Ambulance** - sends signal to the control centre that more paramedics are needed at the place.

## Additional information

The tab with additional information about the selected building is used to show the policemen the total population per building, population per floor, number of floors, and type of the building. 

## Reporting

![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/report.jpg)

The reporting tab in the plugin is used after a completed evacuation of a building. The total population of the building is automatically filled in when a building has been selected in the table. The number of ambulances is updated when a policeman clicks on the button for calling an ambulance. The amount of police officers is accumulated by the number of officers at place, retrieved from the table, and the number of policemen called for help. 