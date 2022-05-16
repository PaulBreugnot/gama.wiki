# Major changes from 1.8.1 to 1.8.2

## Population generation
We can now completely generate a population of agents based on the description of its distribution thanks to the `generate` [statement](Statements#generate).

## Mobility modelling 
Pedestrian Skill & New Driving Skill

## Field & Mesh
* Big/multiband rasters import
* Display: heatmaps

## Headless
* Batch
* Server / Listener

## Installers & versions
Gama 1.8.2 comes with a dedicated installer for every platform, so it's easier for newcomers to get it working.
The MacOS version is now signed and we even have a special build for the M1 architecture which dramatically improves the performances.

## Physics


## Network
To increase the integration between Gama and other applications we improved a lot the network capabilities:
* The communication with *web-services* is now easier with the possibility to execute post/get/update/delete HTTP requests directly in gaml with extensions of the `send` action of the networking skill, as described in the `HTTP POST.gaml` and `HTTP GET.gaml` of the `Plugin models` library.
* Adding support for the websocket protocol in the `network` skill
* General work on the network skill with communication outside of Gama in mind

## Batch

## Parameters exploration methods 
SOBOL, PSO, Custom

## Speed improvement
best use of threads

## Graphes

## Saving / Loading files

## Shortest path

## Layouts

## Environment
Gama 1.8.2 now works with JDK17 and has been tested with Windows 10 and 11, MacOS Big Sur and Monterey as well as Ubuntu 20.04 and 22.04.
This version drops the support for 32 bits architectures.

## User interface
Dark mode integration

## User interaction
It is now possible to open wizards and Dialog from the GAML code.

## Display OpenGL
* A lot faster (2 times)
* Camera / Rotation / Light

## File manipulation
Adding support for copy, remove, zip operations

## Bug fixes
A huge work has been done to make this version more stable and bug free

## Experiment Reproducibility

## Best IDE

## GAML

## File import

## Network / serialization