Describe the rationale behind the choice of visualisation techniques for the given scenario.

Describe in specific terms the visualisation component of the SDSS:

* visualisation elements (maps and/or charts)

The primary visualization elements are the map canvas and the graphic user interface. The map canvas provides visualization of all layers and most importantly the shortest routes. 

The graphic user  interface allows the police officer to see and do many different things. Among them, quickly asses building data such as type (residential, commercial, or industrial), as well as building population and floors. The police officer can also quantify the presence of other police officers and ambulances at the scene as well as send his or her own coordinates (in Rijksdriehoekscoördinaten) and request extra help from first responders. Once a given building is evacuated, reports containing information such as the number of people evacuated and injured can be drafted. It is implied that in these drafts, apart from the graphic user interface, information about type of injury and injury severity is reported.

* design characteristics of individual elements

Police stations are given icons meant to  look like police badges. Buildings are represented using fire-colored points based on priority with red being priority one, orange being priority two, and yellow being priority three.   

* functions created for data visualisation

Routes appear on the map canvas to ensure proper directions and delete themselves upon creation of a new route. They are depicted using thick, bright green lines to add prominence.   

* other packages and functions used for data visualisation (if any)

In addition to our primary layers (buildings, roads, and police stations) a basemap is added from Openstreetmap to provide street names for roads and temporary route layers as well as provide broader geographic context.