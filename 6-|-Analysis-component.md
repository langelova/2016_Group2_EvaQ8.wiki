## Spatial Analysis Algorithm

The most critical component at the heart of spatial operations for the EvaQ8 SDSS is the shortest path function. This function, triggered by the police  officer selecting an individual building and pressing the Start Navigation button in the plugin, initially uses Dijkstra's Algorithm to create a temporary routes layer which guides the officer from the nearest police station to the building of interest in need of evacuation. Upon selecting another row and pressing Start Navigation a second time, the temporary routes layer changes path once again, however this time Dijkstra's algorithm guides it from the prior building to the newly selected building in need of evacuation.  


## Analysis Workflow

In the main window of the graphic user interface, the police officer can also find the priority of the building. Priority, in concept, replicates a cross-section of need-based urgency derived from the direction of the wind (which directs fire sprawl), building type (in order of need: residential, industrial, and commercial), and most importantly the number  of people per building. Being able to visualize priority beside buildings assists the police officer in choosing the building to calculate the shortest route to next. A priority of one represents buildings in greatest need of evacuation while priorities of two and three  represent buildings in lesser need of immediate evacuation.
