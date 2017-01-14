Describe the rationale behind the choice of analysis methods for the given scenario.
Describe in specific terms the analysis component of the SDSS:

analysis workflow from input to output
spatial analysis algorithms used
functions created for data analysis
other packages and functions used for data analysis (if any)






Spatial Analysis Algorithms Used:

The most critical component at the heart of spatial operations for the EvaQ8 SDSS is the shortest path function. This function, triggered by the police  officer selecting a row denoting an individual building and pressing the Start Navigation button on the graphic user interface, initially uses Dijkstra's Algorithm to create a temporary  routes  layer which guides the officer from the nearest police station to the building of interest in need of evacuation. Upon selecting another row denoting a separate building and pressing the Start Navigation button again, Dijkstra's Algorithm is this time used  to guide the police  officer from building to  building.


![](https://github.com/langelova/2016_Group2_EvaQ8/blob/master/2016_Group2_/Pics/Priority_Better.JPG)

Analysis Workflow:

In the main window of the graphic user interface, the police officer can also find the priority of the building. Priority, in concept, replicates a cross-section of need-based urgency derived from the direction of the wind (which directs fire sprawl), building type (in order of need: residential, industrial, and commercial), and most importantly the number  of people per building. Being able to visualize priority beside buildings assists the police officer in choosing the building to calculate the shortest route to next. A priority of one represents buildings in greatest need of evacuation while priorities of two and three  represent buildings in lesser need of immediate evacuation.


[SHOULD WE MENTION ALL BUTTON FUNCTIONALITIES, SUCH AS +1 COMPONENTS HERE?? SOME GROUPS DID IT THAT WAY, OTHERS PLACES THAT INFORMATION IN THE DATA COMPONENT]



