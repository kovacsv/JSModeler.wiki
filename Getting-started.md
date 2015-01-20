### First steps

To use JSModeler we need to include the following files in our HTML documents:
* [Three.js](https://github.com/mrdoob/three.js) framework to visualize models. We only need this file, if we would like to view our objects with the built-in viewer, or any other Three.js based viewer.
* [JSModeler](https://github.com/kovacsv/JSModeler) framework to create models.

```
<script type="text/javascript" src="three.min.js"></script>
<script type="text/javascript" src="jsmodeler.js"></script>
```
 
### Initialize the viewer

JSModeler contains a built-in viewer to show models. The viewer needs the Three.js framework, and we can initialize it for an existing canvas in the onload event of the page. If we have a canvas with an id "example", we can use the following code to initialize the viewer. 

```
var viewerSettings = {
	cameraEyePosition : [-2.0, -1.5, 1.0],
	cameraCenterPosition : [0.0, 0.0, 0.0],
	cameraUpVector : [0.0, 0.0, 1.0]
};

var viewer = new JSM.ThreeViewer ();
var canvas = document.getElementById ('example');
viewer.Start (canvas, viewerSettings);
viewer.Draw ();
```

### Create the first model

The below example shows how to create a Body object and add some vertices and polygons manually. 

```
var body = new JSM.Body ();

body.AddVertex (new JSM.BodyVertex (new JSM.Coord (0.0, 0.0, 0.0)));
body.AddVertex (new JSM.BodyVertex (new JSM.Coord (1.0, 0.0, 0.0)));
body.AddVertex (new JSM.BodyVertex (new JSM.Coord (1.0, 0.0, 1.0)));
body.AddVertex (new JSM.BodyVertex (new JSM.Coord (0.0, 0.0, 1.0)));

body.AddPolygon (new JSM.BodyPolygon ([0, 1, 2, 3]));
```

The above code adds 4 vertices to a body, and then adds a polygon from these vertices. If we would like to use this body in a Three.js based viewer, we can convert it with the below function.

```
var meshes = JSM.ConvertBodyToThreeMeshes (body);
```

The function returns an array of THREE.Mesh objects, which we can use in our viewer. To show the body in the built-in viewer, we can use the following code. 

```
viewer.AddMeshes (meshes);
```
