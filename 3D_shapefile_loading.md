<img width="960" alt="Annotation 2023-04-17 043654_3Dshapefile" src="https://user-images.githubusercontent.com/4437331/232366411-191b0d4a-e2c6-49a8-a8a1-2c3747d9970f.png"/>

Path: Library models/Data/Data Importation/models/3D shapefile Loading.gaml

```java

/**
* Name: 3D shapefile loading
* Author:  
* Description: Model which shows how to create a shape using a 3D Shapefile after this one has been loaded. 
* Tags: 3d, shapefile, load_file
*/
model shapefile_loading

global {
	 
	//file variable that will store the shape file : the "true" argument allows to specify that we want to take into account the 3D dimension of the data
	file shape_file_gis_3d_objects <- shape_file('../includes/Mobilier.shp', true);
	geometry shape <- envelope(shape_file_gis_3d_objects);
	init {
		create gis_3d_object from: shape_file_gis_3d_objects with:[location::location];
	}
}

species gis_3d_object {
	aspect base {
		draw shape  color: #gray border: #darkgray width: 4;
	}
}

experiment display_shape type: gui {

	output {
		display city_display type: 3d axes:false background: #black{
			species gis_3d_object aspect: base;
		}

	}
}





```