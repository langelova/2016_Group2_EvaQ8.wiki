# **Use Case**

The police office receives alert for a fire in a supermarket within the region of Rotterdam. The policemen are responsible for evacuating the buildings in the surrounding area. The policeman starts QGIS along with the “EvaQ8” plugin. On the map the police officer sees the location of the fire and the buildings represented by different colors based on their priority. Along with the graphic information the policeman needs to have an overview of the buildings that have to be evacuated. This is provided by a menu next to the map, which shows in tabular format the whole list of buildings that have to be evacuated and their priority. The policeman can click a button next to the table, which activates the routing option of the plugin and computes the shortest route to the selected building. In order for the policeman to have an overview of how many people live in the building, an additional menu shows up with information about the total population, population per floor, number of floors and type of the selected building.

During the whole operation, it is important for the policeman to know where he is. In order to provide that, the systems has a “location” button on the map, which after activation shows the current location of the officer. The policeman clicks on that button when he arrives at the incident in order to provide information to the dispatcher that he has arrived on the location. This information is accumulated and provided to every police team - namely how many officers are already there.

After having evacuated a building the officer has to provide the amount of evacuated and injured people to the central station. This can be done by typing in a reporting sub-menu of every building, where the information about the people living in the building is automatically filled in. So, the policeman has to type in the amount of the evacuated people, how many of them were injured along with information about whether an ambulance was present during the evacuation operation or not.

Another important consideration for the policeman is the possibility to call an ambulance and other first responders if it is needed. This is provided through two buttons on the map, which after activation send information to the central station conveying that on this particular location either an ambulance or another police team is needed.

The last step is when a building is evacuated it gets green in the application in order to inform the policeman that this is already done.


# **User Experience Workflow**

![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/FLowchart.jpg)