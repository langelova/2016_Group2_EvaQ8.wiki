Describe the objective of the SDSS with reference to the chosen scenario. List, describe and illustrate its main features, covering the different components of a SDSS:


* Objective:

When fires emerge and engulf buildings, it is vital that emergency responders navigate to places in need in a timely manner. It is also vital that first responders choose the right buildings to navigate to first, based on the ultimate priority, how many lives are at stake. Other priorities such as where fire will move next and how to get there are also critical. While firefighters are busy subduing flames and paramedics are busy treating the burnt, it is the role of policemen to ensure evacuation of buildings in harm's way to protect citizens whose lives are at stake.

In today's highly technical era, geospatial technologies can be leveraged to assist those who risks their lives to assist others. Therefore, the designers of the EvaQ8 plugin crafted an interface designed for rapid inter-unit communication with intuitive mapping functionality, because first responders simply don't have the luxury of seconds to spare. 


* User Interaction:

While using the EvaQ8 plugin, the user, a police officer in the line of duty, has many tools at his or her disposal with which to navigate and communicate with fellow first responders. The primary button the officer clicks is called Start Navigation. The officer need not be aware of its underlying code and complexity.  Instead he or she just needs to know the fastest way to drive from the police station nearest to the fire, to the building on fire. From there, should fires spring in other nearby places, policemen must once again know the shortest route to travel between buildings ablaze. EvaQ8 maps the way.

Upon arriving to the scene of a fire, policemen must notify their fellow officers of his or her location. This can be accomplished by simply clicking EvaQ8's Send Location button.

In the event backup is needed, the officer can click the Police button to summon his or her comrades to the scene.

In the event an ambulance is needed, the officer can simply click the Ambulance button and an ambulance will be deployed almost immediately. 


* Data:

The EvaQ8 map canvas relies upon three permanent layers, a temporary layer, and a basemap. 

Buildings - A layer which contains attributes such as latitude and longitude (in Amersfoort / RD New), people, floors, people per floor, nearest police station, distance to nearest police station, and priority (a need-based numeric derived from number of people per building, type of building, and wind direction).

Police Stations - A layer which provides origins where police officers initially disembark on missions to evacuate citizens from burning buildings.

Roads - A layer which encompasses select streets in the city of Rotterdam. This provides the basis for which routes can be drawn upon the grid.

Routes - A temporary layer which displays shortest routes necessary for police to travel, whether between the police station and a burning building or between burning buildings.

Basemap - An Openstreetmap  layer containing streetnames and other elements necessary for geographic context. 


* Analysis

The crux of EvaQ8's analysis lies with determination of shortest paths. Secondary analysis is observable in the incrementation of first responders. Preprocessing took forms such as of priority designations, georeferencing, determination of nearest police stations, and  assurance of code-to-map-to-interface interoperability.


* Visualization

The visualization component is comprised of the map canvas and the graphical user interface. The map  is made  to be easily understood with police  stations which look like police badges, buildings which take on a fire color scheme, and a bright green line guiding officers on the shortest path to the buildings on fire.  


* Reporting

The graphical user  interface is specially designed for reporting.  Whether that takes the form of a police  officer reporting their location and count among colleagues, reporting the injured and evacuated, or reporting the need for reinforcements, it's fair to say reporting is at the heart of EvaQ8 operations.