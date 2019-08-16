# Displays

GAMA allows modelers to [define several kinds of displays](DefiningDisplaysGeneralities) in a [GUI experiment](DefiningGUIExperiment):

* java 2D displays
* OpenGL displays

These 2 kinds of display allow the modeler to display the same objects (agents, charts, texts ...). The OpenGL display offers extended features in particular in terms of 3D visualization.
The OpenGL display offers in addition better performance when zooming in and out.

## Table of contents 

* [Displays](#displays)
  * [Classical displays (java2D)](#classical-displays-java2d)
  * [OpenGL displays](#opengl-displays)


## Classical displays (java2D)

The classical displays displaying any kind of content can be manipulated via the mouse (if no mouse event has been defined):

* the **mouse left** press and move allows to move the camera (in 2D),
* the **mouse right** click opens a context menu allowing the modeler to inspect displayed agents,
* the **wheel** allows the modeler to zoom in or out.

![Toolbar on top of any Java2D display.](resources/images/runningExperiments/displays_java2D_toolbar.png)


Each display provides several buttons to manipulate the display (from left to right):

* **Pause or resume the current view**: when pressed, the display will not be displayed anymore while the simulation is still running,
* **Synchronize**, when pressed, the display and the execution of the model are synchronized. Most of the time, this will reduce the speed of the simulation.
* **Zoom in**,
* **Zoom to fit view**,
* **Zoom out**,
* **Take a snapshot**: take a snapshot saved as a png image in the `snapshots` folder of the model folder.
* **Toggle fullscreen ESC**: when pressed, the current view will be displayed in fullscreen. To exit this mode, press `ESC` key.
* **Browse through all displayed agents**: when pressed [a browse view will be open](InspectorsAndMonitors#agent-browser). Only the species displayed can be browsed.


![More commands in the contextual menu of the display.](resources/images/runningExperiments/displays_java2D_more_commands.png)

In addition to these commands, the contextual menu on the display provides three more commands (in "Presentation"):

* **Toggle side controls**, display/hide a left-side control pane.
* **Toggle overlay**: display/hide a semi-transparent toolbar on the bottom of the display, showing the coordinates of the mouse, the zoom, the number of fps (frame per second) of the simulation, and a scale (taking into account the zoom level).
* **Toggle toolbar**: display/hide the toolbar on the top of the display.


The _Toggle side controls_ button opens a side panel in the display allowing the modeler to configure:

* **General** properties of the display: background and highlight colors, a button to activate/deactivate the antialiasing option and the Zoom rate.
* For each **layer** of the display, we can configure its visibility, transparency, position, and size of the layer. For grid layers, we can in addition show/hide grids. For species layers, we can also configure the displayed aspect. For text layers, we can choose the expression displayed with the color and the font. For the grid layers, we can choose to show or not the grid lines.

![Sidebar and overlay bottom bar available in any display.](resources/images/runningExperiments/display-sidebar-overlay.png)


When the View is displayed in **fullscreen mode**, the toolbar is now located in the bottom of the View and contain in addition to the previously detailed toolbar, the toggle side-control, and overlay controls and the control of the simulation (run, pause, step...).

![Toolbar in a fullscreen mode display.](resources/images/runningExperiments/displays_fullscreen_toolbar.png)


## OpenGL displays

The OpenGL display has an additional button **3D Options** providing 3D features:

* **Use FreeFly camera**/**Use Arcball camera**: switch between cameras, the default camera is the Arcball one,
* **Use mouse to rotate**/**Use mouse to drag** (only with Arcball camera): use left click for one of the 2 actions, left-click + Ctrl for the other of the 2 actions.
* **Apply inertia** (only with Arcball camera): in inertia mode, when the modeler stops moving the camera, there is no straight halt but a kind of inertia.
* **Rotate scene**: rotate the scene around an axis orthogonal to the scene,
* **Split layers**/**Merge layers**: display each layer at a distinct height,
* **Triangulate scene**: display the polygon primitives.

![images/display-OpenGL.png](resources/images/runningExperiments/display-OpenGL.png)

In addition, the bottom overlay bar provides the Camera position in 3D.

### FreeFly camera commands

| **Key** | **Function** |
|:--------------------------|:-----------------------------------------------------------|
| **Double Click** | Zoom Fit     |
| **+**   | Zoom In      |
| **-**   | Zoom Out     |
| **Up**  | Move forward |
| **Down**| Move backward|
| **Left**| Strafe left  |
| **Right**| Strafe right |
| **SHIFT+Up**| Look up      |
| **SHIFT+Down**| Look down    |
| **SHIFT+Left**| Look left    |
| **SHIFT+Right**| Look right   |
| **MOUSE**| Makes the camera look up, down, left and right |
| **MouseWheel**| Zoom-in/out to the current target (center of the screen)|

### ArcBall camera commands

| **Key** | **Function** |
|:--------------------------|:-----------------------------------------------------------|
| **Double Click** | Zoom Fit     |
| **+**   | Zoom In      |
| **-**   | Zoom Out     |
| **Up**  | Horizontal movement to the top|
| **Down**| Horizontal movement to the bottom|
| **Left**| Horizontal movement to the left |
| **Right**| Horizontal movement to the right|
| **SHIFT+Up**| Rotate the model up (decrease the phi angle of the spherical coordinates)|
| **SHIFT+Down**| Rotate the model down (increase the phi angle of the spherical coordinates)|
| **SHIFT+Left**| Rotate the model left (increase the theta angle of the spherical coordinates)|
| **SHIFT+Right**| Rotate the model right (decrease the theta angle of the spherical coordinates)|
| **SPACE** | Reset the pivot to the center of the envelope |
| **KEYPAD 2,4,6,8**| Quick rotation (increase/decrease phi/theta by 30°)|
| **CMD+MOUSE1** | Makes the camera rotate around the model |
| **ALT+LEFT_MOUSE**| Enables ROI Agent Selection |
| **SHIFT+LEFT_MOUSE**| Enables ROI Zoom |
| **SCROLL**| Zoom-in/out to the current target (center of the sphere)|
| **WHEEL CLICK** | Reset the pivot to the center of the envelope |