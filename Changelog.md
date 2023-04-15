# Major changes from 1.8.1 to 1.9.0

## Modelling improvements
### `field` type
A new variable type (field) to support the management (import and use) of large raster geographic data. It allows in particular to:
* import large mono/multi-band rasters 
### `image` type
* Easier to work with images 
### `pedestrian` skill
* Pedestrian Skill: A new plugin has been integrated in GAMA that allows to simulate pedestrian movement. This plugin uses Helbing's social force model as a basis and offers tools to reconstruct paths from an open environment. Example models to illustrate how to use the plugin are provided.
### `driving` skill
* New Driving Skill: The driving skill has been completely redesigned in order to offer a more realistic representation of driver behavior (by explicitly using the Intelligent Driver Model and Lane-change Model MOBIL) and by allowing to take into account multi-lane vehicles - this allows for example to simulate mixed traffic composed of motorcycles and cars.
### Physics extension improvement
* Physics plugin has been completely rewritten and allows to use native implementations of the bullet library in a redesigned framework (where physical agents can coexist with non-physical ones).

## Experiment
### Batch methods
SOBOL, PSO, Custom
### Headless batch
* **batch** makes it possible to run a simulation in gama-headless without any external file in a simple command line
### Reproducibility and random number generation

## Displays
### OpenGL improvements
* faster visualisation 
### `mesh` layer
* display large rasters
### `layout` improvements
* Allow to easily split or compose the displays 
* Possibility to define borderless displays

## User Interface
### Support of HiDPI
### Support of dark mode

## User Interaction
### Addition of wizards and dialogs
* It is now possible to open wizards and dialogs from the GAML code thanks to the [user_confirm](OperatorsSZ#user_confirm), [user_input_dialog](OperatorsSZ#user_input_dialog), [wizard](OperatorsSZ#wizard) and [wizard_page](OperatorsSZ#wizard_page) operators.
### Addition of events
* new events 
### flag to prevent editing

## Advanced programming usages
### `thread` skill
The new thread skill allows to run actions in a specific thread. In particular, this skill is intended to define the minimal set of behaviours required for agents that are able to run an action in a thread.
### File manipulations: `copy`, `zip`, `delete`, `save` improvements
### `network` skill improvements
To increase the integration between Gama and other applications we improved a lot the network capabilities:
* The communication with *web-services* is now easier with the possibility to execute post/get/update/delete HTTP requests directly in gaml with extensions of the `send` action of the networking skill, as described in the `HTTP POST.gaml` and `HTTP GET.gaml` of the `Plugin models` library.
* Adding support for the websocket protocol in the `network` skill
* General work on the network skill with communication outside of Gama in mind
### Databases extension improvements
### Graph improvements
#### Shortest paths
Integration of new algorithms for computing shortest paths in graphs.
* BidirectionalDijkstra: default one - ensure to find the best shortest path - compute one shortest path at a time: https://www.homepages.ucl.ac.uk/~ucahmto/math/2020/05/30/bidirectional-dijkstra.html
* DeltaStepping: ensure to find the best shortest path - compute one shortest path at a time: The delta-stepping algorithm is described in the paper: U. Meyer, P. Sanders, $\Delta$-stepping: a parallelizable shortest path algorithm, Journal of Algorithms, Volume 49, Issue 1, 2003, Pages 114-152, ISSN 0196-6774
* CHBidirectionalDijkstra: ensure to find the best shortest path - compute one shortest path at a time. Based on precomputations (first call of the algorithm). Implementation of the hierarchical query algorithm based on the bidirectional Dijkstra search. The query algorithm is originally described the article: Robert Geisberger, Peter Sanders, Dominik Schultes, and Daniel Delling. 2008. Contraction hierarchies: faster and simpler hierarchical routing in road networks. In Proceedings of the 7th international conference on Experimental algorithms (WEA'08), Catherine C. McGeoch (Ed.). Springer-Verlag, Berlin, Heidelberg, 319-333
* TransitNodeRouting: ensure to find the best shortest path - compute one shortest path at a time. Based on precomputations (first call of the algorithm). The algorithm is designed to operate on sparse graphs with low average outdegree. the algorithm is originally described the article: Arz, Julian &amp; Luxen, Dennis &amp; Sanders, Peter. (2013). Transit Node Routing Reconsidered. 7933. 10.1007/978-3-642-38527-8_7.
#### Input/ouput
#### Layout

## GAMA Server
* **gama-server** runs an instance of gama-headless that will just wait for commands and execute them live.

## OS and computing environments
GAMA 1.9.0 has been tested with:
  * Windows 10 and 11, 
  * MacOS Monterey, Ventura on Intel & Apple Silicon computers
  * Ubuntu 20.04 and 22.04
_Note that this version drops the support for 32 bits architectures._
### Support of JDK 17+
* Gama 1.9.0 brings compatibility with JDK17+ 
### Support of ARM processors
### New installers for Windows, Mac (brew) and Linux (aur, deb)
Gama 1.9.1 comes with a dedicated installer for every platform, so it's easier for newcomers to get it working.
The MacOS version is signed and we have a special build for the M1 architecture which dramatically improves the performances.
### New versions of native libraries: SWT, JTS, GeoTools, bullet, JOGL, JGraphT

## Models library 
### Addition of several models

## Preferences
### Addition of preferences
### Preferences setting
#### Flags 
#### Global or workspace scopes


## User interaction
* It is now possible to open wizards and dialogs from the GAML code thanks to the [user_confirm](OperatorsSZ#user_confirm), [user_input_dialog](OperatorsSZ#user_input_dialog), [wizard](OperatorsSZ#wizard) and [wizard_page](OperatorsSZ#wizard_page) operators.

## OpenGL displays
Great improvements have been done on the displays and specifically on opengl ones. Key points are:
* Lot faster (2 times) on geometries
* Rendering of large-scale images, grids, fields or matrices using the new `mesh` layer, with several colouring options
* More flexibility:
 * `camera` statement to specify the dynamic movements of the camera
 * `light` statements to specify the lighting(s) of the scene
 * `rotate` statement to specify the rotation of the full screen
* Better and more accurate rendering of texts (with 3D, etc.)
* Possibility to choose between several predefined cameras, to save cameras, etc.



## File manipulation
You can now completely manipulate files directly in the gama models with dedicated [`copy_file`](OperatorsBC#copy_file), [`delete_file`](OperatorsDH#delete_file), [`rename_file`](OperatorsNR#rename_file)(which can be used to move a file), [`zip`](OperatorsSZ#zip) and [`unzip`](OperatorsSZ#zip) operators.

## Bug fixes
* A huge work has been done to make this version more stable and bug free

## Experiment Reproducibility

* Great effort towards tracking and limiting the use of random generators outside the ones built in GAMA
* New, faster, more robust and thread-ready Random Number Generators

## Better IDE



## GAML

## File import

## Serialization


# Detailed closed issues

You can also check the complete list of the closed issues on the [github repository](https://github.com/gama-platform/gama/issues?q=+is%3Aclosed+label%3A%22V.+1.8.2%22%2C%22V.+1.9.0%22). Keep in mind that this list is incomplete as a lot of problems where solved without being linked to any issue on github (via the mailing list or internally for example).

# Detailed commits list

You can find here a detailed list of all the commits since 1.8.1 that are neither merges nor ci-related:
* [29e5e3c33](https://github.com/gama-platform/gama/commit/29e5e3c33) [HEADLESS] Update wrapper for JDK version
* [dbe8d7927](https://github.com/gama-platform/gama/commit/dbe8d7927) [MAVEN] Bump compiler plugin/feature version Bump every maven xml config files as well as Java Headers
* [17b11a40f](https://github.com/gama-platform/gama/commit/17b11a40f) GAMA 1.9 IS OUT!.1
* [c6467a3ff](https://github.com/gama-platform/gama/commit/c6467a3ff) [PRODUCT] Add empty folder dropins
* [9ea83f986](https://github.com/gama-platform/gama/commit/9ea83f986) GAMA 1.9 IS OUT!
* [a7963b048](https://github.com/gama-platform/gama/commit/a7963b048) Add a preferences for the execution  slider #3761
* [ef1b6659f](https://github.com/gama-platform/gama/commit/ef1b6659f) Should fix #3711 -- icons are a bit smaller, and should not change size
* [2ff275895](https://github.com/gama-platform/gama/commit/2ff275895) [MODELS] improve description of exhaustive_exploration in model library
* [b2883eca1](https://github.com/gama-platform/gama/commit/b2883eca1) [BATCH] directly fix#3512 alongs with commit 1d1bf43fa869c079159c68d809bd63d9e4e9037c
* [cf489e67e](https://github.com/gama-platform/gama/commit/cf489e67e) logarithmic slider (see #3761)
* [27066ce4a](https://github.com/gama-platform/gama/commit/27066ce4a) An attempt to address #3711 -- please test on the release
* [a12929942](https://github.com/gama-platform/gama/commit/a12929942) Fixes #3760; fixes #3761. maximum_cycle_duration: new var of experiments
* [6b4f7221a](https://github.com/gama-platform/gama/commit/6b4f7221a) Enables org.eclipse.equinox.p2.reconciler.dropins in headless
* [623c09bd9](https://github.com/gama-platform/gama/commit/623c09bd9) [PRODUCT] Fix headless wrapper for macos - Fix #3762
* [1d1bf43fa](https://github.com/gama-platform/gama/commit/1d1bf43fa) Corrects a problem where the exploration parameters were not displayed
* [4f25e41bc](https://github.com/gama-platform/gama/commit/4f25e41bc) Fix the fix of the fix
* [fd65294be](https://github.com/gama-platform/gama/commit/fd65294be) follow up of the follow up
* [eef8422f2](https://github.com/gama-platform/gama/commit/eef8422f2) Follow up for fix #3758
* [9934346dc](https://github.com/gama-platform/gama/commit/9934346dc) Fixes #3758
* [332343724](https://github.com/gama-platform/gama/commit/332343724) [BATCH] strongest criteria for stochanalysis with CV method
* [a3a0188cc](https://github.com/gama-platform/gama/commit/a3a0188cc) Fixes #3763
* [8c151dde0](https://github.com/gama-platform/gama/commit/8c151dde0) See #3755. Java2D/image displays have the possibility to draw field/mesh layers
* [ad8f4644e](https://github.com/gama-platform/gama/commit/ad8f4644e) [BATCH] simplify and clarify the report of stochanalyse exploration method
* [2f0fd3881](https://github.com/gama-platform/gama/commit/2f0fd3881) [physics plugin]update native dll (linux) to 15.0 (TO TEST)
* [b3dcf9df2](https://github.com/gama-platform/gama/commit/b3dcf9df2) [physics plugin]update native dll to 15.0 (newer version has api changes)
* [1c3d9db2a](https://github.com/gama-platform/gama/commit/1c3d9db2a) Fix #3757 (http to https)
* [9a4ad199d](https://github.com/gama-platform/gama/commit/9a4ad199d) minor changes change include to includes for consistancy
* [a5d8449ae](https://github.com/gama-platform/gama/commit/a5d8449ae) Solves a problem where simulations would not be stepped if 'pause' was invoked once in the experiment
* [3236f1267](https://github.com/gama-platform/gama/commit/3236f1267) [PREFS] add warning to the definition of pref_parallel_simulations_all as a workaround for #3741
* [d593b6264](https://github.com/gama-platform/gama/commit/d593b6264) Fixes #3748 - enables to have one outputManager per simulation in batch
* [f65e8c505](https://github.com/gama-platform/gama/commit/f65e8c505) fixes #3754 (management of dx,dy in asc files)
* [a8bed826a](https://github.com/gama-platform/gama/commit/a8bed826a) Close #3753
* [895638a80](https://github.com/gama-platform/gama/commit/895638a80) Do only take "keep_simulations" facet into account for batch experiments
* [28161679e](https://github.com/gama-platform/gama/commit/28161679e) [BATCH] add break statement in switch case
* [9981cc26a](https://github.com/gama-platform/gama/commit/9981cc26a) [BATCH] remove error using uniform sampling in method exploration and error raised when using with facet without a list
* [fa926deb0](https://github.com/gama-platform/gama/commit/fa926deb0) Again for #3712
* [f96ac410b](https://github.com/gama-platform/gama/commit/f96ac410b) [GS] Fixes loading of batch experiment
* [bbc7c862e](https://github.com/gama-platform/gama/commit/bbc7c862e) Corrects a number of problems wrt snapshots on headless displays (image)
* [2f38cf3ad](https://github.com/gama-platform/gama/commit/2f38cf3ad) Fixes #3720 (by telling Java2D to build the menu "by agents" and not "by layer")
* [959e41551](https://github.com/gama-platform/gama/commit/959e41551) Small example model for issue #3685
* [a013f4a16](https://github.com/gama-platform/gama/commit/a013f4a16) Fixes #3744 by adding a real dialog for inputting zoom / lat+lon
* [e77fbe38b](https://github.com/gama-platform/gama/commit/e77fbe38b) Clean the serialize models to address issue #3732
* [479dbd55f](https://github.com/gama-platform/gama/commit/479dbd55f) Fixes #3710 (inspect hangs when simulation synchronized)
* [28438b0c6](https://github.com/gama-platform/gama/commit/28438b0c6) Fixes #3729
* [4eb867960](https://github.com/gama-platform/gama/commit/4eb867960) Fixes #3716
* [969b5fd18](https://github.com/gama-platform/gama/commit/969b5fd18) Fixes #3722
* [4a124aa2c](https://github.com/gama-platform/gama/commit/4a124aa2c) Fixes #3717
* [06ad565f2](https://github.com/gama-platform/gama/commit/06ad565f2) Fixes #3727
* [e9343d3a9](https://github.com/gama-platform/gama/commit/e9343d3a9) Addresses #3731 and #3730
* [188e11edc](https://github.com/gama-platform/gama/commit/188e11edc) Fixes #3737
* [f8f50256a](https://github.com/gama-platform/gama/commit/f8f50256a) Fixes #3742
* [3dce7d7ea](https://github.com/gama-platform/gama/commit/3dce7d7ea) fixes #3725 (remove manager in the scheduler)
* [03b9329b1](https://github.com/gama-platform/gama/commit/03b9329b1) fixes #3739 (multigraph model init)
* [534dc45d1](https://github.com/gama-platform/gama/commit/534dc45d1) Fixes #3713
* [8f7163da5](https://github.com/gama-platform/gama/commit/8f7163da5) Attemps to provide a solution to #3712
* [e2065d27e](https://github.com/gama-platform/gama/commit/e2065d27e) [REMOVE] useless pom in msi.gama.parent and remove reference to genstar
* [683adcf63](https://github.com/gama-platform/gama/commit/683adcf63) Fixes #3705 by reusing the triangulation drawing from 8e1837a64c2035b0a97a839e0a048cfa6bee96b7
* [e25556a6e](https://github.com/gama-platform/gama/commit/e25556a6e) [GENSTAR] remove Gen* from Gama 1.9 and move to experimental plugins
* [8688fc3f8](https://github.com/gama-platform/gama/commit/8688fc3f8) Create grid.png
* [9df3008c0](https://github.com/gama-platform/gama/commit/9df3008c0) Allows to read the prj file of a world file image: linked to #3707
* [af29fd690](https://github.com/gama-platform/gama/commit/af29fd690) Fixes a bug where displaying same-size fields with and w/o triangulation would fail
* [5860f7653](https://github.com/gama-platform/gama/commit/5860f7653) Add type: 3d to a display with mesh, to prevent a warning in the model library models
* [4dc17b4ac](https://github.com/gama-platform/gama/commit/4dc17b4ac) Update CHANGELOG.md
* [08b673e40](https://github.com/gama-platform/gama/commit/08b673e40) Update README.md
* [e6e34b61f](https://github.com/gama-platform/gama/commit/e6e34b61f) Update github-travis.yml
* [1dc41d3cd](https://github.com/gama-platform/gama/commit/1dc41d3cd) Changes to the name of the product ci docs
* [fb8395000](https://github.com/gama-platform/gama/commit/fb8395000) [HEADLESS] Fix memory option in wrapper Doesn't return error message 'Int value expected' anymore
* [76de323a7](https://github.com/gama-platform/gama/commit/76de323a7) [batch] fix issue in reporting
* [3e9626a95](https://github.com/gama-platform/gama/commit/3e9626a95) Fixes #3579
* [7dee928b0](https://github.com/gama-platform/gama/commit/7dee928b0) Corrects a mistake in the build path
* [3aa54f9e1](https://github.com/gama-platform/gama/commit/3aa54f9e1) Includes gama.png icon in the build
* [0bb2199c8](https://github.com/gama-platform/gama/commit/0bb2199c8) Renames a built-in model to avoid a compilation error
* [e3fbaa6ce](https://github.com/gama-platform/gama/commit/e3fbaa6ce) Follow-up
* [597c7ba82](https://github.com/gama-platform/gama/commit/597c7ba82) Fixes #2537. #gama_logo is now available as a constant (500x500 image)
* [d7a06abba](https://github.com/gama-platform/gama/commit/d7a06abba) Better handles transparency in images in OpenGL
* [4f91aba53](https://github.com/gama-platform/gama/commit/4f91aba53) [DEBUG] remove verbose DEBUG ON in GeometryUtils
* [dedfca6cf](https://github.com/gama-platform/gama/commit/dedfca6cf) [batch] remove a NPE due to nil init of facet
* [2443bc68b](https://github.com/gama-platform/gama/commit/2443bc68b) [batch] remove LHS default sampling in stochastic exploration (multiplicative space exploration)
* [fefeb753c](https://github.com/gama-platform/gama/commit/fefeb753c) Cf. #3485
* [75585edf2](https://github.com/gama-platform/gama/commit/75585edf2) Validation of plugins is normally fully functional when enabled (#3468)
* [be02c6b7f](https://github.com/gama-platform/gama/commit/be02c6b7f) Takes HiDPI into account on Windows for OpenGL regular snapshots
* [06f5b7499](https://github.com/gama-platform/gama/commit/06f5b7499) Make sure snapshots are created at the specified intervals
* [30369ed9d](https://github.com/gama-platform/gama/commit/30369ed9d) Various enhancements and bugfixes
* [e5cc913e7](https://github.com/gama-platform/gama/commit/e5cc913e7) Centralises synchronize/desynchronize on GAMA
* [4b74bd617](https://github.com/gama-platform/gama/commit/4b74bd617) Uses the direct method on GAMA to synchronize/desynchronize outputs
* [df87780b6](https://github.com/gama-platform/gama/commit/df87780b6) Makes sure that drawing and updating the chart do not interfere
* [3c0ddf988](https://github.com/gama-platform/gama/commit/3c0ddf988) Removes a probably useless synchronization within SceneHelper
* [f6af1b647](https://github.com/gama-platform/gama/commit/f6af1b647) Uses the new DEBUG.WAIT utility
* [b48d501b5](https://github.com/gama-platform/gama/commit/b48d501b5) Uses the new DEBUG.WAIT utility
* [67a598fa8](https://github.com/gama-platform/gama/commit/67a598fa8) Removal of useless commented code
* [7233f0ebb](https://github.com/gama-platform/gama/commit/7233f0ebb) Uses the new DEBUG.WAIT utility
* [5bb0756b5](https://github.com/gama-platform/gama/commit/5bb0756b5) Uses the new DEBUG.WAIT utility and removes useless commented code
* [07e0047eb](https://github.com/gama-platform/gama/commit/07e0047eb) Removal of useless commented code
* [c84db4f8a](https://github.com/gama-platform/gama/commit/c84db4f8a) Addition of a comment
* [89ef6d69e](https://github.com/gama-platform/gama/commit/89ef6d69e) Uses the new DEBUG.WAIT utility
* [d2c9cbab6](https://github.com/gama-platform/gama/commit/d2c9cbab6) Uses the new DEBUG.WAIT utility
* [690eae4af](https://github.com/gama-platform/gama/commit/690eae4af) Adds an utility allowing to let the current thread wait for xx ms
* [c73fc1478](https://github.com/gama-platform/gama/commit/c73fc1478) For Baptiste : private testing =)
* [fd3e278af](https://github.com/gama-platform/gama/commit/fd3e278af) Removes the synchronization on outputs in AbstractOutputManager.
* [51b08ef44](https://github.com/gama-platform/gama/commit/51b08ef44) Revert "[DOC] Fix core documentation generation"
* [1ccbe9a02](https://github.com/gama-platform/gama/commit/1ccbe9a02) Adds a warning when using 3d displays to only display charts.
* [5c1913fe8](https://github.com/gama-platform/gama/commit/5c1913fe8) [DOC] Fix core documentation generation + Update constant RELEASE_PRODUCT - Remove each functions gathering plugins (no more used by documentation website + no more set in product file) ci docs
* [b02b56d26](https://github.com/gama-platform/gama/commit/b02b56d26) follow the light of #3696 for GS
* [e65468c0b](https://github.com/gama-platform/gama/commit/e65468c0b) Addresses #
* [6be4f64ba](https://github.com/gama-platform/gama/commit/6be4f64ba) Addresses #3696 -- please test
* [9e3631f27](https://github.com/gama-platform/gama/commit/9e3631f27) [HEADLESS] Make compilation error more explicit
* [00971c714](https://github.com/gama-platform/gama/commit/00971c714) Bits of changes regarding the autosave feature and synchronisation
* [8eda2f142](https://github.com/gama-platform/gama/commit/8eda2f142) Tests for a unique chart in the display and derives the snapshot to it.
* [9caedae60](https://github.com/gama-platform/gama/commit/9caedae60) Makes ChartOutput getChart() a public method (instead of private)
* [ea35e349b](https://github.com/gama-platform/gama/commit/ea35e349b) Adds onlyChart() to LayerManager
* [5d7d47f1c](https://github.com/gama-platform/gama/commit/5d7d47f1c) Better fix of save statement in Manual Snapshot
* [ebe1a15d5](https://github.com/gama-platform/gama/commit/ebe1a15d5) Fixes save statement in Manual Snapshot
* [2ea0ebd8f](https://github.com/gama-platform/gama/commit/2ea0ebd8f) [HEADLESS] Gather default JVM value from Gama.ini file Fix #3688
* [1a8ac58de](https://github.com/gama-platform/gama/commit/1a8ac58de) Adresses #3692, #3691, #3689 -- please test and report.
* [91805e03f](https://github.com/gama-platform/gama/commit/91805e03f) Fix broken MANIFEST.MF
* [a3ea67bf3](https://github.com/gama-platform/gama/commit/a3ea67bf3) [SAMPLE HL] Remove broken XML sample for preyPredator
* [e5facd8b2](https://github.com/gama-platform/gama/commit/e5facd8b2) [SAMPLE HL] Remove broken parameter from RoadTraffic model Setting file variable in XML parameter have broken relative path behavior
* [d36b4609a](https://github.com/gama-platform/gama/commit/d36b4609a) Update Event Layer.gaml
* [08929be26](https://github.com/gama-platform/gama/commit/08929be26) Fixes a regression where displaying a matrix<int> would raise an error.
* [9482dce30](https://github.com/gama-platform/gama/commit/9482dce30) Minor adjustments to ImageOperators (rotate)
* [d7d8cbca5](https://github.com/gama-platform/gama/commit/d7d8cbca5) Moves SnapshotMaker to u.g.e.image and makes it a global service
* [c4b482b5a](https://github.com/gama-platform/gama/commit/c4b482b5a) Adds u.g.e.image to the products and pom.xml files of GAMA
* [5544bc9b2](https://github.com/gama-platform/gama/commit/5544bc9b2) Adding a pom.xml to ummisco.gaml.extensions.image
* [1663871f9](https://github.com/gama-platform/gama/commit/1663871f9) Adding a feature to wrap ummisco.gaml.extension.image
* [d44f1ec3a](https://github.com/gama-platform/gama/commit/d44f1ec3a) Adding an info marker if 'format:' is not specified in 'save' (#3684)
* [a55d32f3b](https://github.com/gama-platform/gama/commit/a55d32f3b) Fixes #3684 by allowing 'save' to create new GamaFiles for saving data
* [b3af891ee](https://github.com/gama-platform/gama/commit/b3af891ee) [HEADLESS] Fix path sample folder copy Fixing copy-pasting from macos familly
* [aefc299f7](https://github.com/gama-platform/gama/commit/aefc299f7) windows : Fixes headless script header + installation script improvements
* [ce50798c3](https://github.com/gama-platform/gama/commit/ce50798c3) Adds format to faulty save statements
* [289706960](https://github.com/gama-platform/gama/commit/289706960) First commit of 'ummisco.gaml.extensions.image' (cf #1164)
* [a3577b3a0](https://github.com/gama-platform/gama/commit/a3577b3a0) Improves the documentation of 'matrix_with'
* [49c38bb91](https://github.com/gama-platform/gama/commit/49c38bb91) Fixes #3683 and removes warnings in the model library
* [5a23708c9](https://github.com/gama-platform/gama/commit/5a23708c9) Works around a bug in ImageLayer that prevented it to draw some images
* [46936e617](https://github.com/gama-platform/gama/commit/46936e617) Adds a model to demonstrate the usage of the clipboard
* [061dff95f](https://github.com/gama-platform/gama/commit/061dff95f) Adds the operator type val <- copy_from_clipboard(type);
* [2bb6ee491](https://github.com/gama-platform/gama/commit/2bb6ee491) [GS]add debug-info for expr
* [9cbddd1b8](https://github.com/gama-platform/gama/commit/9cbddd1b8) Allows any element to be passed to texture:
* [efa7c456f](https://github.com/gama-platform/gama/commit/efa7c456f) Reinstalls the fullscreen mode for OpenGL displays
* [84098d065](https://github.com/gama-platform/gama/commit/84098d065) Uses 'image_layer' internally (rather than 'image')
* [c8a039171](https://github.com/gama-platform/gama/commit/c8a039171) Reuses the existing method in GamaIntMatrix (matrix -> image)
* [a9161d089](https://github.com/gama-platform/gama/commit/a9161d089) Adds the possibility to access the topLevel host from any agent
* [bf6b164d6](https://github.com/gama-platform/gama/commit/bf6b164d6) Removes ambiguities in the grammar regarding the "image" symbol
* [c0086d335](https://github.com/gama-platform/gama/commit/c0086d335) [FIX] change exploration model to fit latest commit
* [5d9e39946](https://github.com/gama-platform/gama/commit/5d9e39946) [batch] clean up internship mess + add row output export to stochanalys exploration method
* [d6a72a337](https://github.com/gama-platform/gama/commit/d6a72a337) Forgotten model with its #mouse_down event
* [0a207ead1](https://github.com/gama-platform/gama/commit/0a207ead1) Should provide a solution for #3682
* [658a0889e](https://github.com/gama-platform/gama/commit/658a0889e) Fixes #1918 and partially #3653.
* [93a38bec8](https://github.com/gama-platform/gama/commit/93a38bec8) Fixes snake movements
* [6f47d94ab](https://github.com/gama-platform/gama/commit/6f47d94ab) Makes sure the menuDetect event is correctly sent in OpenGL
* [d90789350](https://github.com/gama-platform/gama/commit/d90789350) Addresses #3669
* [24b87c5c6](https://github.com/gama-platform/gama/commit/24b87c5c6) Proxy plugin (WIP) initial commit
* [98441216b](https://github.com/gama-platform/gama/commit/98441216b) revert files wrong commited
* [2a9bce71c](https://github.com/gama-platform/gama/commit/2a9bce71c) ci release
* [0e02a3438](https://github.com/gama-platform/gama/commit/0e02a3438) [GS] add param for secure socket wss
* [6ef94da8f](https://github.com/gama-platform/gama/commit/6ef94da8f) Improves the robustness of snapshot taking on HiDPI/~HiDPI (cf. #3570)
* [cb4b68ec3](https://github.com/gama-platform/gama/commit/cb4b68ec3) Make sure core tests are correctly loaded.
* [b998cef3b](https://github.com/gama-platform/gama/commit/b998cef3b) Experiments a new way of updating overlays (for #3679) - please test
* [368fc73f8](https://github.com/gama-platform/gama/commit/368fc73f8) [HEADLESS] Update sample and add batch experiment example Also, explain every steps in each README Fix #3663
* [ca89ff773](https://github.com/gama-platform/gama/commit/ca89ff773) [PRODUCT] Copy same headless samples for each release Easier to maintain and reduce duplicated code in git repo - Related #3663
* [32c807d4c](https://github.com/gama-platform/gama/commit/32c807d4c) [JDK] Add new headless config for w/ JDK releases
* [db8556a2f](https://github.com/gama-platform/gama/commit/db8556a2f) Merge pull request #3680 from gama-platform/patch-issue-3657application & folder configuration command
* [3437502bd](https://github.com/gama-platform/gama/commit/3437502bd) [HEADLESS] Move product to centralized ummisco.gama.product
* [3a35155fe](https://github.com/gama-platform/gama/commit/3a35155fe) Should normally restore the correct icons for #3677
* [32c094923](https://github.com/gama-platform/gama/commit/32c094923) Adds DPI settings in windows install script
* [7f5ed3a33](https://github.com/gama-platform/gama/commit/7f5ed3a33) Moves "Validate All" from "Model" menu to "File" menu
* [9594fa79e](https://github.com/gama-platform/gama/commit/9594fa79e) Switches to ImageDescriptor for the navigator contents
* [e9629ce72](https://github.com/gama-platform/gama/commit/e9629ce72) Removes 1.5x & several useless disabled icons
* [bfe6f89dc](https://github.com/gama-platform/gama/commit/bfe6f89dc) Rationalizes the features' organisation and their branding
* [6e30942ea](https://github.com/gama-platform/gama/commit/6e30942ea) Adds @2x images to branding plugin
* [22af53c65](https://github.com/gama-platform/gama/commit/22af53c65) Correctly uses URI & URL and not file access for loading icons
* [e02d536f9](https://github.com/gama-platform/gama/commit/e02d536f9) Better documents the monitors used at startup
* [0f37a25db](https://github.com/gama-platform/gama/commit/0f37a25db) Additions for the problems with zooms in Windows
* [9fdf4f13e](https://github.com/gama-platform/gama/commit/9fdf4f13e) Fixes #3607 and introduces IMeshSmoothProvider
* [3257e2bd5](https://github.com/gama-platform/gama/commit/3257e2bd5) Adds the possibility to redefine the population factory
* [e053c5f19](https://github.com/gama-platform/gama/commit/e053c5f19) Moving around of icons to fix pressing issues in 1.9.0 (#3604)
* [805b6a5be](https://github.com/gama-platform/gama/commit/805b6a5be) fixes #3668
* [101902416](https://github.com/gama-platform/gama/commit/101902416) Tries to stop the early loading of icons (#3604)
* [1f952b9fe](https://github.com/gama-platform/gama/commit/1f952b9fe) Revert "Tentative solution for blurry icons in the navigator."
* [23760b80c](https://github.com/gama-platform/gama/commit/23760b80c) Tentative solution for blurry icons in the navigator.
* [2cd3d574d](https://github.com/gama-platform/gama/commit/2cd3d574d) Addresses #3667. Likely a sync problem between UI and simulation
* [7f9c33dd4](https://github.com/gama-platform/gama/commit/7f9c33dd4) Removal of the x2 version of the splash screen. Size reduction also.
* [1f6596c7b](https://github.com/gama-platform/gama/commit/1f6596c7b) Automate production of the icons spotted in #3604 on Windows.
* [648d692c2](https://github.com/gama-platform/gama/commit/648d692c2) Correctly pushes the 'build' icons (#3604)
* [ceb23ab15](https://github.com/gama-platform/gama/commit/ceb23ab15) [UI] Don't ignore icon build folder
* [9e6e8dfad](https://github.com/gama-platform/gama/commit/9e6e8dfad) Addition of several interfaces for facilitating the extension of GAMA
* [b503fe801](https://github.com/gama-platform/gama/commit/b503fe801) Make sure that synchronization issues do not affect the output manager
* [d39024c97](https://github.com/gama-platform/gama/commit/d39024c97) Trying to find a solution for #3604
* [ba1f1ee05](https://github.com/gama-platform/gama/commit/ba1f1ee05) by taking into account the status of the experiment (batch & headless). Please test if it has the desired behavior.
* [d61293671](https://github.com/gama-platform/gama/commit/d61293671) Cosmetic changes to CoreConstantsSupplier
* [da27c50dd](https://github.com/gama-platform/gama/commit/da27c50dd) Removal of GamaMaterial and related items. Not used anymore since long.
* [08e173dff](https://github.com/gama-platform/gama/commit/08e173dff) Allows plugins to declare constants using the gama.constants extension
* [e9cba5bef](https://github.com/gama-platform/gama/commit/e9cba5bef) Fixes #3660
* [28641bf81](https://github.com/gama-platform/gama/commit/28641bf81) [GS] add command to fetch system file
* [12152aeab](https://github.com/gama-platform/gama/commit/12152aeab) Moves (again) all images / icons to ummisco.gama.ui.shared
* [54f1e985f](https://github.com/gama-platform/gama/commit/54f1e985f) Adds the type to the 'save' statement
* [1f8c0a3c6](https://github.com/gama-platform/gama/commit/1f8c0a3c6) Removes unnecessary icon setting in Workbench Window
* [926a25378](https://github.com/gama-platform/gama/commit/926a25378) ci release
* [3dc1da995](https://github.com/gama-platform/gama/commit/3dc1da995) Update README.md
* [d79aba488](https://github.com/gama-platform/gama/commit/d79aba488) [HEADLESS] Set headless product
* [5bd95c746](https://github.com/gama-platform/gama/commit/5bd95c746) Cont'd
* [4f2882adb](https://github.com/gama-platform/gama/commit/4f2882adb) Cont'd simplification of the products/application (#3659)
* [44e27812a](https://github.com/gama-platform/gama/commit/44e27812a) Addition of a comment regarding the location of icons
* [ebde983ed](https://github.com/gama-platform/gama/commit/ebde983ed) Tries to address (again) #3654
* [071601740](https://github.com/gama-platform/gama/commit/071601740) Tries to solve the issue exposed in #3634
* [4b9ed4316](https://github.com/gama-platform/gama/commit/4b9ed4316) Adds log messages to refresh operations
* [519929283](https://github.com/gama-platform/gama/commit/519929283) Removes org.eclipse.update.configurator from products
* [51dfb7931](https://github.com/gama-platform/gama/commit/51dfb7931) Provides less burden at startup by computing savers on demand
* [f5ea807bb](https://github.com/gama-platform/gama/commit/f5ea807bb) Addresses #3654 by updating links towards icons in the product
* [dc7356aba](https://github.com/gama-platform/gama/commit/dc7356aba) Adds log messages in some critical points
* [253e84c89](https://github.com/gama-platform/gama/commit/253e84c89) Removes a warning in the models library
* [4c45caaf1](https://github.com/gama-platform/gama/commit/4c45caaf1) Provides the file types allowed for the save statement.
* [f48f086c3](https://github.com/gama-platform/gama/commit/f48f086c3) [GS]fix a blank return of expr
* [3a4522b45](https://github.com/gama-platform/gama/commit/3a4522b45) Finer handling of close ISaveDelegates
* [11edffb53](https://github.com/gama-platform/gama/commit/11edffb53) Corrections to models/improvement of SaveStatement choice of delegate
* [d9c06c169](https://github.com/gama-platform/gama/commit/d9c06c169) Fixes an issue where file extensions were not recognized on the web
* [c5e03c803](https://github.com/gama-platform/gama/commit/c5e03c803) In prevision of #1164 / #2537 and possibly #2038
* [8869d64a2](https://github.com/gama-platform/gama/commit/8869d64a2) Refactoring DrawStatement (like SaveStatement and CreateStatement)
* [b53b1c209](https://github.com/gama-platform/gama/commit/b53b1c209) Various enhancements
* [e22c12c13](https://github.com/gama-platform/gama/commit/e22c12c13) Improves snake model
* [bdfe6a3d9](https://github.com/gama-platform/gama/commit/bdfe6a3d9) Update Snake.gaml
* [8a09bc9dc](https://github.com/gama-platform/gama/commit/8a09bc9dc) Update Snake.gaml
* [d5abd14fc](https://github.com/gama-platform/gama/commit/d5abd14fc) Update README.md
* [6a8adb08a](https://github.com/gama-platform/gama/commit/6a8adb08a) Brings back the "window" icons to msi.gama.application (see #3654)
* [c33404f60](https://github.com/gama-platform/gama/commit/c33404f60) add a new model (snake) in the model librarie
* [6529a581b](https://github.com/gama-platform/gama/commit/6529a581b) Removes the production of GAMA icons from the runtime
* [42261fe6d](https://github.com/gama-platform/gama/commit/42261fe6d) Skips the production of icons at startup (now only loads them)
* [2bff63bf6](https://github.com/gama-platform/gama/commit/2bff63bf6) [OSX] Fix headless script for Monterey and previous - Fix #3617
* [f79c4f3db](https://github.com/gama-platform/gama/commit/f79c4f3db) Eliminates a (harmless) error at startup
* [005032a6b](https://github.com/gama-platform/gama/commit/005032a6b) Corrects icons with wrong width / height ratios
* [fa90cde01](https://github.com/gama-platform/gama/commit/fa90cde01) Revises some icons
* [2318c64b5](https://github.com/gama-platform/gama/commit/2318c64b5) For #3647 -- class GamaIconsProducer with no dependencies towards GAMA
* [4be83b3d0](https://github.com/gama-platform/gama/commit/4be83b3d0) Update Issue3570.gaml
* [777d03beb](https://github.com/gama-platform/gama/commit/777d03beb) Adds a model for #3570 + some tags to existing modelsummisco.gama.ui.shared/svg folder It uses eclipse-platform/eclipse.platform.images to generate every svg icons used in GAMA and deploy them in needed places in the repository (this generation is outside the JAVA project source, therefore the batik library isn't needed for that in the project) Doesn't do anything yet as it's a WIP, feel free to trigger it at your will for testing Related #3647
* [2b4dcaec0](https://github.com/gama-platform/gama/commit/2b4dcaec0) Addresses #3445. Please test.
* [a01f58a1b](https://github.com/gama-platform/gama/commit/a01f58a1b) Better handling of missing icons
* [6180bf2da](https://github.com/gama-platform/gama/commit/6180bf2da) Cosmetic changes to the "issues" models
* [90ade83b7](https://github.com/gama-platform/gama/commit/90ade83b7) Returns a custom missing icon
* [421715308](https://github.com/gama-platform/gama/commit/421715308) Moves branding icons where they belong and removes some disabled ones
* [a38f65109](https://github.com/gama-platform/gama/commit/a38f65109) Fixes #3624 with the addition of a small test model
* [65ddc9a33](https://github.com/gama-platform/gama/commit/65ddc9a33) Reinstalls generated icons: ImgBot seems to have corrupted at least one.
* [a75279523](https://github.com/gama-platform/gama/commit/a75279523) Reorganizes access to icons and provides faster/re
* [1c0493e8c](https://github.com/gama-platform/gama/commit/1c0493e8c) Adds the generation and use of disabled icons.
* [ddb948f08](https://github.com/gama-platform/gama/commit/ddb948f08) Moves window icons in msi.gama.application to ummisco.gama.ui.shared
* [f24bf9800](https://github.com/gama-platform/gama/commit/f24bf9800) Adds window icons (used in msi.gama.application and products)
* [74240eea6](https://github.com/gama-platform/gama/commit/74240eea6) Add branding icons + reduces loading time of GAMA when producing icons
* [08c877d4d](https://github.com/gama-platform/gama/commit/08c877d4d) Removes lots of useless imports
* [3e837ccb4](https://github.com/gama-platform/gama/commit/3e837ccb4) Removes a useless creation of instance
* [b3049b1e4](https://github.com/gama-platform/gama/commit/b3049b1e4) Addresses #3583. Please test and report
* [3a86e3306](https://github.com/gama-platform/gama/commit/3a86e3306) Eliminates a potential NPE
* [db98d86db](https://github.com/gama-platform/gama/commit/db98d86db) Creates directly a synchronized wrapped map
* [8f5de4cfb](https://github.com/gama-platform/gama/commit/8f5de4cfb) Removes a warning on unchecked type
* [933580491](https://github.com/gama-platform/gama/commit/933580491) Removes unused retrieval of facet
* [9b6c262f2](https://github.com/gama-platform/gama/commit/9b6c262f2) Enlarges the file icons (to 20x20)
* [50cae1c6f](https://github.com/gama-platform/gama/commit/50cae1c6f) Corrects the size of the view tabs icons
* [a4492a400](https://github.com/gama-platform/gama/commit/a4492a400) Ligthens the collapse/expand icons
* [1c89f7a8b](https://github.com/gama-platform/gama/commit/1c89f7a8b) Update .imgbotconfig
* [17e46f029](https://github.com/gama-platform/gama/commit/17e46f029) Corrects one issue on the "small.collapse" icon
* [5bf4e077a](https://github.com/gama-platform/gama/commit/5bf4e077a) Corrects some glitches in the overlay icons
* [ff60de921](https://github.com/gama-platform/gama/commit/ff60de921) Introducing GamaIconsRenderer, able to produce PNG from SVG files
* [4b497c0f0](https://github.com/gama-platform/gama/commit/4b497c0f0) Commit of the first icons generated from SVG files
* [6a98b10d3](https://github.com/gama-platform/gama/commit/6a98b10d3) Addition of a (temporary) flag for producing the PNG icons
* [702ebf7c8](https://github.com/gama-platform/gama/commit/702ebf7c8) Addresses #3649. Please test and report.
* [22b97234e](https://github.com/gama-platform/gama/commit/22b97234e) Small addition to previous model
* [c6b831732](https://github.com/gama-platform/gama/commit/c6b831732) Adds one example model about the usage of 'abort'
* [484330ef8](https://github.com/gama-platform/gama/commit/484330ef8) Corrects a small visual glitch in the 'warning marker' icon
* [be82106d6](https://github.com/gama-platform/gama/commit/be82106d6) Following previous commit, cleans remaining static vars and annotations
* [ceae843c8](https://github.com/gama-platform/gama/commit/ceae843c8) Addresses #3641. Please test and report.
* [7c4fc5572](https://github.com/gama-platform/gama/commit/7c4fc5572) change the boundary file in the download Spatial Data model
* [8a74b88d4](https://github.com/gama-platform/gama/commit/8a74b88d4) Possible solution for #3646. Please test and report.
* [57e52c62a](https://github.com/gama-platform/gama/commit/57e52c62a) SVG icons regenerated to specify their best size. Improvements in loading time. Removal of some useless icons.
* [90a0fdb71](https://github.com/gama-platform/gama/commit/90a0fdb71) fix similar issue with #3639 in gamaserver by forcing the queries in OneShotAction of Simulation Level
* [506f9eb25](https://github.com/gama-platform/gama/commit/506f9eb25) [PROD] Add saved egit plugin repository and removed wron EasyShell link from runtime
* [090a814ad](https://github.com/gama-platform/gama/commit/090a814ad) Fixes #3644 and improves waterflow field elevation's presentation
* [fc1783459](https://github.com/gama-platform/gama/commit/fc1783459) [RELEASE] Remove updating tag action Breaking the legacy process of overwritting/creating new alpha release ci release
* [17b286ea2](https://github.com/gama-platform/gama/commit/17b286ea2) Provides a solution for #3626. Please test and report
* [9b83ac152](https://github.com/gama-platform/gama/commit/9b83ac152) Puts in comment possible developments for #3626
* [165b4460a](https://github.com/gama-platform/gama/commit/165b4460a) Better comment for the previous commit
* [7cbfb69b7](https://github.com/gama-platform/gama/commit/7cbfb69b7) Tries strategy for problem of non-initialized variables (#3626).
* [e2a1ced25](https://github.com/gama-platform/gama/commit/e2a1ced25) Add the creation of the received agents in MQTT receive agent model
* [08ad6d646](https://github.com/gama-platform/gama/commit/08ad6d646) Minor improvments of MQTT Send and Receive models
* [39b3f7f7b](https://github.com/gama-platform/gama/commit/39b3f7f7b) remove small typo in the stringValue of messages
* [4f4cf7cb9](https://github.com/gama-platform/gama/commit/4f4cf7cb9) Addition of a small Python script that can be run in a Flask server, that can be used to test the HTTP POST.gaml model
* [e419223b4](https://github.com/gama-platform/gama/commit/e419223b4) Small syntax simplification in the DB models
* [6b63ccfee](https://github.com/gama-platform/gama/commit/6b63ccfee) Some cleaning and doc improvment in database models
* [4f1bceeff](https://github.com/gama-platform/gama/commit/4f1bceeff) Some docs related to PostGIS in the connection model
* [8ca82f9cc](https://github.com/gama-platform/gama/commit/8ca82f9cc) Removes debugging code
* [3c8ef528e](https://github.com/gama-platform/gama/commit/3c8ef528e) Removes the 0.5px of margin.
* [56ea39c1f](https://github.com/gama-platform/gama/commit/56ea39c1f) Avoids NPEs/CMEs when adding an error to the runtime handler
* [53a239c21](https://github.com/gama-platform/gama/commit/53a239c21) Avoid several NPEs by testing arguments first
* [b6eaab489](https://github.com/gama-platform/gama/commit/b6eaab489) Synchronizes pop() and push() to avoir CME when creating sub-scopes
* [b6cbb90ed](https://github.com/gama-platform/gama/commit/b6cbb90ed) Synchronizes outputs to avoir CME when reloading a simulation
* [4fb83e2ea](https://github.com/gama-platform/gama/commit/4fb83e2ea) First instance of GAMA with dynamic/vector icons (disabled by default)
* [099431c94](https://github.com/gama-platform/gama/commit/099431c94) Improves some models
* [ca8798c25](https://github.com/gama-platform/gama/commit/ca8798c25) fixes #3603
* [3b8e9c14e](https://github.com/gama-platform/gama/commit/3b8e9c14e) Fixes doc and model formatting
* [5b34daa45](https://github.com/gama-platform/gama/commit/5b34daa45) Improves readability of disabled icons
* [75c885123](https://github.com/gama-platform/gama/commit/75c885123) Guards against NPEs in retrieving features (cf #3638)
* [e98c11370](https://github.com/gama-platform/gama/commit/e98c11370) Corrects a logical error (incorrect use of "-" on a field)
* [edd453b92](https://github.com/gama-platform/gama/commit/edd453b92) Enables reading the alpha component from TIFF files if present.
* [988728591](https://github.com/gama-platform/gama/commit/988728591) Adds whether a GAML file has errors in available metadata
* [8787619af](https://github.com/gama-platform/gama/commit/8787619af) Improves exception/error reporting when creating GAML artefacts
* [570be91a0](https://github.com/gama-platform/gama/commit/570be91a0) Improves error reporting in case of problems at initialisation
* [84cabd460](https://github.com/gama-platform/gama/commit/84cabd460) Modifies osgi init sequence to rely on Activators rather than services
* [1d928014a](https://github.com/gama-platform/gama/commit/1d928014a) [SOBOL] add the ability to use categorical (also points and date) parameter in Sobol AS
* [3cd8da760](https://github.com/gama-platform/gama/commit/3cd8da760) Merge pull request #3637 from gama-platform/clean-travis
* [573771ea3](https://github.com/gama-platform/gama/commit/573771ea3) [JDK] Bump to latest 17.0.6+10
* [937a934d2](https://github.com/gama-platform/gama/commit/937a934d2) possible solution for #3635
* [ac91b7a45](https://github.com/gama-platform/gama/commit/ac91b7a45) A possible solution to #3636
* [86d57e6ba](https://github.com/gama-platform/gama/commit/86d57e6ba) Adds a "label:" facet to "assert" (cf. #3624).
* [538d38ac9](https://github.com/gama-platform/gama/commit/538d38ac9) Removes some debugging leftover !
* [e3849f048](https://github.com/gama-platform/gama/commit/e3849f048) Encapsulates "type", addresses #3627 in verifying if the arg is an id.
* [65e56198c](https://github.com/gama-platform/gama/commit/65e56198c) Avoid creating empty lists for empty children of a symbol
* [00b1745cd](https://github.com/gama-platform/gama/commit/00b1745cd) Adds an "id" facet to "arg", to make sure ids are correctly tracked
* [a0c6aad91](https://github.com/gama-platform/gama/commit/a0c6aad91) Make sure (cf. #3627) that args defined as IDs are correctly labelled
* [afbbfbd8c](https://github.com/gama-platform/gama/commit/afbbfbd8c) Adds a default method to retrieve an argument w/o specifying its type
* [66d91ef81](https://github.com/gama-platform/gama/commit/66d91ef81) Fixes typos/doc/models
* [87b08e73b](https://github.com/gama-platform/gama/commit/87b08e73b) Tries loading the parser without explicit loading of msi.gama.lang.gaml
* [a8457bde1](https://github.com/gama-platform/gama/commit/a8457bde1) Improves embedded models
* [37ddbb8f1](https://github.com/gama-platform/gama/commit/37ddbb8f1) Fixes edges name when generating graphs + doc
* [26760db92](https://github.com/gama-platform/gama/commit/26760db92) Now preloads icons in the UI activator, paving the way for #3604
* [61e835bc0](https://github.com/gama-platform/gama/commit/61e835bc0) Cleans the loading sequence and its log
* [16eba8628](https://github.com/gama-platform/gama/commit/16eba8628) Make the parser load after constants (true, false, ..) are created
* [c3a3d5f12](https://github.com/gama-platform/gama/commit/c3a3d5f12) Addresses #3625 by forcing the parser to load early
* [3e45964ac](https://github.com/gama-platform/gama/commit/3e45964ac) Uses constants in IGamaIcons rather than strings to specify icons
* [8b200e30e](https://github.com/gama-platform/gama/commit/8b200e30e) Addresses #3626 -- to be tested.
* [c56ab25e8](https://github.com/gama-platform/gama/commit/c56ab25e8) Corrects the path to the zoom* icons.
* [5bd5fb92b](https://github.com/gama-platform/gama/commit/5bd5fb92b) Last reorganisation of the icons, all sorted in different folders now
* [39f4fc46c](https://github.com/gama-platform/gama/commit/39f4fc46c) Continue reorganising the icons in GAMA.
* [8fb855ec6](https://github.com/gama-platform/gama/commit/8fb855ec6) Continue working on the reorganisation of icons
* [7599f3011](https://github.com/gama-platform/gama/commit/7599f3011) Makes the type of experiment a dynamical choice based on annotations
* [0a81c6279](https://github.com/gama-platform/gama/commit/0a81c6279) First step for the transition to SVG icons
* [04e6e8aa4](https://github.com/gama-platform/gama/commit/04e6e8aa4) Cleansing code after the commit for #3604
* [4399fefef](https://github.com/gama-platform/gama/commit/4399fefef) Addresses #3604 -
* [96da02b7c](https://github.com/gama-platform/gama/commit/96da02b7c) Removes splash.bmp and adds splash.png
* [c5b4aaecd](https://github.com/gama-platform/gama/commit/c5b4aaecd) Replaces old bmp splash by png version
* [3d7d209d2](https://github.com/gama-platform/gama/commit/3d7d209d2) Addresses #3622
* [8e1837a64](https://github.com/gama-platform/gama/commit/8e1837a64) Cleans the definitions of drawing data for grid/mesh
* [731c18e4b](https://github.com/gama-platform/gama/commit/731c18e4b) Fixes #3621 by providing the correct type to experiment.simulation
* [ea1a69052](https://github.com/gama-platform/gama/commit/ea1a69052) Update HTTP connector to better force the content of sent message
* [73aa39989](https://github.com/gama-platform/gama/commit/73aa39989) See #3620-Allows "Browse xxx population" for 1 agent
* [0988b919c](https://github.com/gama-platform/gama/commit/0988b919c) Fixes #3618 and corrects a problem in the colorization of lines
* [c50fbcfbd](https://github.com/gama-platform/gama/commit/c50fbcfbd) Addresses #3619 by raising errors on iterators with more than 1 argument
* [b01da6b87](https://github.com/gama-platform/gama/commit/b01da6b87) [ModelLibrary] adds folder primitives to FileUtils.gaml model library
* [06016af91](https://github.com/gama-platform/gama/commit/06016af91) fix #3606 #3605
* [f22528e14](https://github.com/gama-platform/gama/commit/f22528e14) Provides the correct type to the list of pairs of maps.
* [63be76975](https://github.com/gama-platform/gama/commit/63be76975) Improves the display of the model Anisotropic Diffusion
* [0906b4813](https://github.com/gama-platform/gama/commit/0906b4813) Improves the display of the model
* [351ae0b04](https://github.com/gama-platform/gama/commit/351ae0b04) Minor updates (to prevent NPE)
* [ef994a5db](https://github.com/gama-platform/gama/commit/ef994a5db) Improves the handling of colors in the mesh layers
* [884b5c361](https://github.com/gama-platform/gama/commit/884b5c361) Adds an operator to build a field dynamically
* [c4c48474b](https://github.com/gama-platform/gama/commit/c4c48474b) Fixes an issue appeared when dealing with #3587
* [1af507559](https://github.com/gama-platform/gama/commit/1af507559) Reinstalls the correct flags
* [22b2dce62](https://github.com/gama-platform/gama/commit/22b2dce62) Adds a is2D() method to display views
* [6f9a54f4d](https://github.com/gama-platform/gama/commit/6f9a54f4d) mvn remove dummy warning not found gaml
* [3936f393d](https://github.com/gama-platform/gama/commit/3936f393d) Relates to #3610. Improves the visualisation
* [0495fceed](https://github.com/gama-platform/gama/commit/0495fceed) Removes useless variables
* [6c331ffac](https://github.com/gama-platform/gama/commit/6c331ffac) Prevents a NPE when creating a new project / model
* [a4d2a56e5](https://github.com/gama-platform/gama/commit/a4d2a56e5) Fixes #3615 by correctly browsing the rows of matrices
* [793bec066](https://github.com/gama-platform/gama/commit/793bec066) Addresses #3613 and #3614.
* [1d1f2da2a](https://github.com/gama-platform/gama/commit/1d1f2da2a) Improves the display of the model with fields, legend, etc.
* [73b2cfd26](https://github.com/gama-platform/gama/commit/73b2cfd26) Minor improvements
* [12097d451](https://github.com/gama-platform/gama/commit/12097d451) ci release
* [06cd987e7](https://github.com/gama-platform/gama/commit/06cd987e7) add possiblity to declare the serial_port name for arduino
* [e1063dfeb](https://github.com/gama-platform/gama/commit/e1063dfeb) Several changes in the visualisation of fields :
* [a87f8a3cd](https://github.com/gama-platform/gama/commit/a87f8a3cd) reverse policy to manage content of an HTTP request : by default the content / body is kept as a String and need to transform it into JSON in the GAML code
* [9de6e770c](https://github.com/gama-platform/gama/commit/9de6e770c) Fixes #3611
* [4b82ffc72](https://github.com/gama-platform/gama/commit/4b82ffc72) Addresses #3308
* [fb95b0edb](https://github.com/gama-platform/gama/commit/fb95b0edb) A few models visualization improvements
* [e379444a7](https://github.com/gama-platform/gama/commit/e379444a7) Delete Comodel 0.gaml
* [092ac9405](https://github.com/gama-platform/gama/commit/092ac9405) Delete Plant Growth Adapter.gaml
* [79fb241fb](https://github.com/gama-platform/gama/commit/79fb241fb) Fixes some models' presentation and documentation
* [fe97fc293](https://github.com/gama-platform/gama/commit/fe97fc293) ci release
* [60bd2339e](https://github.com/gama-platform/gama/commit/60bd2339e) missed exporting jar
* [cc28b236b](https://github.com/gama-platform/gama/commit/cc28b236b) Removes the exception noted in #3602 by using buffer() instead of copy()
* [42549f952](https://github.com/gama-platform/gama/commit/42549f952) try #3588 ci release
* [7cd1a6429](https://github.com/gama-platform/gama/commit/7cd1a6429) Fixes #3602 and rewrites "Moving Agents.gaml"
* [3d38c8a52](https://github.com/gama-platform/gama/commit/3d38c8a52) Prevents  accidental modification of agents' shapes when drawing them
* [ba0b63f86](https://github.com/gama-platform/gama/commit/ba0b63f86) Enforces the use of dispose() for getting rid of symbols and statements.
* [aecf31294](https://github.com/gama-platform/gama/commit/aecf31294) Addresses #3576 by providing a synchronized version of the quadtree
* [ee09d516f](https://github.com/gama-platform/gama/commit/ee09d516f) [Network skill] fixes websocket_server + add example clients to go with models
* [86354c5b1](https://github.com/gama-platform/gama/commit/86354c5b1) Empties screen when no display & "None"/"Stack" is default layout.
* [b8e5641a9](https://github.com/gama-platform/gama/commit/b8e5641a9) Removal of useless library
* [62b1e9aa1](https://github.com/gama-platform/gama/commit/62b1e9aa1) Minor internal API changes.
* [2d904408c](https://github.com/gama-platform/gama/commit/2d904408c) Improves the overlays.
* [6592c4c0a](https://github.com/gama-platform/gama/commit/6592c4c0a) Removes the memoisation of values in the long series chart
* [d8480754a](https://github.com/gama-platform/gama/commit/d8480754a) Fixes #3593 by using the latest API (v5) and a new key
* [453f296c0](https://github.com/gama-platform/gama/commit/453f296c0) Uses the complete URL (incl. query) to cache downloaded files
* [4f8cf15b8](https://github.com/gama-platform/gama/commit/4f8cf15b8) Eliminates a possible NPE during validation of parameters
* [6a98e9cfe](https://github.com/gama-platform/gama/commit/6a98e9cfe) Better aligns the text in the search field on Windows
* [8158fa44b](https://github.com/gama-platform/gama/commit/8158fa44b) Set the fractional computation of scales true by default
* [06440e17d](https://github.com/gama-platform/gama/commit/06440e17d) Zooms cont'd (2)
* [b97291bce](https://github.com/gama-platform/gama/commit/b97291bce) Zooms cont'd.
* [5b8cb7803](https://github.com/gama-platform/gama/commit/5b8cb7803) Logs some info on monitor zooms
* [f9bc0e502](https://github.com/gama-platform/gama/commit/f9bc0e502) Continues working on the combination of native / custom zooms
* [51ac10c41](https://github.com/gama-platform/gama/commit/51ac10c41) Continues working on #3308 and #3596
* [b7465ecd4](https://github.com/gama-platform/gama/commit/b7465ecd4) Tries to load scaling properties earlier
* [74b23b2e8](https://github.com/gama-platform/gama/commit/74b23b2e8) Reinstalls (and renames) the flag "use_precise_scaling" for #3596
* [53e12861f](https://github.com/gama-platform/gama/commit/53e12861f) Minor changes
* [458cd102e](https://github.com/gama-platform/gama/commit/458cd102e) Addresses #3587. Please test (esp. on Linux/Windows)
* [ea86c11ac](https://github.com/gama-platform/gama/commit/ea86c11ac) Add the possibility to send HTTP request with Content-Type=text/plain
* [e23a9cf59](https://github.com/gama-platform/gama/commit/e23a9cf59) Correctly scales text in JOGL rendering.
* [774222e4e](https://github.com/gama-platform/gama/commit/774222e4e) Addresses #3599 and a bunch of pixels-related problems. Please test !
* [8df62c96b](https://github.com/gama-platform/gama/commit/8df62c96b) Eliminates a possible NPE when mixing points and geometries in the QT
* [8c4eb96f5](https://github.com/gama-platform/gama/commit/8c4eb96f5) Address #3600 by removing a PartListener -- please test !
* [dfdb5b410](https://github.com/gama-platform/gama/commit/dfdb5b410) Addresses #3600 by removing a MouseListener -- please test
* [043800793](https://github.com/gama-platform/gama/commit/043800793) Addresses #3598 -- please test.
* [c5f1bc590](https://github.com/gama-platform/gama/commit/c5f1bc590) Enable Properties on virtual folders. Shrinks left toolbar in navigator
* [253acf9c2](https://github.com/gama-platform/gama/commit/253acf9c2) Addresses #3594 by removing the infobox and adding "Properties" to menu
* [5a51dffc9](https://github.com/gama-platform/gama/commit/5a51dffc9) [NetworkSkill] set raw message for TCP server
* [d7ac5ec98](https://github.com/gama-platform/gama/commit/d7ac5ec98) More meaningful casting examples + remove unused processing script
* [73aee5461](https://github.com/gama-platform/gama/commit/73aee5461) [GS]no autorun in server mode
* [6dc627a90](https://github.com/gama-platform/gama/commit/6dc627a90) fixes the exportation into CSV from the shapefile viewer
* [03995301f](https://github.com/gama-platform/gama/commit/03995301f) fixes an issue with spatial data download model
* [c119ed451](https://github.com/gama-platform/gama/commit/c119ed451) [DOC] Remove useless json database generation Now that the website use external search engine, there's no need for custom json database for old custom JS search engine
* [d62d50e16](https://github.com/gama-platform/gama/commit/d62d50e16) [DOC] Purify logs from 'too much occurence' for concept stats
* [1526e4ec6](https://github.com/gama-platform/gama/commit/1526e4ec6) Fix Library models
* [6bc901ea9](https://github.com/gama-platform/gama/commit/6bc901ea9) Fixes a bug that prevented the online doc from being displayed
* [3c1cf701c](https://github.com/gama-platform/gama/commit/3c1cf701c) Addresses #3592 and optimizes saving a grid to an image
* [4f3058950](https://github.com/gama-platform/gama/commit/4f3058950) Corrects a compilation problem (species name conflict)
* [c30be7e60](https://github.com/gama-platform/gama/commit/c30be7e60) Corrects a test problem due to #3590.
* [f859b7128](https://github.com/gama-platform/gama/commit/f859b7128) Addresses #3590. Please test !
* [c47f880be](https://github.com/gama-platform/gama/commit/c47f880be) Fixes some models rendering issues
* [ba7232dcd](https://github.com/gama-platform/gama/commit/ba7232dcd) Adds a IPopulationFactory and removes GamaPopulation>createPopulation
* [ac6ff2057](https://github.com/gama-platform/gama/commit/ac6ff2057) Update README.md
* [0fde876c6](https://github.com/gama-platform/gama/commit/0fde876c6) Follow-up for #3570 with bool operands to `every`.
* [00993dd89](https://github.com/gama-platform/gama/commit/00993dd89) Adds 3 new forms of `every` that return an object based on the cycle
* [f6f4666ea](https://github.com/gama-platform/gama/commit/f6f4666ea) Addresses the first issue in #3570. Please test the fix.
* [578386dd4](https://github.com/gama-platform/gama/commit/578386dd4) [GS]fix NPE when set param
* [391dee3dd](https://github.com/gama-platform/gama/commit/391dee3dd) add an operator to define the hsb value from rgb
* [a8eb2526f](https://github.com/gama-platform/gama/commit/a8eb2526f) Addresses #3581 by reworking the fix for min, max, step facets
* [f96b6a127](https://github.com/gama-platform/gama/commit/f96b6a127) Addresses the problem in #3579 regarding the interactive console view.
* [8dc0ed3df](https://github.com/gama-platform/gama/commit/8dc0ed3df) Adds saving matrix as an image in the save statement
* [14ae192a4](https://github.com/gama-platform/gama/commit/14ae192a4) Fixes #3583 by adding attributes with 'parameter:' to the displayables
* [ea2f08faf](https://github.com/gama-platform/gama/commit/ea2f08faf) Update link plugin EasyShell - related #3559
* [974f96826](https://github.com/gama-platform/gama/commit/974f96826) [GS] Adds more flexibility with input parameters of commands
* [f5e622db4](https://github.com/gama-platform/gama/commit/f5e622db4) fixes #3581
* [1ac397a6b](https://github.com/gama-platform/gama/commit/1ac397a6b) add the possibility to use a negative step for parameter space exploration
* [bac230b66](https://github.com/gama-platform/gama/commit/bac230b66) [BATCH] Init param on range depending on step While using a variable in a parameter range without init value The variable will be initialized with the min if step is incremental or max if decremental  - related #3574
* [ab44027fa](https://github.com/gama-platform/gama/commit/ab44027fa) [BATCH] Init param with init or min value - related #3574
* [9bed89bc7](https://github.com/gama-platform/gama/commit/9bed89bc7) Fixes run and simulation numbers in batch experiment
* [c175ac8cd](https://github.com/gama-platform/gama/commit/c175ac8cd) [GS] Adds back socket_id as optional and simplifies LoadCommand's answer
* [7cd7843df](https://github.com/gama-platform/gama/commit/7cd7843df) Provides a number of changes in random number generation.
* [3cda0aa57](https://github.com/gama-platform/gama/commit/3cda0aa57) [GS] Removes useless socket_id requirements
* [c03e2d697](https://github.com/gama-platform/gama/commit/c03e2d697) [GS] fix a wrong scope to get condition of gui
* [73a69d5ed](https://github.com/gama-platform/gama/commit/73a69d5ed) Prevents an NPE when displaying monitors in parameters view
* [58c7373f3](https://github.com/gama-platform/gama/commit/58c7373f3) Corrects a problem where the parallel: facet was not taken into account
* [e123f0b6e](https://github.com/gama-platform/gama/commit/e123f0b6e) Possible solution for #3577. Please test.
* [80e4f2b29](https://github.com/gama-platform/gama/commit/80e4f2b29) try to fix the issue with step facet
* [1dce9e906](https://github.com/gama-platform/gama/commit/1dce9e906) Revert "Addresses #3571 by removing restrictions on the use of the pairs of facets cell_width-width and cell_height-height"
* [97de76fd6](https://github.com/gama-platform/gama/commit/97de76fd6) Addresses #3571 by removing restrictions on the use of the pairs of facets cell_width-width and cell_height-height
* [db25754ec](https://github.com/gama-platform/gama/commit/db25754ec) Moves constructBufferedImageFromMatrix to GamaIntMatrix.java
* [e6190db59](https://github.com/gama-platform/gama/commit/e6190db59) Adds as_json_string operator to complete #3560
* [883d9e837](https://github.com/gama-platform/gama/commit/883d9e837) Completes #3569
* [4bcff7353](https://github.com/gama-platform/gama/commit/4bcff7353) Addresses #3569
* [7ba26d66a](https://github.com/gama-platform/gama/commit/7ba26d66a) change the tests for the graph
* [afd69764d](https://github.com/gama-platform/gama/commit/afd69764d) fix problem with content type of list of edges when computing shortest path
* [74a2a856f](https://github.com/gama-platform/gama/commit/74a2a856f) [GM] fix an NPE when reload
* [4678d24da](https://github.com/gama-platform/gama/commit/4678d24da) Addresses #3568, updates the "Parameters & Commands" library model
* [159c000b7](https://github.com/gama-platform/gama/commit/159c000b7) A few fixes in knn demo model
* [c7b8b8f74](https://github.com/gama-platform/gama/commit/c7b8b8f74) Issue #3566: improves UI of tests (autorun, summary in status, view to front...)
* [a2b83d0a5](https://github.com/gama-platform/gama/commit/a2b83d0a5) Attempt to provide a solution to #3308. Needs to be tested on Windows !
* [6633febbc](https://github.com/gama-platform/gama/commit/6633febbc) Addresses #3565 with a simple solution.
* [2e9a6a039](https://github.com/gama-platform/gama/commit/2e9a6a039) Revert "Revert "Revert "Provides a possible solution to the issue #3561"""
* [fb6e17d3c](https://github.com/gama-platform/gama/commit/fb6e17d3c) Addresses #3564. Please test !
* [938d55d88](https://github.com/gama-platform/gama/commit/938d55d88) Allows to use fields (e.g. point.pairs, matrix.rows) as unary operators
* [7f0491620](https://github.com/gama-platform/gama/commit/7f0491620) Removes the 3D axes when drawing charts in OpenGL
* [61bea000a](https://github.com/gama-platform/gama/commit/61bea000a) Adds a pair editor in parameters (not activable for the moment)
* [c10b39a82](https://github.com/gama-platform/gama/commit/c10b39a82) Avoids NPE in the parameters view
* [a3756f8b5](https://github.com/gama-platform/gama/commit/a3756f8b5) Changes the text of some preferences for clarity
* [d7d422b0b](https://github.com/gama-platform/gama/commit/d7d422b0b) Revert "Revert "Provides a possible solution to the issue #3561""
* [a3a2d6981](https://github.com/gama-platform/gama/commit/a3a2d6981) Revert "Provides a possible solution to the issue #3561"
* [f2612b942](https://github.com/gama-platform/gama/commit/f2612b942) Fixes return type of in_edges_of
* [042768a21](https://github.com/gama-platform/gama/commit/042768a21) update to_geojson, with attributesFacet, fix a nullExp
* [c650faff1](https://github.com/gama-platform/gama/commit/c650faff1) Fixes two bugs in graph functions
* [791d16413](https://github.com/gama-platform/gama/commit/791d16413) Adds the possibility to directly display a matrix of int as an image
* [53ee3e8ec](https://github.com/gama-platform/gama/commit/53ee3e8ec) [GS]remove OutputCommand
* [9dab871f9](https://github.com/gama-platform/gama/commit/9dab871f9) Provides a possible solution to the issue #3561
* [07e190853](https://github.com/gama-platform/gama/commit/07e190853) add to_geojson operator (to suppress the OutputCommand of GS)
* [928e3a5ed](https://github.com/gama-platform/gama/commit/928e3a5ed) Addresses #3449 by providing an explicit warning on Windows.
* [c50b4e424](https://github.com/gama-platform/gama/commit/c50b4e424) Removes some debug messages.
* [6b28719b8](https://github.com/gama-platform/gama/commit/6b28719b8) [GS]simplify outputcommand (reuse core geojsonSaver)
* [f13b0c063](https://github.com/gama-platform/gama/commit/f13b0c063) Temporarily adding back tabs in some library models for #3449
* [1f21fd483](https://github.com/gama-platform/gama/commit/1f21fd483) Add knn operator
* [955ef17e5](https://github.com/gama-platform/gama/commit/955ef17e5) Removes a useless debug information. Provides first info for #3449
* [03fa32512](https://github.com/gama-platform/gama/commit/03fa32512) Addresses #3560 by adding a case to the casting to map
* [ecd339597](https://github.com/gama-platform/gama/commit/ecd339597) Addresses #3558 by verifying that the parameters set is never empty
* [dd1044547](https://github.com/gama-platform/gama/commit/dd1044547) [GS] better error message in case of NPE on socket
* [86c30d1a2](https://github.com/gama-platform/gama/commit/86c30d1a2) Addresses #2759
* [ddce9b7ec](https://github.com/gama-platform/gama/commit/ddce9b7ec) Merge pull request #3544 from gama-platform/swt22-12
* [3799a4d5b](https://github.com/gama-platform/gama/commit/3799a4d5b) Tackle issue #3510 by being more flexible on the possibility to stepBack
* [d843a5bc2](https://github.com/gama-platform/gama/commit/d843a5bc2) Fixes #3555
* [c3ac271d9](https://github.com/gama-platform/gama/commit/c3ac271d9) Add a comment to explain the previous commit
* [7d7204796](https://github.com/gama-platform/gama/commit/7d7204796) Reverting part of commit 3984a20e445092694c13c76c83560148009366c6
* [9e4f75a25](https://github.com/gama-platform/gama/commit/9e4f75a25) Addresses #3538 by adding a new preference to enable/disable z-fighting
* [9a7d434e1](https://github.com/gama-platform/gama/commit/9a7d434e1) Attempt to fix maven after renaming  the pedestrian skill
* [2fae53394](https://github.com/gama-platform/gama/commit/2fae53394) Make the plugin and the folder have the same name (in order to produce the documentation of the pedestrian skill) cf.issue #123 of the gama-platform.github.io
* [83e36e929](https://github.com/gama-platform/gama/commit/83e36e929) Fixes #3554. A stupid mistake of a default method not redefined.
* [44b0d651a](https://github.com/gama-platform/gama/commit/44b0d651a) [JOGL] Apply fix for SWT above 4.21 on X11 This fix doesn't fix it on Wayland, but JOGL doesn't seem to be compatible with Wayland what so ever Following advice from Martin on the thread here : https://forum.jogamp.org/JOGL-incompatible-with-SWT-4-21-tp4041643p4041973.html Related issue #3553
* [8ac67c445](https://github.com/gama-platform/gama/commit/8ac67c445) Quick and dirty solution to the problem with cycles in experiments
* [72ba5f8f2](https://github.com/gama-platform/gama/commit/72ba5f8f2) Improve the documentation of one facet of simulatedAnnealing method
* [cfeefe66f](https://github.com/gama-platform/gama/commit/cfeefe66f) try to fix #3543
* [dd4f46304](https://github.com/gama-platform/gama/commit/dd4f46304) Addresses #3526 by forcing the reordering of species in the attributes
* [8856cc174](https://github.com/gama-platform/gama/commit/8856cc174) Removes choice of individual fonts for highlighting configurations
* [0b44e2900](https://github.com/gama-platform/gama/commit/0b44e2900) Addresses #3552 by providing an access point (at least for JSON)
* [f00e76ffe](https://github.com/gama-platform/gama/commit/f00e76ffe) Uses the new instanceof operator
* [59f3b9c46](https://github.com/gama-platform/gama/commit/59f3b9c46) Uses new instanceof operator
* [259d31e40](https://github.com/gama-platform/gama/commit/259d31e40) Linked to #3537: change the default effect of the depth facet on lines and add an example model
* [4c70ba823](https://github.com/gama-platform/gama/commit/4c70ba823) Update the documentation about the num of iterations in local search methods
* [3984a20e4](https://github.com/gama-platform/gama/commit/3984a20e4) fixes #3550
* [0c540db10](https://github.com/gama-platform/gama/commit/0c540db10) Remove a warning in the model library
* [534917853](https://github.com/gama-platform/gama/commit/534917853) Update eclipse version
* [b084a8106](https://github.com/gama-platform/gama/commit/b084a8106) [META] Rename 1.9.0-RC1 to raw 1.9.0
* [1d94086fc](https://github.com/gama-platform/gama/commit/1d94086fc) New icons for branding
* [9fb944d40](https://github.com/gama-platform/gama/commit/9fb944d40) Some changes in the branding / dates for 1.9.0
* [4e9cda088](https://github.com/gama-platform/gama/commit/4e9cda088) Update splash.bmp
* [a80a62f4c](https://github.com/gama-platform/gama/commit/a80a62f4c) Revert version bump for file documentation//toc1.8.2.xml
* [c9ad672bb](https://github.com/gama-platform/gama/commit/c9ad672bb) Update project to version 1.9.0 Updat JAVA headers Update maven file.xml bundle version Update package meta-data version Update Travis' toolkit scripts
* [88a37990a](https://github.com/gama-platform/gama/commit/88a37990a) Small enhancements :
* [015208c66](https://github.com/gama-platform/gama/commit/015208c66) [CLEAN MVN] Remove unused variables
* [0c26f0ca1](https://github.com/gama-platform/gama/commit/0c26f0ca1) [CLEAN] Remove unused pom filesExcept SWT
* [d7def4d11](https://github.com/gama-platform/gama/commit/d7def4d11) [GS] adds sync stepBack option
* [556379d90](https://github.com/gama-platform/gama/commit/556379d90) [FIX] patch issue #3543 - hill climbing neighbor solution exploration
* [c4540540d](https://github.com/gama-platform/gama/commit/c4540540d) [BATCH] adjust return of stochanalysis
* [72bfc37d4](https://github.com/gama-platform/gama/commit/72bfc37d4) [JDK] Enforce javaw only for Windows builds
* [b19a9523f](https://github.com/gama-platform/gama/commit/b19a9523f) Adds one use of 'with_size'
* [29d2cb4e3](https://github.com/gama-platform/gama/commit/29d2cb4e3) Add operators 'with_size' and 'with_style' to fonts
* [7a0ed0d67](https://github.com/gama-platform/gama/commit/7a0ed0d67) Avoids NPE in FileUtils
* [e685c61c8](https://github.com/gama-platform/gama/commit/e685c61c8) [JAVA] Change binary execution for embedded jdk - close #3528
* [f790f3e6c](https://github.com/gama-platform/gama/commit/f790f3e6c) Addresses #3527 -- please test
* [a74c44829](https://github.com/gama-platform/gama/commit/a74c44829) Fixes #3542 and addresses #1802 (with an example in 'Boids 3D Analysis')
* [98ef1fb28](https://github.com/gama-platform/gama/commit/98ef1fb28) Addresses #3520 by correctly generating layouts from views
* [e61ac14d0](https://github.com/gama-platform/gama/commit/e61ac14d0) Addresses #3525. Please test.
* [0ea537959](https://github.com/gama-platform/gama/commit/0ea537959) [DEP] Clear some breaking dependencies
* [812a18d2e](https://github.com/gama-platform/gama/commit/812a18d2e) [GEN*] Don't enforce apache lib version
* [e32ba2750](https://github.com/gama-platform/gama/commit/e32ba2750) Simplifies operations
* [2236f6fe6](https://github.com/gama-platform/gama/commit/2236f6fe6) Simplifies several operations ('instanceof', constant strings..)
* [b787b3559](https://github.com/gama-platform/gama/commit/b787b3559) Addresses #3536 and simplifies some statements.
* [d54337432](https://github.com/gama-platform/gama/commit/d54337432) Make sure variables respect Java standards
* [462f81f3c](https://github.com/gama-platform/gama/commit/462f81f3c) Simplifies large strings used in documentation
* [80c6e1a13](https://github.com/gama-platform/gama/commit/80c6e1a13) Simplifies some operatiosn (notably 'instanceof')
* [b7504b0a4](https://github.com/gama-platform/gama/commit/b7504b0a4) Simplifies several operations (notably 'instanceof' operations)
* [187641666](https://github.com/gama-platform/gama/commit/187641666) Simplifies a few chart operations (constant strings, switch)
* [8223d6b5a](https://github.com/gama-platform/gama/commit/8223d6b5a) Simplifies a few boolean expressions
* [293320167](https://github.com/gama-platform/gama/commit/293320167) Renames "var" variable/reuses constant strings
* [6ffb334e7](https://github.com/gama-platform/gama/commit/6ffb334e7) Renames one method in Application to respect Java standards.
* [2ced5879d](https://github.com/gama-platform/gama/commit/2ced5879d) Prevents simple NPE to happen when experiments/simulations are closed
* [d599dbf76](https://github.com/gama-platform/gama/commit/d599dbf76) [MAVEN] Bump JDK version from forgotten package Also help to prevent errors like here https://pastebin.com/98YeZ1Xv
* [1d2bf3946](https://github.com/gama-platform/gama/commit/1d2bf3946) [GITIGNORE] Remove compilation meta-data file
* [2592fbc3f](https://github.com/gama-platform/gama/commit/2592fbc3f) [gamaserver] process direct reload command
* [3e7dd067c](https://github.com/gama-platform/gama/commit/3e7dd067c) Bump Tycho version to 3.0.0 And clear duplicated import line from XML files as it is now breaking error in tycho
* [b617d2d4e](https://github.com/gama-platform/gama/commit/b617d2d4e) update pom_m1
* [f2888860f](https://github.com/gama-platform/gama/commit/f2888860f) Improves the logic of the startup process to answer #3534.
* [4325c2aa1](https://github.com/gama-platform/gama/commit/4325c2aa1) Change the title
* [fec9e9198](https://github.com/gama-platform/gama/commit/fec9e9198) Cleans the code following SonarCloud advices and reports
* [57499d0e3](https://github.com/gama-platform/gama/commit/57499d0e3) Simplifies IGui further. Implement 3 missing try-with structures.
* [f7cb766fa](https://github.com/gama-platform/gama/commit/f7cb766fa) Reduces the number of methods in IConsoleDisplayer
* [1320ce892](https://github.com/gama-platform/gama/commit/1320ce892) Fixes #3529 + Normalizes a number of interfaces
* [8ed97be7f](https://github.com/gama-platform/gama/commit/8ed97be7f) Fixes #3530. Please test.
* [a4d3ddfab](https://github.com/gama-platform/gama/commit/a4d3ddfab) Addresses #3526. Simplifies some geometric/quadtree operations.
* [8ec8018fd](https://github.com/gama-platform/gama/commit/8ec8018fd) Follow-up of the last commit (forgot to commit them)
* [4c8068fbc](https://github.com/gama-platform/gama/commit/4c8068fbc) Addresses #3531. Groups all preferences related to parameters.
* [acefe7242](https://github.com/gama-platform/gama/commit/acefe7242) improve the model about camera definition
* [82d4c5c9f](https://github.com/gama-platform/gama/commit/82d4c5c9f) Update few points in the documentation of graphs.
* [ea8fd31e8](https://github.com/gama-platform/gama/commit/ea8fd31e8) Fixes a bug where agents disappear from a 2D display when inspecting one
* [29548897e](https://github.com/gama-platform/gama/commit/29548897e) add a VM arg for product
* [48e3d3ff6](https://github.com/gama-platform/gama/commit/48e3d3ff6) [GamaServer] small commands fix and import cleanup
* [148912307](https://github.com/gama-platform/gama/commit/148912307) Provides a possible solution for #3519. Please test.
* [7aba956da](https://github.com/gama-platform/gama/commit/7aba956da) [GamaServer] last commit follow up, better message type
* [36b035e2e](https://github.com/gama-platform/gama/commit/36b035e2e) Addresses #3524. Please test.
* [76284eafd](https://github.com/gama-platform/gama/commit/76284eafd) [GamaServer] sends back the play command when simulation reach end conditionAdd custom GAMA sign certificate to embedded JDK
* [bdc683f93](https://github.com/gama-platform/gama/commit/bdc683f93) add javax.activation.jar (linked to issue #3523)
* [2879380f7](https://github.com/gama-platform/gama/commit/2879380f7) [DEBUG] Add extra log to failing msi.gama.processor signing Makes no sense to me as the ummisco.gama.annotation succeed on that exact same step...Proper XML reindent
* [8b4bd6324](https://github.com/gama-platform/gama/commit/8b4bd6324) Generates less garbage when compiling large projects.
* [b8f3774d9](https://github.com/gama-platform/gama/commit/b8f3774d9) Better computes the dependencies between model files
* [1dc4117e8](https://github.com/gama-platform/gama/commit/1dc4117e8) Attempt to fix issue #3518:
* [4cd1ce8aa](https://github.com/gama-platform/gama/commit/4cd1ce8aa) Adds a default light to the display
* [052604ade](https://github.com/gama-platform/gama/commit/052604ade) Fixes two problems related to compilation
* [2d4219389](https://github.com/gama-platform/gama/commit/2d4219389) Adds documentation for GAML
* [787af097c](https://github.com/gama-platform/gama/commit/787af097c) Revert "[ECLIPSE] Bump version from 2022-03 to -09"
* [31d250891](https://github.com/gama-platform/gama/commit/31d250891) Addresses #3515, reverts #3053 and provides different fixes agains NPE.
* [2b4799663](https://github.com/gama-platform/gama/commit/2b4799663) [ECLIPSE] Bump version from 2022-03 to -09
* [e8836a7d7](https://github.com/gama-platform/gama/commit/e8836a7d7) Fixes hiding monitors in the parameters view after invoking this command
* [7b11a6852](https://github.com/gama-platform/gama/commit/7b11a6852) Addresses #3514 - maybe a possible fix for .SHP files
* [7b09e525a](https://github.com/gama-platform/gama/commit/7b09e525a) addresses #3513, mistake, sorry
* [46f08b7ca](https://github.com/gama-platform/gama/commit/46f08b7ca) addresses #3513
* [2ad67ec82](https://github.com/gama-platform/gama/commit/2ad67ec82) Continue to clean the code, this time from warnings (incl. GAML's ones)
* [4959b8c13](https://github.com/gama-platform/gama/commit/4959b8c13) [BATCH] force to use factorial sampling design for betad exploration, now default is exhaustive
* [fc1458006](https://github.com/gama-platform/gama/commit/fc1458006) [BATCH] small fix in Exploration.gaml and random factorial sampling
* [b40f49221](https://github.com/gama-platform/gama/commit/b40f49221) [BATCH] small bug fixes
* [1db4d5b20](https://github.com/gama-platform/gama/commit/1db4d5b20) [BATCH] add random factorial sampling design, kind of exhaustive sampling with random
* [1f73d6503](https://github.com/gama-platform/gama/commit/1f73d6503) Update README.md
* [240559e36](https://github.com/gama-platform/gama/commit/240559e36) [HEADLESS] Fix command to work though symlink In preparation for issue #3474 - ensure that the command 'gama-headless' added in the system path with a symbolic link (symlink) grab properly files in installed directory
* [58e5a4e59](https://github.com/gama-platform/gama/commit/58e5a4e59) GamaServer: add controls over the experiment name
* [ea06a21f8](https://github.com/gama-platform/gama/commit/ea06a21f8) Fix for #3508
* [a0ca6eaa3](https://github.com/gama-platform/gama/commit/a0ca6eaa3) Cleansing
* [25ce587d8](https://github.com/gama-platform/gama/commit/25ce587d8) Cleansing: removes unecessary casting operations
* [82c6d61bd](https://github.com/gama-platform/gama/commit/82c6d61bd) Possible solution to #3507. Please try it !
* [d454000b9](https://github.com/gama-platform/gama/commit/d454000b9) More cleansing of unused bits in GAMA
* [d34ded07f](https://github.com/gama-platform/gama/commit/d34ded07f) Fix conversion exception in step/stepback commands
* [f2952e493](https://github.com/gama-platform/gama/commit/f2952e493) Bit of cleansing here and there. Mostly unused methods / classes
* [dd6653dc7](https://github.com/gama-platform/gama/commit/dd6653dc7) Add the generation of Prism JS file for code highlighting, in the generation of the markdown files
* [484ab0c54](https://github.com/gama-platform/gama/commit/484ab0c54) Removes unused src files of libraries.
* [b1ff25e95](https://github.com/gama-platform/gama/commit/b1ff25e95) Bumps JTS to 1.19 with bug fixes + additions
* [72d81a15c](https://github.com/gama-platform/gama/commit/72d81a15c) Bumps Streamex to version 0.8.1
* [e3f505e95](https://github.com/gama-platform/gama/commit/e3f505e95) Replaces java2D and opengl by 2d and 3d in the models library
* [64449be15](https://github.com/gama-platform/gama/commit/64449be15) GamaServer: add flags to disable console/dialog/status redirections in the LoadCommand
* [3993e4d91](https://github.com/gama-platform/gama/commit/3993e4d91) [BATCH] adds a uniform random sampling methods
* [04604148e](https://github.com/gama-platform/gama/commit/04604148e) [BATCH] try to consolidate results of stochastic analysis, still strange outputs
* [988545435](https://github.com/gama-platform/gama/commit/988545435) [BATCH] try to debug beta distribution, but still work to carry
* [967d9e72a](https://github.com/gama-platform/gama/commit/967d9e72a) [BATCH] finalize switch from sampling specific methods, to generic exploation method with a sampling facet
* [0644030b1](https://github.com/gama-platform/gama/commit/0644030b1) [BATCH] add new SA exploration keywords and remove old ones
* [331152cd4](https://github.com/gama-platform/gama/commit/331152cd4) [BATCH] reflect changes in exploration method definition in model library
* [f8a34f9c6](https://github.com/gama-platform/gama/commit/f8a34f9c6) [BATCH] replace exhaustive and explicit by exploration, with dedicated sampling facet
* [2d0dd4b35](https://github.com/gama-platform/gama/commit/2d0dd4b35) Adds the possibility to use 2d and 3d for defining displays
* [4fa2a9bc2](https://github.com/gama-platform/gama/commit/4fa2a9bc2) Update xsl files for statements example generation to deal with issue #120 from gama-platform.github.io
* [f53a785ca](https://github.com/gama-platform/gama/commit/f53a785ca) Adds the possibility to directly input 3d and 2d as keywords
* [4d8702953](https://github.com/gama-platform/gama/commit/4d8702953) fix #3506
* [b89a745d3](https://github.com/gama-platform/gama/commit/b89a745d3) Fixes #3504 by requiring a string for '3d' and removing 'whisker'
* [381a0b870](https://github.com/gama-platform/gama/commit/381a0b870) Addresses #3498.
* [5cd426a5d](https://github.com/gama-platform/gama/commit/5cd426a5d) GamaServer: add status-bar messages redirection
* [a591cb4e0](https://github.com/gama-platform/gama/commit/a591cb4e0) GamaServer: redirect simulation outputs + general improvements
* [638e3e6c6](https://github.com/gama-platform/gama/commit/638e3e6c6) Fixes #3499. switch was not thoroughly cleaning the `break`status
* [87c632a9b](https://github.com/gama-platform/gama/commit/87c632a9b) Fixes #3501 -- due to an exception in the creation of a color
* [741410afd](https://github.com/gama-platform/gama/commit/741410afd) Correctly computes the 'parameter:' facet
* [d8fbde79c](https://github.com/gama-platform/gama/commit/d8fbde79c) Complements the fixes to #3493/#3494 by considering the parameter: facet
* [ddda77c7f](https://github.com/gama-platform/gama/commit/ddda77c7f) Introduces a runtime error when no agent is available to run a code
* [6821648df](https://github.com/gama-platform/gama/commit/6821648df) Avoids invisible NPE in the compilation of GAML code
* [1f560005e](https://github.com/gama-platform/gama/commit/1f560005e) Addresses #3493 and #3494 on the compilation side
* [04133e3ab](https://github.com/gama-platform/gama/commit/04133e3ab) Addresses #3493 and #3494
* [1808fb28a](https://github.com/gama-platform/gama/commit/1808fb28a) Update of the processor to manage more datatypes (to display them properly in the doc) cf. issue gama-platform/gama-platform.github.io#119
* [2a3adec7e](https://github.com/gama-platform/gama/commit/2a3adec7e) Fixes #3495. Fixes #3491
* [344bfcd07](https://github.com/gama-platform/gama/commit/344bfcd07) In the light of the #3495, introduces a level of abstraction for doc
* [a04494195](https://github.com/gama-platform/gama/commit/a04494195) Fix commands error messages and add Exception to Jsoner
* [8a70c9ffb](https://github.com/gama-platform/gama/commit/8a70c9ffb) gamaserver remove 'savehelper'
* [861e47970](https://github.com/gama-platform/gama/commit/861e47970) Better command protections for GamaServer + cleanup
* [70b20d87a](https://github.com/gama-platform/gama/commit/70b20d87a) Improves the coherence of the actions documentation in the editor
* [91eb8f113](https://github.com/gama-platform/gama/commit/91eb8f113) gamaserver add sync to step (wait for finish)
* [0cfbdc2f8](https://github.com/gama-platform/gama/commit/0cfbdc2f8) Switch to openMessageDialog()/openErrorDialog() instead of tell/error
* [dbbb2530c](https://github.com/gama-platform/gama/commit/dbbb2530c) Passes the scope to tell / error dialogs opening
* [cde69477d](https://github.com/gama-platform/gama/commit/cde69477d) Additional commit to IScope / ExecutionScope
* [9d6319dea](https://github.com/gama-platform/gama/commit/9d6319dea) Adds the possibility to store arbitrary data in the scope
* [0c2da86c9](https://github.com/gama-platform/gama/commit/0c2da86c9) Eases the definition of a headless logger for GAMA server
* [9d718c8dd](https://github.com/gama-platform/gama/commit/9d718c8dd) Update of the processor to manage more datatypes (to display them properly in the doc) cf. issue https://github.com/gama-platform/gama-platform.github.io/issues/119
* [c1984d5af](https://github.com/gama-platform/gama/commit/c1984d5af) Adds some doc to the virtual 'thread_action' action
* [86e15df74](https://github.com/gama-platform/gama/commit/86e15df74) GamaServer fix json + cleanup + followup of #3478  in GamaWebSocketServer
* [581e4d0a1](https://github.com/gama-platform/gama/commit/581e4d0a1) gamaserver an condition in commandresponse for built-in geojson
* [159979c11](https://github.com/gama-platform/gama/commit/159979c11) Fix for GamaServerMessage and CommandResponse toJson
* [f8c7e9930](https://github.com/gama-platform/gama/commit/f8c7e9930) First attempt for #3479 and #3478
* [2a6e27ebd](https://github.com/gama-platform/gama/commit/2a6e27ebd) gamaserver fix bug 0 of nb_step
* [ff3a653be](https://github.com/gama-platform/gama/commit/ff3a653be) GamaServer add  nb_step parameter - ci release
* [627a5d865](https://github.com/gama-platform/gama/commit/627a5d865) gamaserver restructure the big switch
* [6bd1d0861](https://github.com/gama-platform/gama/commit/6bd1d0861) Remove console input in gamalistener loop - ci release
* [c7754be77](https://github.com/gama-platform/gama/commit/c7754be77) gamaserver add verbose for debug
* [17b113397](https://github.com/gama-platform/gama/commit/17b113397) Addresses #3491 -- please test
* [96f421292](https://github.com/gama-platform/gama/commit/96f421292) Forces species/models implementing `thread` to redefine `thread_action`
* [da86b056a](https://github.com/gama-platform/gama/commit/da86b056a) Improves the ThreadSkill by providing both 'every' and 'interval'
* [94394d73a](https://github.com/gama-platform/gama/commit/94394d73a) Improves the ThreadSkill to have a real "rate" of execution
* [ab89eb1af](https://github.com/gama-platform/gama/commit/ab89eb1af) Improves the thread skill to operate multiple skills in parallel.
* [1db9828e0](https://github.com/gama-platform/gama/commit/1db9828e0) Changed ThreadSkill so that interval respects GAML default unit (sec)
* [ff0a0f228](https://github.com/gama-platform/gama/commit/ff0a0f228) Still simplifying headless operations for #3482
* [29713d1a8](https://github.com/gama-platform/gama/commit/29713d1a8) Simplifies further Jobs and Executors in headless
* [65b1660f1](https://github.com/gama-platform/gama/commit/65b1660f1) update documentation (for issue #117 in gamaplatform.io)
* [4fab92ca4](https://github.com/gama-platform/gama/commit/4fab92ca4) update documentation (for issue #117 in gamaplatform.io) and remove irrelevant time related actions
* [d94a387f3](https://github.com/gama-platform/gama/commit/d94a387f3) Further addresses #3482
* [ee036a7c0](https://github.com/gama-platform/gama/commit/ee036a7c0) Offers some possible fix for #3482
* [3a515c36d](https://github.com/gama-platform/gama/commit/3a515c36d) Improves the startup log
* [774402a64](https://github.com/gama-platform/gama/commit/774402a64) Small changes to metadata handling
* [cc0f5d454](https://github.com/gama-platform/gama/commit/cc0f5d454) [HEADLESS] Doesn't use workspace in workspace with flag -socketgama.docker/commit/3cf37fa6d497933b41e39880dcab5897b0e9569b
* [892e09245](https://github.com/gama-platform/gama/commit/892e09245) [BATCH] fix Exploration model
* [e589a7d6b](https://github.com/gama-platform/gama/commit/e589a7d6b) [BATCH] update Exploration model
* [174e2d460](https://github.com/gama-platform/gama/commit/174e2d460) fixes #3488
* [908f8f643](https://github.com/gama-platform/gama/commit/908f8f643) Handcrafted merge because I don't know how to end a mergetool correctly
* [06dd02ec6](https://github.com/gama-platform/gama/commit/06dd02ec6) [Batch] move exhaustive and explicit from method to sampling facet
* [315639435](https://github.com/gama-platform/gama/commit/315639435) [Batch] remove ugly main in explicit exploration
* [1d248249a](https://github.com/gama-platform/gama/commit/1d248249a) [Batch] fix error in beta d
* [88429f3c7](https://github.com/gama-platform/gama/commit/88429f3c7) [Models library] little changes exploration.gaml
* [6103d4b0a](https://github.com/gama-platform/gama/commit/6103d4b0a) [SAMPLING] Change the way to call sampling methods (static methods)
* [972c449b8](https://github.com/gama-platform/gama/commit/972c449b8) [BATCH] Small fix for Sobol exploration
* [363b20677](https://github.com/gama-platform/gama/commit/363b20677) [MORRIS] Fix the Morris stat method
* [01d70db9c](https://github.com/gama-platform/gama/commit/01d70db9c) [MORRIS] Fix due to Morris method
* [a90097810](https://github.com/gama-platform/gama/commit/a90097810) [MORRIS] Fix the morris method
* [cb33e89d7](https://github.com/gama-platform/gama/commit/cb33e89d7) [BATCH] small fix on morris exploration
* [b23bc1b56](https://github.com/gama-platform/gama/commit/b23bc1b56) [STOCHANALYSIS] Little ajustement on report for stochanalysis
* [5897cf6f9](https://github.com/gama-platform/gama/commit/5897cf6f9) [BATCH] fix stochastic analysis
* [7e73dae8d](https://github.com/gama-platform/gama/commit/7e73dae8d) [Batch] new model library on exploration and calibration (replace Batch.gaml), plus minor changes in exploration pckg
* [04928c4ac](https://github.com/gama-platform/gama/commit/04928c4ac) add dependency slf4j for java_websocket
* [3d9ffe610](https://github.com/gama-platform/gama/commit/3d9ffe610) Simplifies ParametersSet further (see #3487)
* [a25536855](https://github.com/gama-platform/gama/commit/a25536855) Addresses #3487. Please test.
* [4c9eff4d2](https://github.com/gama-platform/gama/commit/4c9eff4d2) ci release
* [6597f6f9f](https://github.com/gama-platform/gama/commit/6597f6f9f) non automatic merge not a good news
* [908d303df](https://github.com/gama-platform/gama/commit/908d303df) Explicitly sets the new -Denable_debug flag to true in the produts
* [7cfcfc670](https://github.com/gama-platform/gama/commit/7cfcfc670) Changes some DEBUG.ON() statements and creates a new flag
* [58e29110d](https://github.com/gama-platform/gama/commit/58e29110d) Add default step in exhaustive because no more mandatory
* [e160ea133](https://github.com/gama-platform/gama/commit/e160ea133) [STOCHANALYSIS] Changes on the way to perform the StochanalysisExploration
* [f38a8ff7a](https://github.com/gama-platform/gama/commit/f38a8ff7a) Relax constraint on explorable parameter - no more step required
* [50c54b584](https://github.com/gama-platform/gama/commit/50c54b584) [STOCHANALYSIS] Add new method for stochanalysis
* [e9938b50b](https://github.com/gama-platform/gama/commit/e9938b50b) add stochanalysis to batch model library
* [6fae1042e](https://github.com/gama-platform/gama/commit/6fae1042e) manage import in stats extension of sobol classes after refactoring
* [046e278f4](https://github.com/gama-platform/gama/commit/046e278f4) Fix bug with among facet and latin hypercube sampling, plus stochanalysis doc
* [06c7404ff](https://github.com/gama-platform/gama/commit/06c7404ff) Move updates.gama-platform.org links from HTTP to HTTPS
* [de25e6b37](https://github.com/gama-platform/gama/commit/de25e6b37) Removes strict requirements
* [3e9621bf0](https://github.com/gama-platform/gama/commit/3e9621bf0) Gets rid of slf4j and log4j due to conflicts of libraries
* [29f21be9b](https://github.com/gama-platform/gama/commit/29f21be9b) Removes mentions to ICU4J
* [e51dfb3e3](https://github.com/gama-platform/gama/commit/e51dfb3e3) Replaces equinox.ds by felix.scr
* [8d57296c8](https://github.com/gama-platform/gama/commit/8d57296c8) Removes dependencies to equinox.ds
* [c8af71cc4](https://github.com/gama-platform/gama/commit/c8af71cc4) Put the correct ids in the pom.xml
* [8b2fbbead](https://github.com/gama-platform/gama/commit/8b2fbbead) Enforces the 1.8.2.qualifier scheme to all plugins (2)
* [676595946](https://github.com/gama-platform/gama/commit/676595946) Enforces the 1.8.2.qualifier scheme to all plugins
* [1460cd6a6](https://github.com/gama-platform/gama/commit/1460cd6a6) Adds correct version numbers to plugins (1.8.2.qualifier)
* [751494c29](https://github.com/gama-platform/gama/commit/751494c29) Builds two forgottent branding plugins
* [77c04e711](https://github.com/gama-platform/gama/commit/77c04e711) Remove equinox.security plugin from the new UI dependencies
* [823ace086](https://github.com/gama-platform/gama/commit/823ace086) Trying to remove org.osgi.services.prefs from dependencies
* [5cad24f3b](https://github.com/gama-platform/gama/commit/5cad24f3b) Making required dependencies explicit
* [e17e1ad4b](https://github.com/gama-platform/gama/commit/e17e1ad4b) Trying to get around the compilation errors in Github actions
* [41e9bebb9](https://github.com/gama-platform/gama/commit/41e9bebb9) Adds org.osgi.service.prefs to the dependencies
* [a6fef8216](https://github.com/gama-platform/gama/commit/a6fef8216) Update category.xml
* [cf5d885dc](https://github.com/gama-platform/gama/commit/cf5d885dc) Separates UI and non-UI dependencies into two separate plugins
* [d9e670b67](https://github.com/gama-platform/gama/commit/d9e670b67) Update compile.sh
* [393cb5575](https://github.com/gama-platform/gama/commit/393cb5575) More work on cleaning the plugin definitions
* [50af7a403](https://github.com/gama-platform/gama/commit/50af7a403) Update compile.sh
* [33f493b74](https://github.com/gama-platform/gama/commit/33f493b74) Further tweaking the build properties of the audio plugin
* [30203a7c2](https://github.com/gama-platform/gama/commit/30203a7c2) Tries to fix the compilation problem on Maven
* [51414002a](https://github.com/gama-platform/gama/commit/51414002a) Update compile.sh
* [5456e2225](https://github.com/gama-platform/gama/commit/5456e2225) Adds maven information to the new empty plugins for branding
* [8bdc09e29](https://github.com/gama-platform/gama/commit/8bdc09e29) Tries to circumvent API changes in Xtext between 2.6 and 2.7
* [8e860d138](https://github.com/gama-platform/gama/commit/8e860d138) Adds some runtime information to resources, features and plugins
* [703299fed](https://github.com/gama-platform/gama/commit/703299fed) Simplifies some computations in charts
* [dadcee918](https://github.com/gama-platform/gama/commit/dadcee918) Fixes bugs in websocket raw clients + cleaning up - ci release
* [f2a6c27f9](https://github.com/gama-platform/gama/commit/f2a6c27f9) Temp fix for #3485 + provides an explicit default encoding to projects
* [22b8e769a](https://github.com/gama-platform/gama/commit/22b8e769a) Removes useless (but error prone) builders from the project
* [79dbe4226](https://github.com/gama-platform/gama/commit/79dbe4226) Possibility to generate classic graphs from existing nodes
* [bcbaf76ef](https://github.com/gama-platform/gama/commit/bcbaf76ef) Fixing documentation
* [2a07df81d](https://github.com/gama-platform/gama/commit/2a07df81d) Export stochanalysis to prevent compilation error in Stats
* [13a225904](https://github.com/gama-platform/gama/commit/13a225904) [STOCHANALYSE] Adjustement for the calcul of the minimum number of sample required
* [4ab5dc474](https://github.com/gama-platform/gama/commit/4ab5dc474) [STOCHANALYSE] Add Stochanalyse from CSV file method
* [022c85c4b](https://github.com/gama-platform/gama/commit/022c85c4b) [BETAD][STOCHANALYSE] Add keyword for stochanalyse (STO) and add to METHOD: STO and BETAD
* [d85438e8c](https://github.com/gama-platform/gama/commit/d85438e8c) [SALTELLI] Fix the batchValidator for saltelli sampling in exhaustive exploration
* [2e987be94](https://github.com/gama-platform/gama/commit/2e987be94) [BETAD][STOCHANALYSE] Add method class BetaExploration and StochanalysisExploration
* [b5e27d002](https://github.com/gama-platform/gama/commit/b5e27d002) [STOCHANALYSE] Add the StochanalysisExploration file
* [9386a0d24](https://github.com/gama-platform/gama/commit/9386a0d24) [STOCHANALYSE] Add the Stochanalysis class
* [2ad547410](https://github.com/gama-platform/gama/commit/2ad547410) [MORRIS] Fix morris sampling
* [d8d5783af](https://github.com/gama-platform/gama/commit/d8d5783af) [BETAD] Fix bug on betaexploration
* [b5e599104](https://github.com/gama-platform/gama/commit/b5e599104) Add a thread skill to run an action in a thread
* [ef4e002f0](https://github.com/gama-platform/gama/commit/ef4e002f0) [MODELS] add exhaustive with sampling method in Batch.gaml model exemples
* [f3b7e5910](https://github.com/gama-platform/gama/commit/f3b7e5910) [FIX] no parameters in exhaustive batch with sampling facet
* [b2dd3bd69](https://github.com/gama-platform/gama/commit/b2dd3bd69) [BATCH] add beta d based on kuiper distance for SA
* [f8f4e5c21](https://github.com/gama-platform/gama/commit/f8f4e5c21) [EXT] remove reference to ext lib removed still in build.properties
* [eedeba9ba](https://github.com/gama-platform/gama/commit/eedeba9ba) Delete com.github.haifengl.smile-math-2.6.0.jar
* [724e6ca82](https://github.com/gama-platform/gama/commit/724e6ca82) [BATCH] remove ext import, plz one day we'll have a good way to rely on ext lib
* [b570e03c5](https://github.com/gama-platform/gama/commit/b570e03c5) [BATCH] clean up and continue betad implem
* [f2e40d5c9](https://github.com/gama-platform/gama/commit/f2e40d5c9) Merge pull request #3481 from Quittqick/GAMA_1.8.2
* [b9b3438c1](https://github.com/gama-platform/gama/commit/b9b3438c1) [STATS] update sobol opertor to reflect package changes
* [c6cfde2ae](https://github.com/gama-platform/gama/commit/c6cfde2ae) [STATS] add the smile math lib for empirical distribution
* [98e363e71](https://github.com/gama-platform/gama/commit/98e363e71) [BATCH] refactor exploration methods and start implementing betad
* [e093a579f](https://github.com/gama-platform/gama/commit/e093a579f) [EXPLICIT] Add the possibility to read a CSV in the explicit method
* [ed469269d](https://github.com/gama-platform/gama/commit/ed469269d) Completing network's documentation
* [7f6a1bc3e](https://github.com/gama-platform/gama/commit/7f6a1bc3e) Typos in the doc (again)
* [5e3b623d3](https://github.com/gama-platform/gama/commit/5e3b623d3) Typos and formatting in documentation
* [cd8e2ac03](https://github.com/gama-platform/gama/commit/cd8e2ac03) [SAMPLING] Fix bug on Morris sampling
* [d5e8565d7](https://github.com/gama-platform/gama/commit/d5e8565d7) [SAMPLING] Fix bug on LatinHypercube sampling
* [59b9a2c62](https://github.com/gama-platform/gama/commit/59b9a2c62) Fixes a bug in the control flow regarding loop and if statements
* [73eae2485](https://github.com/gama-platform/gama/commit/73eae2485) Update GamlResource.java
* [cfb6b5c35](https://github.com/gama-platform/gama/commit/cfb6b5c35) Begins transition to getLocation(IScope) from getLocation() (agents)
* [9dc84854a](https://github.com/gama-platform/gama/commit/9dc84854a) getLocation(scope) introduced too early. Reverting (again !)
* [f6344f5b2](https://github.com/gama-platform/gama/commit/f6344f5b2) getLocation(scope) introduced too early. Reverting the previous commit
* [9bf55c5bf](https://github.com/gama-platform/gama/commit/9bf55c5bf) Moves to functional switch
* [05aa77ea7](https://github.com/gama-platform/gama/commit/05aa77ea7) Fixes a bug introduced in EGaml related to the spe
* [680f6209b](https://github.com/gama-platform/gama/commit/680f6209b) Update GamaBundleLoader.java
* [e596b792d](https://github.com/gama-platform/gama/commit/e596b792d) Simplifies Mesh and Text drawing operations
* [491a3c666](https://github.com/gama-platform/gama/commit/491a3c666) Simplifies and removes commented code
* [91f28c294](https://github.com/gama-platform/gama/commit/91f28c294) Simplifies the instantiation of DrawingData
* [9627a6d96](https://github.com/gama-platform/gama/commit/9627a6d96) Follow-up on #3476 (and also #3477)
* [fdacafd3e](https://github.com/gama-platform/gama/commit/fdacafd3e) Performance related commit [compilation] #3476
* [0fc27f5ea](https://github.com/gama-platform/gama/commit/0fc27f5ea) Various optimizations to the graphic context/runtime context
* [555892a62](https://github.com/gama-platform/gama/commit/555892a62) Continue addressing #3472; turns boolean into EnumSet in descriptions
* [9a4bba9cb](https://github.com/gama-platform/gama/commit/9a4bba9cb) Prevents a NPE from happening in batch experiments
* [8f6e454da](https://github.com/gama-platform/gama/commit/8f6e454da) Ommitted to commit these files previously
* [92f4db211](https://github.com/gama-platform/gama/commit/92f4db211) Addresses #3472, #3468 and marginally #3473
* [515ea9e19](https://github.com/gama-platform/gama/commit/515ea9e19) for #3473
* [cb114a046](https://github.com/gama-platform/gama/commit/cb114a046) GamaServer sends a message when the command is unknown
* [4140ebccb](https://github.com/gama-platform/gama/commit/4140ebccb) Prevents GamaServer from shutting down when loading wrong file
* [d5896315d](https://github.com/gama-platform/gama/commit/d5896315d) Add support for parameters without type in gama-server - ci release
* [0cad59886](https://github.com/gama-platform/gama/commit/0cad59886) Allows to import attributes (for nodes and edges) from GraphML datafile.
* [2271b8716](https://github.com/gama-platform/gama/commit/2271b8716) Merge pull request #3471 from Quittqick/GAMA_1.8.2
* [6f5782096](https://github.com/gama-platform/gama/commit/6f5782096) [SAMPLING] Changing some parameters names and comments
* [7ad4d6b04](https://github.com/gama-platform/gama/commit/7ad4d6b04) [SAMPLING] Add some new warning in BatchValidator for Exhaustive method
* [844d6f7dd](https://github.com/gama-platform/gama/commit/844d6f7dd) [SAMPLING] Add the Orthogonal exploration to ExhaustiveSearch exploration
* [69317d0e3](https://github.com/gama-platform/gama/commit/69317d0e3) [SAMPLING] Creation of the JAVA Class OrthogonalSampling.java
* [c543d67bd](https://github.com/gama-platform/gama/commit/c543d67bd) [SAMPLING] Add a new Keyword ORTHOGONAL
* [6955f925a](https://github.com/gama-platform/gama/commit/6955f925a) [SAMPLING] Add warnings in the BatchValidator in ExperimentPlan.java
* [78b65c8f6](https://github.com/gama-platform/gama/commit/78b65c8f6) Remove dependencies only used for compiling the grammar
* [390c3a19b](https://github.com/gama-platform/gama/commit/390c3a19b) ALlows to declare a list following a pragma name
* [fa14283b6](https://github.com/gama-platform/gama/commit/fa14283b6) Three fixes:
* [c3add7f05](https://github.com/gama-platform/gama/commit/c3add7f05) Removes useless logging
* [7dc3888c9](https://github.com/gama-platform/gama/commit/7dc3888c9) [SAMPLING] Reorganized batch.exploration file
* [99f048daa](https://github.com/gama-platform/gama/commit/99f048daa) [EXHAUSTIVE] Add the possibility to run a Saltelli/Morris/LatinHypercube sampling in Exhaustive method
* [71ae1531c](https://github.com/gama-platform/gama/commit/71ae1531c) [SAMPLING] Creation of the JAVA Class SaltelliSampling.java
* [4aa42bca9](https://github.com/gama-platform/gama/commit/4aa42bca9) [SAMPLING] Creation of the JAVA Class MorrisSampling.java
* [b689ec201](https://github.com/gama-platform/gama/commit/b689ec201) [SAMPLING] Creation of the JAVA Class LatinHypercubeSampling.java
* [028ea3fec](https://github.com/gama-platform/gama/commit/028ea3fec) [SAMPLING] Creation of a package sampling in batch.exploration with the new JAVA Class SamplingUtils.java
* [36cd6467d](https://github.com/gama-platform/gama/commit/36cd6467d) [MORRIS] Add the Morris Analysis function in class Stats.java
* [36e39970b](https://github.com/gama-platform/gama/commit/36e39970b) [MORRIS] Add Keyword MORRIS in class IKeyword.java and MORRIS tag in METHODS List
* [c426c7194](https://github.com/gama-platform/gama/commit/c426c7194) [MORRIS] Add MorrisExploration.class in CLASSES in class IExploration.java
* [19ec2083c](https://github.com/gama-platform/gama/commit/19ec2083c) [MORRIS] Creation of the JAVA Class MorrisExploration.java
* [51de652fa](https://github.com/gama-platform/gama/commit/51de652fa) [MORRIS] Creation of the JAVA Class Morris.java
* [724d0bb9f](https://github.com/gama-platform/gama/commit/724d0bb9f) Merge pull request #3469 from Quittqick/GAMA_1.8.2
* [4d15c0b63](https://github.com/gama-platform/gama/commit/4d15c0b63) Merge branch 'gama-platform:GAMA_1.8.2' into GAMA_1.8.2
* [a131d0294](https://github.com/gama-platform/gama/commit/a131d0294) [Regression] add an operator residuals to compute residuals for regression and update GamaRegression class
* [c075a2089](https://github.com/gama-platform/gama/commit/c075a2089) Last commit follow-up
* [cf4861a24](https://github.com/gama-platform/gama/commit/cf4861a24) [Regression] add an operator rSquare to compute adjusted R² for regression
* [54949eb0d](https://github.com/gama-platform/gama/commit/54949eb0d) [Regression] fix regression operator build documentation
* [813d7e0c1](https://github.com/gama-platform/gama/commit/813d7e0c1) [Sobol] update model exploration example for Sobol method
* [c2519a27c](https://github.com/gama-platform/gama/commit/c2519a27c) [Sobol] add a sobolAnalysis operator to perform Sobol on .csv file
* [2181a4bc2](https://github.com/gama-platform/gama/commit/2181a4bc2) [Sobol] update SobolExploration to use the Sobol class
* [eb11a7273](https://github.com/gama-platform/gama/commit/eb11a7273) [Sobol] add a Sobol class
* [111ae8c81](https://github.com/gama-platform/gama/commit/111ae8c81) TCP messages sent won't be escaped nor have automaticaly end-of-line appended in raw mode
* [ba7b7e007](https://github.com/gama-platform/gama/commit/ba7b7e007) tcp raw dont send additional character on connected
* [8fa52a277](https://github.com/gama-platform/gama/commit/8fa52a277) ci release
* [d98ae7921](https://github.com/gama-platform/gama/commit/d98ae7921) Update ClientService.java
* [7c7f0e94c](https://github.com/gama-platform/gama/commit/7c7f0e94c) Should provide a solution to #3460. Please test and report !
* [e7373db1b](https://github.com/gama-platform/gama/commit/e7373db1b) Fixes #3465 and improves the consistency of views regarding color/themes
* [a09ac6293](https://github.com/gama-platform/gama/commit/a09ac6293) gamaserver try ssl socket
* [6c4f70775](https://github.com/gama-platform/gama/commit/6c4f70775) gamaserver catch an exception
* [ca9d94a39](https://github.com/gama-platform/gama/commit/ca9d94a39) ci release
* [0bd6ff841](https://github.com/gama-platform/gama/commit/0bd6ff841) Tentative fix for #3467 please test
* [b6bc9f8b4](https://github.com/gama-platform/gama/commit/b6bc9f8b4) small message in websocket

* [5ab27e15b](https://github.com/gama-platform/gama/commit/5ab27e15b) - Fix typos in model
* [0c492b2d8](https://github.com/gama-platform/gama/commit/0c492b2d8) - [FIX] Re-add removed xtext dependency Re-add org.apache.commons.lang next to lang3 (cf commit efa57054df0d55fe2f0adebea432c73f7e6abc7e ) as needed by xtext to compile. Without this dependency, after a 'clean' in Eclipse, Gama doesn't start anymore
* [989d0fab2](https://github.com/gama-platform/gama/commit/989d0fab2) - Updating version number to 1.8.2-RC2 for installers
* [48b6f0307](https://github.com/gama-platform/gama/commit/48b6f0307) - Update MulticriteriaAnalyzeOperator.java
* [ca726ace0](https://github.com/gama-platform/gama/commit/ca726ace0) - Documentation fix
* [d2d51e117](https://github.com/gama-platform/gama/commit/d2d51e117) - Networking documentation
* [d37f7b00c](https://github.com/gama-platform/gama/commit/d37f7b00c) - Update windows_installer_script.iss
* [efa57054d](https://github.com/gama-platform/gama/commit/efa57054d) - Replaces org.apache.commons.lang dependency w. org.apache.commons.lang3
* [8fcbf279e](https://github.com/gama-platform/gama/commit/8fcbf279e) - Adds a preference to render charts at smaller sizes
* [3ab16731f](https://github.com/gama-platform/gama/commit/3ab16731f) - Deleting TcpSkill
* [7e328c983](https://github.com/gama-platform/gama/commit/7e328c983) - Fixing links in the documentation
* [fbc23ccf2](https://github.com/gama-platform/gama/commit/fbc23ccf2) - Refines the user input dialog
* [622d30425](https://github.com/gama-platform/gama/commit/622d30425) - Fixes [#3463](https://github.com/gama-platform/gama/issues/3463) and adds the possibility to remove titles from dialogs
* [40e85f860](https://github.com/gama-platform/gama/commit/40e85f860) - Simplifies Java2D on macOS + corrects background in layout
* [455092add](https://github.com/gama-platform/gama/commit/455092add) - try to fix [#3461](https://github.com/gama-platform/gama/issues/3461)
* [1f52612c7](https://github.com/gama-platform/gama/commit/1f52612c7) - Mino adjustments on the Linux part of [#3448](https://github.com/gama-platform/gama/issues/3448)
* [5ab771e18](https://github.com/gama-platform/gama/commit/5ab771e18) - Refinements of SwingControl
* [ebe4c5f97](https://github.com/gama-platform/gama/commit/ebe4c5f97) - [#3448](https://github.com/gama-platform/gama/issues/3448) again
* [918f4c251](https://github.com/gama-platform/gama/commit/918f4c251) - Continues to address [#3448](https://github.com/gama-platform/gama/issues/3448) on Windows
* [4b35623bc](https://github.com/gama-platform/gama/commit/4b35623bc) - First commit in a series that addresses [#3448](https://github.com/gama-platform/gama/issues/3448)
* [0ab781677](https://github.com/gama-platform/gama/commit/0ab781677) - Fixes [#3459](https://github.com/gama-platform/gama/issues/3459). Preferences set in a model are now restored at the end.
* [6f431c092](https://github.com/gama-platform/gama/commit/6f431c092) - workaround for [#3433](https://github.com/gama-platform/gama/issues/3433)
* [73d029825](https://github.com/gama-platform/gama/commit/73d029825) - Small changes to the chart outputs (with back/front images)
* [456b3ccda](https://github.com/gama-platform/gama/commit/456b3ccda) - Addresse [#3442](https://github.com/gama-platform/gama/issues/3442)
* [2016cab7b](https://github.com/gama-platform/gama/commit/2016cab7b) - Improves the coloring of text and the editors' menu on windows
* [46c6e6b4a](https://github.com/gama-platform/gama/commit/46c6e6b4a) - Possible solution to [#3339](https://github.com/gama-platform/gama/issues/3339). Please test !
* [9ea4ff224](https://github.com/gama-platform/gama/commit/9ea4ff224) - Reverts one more change that causes compilation problems
* [d55641ae2](https://github.com/gama-platform/gama/commit/d55641ae2) - Reverts somes changes which seem to create compilation problems
* [68f6f788e](https://github.com/gama-platform/gama/commit/68f6f788e) - Enforces the use of LinkedHashSet over HashSet in more classes
* [acb143b2a](https://github.com/gama-platform/gama/commit/acb143b2a) - Replaces HashSet with LinkedHashSet where possible.
* [9e5c9908f](https://github.com/gama-platform/gama/commit/9e5c9908f) - Fixes [#3458](https://github.com/gama-platform/gama/issues/3458).
* [4aa718d89](https://github.com/gama-platform/gama/commit/4aa718d89) - References the issue in the code
* [f888addb5](https://github.com/gama-platform/gama/commit/f888addb5) - Addresses [#3435](https://github.com/gama-platform/gama/issues/3435). Please test on Windows and Linux.
* [846b87997](https://github.com/gama-platform/gama/commit/846b87997) - [RANDOM] remove gaussian mean and stdv from pseudo skew distribution
* [ed366446f](https://github.com/gama-platform/gama/commit/ed366446f) - [RANDOM] add mean and stdv parameter to skewed gaussian random distribution
* [64f2b49ad](https://github.com/gama-platform/gama/commit/64f2b49ad) - [BATCH] make it possible to ACTUALLY use average fitness for optimization purpose
* [c5938db1e](https://github.com/gama-platform/gama/commit/c5938db1e) - Reverting the previous solution for [#3339](https://github.com/gama-platform/gama/issues/3339).
* [489e32e6f](https://github.com/gama-platform/gama/commit/489e32e6f) - Fixes [#3453](https://github.com/gama-platform/gama/issues/3453) by enhancing the validator of user_command
* [7a15cd76a](https://github.com/gama-platform/gama/commit/7a15cd76a) - Small fixes of errors in OpenGL
* [cb55981a1](https://github.com/gama-platform/gama/commit/cb55981a1) - gamaserver: set param by title or varname
* [36e036bf4](https://github.com/gama-platform/gama/commit/36e036bf4) - gamaserver: parameters's type casting
* [b7e231fda](https://github.com/gama-platform/gama/commit/b7e231fda) - Allows to evaluation vars early
* [515185797](https://github.com/gama-platform/gama/commit/515185797) - Fixes [#3438](https://github.com/gama-platform/gama/issues/3438) and provides a basis for border/background of layers
* [1530985cc](https://github.com/gama-platform/gama/commit/1530985cc) - gamaserver: set param by varname, not title
* [51a2b1285](https://github.com/gama-platform/gama/commit/51a2b1285) - add  field for experiment agent
* [92d6b375a](https://github.com/gama-platform/gama/commit/92d6b375a) - Reverts changes that prevented mouse clicks on opengl
* [efb45278a](https://github.com/gama-platform/gama/commit/efb45278a) - Gets rid of deprecated JApplet and addresses [#3446](https://github.com/gama-platform/gama/issues/3446)
* [09c2c7890](https://github.com/gama-platform/gama/commit/09c2c7890) - Cleanses ILayeredDisplayData and ILayerData from unused events
* [a32cd225b](https://github.com/gama-platform/gama/commit/a32cd225b) - Prevents possiblities of NPE in the management of views
* [6a6df9b3d](https://github.com/gama-platform/gama/commit/6a6df9b3d) - Corrects a wrong display angle
* [afb3fb083](https://github.com/gama-platform/gama/commit/afb3fb083) - Fixes [#3443](https://github.com/gama-platform/gama/issues/3443) by displaying a disabled image when unchecked
* [dd8076c45](https://github.com/gama-platform/gama/commit/dd8076c45) - gamaserver:minor modif
* [e97080194](https://github.com/gama-platform/gama/commit/e97080194) - Fixes an error introduced in the previous commit
* [b725d8cdb](https://github.com/gama-platform/gama/commit/b725d8cdb) - Fixes [#3436](https://github.com/gama-platform/gama/issues/3436) by taking into account strings of length 1.
* [5d6d7124a](https://github.com/gama-platform/gama/commit/5d6d7124a) - Addresses [#3437](https://github.com/gama-platform/gama/issues/3437) by calling the correct addValue() method
* [98fea8d1f](https://github.com/gama-platform/gama/commit/98fea8d1f) - Addresses [#3445](https://github.com/gama-platform/gama/issues/3445). Please test.
* [6446d4af1](https://github.com/gama-platform/gama/commit/6446d4af1) - fix [#3416](https://github.com/gama-platform/gama/issues/3416)
* [d2e5bcdf5](https://github.com/gama-platform/gama/commit/d2e5bcdf5) - Addresses [#3451](https://github.com/gama-platform/gama/issues/3451). Please test with various displays and zooms
* [d20571eeb](https://github.com/gama-platform/gama/commit/d20571eeb) - Removes two apparently conflicting (and useless) computations
* [f8eacb6b9](https://github.com/gama-platform/gama/commit/f8eacb6b9) - ALlows to set zNear and zFar
* [b53b371b1](https://github.com/gama-platform/gama/commit/b53b371b1) - gamaserver: eliminate a double compilation of model
* [ae24c917b](https://github.com/gama-platform/gama/commit/ae24c917b) - gamaserver: separate exp_job and exp_controller
* [da7b871b7](https://github.com/gama-platform/gama/commit/da7b871b7) - gamaserver: work on reload mechanism
* [20436b7ed](https://github.com/gama-platform/gama/commit/20436b7ed) - minor improve gamaserver controller (reload)
* [ad628944a](https://github.com/gama-platform/gama/commit/ad628944a) - catch an exception closed-ring
* [e25ca501d](https://github.com/gama-platform/gama/commit/e25ca501d) - Fixes [#3450](https://github.com/gama-platform/gama/issues/3450)
* [2d3f99b71](https://github.com/gama-platform/gama/commit/2d3f99b71) - Fix warning flags in library models
* [a5bc324c1](https://github.com/gama-platform/gama/commit/a5bc324c1) - fix network test
* [0ef07caba](https://github.com/gama-platform/gama/commit/0ef07caba) - fix network test
* [122cf4c03](https://github.com/gama-platform/gama/commit/122cf4c03) - fetch meesage from network when it come
* [019af9afc](https://github.com/gama-platform/gama/commit/019af9afc) - Fixing shortcut icon issue
* [0bad673c8](https://github.com/gama-platform/gama/commit/0bad673c8) - fix [#3432](https://github.com/gama-platform/gama/issues/3432) by finish the implementation of websocket in GAML
* [3978b58cd](https://github.com/gama-platform/gama/commit/3978b58cd) - Moves all mouse/world coordinates and ROI computation to CameraHelper
* [7078362ef](https://github.com/gama-platform/gama/commit/7078362ef) - Avoids a NPE when layouting displays
* [6d320ebaf](https://github.com/gama-platform/gama/commit/6d320ebaf) - Fixes [#3441](https://github.com/gama-platform/gama/issues/3441) by reinstalling a line suppressed by mistake
* [ee3f8d3f3](https://github.com/gama-platform/gama/commit/ee3f8d3f3) - Prevents an NPE when the experiment closes in batch
* [f5ea626ec](https://github.com/gama-platform/gama/commit/f5ea626ec) - Add 8bits icons
* [f1e81514c](https://github.com/gama-platform/gama/commit/f1e81514c) - Adds the possibility to know if the screen is HiDPI or not.
* [178ef48b4](https://github.com/gama-platform/gama/commit/178ef48b4) - fix for [#3439](https://github.com/gama-platform/gama/issues/3439)
* [edfea3dfc](https://github.com/gama-platform/gama/commit/edfea3dfc) - fix for [#3440](https://github.com/gama-platform/gama/issues/3440)
* [48a59ac28](https://github.com/gama-platform/gama/commit/48a59ac28) - Prevents a threading error when setting preferences
* [0865478b8](https://github.com/gama-platform/gama/commit/0865478b8) - Error fixed in the `tell` action.
* [b979fec0f](https://github.com/gama-platform/gama/commit/b979fec0f) - Reenables the visible / transparency facets for charts
* [0e570571f](https://github.com/gama-platform/gama/commit/0e570571f) - Allows to redefine built-in actions in 'model'
* [5f8526bcf](https://github.com/gama-platform/gama/commit/5f8526bcf) - Fixes the arg ('message') that prevents from redefining the primitive
* [667229534](https://github.com/gama-platform/gama/commit/667229534) - Unlocks the coordinates in [#mouse_move](https://github.com/gama-platform/gama/issues/mouse_move) events
* [50b0cf156](https://github.com/gama-platform/gama/commit/50b0cf156) - Addition of the 'capitalize' operator on strings
* [6c67eb3de](https://github.com/gama-platform/gama/commit/6c67eb3de) - Various enhancements and bugfixes
* [e609f674c](https://github.com/gama-platform/gama/commit/e609f674c) - Add a simple operator to play a sound
* [5fc235b52](https://github.com/gama-platform/gama/commit/5fc235b52) - Fixes an issue where all displays would be synchronized by default
* [cae14bd9b](https://github.com/gama-platform/gama/commit/cae14bd9b) - [MVN] Bump Wagon from 2.12 to 3.5.1 Should fix deploy silent timeout error when SCP May break on future v4 as SCP is now deprecated by Apache Maven...
* [bc37007a5](https://github.com/gama-platform/gama/commit/bc37007a5) - Reduces the flickering introduced on Windows by the last commit
* [24b29d753](https://github.com/gama-platform/gama/commit/24b29d753) - Fixes [#3338](https://github.com/gama-platform/gama/issues/3338) by implementing a new way to display experiments in editors
* [722092ff6](https://github.com/gama-platform/gama/commit/722092ff6) - local maven build on m1 in 20s
* [e5d00a5b7](https://github.com/gama-platform/gama/commit/e5d00a5b7) - reactivate multithread tcp server in network plugin
* [6325dfd83](https://github.com/gama-platform/gama/commit/6325dfd83) - for [#3430](https://github.com/gama-platform/gama/issues/3430) : add sender in raw message
* [063344750](https://github.com/gama-platform/gama/commit/063344750) - Improves the doc of IGamaConverter
* [d807dfff5](https://github.com/gama-platform/gama/commit/d807dfff5) - Further refactoring of the Converter hierarchy in serialize
* [2d7f1f255](https://github.com/gama-platform/gama/commit/2d7f1f255) - Tries to address [#3423](https://github.com/gama-platform/gama/issues/3423) by refreshing the Windows icon
* [1a69ef09a](https://github.com/gama-platform/gama/commit/1a69ef09a) - Provides a possible solution to [#3428](https://github.com/gama-platform/gama/issues/3428). **NEEDS TO BE TESTED**
* [8a4790cea](https://github.com/gama-platform/gama/commit/8a4790cea) - Preliminary refactoring of the Converter hierarchy ([#3428](https://github.com/gama-platform/gama/issues/3428)). PLEASE TEST
* [a35351fdb](https://github.com/gama-platform/gama/commit/a35351fdb) - Adds two missing icons.
* [dbf66719d](https://github.com/gama-platform/gama/commit/dbf66719d) - Fixes [#3434](https://github.com/gama-platform/gama/issues/3434) by implementing vivid colors and a larger gutter for markers
* [8ac5b1b4d](https://github.com/gama-platform/gama/commit/8ac5b1b4d) - Fixes [#3426](https://github.com/gama-platform/gama/issues/3426) on Linux (already fixed on macOS)
* [15688bf3b](https://github.com/gama-platform/gama/commit/15688bf3b) - Fixes a problem with the upscaling of java2D displays on HiDPI Windows
* [816b04961](https://github.com/gama-platform/gama/commit/816b04961) - Workaround a blocking problem on Windows with 2+ java2D displays
* [939fac5b5](https://github.com/gama-platform/gama/commit/939fac5b5) - refix for [#3418](https://github.com/gama-platform/gama/issues/3418): messagebox's identifier is null as raw message from outside of gama is not wellformed-gamamessage, so to avoid, push that raw message to ALL channel
* [e0ad73eb9](https://github.com/gama-platform/gama/commit/e0ad73eb9) - Update windows_installer_script.iss
* [a1b33f17a](https://github.com/gama-platform/gama/commit/a1b33f17a) - Restricts the "reparenting" trick to macOS
* [b9db7c7ab](https://github.com/gama-platform/gama/commit/b9db7c7ab) - Fixes a rare case of interthread blocking on Windows
* [39a26a0b0](https://github.com/gama-platform/gama/commit/39a26a0b0) - Fixes more problems and glitches on macOS.
* [13f006aec](https://github.com/gama-platform/gama/commit/13f006aec) - Improves both sync & autosave (crash on macOS)
* [f8674fa4e](https://github.com/gama-platform/gama/commit/f8674fa4e) - Fixing [#3422](https://github.com/gama-platform/gama/issues/3422) + changing default install directory to 64 bits Program Files
* [5ae988cf9](https://github.com/gama-platform/gama/commit/5ae988cf9) - fix [#3431](https://github.com/gama-platform/gama/issues/3431)
* [ed19d985c](https://github.com/gama-platform/gama/commit/ed19d985c) - Modernizes a bit the Event Layer model
* [ece98c502](https://github.com/gama-platform/gama/commit/ece98c502) - Addresses [#3426](https://github.com/gama-platform/gama/issues/3426) for macOS (working).
* [414cb3c88](https://github.com/gama-platform/gama/commit/414cb3c88) - Simplifies the management of display synchronization
* [7f145326b](https://github.com/gama-platform/gama/commit/7f145326b) - Enables to control synchronization of experiments from the GUI
* [2a7ed08ca](https://github.com/gama-platform/gama/commit/2a7ed08ca) - Adds possibilities to parameters:
* [2cce9edfd](https://github.com/gama-platform/gama/commit/2cce9edfd) - Remove the public transport skill (linked to ESCAPE) from GAMA
* [aff310769](https://github.com/gama-platform/gama/commit/aff310769) - add the possibility to remove the "Agent says" from the tell action.
* [d3cbe8cd6](https://github.com/gama-platform/gama/commit/d3cbe8cd6) - [SEARCH] Change inbuilt URL search Make it compatible with new search page with Algolia with commit gama-platform/gama-platform.github.io/commit/15efbe199960c906414240976346fd5373acd09d
* [6251ab01e](https://github.com/gama-platform/gama/commit/6251ab01e) - Fixes quitting the application impossible with displays open.
* [6def566aa](https://github.com/gama-platform/gama/commit/6def566aa) - Generalizes the drawing within the SWT thread
* [bcb8bd4de](https://github.com/gama-platform/gama/commit/bcb8bd4de) - Fixes two problems of fullscreen views. Adds debug info.
* [a2701127c](https://github.com/gama-platform/gama/commit/a2701127c) - Removing some old DEBUG infos
* [46788bed9](https://github.com/gama-platform/gama/commit/46788bed9) - Continues fixing glitches on the new displays architecture.
* [b386cdc60](https://github.com/gama-platform/gama/commit/b386cdc60) - Continues fixing small problems on displays (esp. in macOS)
* [36c2695be](https://github.com/gama-platform/gama/commit/36c2695be) - fix [#3427](https://github.com/gama-platform/gama/issues/3427)
* [2cb5b95fe](https://github.com/gama-platform/gama/commit/2cb5b95fe) - fixes an error with roadskill
* [f2618e4c9](https://github.com/gama-platform/gama/commit/f2618e4c9) - Two macOS problems solved
* [9341e74c4](https://github.com/gama-platform/gama/commit/9341e74c4) - Changes for the displays
* [cb23c9213](https://github.com/gama-platform/gama/commit/cb23c9213) - Update GIS Data with .prj file
* [bd82c528e](https://github.com/gama-platform/gama/commit/bd82c528e) - minor clean irit.database
* [a2114b807](https://github.com/gama-platform/gama/commit/a2114b807) - raw message for tcp server
* [bbd38c85b](https://github.com/gama-platform/gama/commit/bbd38c85b) - [Headless Batch] Doesn't encode URI - Related [#3417](https://github.com/gama-platform/gama/issues/3417)
* [7f5f1a5a8](https://github.com/gama-platform/gama/commit/7f5f1a5a8) - fixes [#3419](https://github.com/gama-platform/gama/issues/3419)
* [a505ed678](https://github.com/gama-platform/gama/commit/a505ed678) - gamalistener add param when reload, add crs in output
* [017238a1e](https://github.com/gama-platform/gama/commit/017238a1e) - add a test in the driving skill to avoid an error
* [3d39a5390](https://github.com/gama-platform/gama/commit/3d39a5390) - Fix bat headless script [#3393](https://github.com/gama-platform/gama/issues/3393)
* [0d5cae104](https://github.com/gama-platform/gama/commit/0d5cae104) - [HEADLESS] Remove '-write-xmi' from help message Don't know how to use it, what it is for, nor anything
* [a40087a78](https://github.com/gama-platform/gama/commit/a40087a78) - [REALEASE] Update predatorPrey xml sample More coherent with new documentation
* [4b5a826e9](https://github.com/gama-platform/gama/commit/4b5a826e9) - [HEADLESS] Make wrapper executable file Remove the need to launch it with 'bash ./gama-headless.sh'
* [4b98046fd](https://github.com/gama-platform/gama/commit/4b98046fd) - Remove preferences about spacialite in the preferences model
* [ff3b41127](https://github.com/gama-platform/gama/commit/ff3b41127) - Clean database code
* [44accb3e6](https://github.com/gama-platform/gama/commit/44accb3e6) - remove MySQL connector lib from  build.properties  as it  is not used anymore
* [0ecdf213e](https://github.com/gama-platform/gama/commit/0ecdf213e) - Remove the "support" of spatialite... sqlite is kept,  but  not its spatial component
* [26fc422c2](https://github.com/gama-platform/gama/commit/26fc422c2) - Refactor of  the databases : rely on Geotools for MySQL and POSTGRES/POSTGIS connection - remove the external library for mysql
* [4a0bd1ce9](https://github.com/gama-platform/gama/commit/4a0bd1ce9) - [JDK] Move release M1 on new JDK 17.0.3-7 LTS Same as every other release
* [c76d955db](https://github.com/gama-platform/gama/commit/c76d955db) - gamalistener some minorr cleanup
* [0fea79018](https://github.com/gama-platform/gama/commit/0fea79018) - Fixes a type problem on `all_indexes_of`
* [4d3af63e2](https://github.com/gama-platform/gama/commit/4d3af63e2) - [DOC] Rename exhaustive index md filename ci docs
* [3c1af2dc9](https://github.com/gama-platform/gama/commit/3c1af2dc9) - gamalistener: add params when launch, interactive mode
* [5ad72a9e6](https://github.com/gama-platform/gama/commit/5ad72a9e6) - Simple changes for debugging and improving toolbar behavior
* [365cc80ab](https://github.com/gama-platform/gama/commit/365cc80ab) - [DOC] Generate doc every Saturday midnight
* [3422b50da](https://github.com/gama-platform/gama/commit/3422b50da) - gamalistener: add reload, paramset
* [c15417eee](https://github.com/gama-platform/gama/commit/c15417eee) - update databasr project
* [2c8ec9cb0](https://github.com/gama-platform/gama/commit/2c8ec9cb0) - Update Databases : remove Oracle  and SQL Server support from GAMA core The support has been moved in a dedicated experimental plugin
* [c6d8366b1](https://github.com/gama-platform/gama/commit/c6d8366b1) - update tree and season toy model
* [ad7ff429d](https://github.com/gama-platform/gama/commit/ad7ff429d) - real fix for [#3407](https://github.com/gama-platform/gama/issues/3407) and some other toy comodel which has myself computation issue in creation of micro experiment
* [a6dba9fc3](https://github.com/gama-platform/gama/commit/a6dba9fc3) - Fixes an incorrect snapshot operation in opengl
* [f6aae1234](https://github.com/gama-platform/gama/commit/f6aae1234) - fix [#3413](https://github.com/gama-platform/gama/issues/3413)
* [a602503c2](https://github.com/gama-platform/gama/commit/a602503c2) - Removes some useless preferences + improves slider presentation
* [7cfc8a08e](https://github.com/gama-platform/gama/commit/7cfc8a08e) - Fixes [#3411](https://github.com/gama-platform/gama/issues/3411).
* [db74a08ba](https://github.com/gama-platform/gama/commit/db74a08ba) - update database model for Postresql/postgis
* [7fcbb1562](https://github.com/gama-platform/gama/commit/7fcbb1562) - [HEADLESS] Fix batch simulations not starting Link to 1eeb4495690e10eb57b07643fb1fa601eae870df - HeadlessExperimentController.java
* [0a7366954](https://github.com/gama-platform/gama/commit/0a7366954) - [HEADLESS] Finish fix [#3376](https://github.com/gama-platform/gama/issues/3376) Link to 0b00905a9317ac03f68a1839e04762d3a9138f54
* [1eeb44956](https://github.com/gama-platform/gama/commit/1eeb44956) - Prevents problems in non-NEWT Windows
* [46c311354](https://github.com/gama-platform/gama/commit/46c311354) - Repair the  connection with MYSQL
* [f61b9c37f](https://github.com/gama-platform/gama/commit/f61b9c37f) - Follow up on [#3376](https://github.com/gama-platform/gama/issues/3376)
* [577dfb5c0](https://github.com/gama-platform/gama/commit/577dfb5c0) - Added example for Stochastic Differential Equations
* [0b00905a9](https://github.com/gama-platform/gama/commit/0b00905a9) - Addresses [#3376](https://github.com/gama-platform/gama/issues/3376). Please test !
* [15960462d](https://github.com/gama-platform/gama/commit/15960462d) - Add dynamic: true to camera in order that it can be moved from  process
* [bcffa2910](https://github.com/gama-platform/gama/commit/bcffa2910) - Update Comodel Example (Populations Mutated).gaml
* [b3d7d12cb](https://github.com/gama-platform/gama/commit/b3d7d12cb) - Update TestWebAddress.gaml
* [1aac29cf4](https://github.com/gama-platform/gama/commit/1aac29cf4) - fixing broken is_reachable + model
* [d6d8646c8](https://github.com/gama-platform/gama/commit/d6d8646c8) - Fixes [#3392](https://github.com/gama-platform/gama/issues/3392) by adding a small delay to static layers
* [4291b6b52](https://github.com/gama-platform/gama/commit/4291b6b52) - Update  doc of the  Rules architecture
* [0a9c772f6](https://github.com/gama-platform/gama/commit/0a9c772f6) - updated ODE library models
* [1c8d6d008](https://github.com/gama-platform/gama/commit/1c8d6d008) - Improves the TextDisplayer for parameters. Adds a new splash screen.
* [02602bd36](https://github.com/gama-platform/gama/commit/02602bd36) - fixing [#3379](https://github.com/gama-platform/gama/issues/3379)
* [dac13ed7e](https://github.com/gama-platform/gama/commit/dac13ed7e) - Fix [#3410](https://github.com/gama-platform/gama/issues/3410)
* [43c47995e](https://github.com/gama-platform/gama/commit/43c47995e) - [FIX] Remove need of removed HTML page for Headless
* [aabf346c7](https://github.com/gama-platform/gama/commit/aabf346c7) - for [#3410](https://github.com/gama-platform/gama/issues/3410)
* [478c5fe97](https://github.com/gama-platform/gama/commit/478c5fe97) - Update  doc and  processor to display some missing statements: address issue  [#92](https://github.com/gama-platform/gama/issues/92) of the website
* [e02fb9a7c](https://github.com/gama-platform/gama/commit/e02fb9a7c) - Fixes [#3400](https://github.com/gama-platform/gama/issues/3400) by introducing the new 'text' statement in parameters
* [34ec62fc6](https://github.com/gama-platform/gama/commit/34ec62fc6) - for [#3410](https://github.com/gama-platform/gama/issues/3410)
* [306251231](https://github.com/gama-platform/gama/commit/306251231) - Remove client server code from GAMA source (now in
* [b9f590c02](https://github.com/gama-platform/gama/commit/b9f590c02) - clean data of Buildings of Montpellier
* [df186ccc7](https://github.com/gama-platform/gama/commit/df186ccc7) - typos in library models
* [8b0489e05](https://github.com/gama-platform/gama/commit/8b0489e05) - enables to define the maximal y value for radar chart (chart.... y_range: 100) - related to: [#3408](https://github.com/gama-platform/gama/issues/3408)
* [927cacde1](https://github.com/gama-platform/gama/commit/927cacde1) - fix [#3407](https://github.com/gama-platform/gama/issues/3407) , change error meesage of unavailable display type to warning
* [9b7d99b0f](https://github.com/gama-platform/gama/commit/9b7d99b0f) - Fix [#3403](https://github.com/gama-platform/gama/issues/3403) by initializing the torus in the Field DiffusionContext
* [657b9648d](https://github.com/gama-platform/gama/commit/657b9648d) - Follow up to the last commit
* [b92aef002](https://github.com/gama-platform/gama/commit/b92aef002) - Moves GamaObjFile to core (from opengl)
* [3023f3eb9](https://github.com/gama-platform/gama/commit/3023f3eb9) - Fixed headless wrapper again
* [e8132d269](https://github.com/gama-platform/gama/commit/e8132d269) - Add a new operator (and model) to test the reachability of a web address
* [071a2fd0e](https://github.com/gama-platform/gama/commit/071a2fd0e) - Fixing headless wrapper for windows without JDK
* [583877ca5](https://github.com/gama-platform/gama/commit/583877ca5) - improve the visual aspect of model Ant foraging in charts
* [a5409dda7](https://github.com/gama-platform/gama/commit/a5409dda7) - Minor visual change and setting of camera for Toy Model library
* [f8a3dce85](https://github.com/gama-platform/gama/commit/f8a3dce85) - Updater Jsoner for colors
* [8c3623108](https://github.com/gama-platform/gama/commit/8c3623108) - Fixes [#3404](https://github.com/gama-platform/gama/issues/3404) by using 'invokeLater' rather than 'invokeAndWait' in AWT
* [7a70ab9fa](https://github.com/gama-platform/gama/commit/7a70ab9fa) - Add a link between core and serialize to use xstream to Jsonify some objects
* [96d937f1c](https://github.com/gama-platform/gama/commit/96d937f1c) - MInor visuale change
* [c570b227d](https://github.com/gama-platform/gama/commit/c570b227d) - fix [#3402](https://github.com/gama-platform/gama/issues/3402)
* [a374890ca](https://github.com/gama-platform/gama/commit/a374890ca) - [DOC] Fix html tag for documentation ci docs
* [960332aa5](https://github.com/gama-platform/gama/commit/960332aa5) - update mapquest appkey
* [16b998ef6](https://github.com/gama-platform/gama/commit/16b998ef6) - Update l-tri light
* [04c966784](https://github.com/gama-platform/gama/commit/04c966784) - fixes the path to the file used for the download data model
* [f9d8fdaf1](https://github.com/gama-platform/gama/commit/f9d8fdaf1) - improve the visual aspect of OBj file loading model (size of the world)
* [da7efad7f](https://github.com/gama-platform/gama/commit/da7efad7f) - Follow-up previous commit
* [c2cd82f6d](https://github.com/gama-platform/gama/commit/c2cd82f6d) - Fixes [#3399](https://github.com/gama-platform/gama/issues/3399).
* [1a1440f40](https://github.com/gama-platform/gama/commit/1a1440f40) - Fixes [#3397](https://github.com/gama-platform/gama/issues/3397). Fixes [#3391](https://github.com/gama-platform/gama/issues/3391).
* [dcc3bf6af](https://github.com/gama-platform/gama/commit/dcc3bf6af) - [MAC SIGN] Clear *.tmp jar files - Fix [#3377](https://github.com/gama-platform/gama/issues/3377) v2 ci release
* [c8fac62a0](https://github.com/gama-platform/gama/commit/c8fac62a0) - [MAC SIGN] Clear *.tmp jar files - Fix [#3377](https://github.com/gama-platform/gama/issues/3377) ci release
* [0a140cdf1](https://github.com/gama-platform/gama/commit/0a140cdf1) - updated ODE test models
* [c73edd053](https://github.com/gama-platform/gama/commit/c73edd053) - Add lib in the META-INF for JSON export
* [b0470d18a](https://github.com/gama-platform/gama/commit/b0470d18a) - Update Serializer to add the possibility to export into JSON
* [221dd3a3d](https://github.com/gama-platform/gama/commit/221dd3a3d) - [GEN*] Clean javadoc Change from bad HTML to full MarkDown
* [3797afd1c](https://github.com/gama-platform/gama/commit/3797afd1c) - Fix Incremental Model lightning
* [42da666f8](https://github.com/gama-platform/gama/commit/42da666f8) - Prevents native physics models to hang on quitting on macOS and Linux
* [4a43bc61d](https://github.com/gama-platform/gama/commit/4a43bc61d) - Remove one of the Websocket used to get the simulation output
* [e99eb13e2](https://github.com/gama-platform/gama/commit/e99eb13e2) - Fixes [#3389](https://github.com/gama-platform/gama/issues/3389).
* [44f2476c3](https://github.com/gama-platform/gama/commit/44f2476c3) - Fixes [#3388](https://github.com/gama-platform/gama/issues/3388)
* [dd2504b18](https://github.com/gama-platform/gama/commit/dd2504b18) - Modified ODE models
* [ab92bc74f](https://github.com/gama-platform/gama/commit/ab92bc74f) - remove the parallel computation in the hydrological model (issue [#3380](https://github.com/gama-platform/gama/issues/3380))
* [0cafd2c08](https://github.com/gama-platform/gama/commit/0cafd2c08) - Fixes [#3346](https://github.com/gama-platform/gama/issues/3346) -- but not the "frontmost display" part.
* [37fe21e21](https://github.com/gama-platform/gama/commit/37fe21e21) - Fixes [#3386](https://github.com/gama-platform/gama/issues/3386) by removing the "classical" built-in equations
* [f243a1092](https://github.com/gama-platform/gama/commit/f243a1092) - fix [#3387](https://github.com/gama-platform/gama/issues/3387)
* [715569f7a](https://github.com/gama-platform/gama/commit/715569f7a) - Fixes [#3385](https://github.com/gama-platform/gama/issues/3385) (keeping a cache of the built-in doc)
* [c7047abef](https://github.com/gama-platform/gama/commit/c7047abef) - Documentation fixing [#3002](https://github.com/gama-platform/gama/issues/3002)
* [9d5b9aee6](https://github.com/gama-platform/gama/commit/9d5b9aee6) - Fixing Table Of Content  (https://github.com/gama-platform/gama/wiki/BuiltInArchitectures)
* [dd0d054b1](https://github.com/gama-platform/gama/commit/dd0d054b1) - [#3384](https://github.com/gama-platform/gama/issues/3384) missing file, sorry benoit
* [af94d59e2](https://github.com/gama-platform/gama/commit/af94d59e2) - [#3384](https://github.com/gama-platform/gama/issues/3384) please test
* [834b9c5d5](https://github.com/gama-platform/gama/commit/834b9c5d5) - Documentation fixing [#3002](https://github.com/gama-platform/gama/issues/3002)
* [bbba98d88](https://github.com/gama-platform/gama/commit/bbba98d88) - [CLEAN] Remove unsused package
* [6c365bf68](https://github.com/gama-platform/gama/commit/6c365bf68) - Improve the visual aspect of pedestrian models
* [77cc9e6ef](https://github.com/gama-platform/gama/commit/77cc9e6ef) - improve visual aspect of genstar example model
* [e24264186](https://github.com/gama-platform/gama/commit/e24264186) - Suppresses some harmless warnings.
* [27d562bed](https://github.com/gama-platform/gama/commit/27d562bed) - Add a simple example of usage of the driving skill
* [8c0ba94ad](https://github.com/gama-platform/gama/commit/8c0ba94ad) - Hides some very little used preferences from the prefs view
* [8680a1822](https://github.com/gama-platform/gama/commit/8680a1822) - Fixes [#3383](https://github.com/gama-platform/gama/issues/3383)
* [2eff8d5b3](https://github.com/gama-platform/gama/commit/2eff8d5b3) - Remove rotation in ants
* [74d1aaf04](https://github.com/gama-platform/gama/commit/74d1aaf04) - Fixes [#3365](https://github.com/gama-platform/gama/issues/3365).
* [11b2a5f3d](https://github.com/gama-platform/gama/commit/11b2a5f3d) - MapBox v1.0 Proof of concept
* [89a1811b9](https://github.com/gama-platform/gama/commit/89a1811b9) - Remove RFile and the RCaller lib from GAMA The access to R is delegated to the external plugin (cF. experimental)
* [cdb2394eb](https://github.com/gama-platform/gama/commit/cdb2394eb) - Reorganizes the display views:
* [8d5a571dc](https://github.com/gama-platform/gama/commit/8d5a571dc) - Update doc / processor to generate pdf
* [c34e95e64](https://github.com/gama-platform/gama/commit/c34e95e64) - MapBox Client WIP (Code cleaning)
* [3f4aa1e10](https://github.com/gama-platform/gama/commit/3f4aa1e10) - gama listener launch experiment without parameter input from xml of headless
* [a15a507ad](https://github.com/gama-platform/gama/commit/a15a507ad) - Improves the handling of NEWT Windows when going fullscreen
* [e2585a287](https://github.com/gama-platform/gama/commit/e2585a287) - New feature : capability  to send HTTP request (e.g. to  Web service)
* [14dee4ea6](https://github.com/gama-platform/gama/commit/14dee4ea6) - Addresses the continuation of [#3337](https://github.com/gama-platform/gama/issues/3337)
* [ac91e928a](https://github.com/gama-platform/gama/commit/ac91e928a) - fixes data for traffic tutorial
* [2b46fa03e](https://github.com/gama-platform/gama/commit/2b46fa03e) - update of the processor to manage  better some exotic data type returned by  operators
* [f2a9baf4c](https://github.com/gama-platform/gama/commit/f2a9baf4c) - clean gis data of road traffic tuto
* [30f266ef1](https://github.com/gama-platform/gama/commit/30f266ef1) - Working on GAMAWeb Client (WIP)
* [4ddf06ceb](https://github.com/gama-platform/gama/commit/4ddf06ceb) - Documenting [#3342](https://github.com/gama-platform/gama/issues/3342)
* [7d50289d7](https://github.com/gama-platform/gama/commit/7d50289d7) - fixes a problem with pie chart and background color
* [3621175a2](https://github.com/gama-platform/gama/commit/3621175a2) - complement for [#2984](https://github.com/gama-platform/gama/issues/2984)
* [9fd1124ca](https://github.com/gama-platform/gama/commit/9fd1124ca) - Fixes [#2984](https://github.com/gama-platform/gama/issues/2984).
* [cbe2ec283](https://github.com/gama-platform/gama/commit/cbe2ec283) - Fixes [#3338](https://github.com/gama-platform/gama/issues/3338). Better display of editor buttons on Windows
* [93ccdf7b6](https://github.com/gama-platform/gama/commit/93ccdf7b6) - Adds native Apple Silicon launcher
* [22c941cbb](https://github.com/gama-platform/gama/commit/22c941cbb) - Adresses [#3337](https://github.com/gama-platform/gama/issues/3337), [#3353](https://github.com/gama-platform/gama/issues/3353), [#3358](https://github.com/gama-platform/gama/issues/3358). Please test and close issues if ok
* [dad367de1](https://github.com/gama-platform/gama/commit/dad367de1) - [HEADLESS] More permissive JDK check Was very strict on the name format, but it can create some issues like for AlpineLinux which is used as based for GAMA Dockers ci release
* [7a3eee23a](https://github.com/gama-platform/gama/commit/7a3eee23a) - add more possibilities (and examples) for pie charts (related to issue [#3343](https://github.com/gama-platform/gama/issues/3343))
* [ecb0b0c98](https://github.com/gama-platform/gama/commit/ecb0b0c98) - address [#3372](https://github.com/gama-platform/gama/issues/3372)
* [059fddae3](https://github.com/gama-platform/gama/commit/059fddae3) - [LIN] Apply workaround and fix [#3373](https://github.com/gama-platform/gama/issues/3373)
* [d581b4e9c](https://github.com/gama-platform/gama/commit/d581b4e9c) - Fixed headless wrapper for windows [#3367](https://github.com/gama-platform/gama/issues/3367)
* [9cf7ecac4](https://github.com/gama-platform/gama/commit/9cf7ecac4) - [GHA JDK] Remove jdk check on gama-headless.sh w/ JDK build
* [2f23142be](https://github.com/gama-platform/gama/commit/2f23142be) - Fix for [#3371](https://github.com/gama-platform/gama/issues/3371)
* [bd8dc664f](https://github.com/gama-platform/gama/commit/bd8dc664f) - fixes [#3342](https://github.com/gama-platform/gama/issues/3342) for opengl
* [0af9ed4c3](https://github.com/gama-platform/gama/commit/0af9ed4c3) - Fixes [#3370](https://github.com/gama-platform/gama/issues/3370) by setting a default workspace name
* [cb38badf5](https://github.com/gama-platform/gama/commit/cb38badf5) - Working on GamaWeb HelloWorld
* [c86d2a6e1](https://github.com/gama-platform/gama/commit/c86d2a6e1) - Update Copyright year in Info.plist
* [f49e3680e](https://github.com/gama-platform/gama/commit/f49e3680e) - More trials to make GLCanvas and NEWTCanvas coexist...
* [baabbd002](https://github.com/gama-platform/gama/commit/baabbd002) - updated file operators and examples
* [ee2732065](https://github.com/gama-platform/gama/commit/ee2732065) - fixes [#3355](https://github.com/gama-platform/gama/issues/3355): keep the order of the experiments in a file
* [c3a8f544c](https://github.com/gama-platform/gama/commit/c3a8f544c) - should fix issue [#102](https://github.com/gama-platform/gama/issues/102) (of the documentation) : improve the paring of files constructors to avoid displaying empty example block
* [29219efd1](https://github.com/gama-platform/gama/commit/29219efd1) - updated documentation for copy/rename
* [eeb3d7f9f](https://github.com/gama-platform/gama/commit/eeb3d7f9f) - Reinstiates the -Duse_native_opengl_window flag (false by default)
* [acda6dbe1](https://github.com/gama-platform/gama/commit/acda6dbe1) - complement for [#3366](https://github.com/gama-platform/gama/issues/3366)
* [dd33b001e](https://github.com/gama-platform/gama/commit/dd33b001e) - Fix the restoration of simulations from files
* [6e78ecd57](https://github.com/gama-platform/gama/commit/6e78ecd57) - Address  issue  [#90](https://github.com/gama-platform/gama/issues/90) of the GAMA  website: generation of the documentation of skills' actions
* [456b96840](https://github.com/gama-platform/gama/commit/456b96840) - add a warning for the projection of grids (related to issue [#3345](https://github.com/gama-platform/gama/issues/3345))
* [313ae572b](https://github.com/gama-platform/gama/commit/313ae572b) - Fixes [#3366](https://github.com/gama-platform/gama/issues/3366) by providing a correct copy of function calls
* [0b3ab4333](https://github.com/gama-platform/gama/commit/0b3ab4333) - [HEAD] Port ummisco.gama.product wrapper to w/jdk version + Check JDK version + catch -write-xmi option + Update copyright year everywhere
* [0f456db01](https://github.com/gama-platform/gama/commit/0f456db01) - fixes [#3357](https://github.com/gama-platform/gama/issues/3357) - propose a rename_file and a copy_file operators
* [56fc5c3ea](https://github.com/gama-platform/gama/commit/56fc5c3ea) - Fix previous revert
* [9df63faaf](https://github.com/gama-platform/gama/commit/9df63faaf) - Revert d4750ea51
* [2aa74390e](https://github.com/gama-platform/gama/commit/2aa74390e) - Fixing issue [#3288](https://github.com/gama-platform/gama/issues/3288)
* [d4750ea51](https://github.com/gama-platform/gama/commit/d4750ea51) - [GHA RELEASE] Add format for ArchLinux based ci release
* [67dd3df30](https://github.com/gama-platform/gama/commit/67dd3df30) - [1.8.1] Cherrypick new ISSUE_TEMPLATE files
* [b47e22bd9](https://github.com/gama-platform/gama/commit/b47e22bd9) - gamalistener, try with json format standardized
* [05324c17c](https://github.com/gama-platform/gama/commit/05324c17c) - [GHA DEB] Fix switching java version Do for Debian installer test job ci release
* [98eaa00be](https://github.com/gama-platform/gama/commit/98eaa00be) - [GHA DEB TEST] Update Java Env before running test ci release
* [d3da9813f](https://github.com/gama-platform/gama/commit/d3da9813f) - [HEADLESS] Add catch if not running JDK 17
* [77638d097](https://github.com/gama-platform/gama/commit/77638d097) - [GHA DEB] Fix fix path in headless helper for jdk build v2 Forgot to remove previous command which was to fix... 🙈 ci release
* [40099a5f8](https://github.com/gama-platform/gama/commit/40099a5f8) - Update TcpSkill.java
* [ed975e4e4](https://github.com/gama-platform/gama/commit/ed975e4e4) - [GHA DEB] Fix fix path in headless helper for jdk build Set full path for the JDK embedded binary ci release
* [990650117](https://github.com/gama-platform/gama/commit/990650117) - fixing typos and error messages in tcp skill
* [4fcef7daa](https://github.com/gama-platform/gama/commit/4fcef7daa) - [GHA DEB] Fix path relative path in headless helper We know where GAMA is install, so we can hard-code it and limit future problem ci release
* [923f51b9e](https://github.com/gama-platform/gama/commit/923f51b9e) - [GHA DEB] Explicit update apt database Prevent current error downloading inexisting package ci release
* [fd1ea5832](https://github.com/gama-platform/gama/commit/fd1ea5832) - [GHA DEB] Apply previous commit for w/ JDK on the fly ci release
* [fe6782a2d](https://github.com/gama-platform/gama/commit/fe6782a2d) - [DEB] Add Dependency and conflicts Will install JDK 17 automatically for light version and replace version w/ JDK if already present
* [4c374cab3](https://github.com/gama-platform/gama/commit/4c374cab3) - address [#3360](https://github.com/gama-platform/gama/issues/3360)
* [ccc131834](https://github.com/gama-platform/gama/commit/ccc131834) - [GHA DEB] Install local deb can't be chained in command ci release
* [4f8f307c4](https://github.com/gama-platform/gama/commit/4f8f307c4) - [DEB] Add GPL3 copyright in release ci release
* [53ac2dae5](https://github.com/gama-platform/gama/commit/53ac2dae5) - [GHA DEB] Fix test installer job
* [71b32ae57](https://github.com/gama-platform/gama/commit/71b32ae57) - [DEB] Copy icon in product Fix missing icon in drawer and task bar
* [dc7c65c22](https://github.com/gama-platform/gama/commit/dc7c65c22) - [PUB] Fix macOS loop Empty cells in array are skipped in bash, which was missing some of our builds ci release
* [b33f47921](https://github.com/gama-platform/gama/commit/b33f47921) - [GHA DEB] Fix post remove script Fix deadlock script from bad copy-paste
* [ff9fb14fe](https://github.com/gama-platform/gama/commit/ff9fb14fe) - [GHA REL] Auto-scale archive upload loop ci release
* [1b9794ff5](https://github.com/gama-platform/gama/commit/1b9794ff5) - [GHA REL] Add linux zip in gama-zip-builds artifact Last thing missing for publish script ci release
* [585f5ed38](https://github.com/gama-platform/gama/commit/585f5ed38) - [GHA REL] Fix echo var instead of command ci release
* [57835d20a](https://github.com/gama-platform/gama/commit/57835d20a) - Fix some issues on unuserialize
* [5812716cb](https://github.com/gama-platform/gama/commit/5812716cb) - Revert "[MAC SIGN] Use absolute path for source txt file"
* [167513de8](https://github.com/gama-platform/gama/commit/167513de8) - [GHA REL] Pass Github's var to bash env one ci release
* [0d9973e80](https://github.com/gama-platform/gama/commit/0d9973e80) - [MAC SIGN] Use absolute path for source txt file
* [8611c6be7](https://github.com/gama-platform/gama/commit/8611c6be7) - [GHA DEB] Change postrm file permission ci release
* [880522a9f](https://github.com/gama-platform/gama/commit/880522a9f) - [GHA MAC] Process only files flagged in pre-sign job ci release
* [b64b960ac](https://github.com/gama-platform/gama/commit/b64b960ac) - Fix color printing
* [9509a07ee](https://github.com/gama-platform/gama/commit/9509a07ee) - [DEB] Better clean-up after install Also, add 'gama-headless' in system PATH
* [22ba009bb](https://github.com/gama-platform/gama/commit/22ba009bb) - Revert "[JAR] Remove useless lib from jSerialComm"
* [36f0a1477](https://github.com/gama-platform/gama/commit/36f0a1477) - Revert "[GEOTOOLS] Clean jar file"
* [62403e287](https://github.com/gama-platform/gama/commit/62403e287) - [MAC PRE-SIGN] Prettier logs
* [a42507214](https://github.com/gama-platform/gama/commit/a42507214) - [MAC SIGN] Not deleting source file anymore ci release
* [b0f2d7d8d](https://github.com/gama-platform/gama/commit/b0f2d7d8d) - [GHA MAC] Use result file from pre-sign job ci release
* [7734ed68f](https://github.com/gama-platform/gama/commit/7734ed68f) - [GHA MAC] Add pre-signing CI step Use Linux VM to fetch list of jar to open and sign -> Done to prevent silent hanging of heavy MacOS' Github runner
* [d0d5fa9a4](https://github.com/gama-platform/gama/commit/d0d5fa9a4) - [GHA MAC] Remove IS_WITH_JDK reverse var
* [70a6f1df9](https://github.com/gama-platform/gama/commit/70a6f1df9) - restructure websocket, move to network plugin (to be a protocol beside tcp, udp) and to be able to use tcp, udp in headless listener
* [1a0a314aa](https://github.com/gama-platform/gama/commit/1a0a314aa) - [RELEASE] Add exe installer
* [97d23da34](https://github.com/gama-platform/gama/commit/97d23da34) - [JDK] Start revert 993db9eb52 Still missing aarch64 build
* [14897659c](https://github.com/gama-platform/gama/commit/14897659c) - [GHA DEB] Change permission for postinst script was bad permissions 644 (must be >=0555 and <=0775) -> Is now 0775 ci release
* [8deb4c4b6](https://github.com/gama-platform/gama/commit/8deb4c4b6) - [GHA DEB] Fix unzip path ci release
* [45c0b9cb5](https://github.com/gama-platform/gama/commit/45c0b9cb5) - [GHA DEB] Add postinst file Set permissions for freshly installed gama application ci release
* [aa9b3cff8](https://github.com/gama-platform/gama/commit/aa9b3cff8) - [GHA MAC] Un-parallelize signatures ci release
* [4e03770a9](https://github.com/gama-platform/gama/commit/4e03770a9) - [GHA MAC] Parallelize per archi Only run 2 VM at a time, 4 seems too big :( ci release
* [c0ef62ebf](https://github.com/gama-platform/gama/commit/c0ef62ebf) - [MAC SIGN] Clear some debug log
* [17b62c460](https://github.com/gama-platform/gama/commit/17b62c460) - [GHA MAC] Re-parallelize 4 signing processes Error seems to come from old Xcode application usage ci release
* [4f70217ea](https://github.com/gama-platform/gama/commit/4f70217ea) - [GHA WIN] Write sed modification in file Command was applied only in log display text, not an infile modification
* [9e5f0334f](https://github.com/gama-platform/gama/commit/9e5f0334f) - [GHA MAC] Bump runner to JDK 17 LTS
* [17729e0cc](https://github.com/gama-platform/gama/commit/17729e0cc) - [GHA MAC] Use default Xcode version Was hardcoded on 13.0 from before it turns default one ci release
* [e12e3da31](https://github.com/gama-platform/gama/commit/e12e3da31) - [GHA MAC] Signing one build at a time ci release
* [e7054f7bd](https://github.com/gama-platform/gama/commit/e7054f7bd) - [GHA WIN] Fix msi needs + Add mendatory LICENSE file + Unzip ressources + Fix input directory ci release
* [022fdc1c9](https://github.com/gama-platform/gama/commit/022fdc1c9) - [GHA MAC] Explicit shell for composite Github Action ain't smart enough to know which runner to run bash commands, so it needs to be explicited for each job step ci release
* [9bbc6662c](https://github.com/gama-platform/gama/commit/9bbc6662c) - [GHA MAC] Full checkout Less clean, but should work well ci release
* [f9a7452f5](https://github.com/gama-platform/gama/commit/f9a7452f5) - [GHA MAC] Checkout composite action first + soft parts comments ci release
* [46f4d4b48](https://github.com/gama-platform/gama/commit/46f4d4b48) - [GHA MAC] Move from matrix to composite action Will allow to more easily/prettily separate signature for 4 macOS built ci release
* [fcab28e66](https://github.com/gama-platform/gama/commit/fcab28e66) - [GHA MAC] Try to reverse list on JDK ci release
* [993db9eb5](https://github.com/gama-platform/gama/commit/993db9eb5) - [JDK] Temporary link hard-coded Temurin is releasing a new stable version, so hard code link to have script still running ci release
* [ff131d259](https://github.com/gama-platform/gama/commit/ff131d259) - [GHA MAC] Sub-parallelize mac builds Only 2 VM at the time, should prevent signature timeout ci release
* [6e88c1eab](https://github.com/gama-platform/gama/commit/6e88c1eab) - [GHA MAC] Try to reverse list only for JDK ones ci release
* [27653ff50](https://github.com/gama-platform/gama/commit/27653ff50) - [GHA MAC] Print processed file only if opened ci release
* [b499af34f](https://github.com/gama-platform/gama/commit/b499af34f) - [GHA MAC] Add delay between each mac VM + keep reverse list only for JDK ones   -> Try to reduce submission concurrency ci release
* [ed64a99ba](https://github.com/gama-platform/gama/commit/ed64a99ba) - [JAR] Remove useless lib from jSerialComm ci release
* [3bfbb74b9](https://github.com/gama-platform/gama/commit/3bfbb74b9) - [GHA MAC] Apply job delay for JDK signing ci release
* [1dbe17012](https://github.com/gama-platform/gama/commit/1dbe17012) - Adding windows inno-setup script + icon
* [f7abf5568](https://github.com/gama-platform/gama/commit/f7abf5568) - [GHA MAC] Replace missing tac command ci release
* [bcf391e06](https://github.com/gama-platform/gama/commit/bcf391e06) - [GEOTOOLS] Clean jar file Remove useless native lib like for DragonBSD May help fix signature script for MacOS
* [64f67d8cd](https://github.com/gama-platform/gama/commit/64f67d8cd) - [GHA MAC] Try to de-parallelize macos jobs ci release
* [06707de9d](https://github.com/gama-platform/gama/commit/06707de9d) - [GHA MAC] Add debug information while signing ci release
* [f6aaae916](https://github.com/gama-platform/gama/commit/f6aaae916) - [GHA DEB] Fix debian package preparation Forgot to change zip file name to process
* [43232545a](https://github.com/gama-platform/gama/commit/43232545a) - [GHA MAC] Try to fix macOS hanging Send text console message every 25 seconds to not have job timeouted ci release
* [b123b2b45](https://github.com/gama-platform/gama/commit/b123b2b45) - Revert 3ebee6152 - Can't use self hosted MacOS runner
* [4580e65a2](https://github.com/gama-platform/gama/commit/4580e65a2) - [PUBLISH] Refactor renaming loop ci release
* [783111a78](https://github.com/gama-platform/gama/commit/783111a78) - [GHA DOC] Disable latest commit message trigger Use only workflow ones to trigger doc generation Prevent re-trigger release or else
* [2e117b691](https://github.com/gama-platform/gama/commit/2e117b691) - [GHA DEB] Fix filename for post-package build check ci release
* [8b8e56260](https://github.com/gama-platform/gama/commit/8b8e56260) - [DEB] Fix wrong copy-paste ci release
* [91462c461](https://github.com/gama-platform/gama/commit/91462c461) - [DEB] Add EOL mark
* [d4120979b](https://github.com/gama-platform/gama/commit/d4120979b) - [GHA DEB] Fix wrong command ci release Promise, it's the last one...
* [367d6e9c1](https://github.com/gama-platform/gama/commit/367d6e9c1) - [GHA DEB] Fix missing folder ci release
* [344933caa](https://github.com/gama-platform/gama/commit/344933caa) - [DEB] Generate 2 release for GAMA w/ and w/o JDK
* [bf39a8d71](https://github.com/gama-platform/gama/commit/bf39a8d71) - [DEB] Get extra ressources from current branch
* [ebe09227c](https://github.com/gama-platform/gama/commit/ebe09227c) - [DEB] Change default icon for linux Moving to icns like MacOS Will bring easier icon evolution (only one file) and xpm ain't much supported by linux
* [a351c05a7](https://github.com/gama-platform/gama/commit/a351c05a7) - [DOC] Trigger website rebuild with POST request instead of empty commit
* [4724b0646](https://github.com/gama-platform/gama/commit/4724b0646) - [GHA DOC] Fix publish git commands v2
* [57fa1a295](https://github.com/gama-platform/gama/commit/57fa1a295) - [GHA DOC] Mini optimisation Doesn't generate product, not needed for documentation workflow 🧐
* [f19fc1e14](https://github.com/gama-platform/gama/commit/f19fc1e14) - [DOC] Remove WebsiteGeneration.md generation File removed since gama-platform/gama-platform.github.io[#86](https://github.com/gama-platform/gama/issues/86) Remove one error line while generating documentation
* [0e81712d2](https://github.com/gama-platform/gama/commit/0e81712d2) - [GHA DOC] Fix wiki update git commands
* [bf0c078d6](https://github.com/gama-platform/gama/commit/bf0c078d6) - [GHA DOC] Fix paths broken since moved from Travis to Github Actions
* [4d001b66f](https://github.com/gama-platform/gama/commit/4d001b66f) - [GHA DOC] Remove push trigger Needed to enable workflow present only on non-default branch
* [551c26732](https://github.com/gama-platform/gama/commit/551c26732) - [GHA DOC] Enable workflow
* [99d1ebac8](https://github.com/gama-platform/gama/commit/99d1ebac8) - [GHA DOC] Regen doc on GAMA_1.8.2 branch
* [20aecfa70](https://github.com/gama-platform/gama/commit/20aecfa70) - [TRAVIS] Init refresh doc GHA
* [faa146194](https://github.com/gama-platform/gama/commit/faa146194) - fixes [#3347](https://github.com/gama-platform/gama/issues/3347)
* [75aa3047a](https://github.com/gama-platform/gama/commit/75aa3047a) - Base for a workaround for [#2828](https://github.com/gama-platform/gama/issues/2828)
* [028025d2a](https://github.com/gama-platform/gama/commit/028025d2a) - BoxAndWhisker charts first version
* [4243f84e8](https://github.com/gama-platform/gama/commit/4243f84e8) - BDI tutorial
* [18da57fb2](https://github.com/gama-platform/gama/commit/18da57fb2) - Update BDI tutorial 3.gaml
* [a3ec486eb](https://github.com/gama-platform/gama/commit/a3ec486eb) - Fixing typos in prey-predator tutorial
* [20ca04aea](https://github.com/gama-platform/gama/commit/20ca04aea) - fixes [#3340](https://github.com/gama-platform/gama/issues/3340)
* [c4964aec8](https://github.com/gama-platform/gama/commit/c4964aec8) - update of scheduler models to schedule the manager
* [2bb1367b5](https://github.com/gama-platform/gama/commit/2bb1367b5) - fixes 3339
* [1676e41ce](https://github.com/gama-platform/gama/commit/1676e41ce) - gamalistener try with styling in webgis
* [5463c6770](https://github.com/gama-platform/gama/commit/5463c6770) - workaround for [#3334](https://github.com/gama-platform/gama/issues/3334)
* [bd4f9aaff](https://github.com/gama-platform/gama/commit/bd4f9aaff) - fix wrong declaration of startup model preference, mentioned in [#3332](https://github.com/gama-platform/gama/issues/3332)
* [4b2d5af0f](https://github.com/gama-platform/gama/commit/4b2d5af0f) - sorry, remove wrong file
* [cfeef0ffc](https://github.com/gama-platform/gama/commit/cfeef0ffc) - HeadlessListener add expression evaluate
* [191e29aab](https://github.com/gama-platform/gama/commit/191e29aab) - Fixes [#3336](https://github.com/gama-platform/gama/issues/3336) by correctly handling double values in temporal expressions
* [e41f33f0b](https://github.com/gama-platform/gama/commit/e41f33f0b) - update parameter initialization
* [c893f9716](https://github.com/gama-platform/gama/commit/c893f9716) - fix advanced social force model
* [cbc1239bc](https://github.com/gama-platform/gama/commit/cbc1239bc) - HeadlessListener try to use processQueue
* [8d19a47c4](https://github.com/gama-platform/gama/commit/8d19a47c4) - HeadlessListener mimic processCommand of experimentController
* [d590dc77f](https://github.com/gama-platform/gama/commit/d590dc77f) - Simplifies some OpenGL geometrical operations
* [cffcbb21d](https://github.com/gama-platform/gama/commit/cffcbb21d) - Avoids a casting problem when passing only points
* [d38b6eb9e](https://github.com/gama-platform/gama/commit/d38b6eb9e) - See [#2761](https://github.com/gama-platform/gama/issues/2761). Prevents overlays to rotate when the display rotates
* [32a4f40d5](https://github.com/gama-platform/gama/commit/32a4f40d5) - Darkns the red color in the navigator
* [a88e7ca21](https://github.com/gama-platform/gama/commit/a88e7ca21) - Possible fix for [#3335](https://github.com/gama-platform/gama/issues/3335).
* [5503a9ea6](https://github.com/gama-platform/gama/commit/5503a9ea6) - Update MessageFactory.java
* [f6f53dc2f](https://github.com/gama-platform/gama/commit/f6f53dc2f) - fix wrong declaration of default model preference, mentioned in [#3332](https://github.com/gama-platform/gama/issues/3332)
* [cb9312a60](https://github.com/gama-platform/gama/commit/cb9312a60) - Fixes [#3332](https://github.com/gama-platform/gama/issues/3332) - a NPE due to a bad initialization of preferences
* [1322364f5](https://github.com/gama-platform/gama/commit/1322364f5) - Fixes [#3305](https://github.com/gama-platform/gama/issues/3305) by coloring built-in attributes in shapefiles in red
* [00531c7ff](https://github.com/gama-platform/gama/commit/00531c7ff) - re-add old genstar operatirs
* [a33244b09](https://github.com/gama-platform/gama/commit/a33244b09) - headless listener, some manangement of stocking experiments
* [dca10a2a9](https://github.com/gama-platform/gama/commit/dca10a2a9) - Attempts to improve the appearance of GAMA on M1 macOS (see [#3324](https://github.com/gama-platform/gama/issues/3324))
* [93dbbfc62](https://github.com/gama-platform/gama/commit/93dbbfc62) - add raw facet to connect statement, turn the message of only TCP to raw format, no compositeMessage
* [4db2bbd3a](https://github.com/gama-platform/gama/commit/4db2bbd3a) - Update TcpSkill.java
* [3a640525f](https://github.com/gama-platform/gama/commit/3a640525f) - adding basic documentation to tcp skill
* [c9a3629eb](https://github.com/gama-platform/gama/commit/c9a3629eb) - Adding raw tcp skill to the network plugin
* [6f9b62687](https://github.com/gama-platform/gama/commit/6f9b62687) - typo in Moving 3D Object.gaml
* [3730e24b9](https://github.com/gama-platform/gama/commit/3730e24b9) - [TRAVIS] Add M1 build in zip w/ jdk script
* [638af7860](https://github.com/gama-platform/gama/commit/638af7860) - [TRAVIS] Clean zipping script Remove dead code, still need to optimize copy-pasted parts
* [032202cfb](https://github.com/gama-platform/gama/commit/032202cfb) - [BUILD] Add extraresource on M1 build
* [af2b66aa3](https://github.com/gama-platform/gama/commit/af2b66aa3) - [MAVEN] Move back Tycho on stable 2.6.0
* [fdf60f9da](https://github.com/gama-platform/gama/commit/fdf60f9da) - [MAVEN] Clean build target Sorry, but noone is using Linux ppc64le anymore...
* [4822a6220](https://github.com/gama-platform/gama/commit/4822a6220) - [MAVEN] Fix commit d367474fbdc8b10d255a52420783b1b16704360e Properly link SWT M1 fragment for Maven compilation
* [5faade08d](https://github.com/gama-platform/gama/commit/5faade08d) - add environment aarch64 forr  [#3331](https://github.com/gama-platform/gama/issues/3331)
* [0a73a1b3f](https://github.com/gama-platform/gama/commit/0a73a1b3f) - Tries to circumvent the bug in SWT regarding HiDPI handling...
* [aa94633a5](https://github.com/gama-platform/gama/commit/aa94633a5) - Removes autoscaleup in Java2D Displays
* [1929e680d](https://github.com/gama-platform/gama/commit/1929e680d) - Generalizes the "bringToTop(...)" call in the activation of displays
* [0c4f0659d](https://github.com/gama-platform/gama/commit/0c4f0659d) - Forces the activation of views on macOS.
* [cb6fe2777](https://github.com/gama-platform/gama/commit/cb6fe2777) - Adds option (-Dsun.java2d.uiScale.enabled=false)for fractional scales
* [94d0cdeb8](https://github.com/gama-platform/gama/commit/94d0cdeb8) - Avoids a stall when having a fullscreen display on macOS
* [d367474fb](https://github.com/gama-platform/gama/commit/d367474fb) - Adds missing SW component ([#3324](https://github.com/gama-platform/gama/issues/3324))
* [5f0e824a3](https://github.com/gama-platform/gama/commit/5f0e824a3) - Fixes [#3325](https://github.com/gama-platform/gama/issues/3325). Requires further testing on fast PCs / macOS / Linux
* [ecd888e23](https://github.com/gama-platform/gama/commit/ecd888e23) - Fixes [#3313](https://github.com/gama-platform/gama/issues/3313) and [#3239](https://github.com/gama-platform/gama/issues/3239). Needs to be tested carefully on fast PCs
* [f9f75d7cd](https://github.com/gama-platform/gama/commit/f9f75d7cd) - upload zip and compile from the temp unzip onserver
* [b1ff8a156](https://github.com/gama-platform/gama/commit/b1ff8a156) - headless listener, commit output endpoint to get geojson of species
* [0948990aa](https://github.com/gama-platform/gama/commit/0948990aa) - headless listener, commit the example of geojson serializing
* [03f4a0355](https://github.com/gama-platform/gama/commit/03f4a0355) - Fixes [#3324](https://github.com/gama-platform/gama/issues/3324) by providing native M1 libraries to JOGL and JBullet
* [2bcdbce1e](https://github.com/gama-platform/gama/commit/2bcdbce1e) - WebUI, stepping, closing experiment
* [cce01b70b](https://github.com/gama-platform/gama/commit/cce01b70b) - better JS display management
* [939456cce](https://github.com/gama-platform/gama/commit/939456cce) - gama lisening mode, add exit command
* [bc6b72842](https://github.com/gama-platform/gama/commit/bc6b72842) - Bump SWT version from 2021-12 to 2022-03 ci release
* [a10547458](https://github.com/gama-platform/gama/commit/a10547458) - Adds a plugin required by Guava on Eclipse 2022-03
* [f3792e89f](https://github.com/gama-platform/gama/commit/f3792e89f) - Adds a different animator depending on the architecture and os
* [4571e7b1f](https://github.com/gama-platform/gama/commit/4571e7b1f) - Fixes [#3307](https://github.com/gama-platform/gama/issues/3307). Adds a timer and distinguishes between heap/non-heap memory
* [b89eacabd](https://github.com/gama-platform/gama/commit/b89eacabd) - gama listening mode, basically usable, need review to reorganise classes and more features
* [f4c21f291](https://github.com/gama-platform/gama/commit/f4c21f291) - Adds a simplified GLAnimator to better address [#3324](https://github.com/gama-platform/gama/issues/3324).
* [a188a2525](https://github.com/gama-platform/gama/commit/a188a2525) - Sort of "fixes" [#3323](https://github.com/gama-platform/gama/issues/3323) by declaring ranges of names in menus
* [2df6e07a9](https://github.com/gama-platform/gama/commit/2df6e07a9) - Minor additions and changes in some Library models
* [a2bb31564](https://github.com/gama-platform/gama/commit/a2bb31564) - Adds a preference for setting the default intensity of lights in OpenGL
* [d1efcb416](https://github.com/gama-platform/gama/commit/d1efcb416) - Fixes [#3326](https://github.com/gama-platform/gama/issues/3326) & warnings for camera, light and rotation in Java2D display
* [a4124f0e1](https://github.com/gama-platform/gama/commit/a4124f0e1) - Fixes [#3328](https://github.com/gama-platform/gama/issues/3328). Big with smooth: true and refresh: false in mesh layers.
* [750b85c86](https://github.com/gama-platform/gama/commit/750b85c86) - Use of black magic to fix [#3267](https://github.com/gama-platform/gama/issues/3267) (genstar)
* [6e3e9b798](https://github.com/gama-platform/gama/commit/6e3e9b798) - First step to fix Genstar errors ([#3267](https://github.com/gama-platform/gama/issues/3267))
* [b0ddba32c](https://github.com/gama-platform/gama/commit/b0ddba32c) - Fixes [#3327](https://github.com/gama-platform/gama/issues/3327) by drawing visual affordances on foldable sections
* [80fd6050b](https://github.com/gama-platform/gama/commit/80fd6050b) - Add 'cells_overlapping' to provide better results than the cells_in when geometry are polylines.
* [892a4c47d](https://github.com/gama-platform/gama/commit/892a4c47d) - Genstar: replace genstar jar files by the code of Genstar
* [5dcc57596](https://github.com/gama-platform/gama/commit/5dcc57596) - Update ProjectSetForGama.psf
* [d16d81026](https://github.com/gama-platform/gama/commit/d16d81026) - Improves (by a factor of 10x !) the "smoothing" of mesh displays
* [58135680c](https://github.com/gama-platform/gama/commit/58135680c) - Put smaller and better structured sources for JOGL
* [075c830c3](https://github.com/gama-platform/gama/commit/075c830c3) - Modification of some default values for attributes in these models
* [ba8fe52a8](https://github.com/gama-platform/gama/commit/ba8fe52a8) - Fixes [#3271](https://github.com/gama-platform/gama/issues/3271) by documenting the necessity to read 'end_conversation'
* [ebac92d32](https://github.com/gama-platform/gama/commit/ebac92d32) - change the name of a model (download spatial data)
* [b33340288](https://github.com/gama-platform/gama/commit/b33340288) - add a warning for Gamagrid file in case of problem with the CRS ([#3304](https://github.com/gama-platform/gama/issues/3304))
* [3bf0bb666](https://github.com/gama-platform/gama/commit/3bf0bb666) - [PRODUCT] Fix new guard options Related to conversation on commit 492cf3b3d33bb0e398c75e1dfce2d4d5a6000e65
* [906890ffd](https://github.com/gama-platform/gama/commit/906890ffd) - Removes the fonts still residing in the opengl plugin (not used anymore)
* [f00d44695](https://github.com/gama-platform/gama/commit/f00d44695) - Fixes [#3321](https://github.com/gama-platform/gama/issues/3321) and reduces the pressure on memory when building textures
* [edd183eb3](https://github.com/gama-platform/gama/commit/edd183eb3) - Fix a Windows bug (incorrect "hidden" event sent to displays w/o tabs)
* [e9e8ca0c8](https://github.com/gama-platform/gama/commit/e9e8ca0c8) - Tests solution to [#3318](https://github.com/gama-platform/gama/issues/3318) on Linux and fixes one specific issue
* [0f781fbc6](https://github.com/gama-platform/gama/commit/0f781fbc6) - GAMA listener, try to add dynamic output
* [2dd2405bb](https://github.com/gama-platform/gama/commit/2dd2405bb) - js dynamic add widget of output
* [c267590d6](https://github.com/gama-platform/gama/commit/c267590d6) - Fixes [#3318](https://github.com/gama-platform/gama/issues/3318). Needs to be tested more seriously on Linux and Windows
* [bb20f7580](https://github.com/gama-platform/gama/commit/bb20f7580) - Removes two arguments ("use_old_sync_strategy" and "use_old_animator")
* [4b08a62c8](https://github.com/gama-platform/gama/commit/4b08a62c8) - Adds JOGL sources
* [c16f29d10](https://github.com/gama-platform/gama/commit/c16f29d10) - Adds the option to print the stack trace of the current Thread
* [fa7f3dc2d](https://github.com/gama-platform/gama/commit/fa7f3dc2d) - Update README.md
* [2f46735d1](https://github.com/gama-platform/gama/commit/2f46735d1) - Update README.md
* [b760e0a4a](https://github.com/gama-platform/gama/commit/b760e0a4a) - Eliminates a useless condition (taken in charge already)
* [974822ce8](https://github.com/gama-platform/gama/commit/974822ce8) - Eliminates an error introduced in the previous commit
* [8d8ab30fb](https://github.com/gama-platform/gama/commit/8d8ab30fb) - A fix to the previous workaround to enable JOGL to run on Ubuntu [#3199](https://github.com/gama-platform/gama/issues/3199)
* [733101632](https://github.com/gama-platform/gama/commit/733101632) - A tentative fix for [#3199](https://github.com/gama-platform/gama/issues/3199). Needs to be verified and heavily tested !
* [e3ab832bd](https://github.com/gama-platform/gama/commit/e3ab832bd) - Adds an "Attributes" category to shapefiles in the navigator (see [#3305](https://github.com/gama-platform/gama/issues/3305))
* [9a7c8ea73](https://github.com/gama-platform/gama/commit/9a7c8ea73) - [#3312](https://github.com/gama-platform/gama/issues/3312) test inf
* [492cf3b3d](https://github.com/gama-platform/gama/commit/492cf3b3d) - Adding more options to guard against JVM crazyness :)
* [897cdefa3](https://github.com/gama-platform/gama/commit/897cdefa3) - Improves the formatting of the source files
* [a6c30971e](https://github.com/gama-platform/gama/commit/a6c30971e) - Adds the arguments of GAMA in the product with their default value
* [a667e6042](https://github.com/gama-platform/gama/commit/a667e6042) - [#2984](https://github.com/gama-platform/gama/issues/2984) Avoids recreating executors in case of a "listening server" mode
* [06441d5e5](https://github.com/gama-platform/gama/commit/06441d5e5) - Addresses (and fixes) [#2984](https://github.com/gama-platform/gama/issues/2984) by providing an executor based runtime
* [f27edf781](https://github.com/gama-platform/gama/commit/f27edf781) - new js ui
* [6c4667801](https://github.com/gama-platform/gama/commit/6c4667801) - change  the classpath, so that headless uses the default Java version of the workspace
* [e15a6489a](https://github.com/gama-platform/gama/commit/e15a6489a) - change classpath of the headless to fix compilation  error  introdducedd by  Websocket
* [71896e22b](https://github.com/gama-platform/gama/commit/71896e22b) - Fixes [#2176](https://github.com/gama-platform/gama/issues/2176) by adding a 'rotate:' facet to layers
* [d600af94a](https://github.com/gama-platform/gama/commit/d600af94a) - simple web gui to communicate with gama headless daemon
* [82f67f8d7](https://github.com/gama-platform/gama/commit/82f67f8d7) - headless run as daemon, communicate through websocket
* [b3d199c25](https://github.com/gama-platform/gama/commit/b3d199c25) - Corrects a bug where casting a field to a matrix would return the field
* [b9f113740](https://github.com/gama-platform/gama/commit/b9f113740) - Fixes a bug where inspecting in OpenGL would lead to an NPE
* [9510a1c89](https://github.com/gama-platform/gama/commit/9510a1c89) - Fixes a bug where the deprecation of a facet could lead to a NPE
* [ba5159ab7](https://github.com/gama-platform/gama/commit/ba5159ab7) - Make deprecated 'ambient_light' facet work again in the new light system
* [7a093a406](https://github.com/gama-platform/gama/commit/7a093a406) - Fixes [#3306](https://github.com/gama-platform/gama/issues/3306).
* [d661da131](https://github.com/gama-platform/gama/commit/d661da131) - A bit of cleansing of constants and keywords
* [e665ff7b5](https://github.com/gama-platform/gama/commit/e665ff7b5) - Refactors 'light' in 'display' to be on par with 'camera' and 'rotation'
* [a6d88bdfe](https://github.com/gama-platform/gama/commit/a6d88bdfe) - Fixes [#2761](https://github.com/gama-platform/gama/issues/2761). Addition of the `rotation` statement.
* [374578a79](https://github.com/gama-platform/gama/commit/374578a79) - Reenables rotation of displays (for [#2761](https://github.com/gama-platform/gama/issues/2761)). Simplifies cameras
* [6949c48f9](https://github.com/gama-platform/gama/commit/6949c48f9) - Enforcing the "positive y" policy regarding cameras in GAML/GAMA ([#2694](https://github.com/gama-platform/gama/issues/2694))
* [07abedd23](https://github.com/gama-platform/gama/commit/07abedd23) - Reduces the number of resources used to draw arrows
* [c023c8c57](https://github.com/gama-platform/gama/commit/c023c8c57) - Fix for [#995](https://github.com/gama-platform/gama/issues/995). Addition of the [#isometric](https://github.com/gama-platform/gama/issues/isometric) camera
* [46500e8ae](https://github.com/gama-platform/gama/commit/46500e8ae) - Implements an explicit release of buffers in dispose() (see [#3307](https://github.com/gama-platform/gama/issues/3307))
* [b08cc3e46](https://github.com/gama-platform/gama/commit/b08cc3e46) - Fixes a problem of camera settings in Grid DEM.gaml model
* [ac8cc8039](https://github.com/gama-platform/gama/commit/ac8cc8039) - Adapts library models to the new camera declaration syntax
* [4d8eac87c](https://github.com/gama-platform/gama/commit/4d8eac87c) - Fixes for [#2757](https://github.com/gama-platform/gama/issues/2757), [#2742](https://github.com/gama-platform/gama/issues/2742), [#1159](https://github.com/gama-platform/gama/issues/1159), [#579](https://github.com/gama-platform/gama/issues/579), [#2746](https://github.com/gama-platform/gama/issues/2746) and [#2640](https://github.com/gama-platform/gama/issues/2640)
* [f5b9e4277](https://github.com/gama-platform/gama/commit/f5b9e4277) - Adds a default getMaxDimension() method to IShape
* [9335339b2](https://github.com/gama-platform/gama/commit/9335339b2) - Adds 'rounded' method
* [6134efc98](https://github.com/gama-platform/gama/commit/6134efc98) - Handles 'autorun' so that experiments run once the displays are ready
* [29fd57e4b](https://github.com/gama-platform/gama/commit/29fd57e4b) - Allows to create a separator without a "width"
* [dfbb06b3d](https://github.com/gama-platform/gama/commit/dfbb06b3d) - Makes sure the search for display views happens in the right thread
* [bfab2b59f](https://github.com/gama-platform/gama/commit/bfab2b59f) - Adds the reference to the new icon ('display.camera2')
* [5ec9cec47](https://github.com/gama-platform/gama/commit/5ec9cec47) - Accepts arbitrary collections for the "among" facet in "parameter"
* [69263d2ef](https://github.com/gama-platform/gama/commit/69263d2ef) - Allows to specify a horizontal offset for pop-up menus
* [1ea39d14a](https://github.com/gama-platform/gama/commit/1ea39d14a) - Adds a new icon for the camera controls
* [ba2d13743](https://github.com/gama-platform/gama/commit/ba2d13743) - Minor change to grammar to accomodate for the use of camera in display
* [d8f307286](https://github.com/gama-platform/gama/commit/d8f307286) - move PlayMusicSkill from network to gaml.extensions.sound
* [4475a0d9c](https://github.com/gama-platform/gama/commit/4475a0d9c) - make network export org.eclipse.paho.client.mqttv3-1.0.2-3.jar
* [dedbc28ed](https://github.com/gama-platform/gama/commit/dedbc28ed) - Update gama.product
* [aaae3e669](https://github.com/gama-platform/gama/commit/aaae3e669) - uupdate  of  the product to deal with some specific tiff files.
* [77ed1993c](https://github.com/gama-platform/gama/commit/77ed1993c) - Fixes [#3303](https://github.com/gama-platform/gama/issues/3303) -- empty strings were not considered in a rare case
* [8147c34fb](https://github.com/gama-platform/gama/commit/8147c34fb) - Fixes [#2279](https://github.com/gama-platform/gama/issues/2279) by attaching size/position to the trace elements.
* [9f59fce33](https://github.com/gama-platform/gama/commit/9f59fce33) - Substantial change to deal with [#2744](https://github.com/gama-platform/gama/issues/2744), [#3279](https://github.com/gama-platform/gama/issues/3279), [#3221](https://github.com/gama-platform/gama/issues/3221)
* [f13000309](https://github.com/gama-platform/gama/commit/f13000309) - Improves the documentation and robustness of autosave in display/output
* [5b2e4e6cd](https://github.com/gama-platform/gama/commit/5b2e4e6cd) - Fixes [#3121](https://github.com/gama-platform/gama/issues/3121) by adding an autosave: facet for the output section
* [4c489c558](https://github.com/gama-platform/gama/commit/4c489c558) - Fixes [#3302](https://github.com/gama-platform/gama/issues/3302) by adding information to multiple imports
* [50d968d2f](https://github.com/gama-platform/gama/commit/50d968d2f) - Avoids a NPE when consulting the documentation of global attributes
* [e688d85fb](https://github.com/gama-platform/gama/commit/e688d85fb) - Avoids a NPE when consulting the documentation of actions / primitives
* [40010c8d6](https://github.com/gama-platform/gama/commit/40010c8d6) - Moves a global list from GamlSyntacticConverter to ISymbolKind
* [847443e99](https://github.com/gama-platform/gama/commit/847443e99) - Computes for once the documentation of primitives and their args
* [3c16740ba](https://github.com/gama-platform/gama/commit/3c16740ba) - Avoids creating useless StringBuilder for actions with no args
* [d3f14efaf](https://github.com/gama-platform/gama/commit/d3f14efaf) - Fixes [#3285](https://github.com/gama-platform/gama/issues/3285) by ensuring rotateModel() is called inside the drawing loop
* [d661d6990](https://github.com/gama-platform/gama/commit/d661d6990) - Fixes [#3279](https://github.com/gama-platform/gama/issues/3279) Issue when upVector was aligned with the lookAt vector
* [0e57d04c3](https://github.com/gama-platform/gama/commit/0e57d04c3) - Adds a more meaningful documentation to 'seed' (cf. [#3300](https://github.com/gama-platform/gama/issues/3300))
* [d23ad76c9](https://github.com/gama-platform/gama/commit/d23ad76c9) - Fixes a problem where built-in variables were not correctly documented
* [66d774d65](https://github.com/gama-platform/gama/commit/66d774d65) - [BATCH] rebuild Saatteli sampling correctly and add proper path for automatic output batch file
* [898ae1f7f](https://github.com/gama-platform/gama/commit/898ae1f7f) - adding support for GamaColor serialization (see [#3288](https://github.com/gama-platform/gama/issues/3288) )
* [fe7d91523](https://github.com/gama-platform/gama/commit/fe7d91523) - [BATCH] add raw result outputs for Sobol, need to extend to all batch, plus remove Set from exploration algo
* [61e89ee82](https://github.com/gama-platform/gama/commit/61e89ee82) - [HEADLESS] Error on batch XML GAMA will display an error message when generating an XML for a batch experiment and inform about the '-batch' flag for this purpose Fix [#2972](https://github.com/gama-platform/gama/issues/2972)
* [8550de9ca](https://github.com/gama-platform/gama/commit/8550de9ca) - [COMPILE] Finish bump GAMA version Forgot some extra pom.xml
* [b523b9a09](https://github.com/gama-platform/gama/commit/b523b9a09) - [COMPILE] Finish bump versions Comments / GAMA version / default project JDK
* [7eeaa85ae](https://github.com/gama-platform/gama/commit/7eeaa85ae) - fix warnings in library models
* [c0f101653](https://github.com/gama-platform/gama/commit/c0f101653) - Cherrypick 673a0deab1b798e881edb5e0b0853f9d880fa665 ' fix for [#3230](https://github.com/gama-platform/gama/issues/3230) ' Picked to resolve breaking auto-merging following commit
* [6d3331b42](https://github.com/gama-platform/gama/commit/6d3331b42) - complement for item of [#2955](https://github.com/gama-platform/gama/issues/2955)
* [0c6c8a190](https://github.com/gama-platform/gama/commit/0c6c8a190) - add menu item for [#2955](https://github.com/gama-platform/gama/issues/2955)
* [648b3fb04](https://github.com/gama-platform/gama/commit/648b3fb04) - Fixes [#3299](https://github.com/gama-platform/gama/issues/3299)
* [0f1f8b8f1](https://github.com/gama-platform/gama/commit/0f1f8b8f1) - A solution to [#2955](https://github.com/gama-platform/gama/issues/2955). Plus some additions to parameters:
* [f7c6f1e33](https://github.com/gama-platform/gama/commit/f7c6f1e33) - Simplification of the scheduler/controller operations for experiments
* [ae4b88343](https://github.com/gama-platform/gama/commit/ae4b88343) - [Batch] remove keep simulation from Sobol, first step to deal with [#3263](https://github.com/gama-platform/gama/issues/3263)
* [2c141f869](https://github.com/gama-platform/gama/commit/2c141f869) - fixes some issues with batch exploration (avoid repetition of tested solutions)
* [b2c58a381](https://github.com/gama-platform/gama/commit/b2c58a381) - change rnd_choice to make it work like in GAMA 1.8.1
* [7e83ce28c](https://github.com/gama-platform/gama/commit/7e83ce28c) - A refactoring of ExperimentScheduler with the following features:
* [a09e6c1a4](https://github.com/gama-platform/gama/commit/a09e6c1a4) - Adding headers and auto-javadoc to msi.gama.annotations
* [653e8971b](https://github.com/gama-platform/gama/commit/653e8971b) - Adding headers and auto-javadoc to msi.gama.processor
* [dd7f6f6f6](https://github.com/gama-platform/gama/commit/dd7f6f6f6) - Adding headers and auto-javadoc to core extensions
* [ef5662621](https://github.com/gama-platform/gama/commit/ef5662621) - Adding headers and auto-javadoc to all GAMA UI plugins
* [f655e2b85](https://github.com/gama-platform/gama/commit/f655e2b85) - Adding headers and auto-javadoc to msi.gama.lang.gaml and headless
* [aa944e592](https://github.com/gama-platform/gama/commit/aa944e592) - Adding headers and auto-javadoc to msi.gama.core
* [2df167baf](https://github.com/gama-platform/gama/commit/2df167baf) - Adding headers and auto-javadoc to msi.gama.documentation
* [f4eece21d](https://github.com/gama-platform/gama/commit/f4eece21d) - Cleansing commit
* [d36560e4e](https://github.com/gama-platform/gama/commit/d36560e4e) - Fixes [#3294](https://github.com/gama-platform/gama/issues/3294) and provides new preferences regarding the save actions
* [31ddfab89](https://github.com/gama-platform/gama/commit/31ddfab89) - replace Hashset by LinkedHashSet
* [47cf56e96](https://github.com/gama-platform/gama/commit/47cf56e96) - Fixes [#3266](https://github.com/gama-platform/gama/issues/3266), with a few API changes (see below):
* [081b16055](https://github.com/gama-platform/gama/commit/081b16055) - [ZIP] Update jdk link regex Only for MacOS and Windows
* [dc39b47ed](https://github.com/gama-platform/gama/commit/dc39b47ed) - Merge pull request [#3283](https://github.com/gama-platform/gama/issues/3283) from gama-platform/GAMA_1.8.2_jdk17
* [03b6c46b8](https://github.com/gama-platform/gama/commit/03b6c46b8) - [ZIP] Regex latest JDK 17
* [55737e89d](https://github.com/gama-platform/gama/commit/55737e89d) - Fixes issues [#3284](https://github.com/gama-platform/gama/issues/3284) by correctly tracking column numbers in csv files
* [e30c0ff79](https://github.com/gama-platform/gama/commit/e30c0ff79) - Addresses Issue [#3288](https://github.com/gama-platform/gama/issues/3288) by providing :
* [d3f3b5b46](https://github.com/gama-platform/gama/commit/d3f3b5b46) - Fixes a bug introduced in the latest commit.
* [a962a942b](https://github.com/gama-platform/gama/commit/a962a942b) - Commit dedicated to accelerate the startup sequence of GAMA (by ~2x)
* [c9262c160](https://github.com/gama-platform/gama/commit/c9262c160) - [TYCHO] Move to official release
* [377fb00eb](https://github.com/gama-platform/gama/commit/377fb00eb) - Fixes [#3280](https://github.com/gama-platform/gama/issues/3280)
* [a74426df4](https://github.com/gama-platform/gama/commit/a74426df4) - add new file operators (zip/unzip/delete)
* [b6b0df7a8](https://github.com/gama-platform/gama/commit/b6b0df7a8) - [JOGL] Add jzy3d maven repository
* [faa736dae](https://github.com/gama-platform/gama/commit/faa736dae) - [ZIP] Re-add sudo in JDK zipping script
* [8c6006bba](https://github.com/gama-platform/gama/commit/8c6006bba) - [JDK17] Set Tycho to properly use JDK 17
* [71363c6c7](https://github.com/gama-platform/gama/commit/71363c6c7) - [ENHANCEMENT] Bump msi.gama.processor version Bump from 1.4.0 to 1.8.2 for more homogeneous project
* [bb7de69df](https://github.com/gama-platform/gama/commit/bb7de69df) - [JOGL] Update local jar with jzy3d/jogl-maven-deployer 2.4 RC 4
* [8c584b44f](https://github.com/gama-platform/gama/commit/8c584b44f) - [JDK17] Change embedded version Downgrade to LTS version (17.0.1+12)
* [2bb9b4431](https://github.com/gama-platform/gama/commit/2bb9b4431) - [JDK17] Init commit to new building architecture Bump from Tycho 2.4.0 to 2.6.0-SNAPSHOT (waiting for official release) Bump SWT to 2021-03 to 2021-12 Bump JDK from 15 to 17
* [fef1536a1](https://github.com/gama-platform/gama/commit/fef1536a1) - [merge] merge with conflicting commit ce409d7b
* [605551cad](https://github.com/gama-platform/gama/commit/605551cad) - fixes [#2945](https://github.com/gama-platform/gama/issues/2945)
* [15839b2df](https://github.com/gama-platform/gama/commit/15839b2df) - fixes [#3273](https://github.com/gama-platform/gama/issues/3273)
* [22dbbd4aa](https://github.com/gama-platform/gama/commit/22dbbd4aa) - fixes [#3272](https://github.com/gama-platform/gama/issues/3272) - copy of graph now copy also the weights
* [6848b16a8](https://github.com/gama-platform/gama/commit/6848b16a8) - Possible fix for [#3268](https://github.com/gama-platform/gama/issues/3268).
* [dd9e55426](https://github.com/gama-platform/gama/commit/dd9e55426) - Handles incompatibility between actions in imported models
* [af3a50791](https://github.com/gama-platform/gama/commit/af3a50791) - Reverts eb11efda852d2621377590f72bad16878ee6c19c / [#2945](https://github.com/gama-platform/gama/issues/2945)
* [903656a3b](https://github.com/gama-platform/gama/commit/903656a3b) - A follow-up to ce409d7bee43c3dc04c9051b61caaf36cce0dec0
* [eb11efda8](https://github.com/gama-platform/gama/commit/eb11efda8) - Fixes [#2945](https://github.com/gama-platform/gama/issues/2945). Graphs created from nodes do not duplicate edges anymore
* [4f5bd45c6](https://github.com/gama-platform/gama/commit/4f5bd45c6) - Removal of 'as_distance_graph(container, map)'
* [ce409d7be](https://github.com/gama-platform/gama/commit/ce409d7be) - Possible fix for [#3263](https://github.com/gama-platform/gama/issues/3263). Please test !
* [5b221236a](https://github.com/gama-platform/gama/commit/5b221236a) - Fixes [#3262](https://github.com/gama-platform/gama/issues/3262).
* [f3e3566fb](https://github.com/gama-platform/gama/commit/f3e3566fb) - Fixes [#3265](https://github.com/gama-platform/gama/issues/3265).
* [eac5eb404](https://github.com/gama-platform/gama/commit/eac5eb404) - Fixes [#3221](https://github.com/gama-platform/gama/issues/3221).
* [b15828886](https://github.com/gama-platform/gama/commit/b15828886) - Fixes a problem of thread race in macOS
* [d19141870](https://github.com/gama-platform/gama/commit/d19141870) - Avoids NPE in two OpenGL components
* [ddd2907e8](https://github.com/gama-platform/gama/commit/ddd2907e8) - Fixes [#3261](https://github.com/gama-platform/gama/issues/3261).
* [22d0d8827](https://github.com/gama-platform/gama/commit/22d0d8827) - Corrects a model with the new name for tTest: t_test
* [b70a74842](https://github.com/gama-platform/gama/commit/b70a74842) - For [#3260](https://github.com/gama-platform/gama/issues/3260) and [#3265](https://github.com/gama-platform/gama/issues/3265). Gathers and reorders all statistical operators.
* [cffbdaf94](https://github.com/gama-platform/gama/commit/cffbdaf94) - Fixes [#3260](https://github.com/gama-platform/gama/issues/3260) by getting rid of the 2 stat operators calling RCaller
* [485f0260d](https://github.com/gama-platform/gama/commit/485f0260d) - Fixes Issue [#3264](https://github.com/gama-platform/gama/issues/3264).
* [d515ee511](https://github.com/gama-platform/gama/commit/d515ee511) - Should fix [#3258](https://github.com/gama-platform/gama/issues/3258) by forcing the navigator to refresh its contents.
* [b1b66f30d](https://github.com/gama-platform/gama/commit/b1b66f30d) - Fixes Issue [#3254](https://github.com/gama-platform/gama/issues/3254) by looking at subspecies members when a list whose contents type is a species is passed as a filter.
* [1bef2f76f](https://github.com/gama-platform/gama/commit/1bef2f76f) - Fixes Issue [#3250](https://github.com/gama-platform/gama/issues/3250) by adding a GraphicsScope
* [be37bac1a](https://github.com/gama-platform/gama/commit/be37bac1a) - [Batch] clean up doc of Sobol batch method
* [76886804d](https://github.com/gama-platform/gama/commit/76886804d) - Merge remote-tracking branch 'origin/GAMA_1.8.2' into GAMA_1.8.2_batch
* [56b84be1f](https://github.com/gama-platform/gama/commit/56b84be1f) - Add tTest to regression model
* [efa94f149](https://github.com/gama-platform/gama/commit/efa94f149) - [GAML Syntax] add random network and found a bug with graph generator
* [47b437f68](https://github.com/gama-platform/gama/commit/47b437f68) - [Stats] add tTest statistics to have p-value from 2 vectors
* [6e484fd08](https://github.com/gama-platform/gama/commit/6e484fd08) - [Stats] add RSquare statistics and residuals attribute to GamaRegression type
* [9b4f2d01d](https://github.com/gama-platform/gama/commit/9b4f2d01d) - Attempt to fix issue [#3111](https://github.com/gama-platform/gama/issues/3111)  by  introducing a new Converter for BDIPlan
* [945ea5155](https://github.com/gama-platform/gama/commit/945ea5155) - [R] commit Results folder
* [6d60da691](https://github.com/gama-platform/gama/commit/6d60da691) - [traffic] Avoid duplicating info in road nodes
* [94c015934](https://github.com/gama-platform/gama/commit/94c015934) - Fixes the save of the result in SoBol
* [c5adef1c5](https://github.com/gama-platform/gama/commit/c5adef1c5) - [Fix] strange case of empty outputs
* [d3e486e05](https://github.com/gama-platform/gama/commit/d3e486e05) - [REPORT] add a report for Sobol First and Total indices, but bugged
* [479b66880](https://github.com/gama-platform/gama/commit/479b66880) - [traffic] Fix incorrect return value for `as_driving_graph`
* [bed5a0e61](https://github.com/gama-platform/gama/commit/bed5a0e61) - [FIX] fix repeat effect in Saltelli sampling to fit MoaeFramework expected output table
* [13e414d0d](https://github.com/gama-platform/gama/commit/13e414d0d) - Merge remote-tracking branch 'origin/GAMA_1.8.2' into GAMA_1.8.2_batch
* [4a45a26a7](https://github.com/gama-platform/gama/commit/4a45a26a7) - [BATCH] separate exploration and calibration in batch experiment
* [4ddc5b1ca](https://github.com/gama-platform/gama/commit/4ddc5b1ca) - Slightly adjust a warning message
* [475d5e6d5](https://github.com/gama-platform/gama/commit/475d5e6d5) - [traffic] Improve an error msg
* [670addd83](https://github.com/gama-platform/gama/commit/670addd83) - allows to load color from OSM data
* [a67b137d6](https://github.com/gama-platform/gama/commit/a67b137d6) - Update ImageUtils.java
* [be13e83ed](https://github.com/gama-platform/gama/commit/be13e83ed) - [traffic] Throw an error when using parallelism with driving skill
* [d7e072278](https://github.com/gama-platform/gama/commit/d7e072278) - [traffic] Fix unwanted deadlocks at intersections
* [6936f735c](https://github.com/gama-platform/gama/commit/6936f735c) - [Sobol] Try to output a report
* [bf3533f43](https://github.com/gama-platform/gama/commit/bf3533f43) - [Merge] pull back changes from main 1.8.2 branch
* [5b5f851eb](https://github.com/gama-platform/gama/commit/5b5f851eb) - Fixes an issue in the annotation processor
* [f5c8a5b23](https://github.com/gama-platform/gama/commit/f5c8a5b23) - [GitFix] roll back to a non pushed commit
* [9f819c291](https://github.com/gama-platform/gama/commit/9f819c291) - workaroung
* [c7fa7521a](https://github.com/gama-platform/gama/commit/c7fa7521a) - [Refactor] refactor packages of kernel batch feature
* [6493b143d](https://github.com/gama-platform/gama/commit/6493b143d) - [batch] toward a clean batch branch
* [640de1b83](https://github.com/gama-platform/gama/commit/640de1b83) - [batch] fighting with git to have a proper batch branch
* [945ef1226](https://github.com/gama-platform/gama/commit/945ef1226) - Make the description of preferences on parallelism more explicit
* [01e98569d](https://github.com/gama-platform/gama/commit/01e98569d) - Add public transport skill to the traffic plugin
* [45d84bc11](https://github.com/gama-platform/gama/commit/45d84bc11) - Fixes java2D displays not shown on macOS in mixed envrts (w. opengl).
* [fde23e373](https://github.com/gama-platform/gama/commit/fde23e373) - Resolves one locking problem with NEWT displays
* [ff11705a7](https://github.com/gama-platform/gama/commit/ff11705a7) - Fixes a problem where reading large shapefiles would fill the memory
* [02fde134f](https://github.com/gama-platform/gama/commit/02fde134f) - More work on the interthreading issues on Windows 11/macOSX
* [b015274e4](https://github.com/gama-platform/gama/commit/b015274e4) - Continue working on interlocking threads on JDK17...
* [a192a0ae7](https://github.com/gama-platform/gama/commit/a192a0ae7) - Removes one possible thread interlocking w. multiple Java2D displays
* [203206961](https://github.com/gama-platform/gama/commit/203206961) - Better handles the refreshing of the navigator
* [9f355658b](https://github.com/gama-platform/gama/commit/9f355658b) - Maintenance commit + fixes serious issue in workspace cloning
* [f65e6ec8b](https://github.com/gama-platform/gama/commit/f65e6ec8b) - Corrects threading issues with OpenGL displays (esp. new NEWT ones)
* [4c4645ee9](https://github.com/gama-platform/gama/commit/4c4645ee9) - Adresses [#3245](https://github.com/gama-platform/gama/issues/3245).More a patch than a fix, however...
* [6468602e7](https://github.com/gama-platform/gama/commit/6468602e7) - Fixes [#3241](https://github.com/gama-platform/gama/issues/3241) by setting a minimum size for parameters controls
* [8ba72ba19](https://github.com/gama-platform/gama/commit/8ba72ba19) - Fixes [#3243](https://github.com/gama-platform/gama/issues/3243). Please test for possible impact on parameters
* [ebcdae8fe](https://github.com/gama-platform/gama/commit/ebcdae8fe) - Correctly sets color and font of input dialogs. ci release
* [f73074a0a](https://github.com/gama-platform/gama/commit/f73074a0a) - Fixes a silent bug that could prevent user input dialogs to open
* [ccf0b260e](https://github.com/gama-platform/gama/commit/ccf0b260e) - Fixes [#3149](https://github.com/gama-platform/gama/issues/3149) with Java2D displays.
* [0df4f85b2](https://github.com/gama-platform/gama/commit/0df4f85b2) - try to fix [#3224](https://github.com/gama-platform/gama/issues/3224)
* [dca6ee79d](https://github.com/gama-platform/gama/commit/dca6ee79d) - [batch] refactor a little bit the batch experiment package, begin to add exploration methods
* [640de1b83](https://github.com/gama-platform/gama/commit/640de1b83) - [batch] fighting with git to have a proper batch branch
* [6493b143d](https://github.com/gama-platform/gama/commit/6493b143d) - [batch] toward a clean batch branch
* [c7fa7521a](https://github.com/gama-platform/gama/commit/c7fa7521a) - [Refactor] refactor packages of kernel batch feature
* [9f819c291](https://github.com/gama-platform/gama/commit/9f819c291) - workaroung
* [f5c8a5b23](https://github.com/gama-platform/gama/commit/f5c8a5b23) - [GitFix] roll back to a non pushed commit
* [bf3533f43](https://github.com/gama-platform/gama/commit/bf3533f43) - [Merge] pull back changes from main 1.8.2 branch
* [6936f735c](https://github.com/gama-platform/gama/commit/6936f735c) - [Sobol] Try to output a report
* [475d5e6d5](https://github.com/gama-platform/gama/commit/475d5e6d5) - [traffic] Improve an error msg
* [4ddc5b1ca](https://github.com/gama-platform/gama/commit/4ddc5b1ca) - Slightly adjust a warning message
* [4a45a26a7](https://github.com/gama-platform/gama/commit/4a45a26a7) - [BATCH] separate exploration and calibration in batch experiment
* [13e414d0d](https://github.com/gama-platform/gama/commit/13e414d0d) - Merge remote-tracking branch 'origin/GAMA_1.8.2' into GAMA_1.8.2_batch
* [bed5a0e61](https://github.com/gama-platform/gama/commit/bed5a0e61) - [FIX] fix repeat effect in Saltelli sampling to fit MoaeFramework expected output table
* [479b66880](https://github.com/gama-platform/gama/commit/479b66880) - [traffic] Fix incorrect return value for `as_driving_graph`
* [d3e486e05](https://github.com/gama-platform/gama/commit/d3e486e05) - [REPORT] add a report for Sobol First and Total indices, but bugged
* [c5adef1c5](https://github.com/gama-platform/gama/commit/c5adef1c5) - [Fix] strange case of empty outputs
* [94c015934](https://github.com/gama-platform/gama/commit/94c015934) - Fixes the save of the result in SoBol
* [6d60da691](https://github.com/gama-platform/gama/commit/6d60da691) - [traffic] Avoid duplicating info in road nodes
* [945ea5155](https://github.com/gama-platform/gama/commit/945ea5155) - [R] commit Results folder
* [9b4f2d01d](https://github.com/gama-platform/gama/commit/9b4f2d01d) - Attempt to fix issue [#3111](https://github.com/gama-platform/gama/issues/3111)  by  introducing a new Converter for BDIPlan
* [6e484fd08](https://github.com/gama-platform/gama/commit/6e484fd08) - [Stats] add RSquare statistics and residuals attribute to GamaRegression type
* [47b437f68](https://github.com/gama-platform/gama/commit/47b437f68) - [Stats] add tTest statistics to have p-value from 2 vectors
* [efa94f149](https://github.com/gama-platform/gama/commit/efa94f149) - [GAML Syntax] add random network and found a bug with graph generator
* [56b84be1f](https://github.com/gama-platform/gama/commit/56b84be1f) - Add tTest to regression model
* [76886804d](https://github.com/gama-platform/gama/commit/76886804d) - Merge remote-tracking branch 'origin/GAMA_1.8.2' into GAMA_1.8.2_batch
* [be37bac1a](https://github.com/gama-platform/gama/commit/be37bac1a) - [Batch] clean up doc of Sobol batch method
* [1bef2f76f](https://github.com/gama-platform/gama/commit/1bef2f76f) - Fixes Issue [#3250](https://github.com/gama-platform/gama/issues/3250) by adding a GraphicsScope
* [b1b66f30d](https://github.com/gama-platform/gama/commit/b1b66f30d) - Fixes Issue [#3254](https://github.com/gama-platform/gama/issues/3254) by looking at subspecies members when a list whose contents type is a species is passed as a filter.
* [d515ee511](https://github.com/gama-platform/gama/commit/d515ee511) - Should fix [#3258](https://github.com/gama-platform/gama/issues/3258) by forcing the navigator to refresh its contents.
* [485f0260d](https://github.com/gama-platform/gama/commit/485f0260d) - Fixes Issue [#3264](https://github.com/gama-platform/gama/issues/3264).
* [cffbdaf94](https://github.com/gama-platform/gama/commit/cffbdaf94) - Fixes [#3260](https://github.com/gama-platform/gama/issues/3260) by getting rid of the 2 stat operators calling RCaller
* [b70a74842](https://github.com/gama-platform/gama/commit/b70a74842) - For #3260 and [#3265](https://github.com/gama-platform/gama/issues/3265). Gathers and reorders all statistical operators.
* [22d0d8827](https://github.com/gama-platform/gama/commit/22d0d8827) - Corrects a model with the new name for tTest: t_test
* [ddd2907e8](https://github.com/gama-platform/gama/commit/ddd2907e8) - Fixes [#3261](https://github.com/gama-platform/gama/issues/3261).
* [d19141870](https://github.com/gama-platform/gama/commit/d19141870) - Avoids NPE in two OpenGL components
* [b15828886](https://github.com/gama-platform/gama/commit/b15828886) - Fixes a problem of thread race in macOS
* [eac5eb404](https://github.com/gama-platform/gama/commit/eac5eb404) - Fixes [#3221](https://github.com/gama-platform/gama/issues/3221).
* [f3e3566fb](https://github.com/gama-platform/gama/commit/f3e3566fb) - Fixes [#3265](https://github.com/gama-platform/gama/issues/3265).
* [5b221236a](https://github.com/gama-platform/gama/commit/5b221236a) - Fixes [#3262](https://github.com/gama-platform/gama/issues/3262).
* [ce409d7be](https://github.com/gama-platform/gama/commit/ce409d7be) - Possible fix for [#3263](https://github.com/gama-platform/gama/issues/3263). Please test !
* [4f5bd45c6](https://github.com/gama-platform/gama/commit/4f5bd45c6) - Removal of 'as_distance_graph(container, map)'
* [eb11efda8](https://github.com/gama-platform/gama/commit/eb11efda8) - Fixes [#2945](https://github.com/gama-platform/gama/issues/2945). Graphs created from nodes do not duplicate edges anymore
* [903656a3b](https://github.com/gama-platform/gama/commit/903656a3b) - A follow-up to ce409d7bee43c3dc04c9051b61caaf36cce0dec0
* [af3a50791](https://github.com/gama-platform/gama/commit/af3a50791) - Reverts eb11efda852d2621377590f72bad16878ee6c19c / [#2945](https://github.com/gama-platform/gama/issues/2945)
* [dd9e55426](https://github.com/gama-platform/gama/commit/dd9e55426) - Handles incompatibility between actions in imported models
* [6848b16a8](https://github.com/gama-platform/gama/commit/6848b16a8) - Possible fix for [#3268](https://github.com/gama-platform/gama/issues/3268).
* [22dbbd4aa](https://github.com/gama-platform/gama/commit/22dbbd4aa) - fixes [#3272](https://github.com/gama-platform/gama/issues/3272) - copy of graph now copy also the weights
* [15839b2df](https://github.com/gama-platform/gama/commit/15839b2df) - fixes [#3273](https://github.com/gama-platform/gama/issues/3273)
* [605551cad](https://github.com/gama-platform/gama/commit/605551cad) - fixes [#2945](https://github.com/gama-platform/gama/issues/2945)
* [fef1536a1](https://github.com/gama-platform/gama/commit/fef1536a1) - [merge] merge with conflicting commit ce409d7b
* [2bb9b4431](https://github.com/gama-platform/gama/commit/2bb9b4431) - [JDK17] Init commit to new building architecture Bump from Tycho 2.4.0 to 2.6.0-SNAPSHOT (waiting for official release) Bump SWT to 2021-03 to 2021-12 Bump JDK from 15 to 17
* [8c584b44f](https://github.com/gama-platform/gama/commit/8c584b44f) - [JDK17] Change embedded version Downgrade to LTS version (17.0.1+12)
* [bb7de69df](https://github.com/gama-platform/gama/commit/bb7de69df) - [JOGL] Update local jar with jzy3d/jogl-maven-deployer 2.4 RC 4
* [71363c6c7](https://github.com/gama-platform/gama/commit/71363c6c7) - [ENHANCEMENT] Bump msi.gama.processor version Bump from 1.4.0 to 1.8.2 for more homogeneous project
* [8c6006bba](https://github.com/gama-platform/gama/commit/8c6006bba) - [JDK17] Set Tycho to properly use JDK 17
* [faa736dae](https://github.com/gama-platform/gama/commit/faa736dae) - [ZIP] Re-add sudo in JDK zipping script
* [b6b0df7a8](https://github.com/gama-platform/gama/commit/b6b0df7a8) - [JOGL] Add jzy3d maven repository
* [a74426df4](https://github.com/gama-platform/gama/commit/a74426df4) - add new file operators (zip/unzip/delete)
* [377fb00eb](https://github.com/gama-platform/gama/commit/377fb00eb) - Fixes [#3280](https://github.com/gama-platform/gama/issues/3280)
* [c9262c160](https://github.com/gama-platform/gama/commit/c9262c160) - [TYCHO] Move to official release
* [a962a942b](https://github.com/gama-platform/gama/commit/a962a942b) - Commit dedicated to accelerate the startup sequence of GAMA (by ~2x)
* [d3f3b5b46](https://github.com/gama-platform/gama/commit/d3f3b5b46) - Fixes a bug introduced in the latest commit.
* [e30c0ff79](https://github.com/gama-platform/gama/commit/e30c0ff79) - Addresses Issue [#3288](https://github.com/gama-platform/gama/issues/3288) by providing :
* [55737e89d](https://github.com/gama-platform/gama/commit/55737e89d) - Fixes issues [#3284](https://github.com/gama-platform/gama/issues/3284) by correctly tracking column numbers in csv files
* [03b6c46b8](https://github.com/gama-platform/gama/commit/03b6c46b8) - [ZIP] Regex latest JDK 17
* [dc39b47ed](https://github.com/gama-platform/gama/commit/dc39b47ed) - Merge pull request [#3283](https://github.com/gama-platform/gama/issues/3283) from gama-platform/GAMA_1.8.2_jdk17
* [b55cb47f4](https://github.com/gama-platform/gama/commit/b55cb47f4) - [GHA] Update to JDK 17
* [081b16055](https://github.com/gama-platform/gama/commit/081b16055) - [ZIP] Update jdk link regex Only for MacOS and Windows
* [47cf56e96](https://github.com/gama-platform/gama/commit/47cf56e96) - Fixes [#3266](https://github.com/gama-platform/gama/issues/3266), with a few API changes (see below):
* [31ddfab89](https://github.com/gama-platform/gama/commit/31ddfab89) - replace Hashset by LinkedHashSet
* [d36560e4e](https://github.com/gama-platform/gama/commit/d36560e4e) - Fixes [#3294](https://github.com/gama-platform/gama/issues/3294) and provides new preferences regarding the save actions
* [f4eece21d](https://github.com/gama-platform/gama/commit/f4eece21d) - Cleansing commit
* [2df167baf](https://github.com/gama-platform/gama/commit/2df167baf) - Adding headers and auto-javadoc to msi.gama.documentation
* [aa944e592](https://github.com/gama-platform/gama/commit/aa944e592) - Adding headers and auto-javadoc to msi.gama.core
* [f655e2b85](https://github.com/gama-platform/gama/commit/f655e2b85) - Adding headers and auto-javadoc to msi.gama.lang.gaml and headless
* [ef5662621](https://github.com/gama-platform/gama/commit/ef5662621) - Adding headers and auto-javadoc to all GAMA UI plugins
* [dd7f6f6f6](https://github.com/gama-platform/gama/commit/dd7f6f6f6) - Adding headers and auto-javadoc to core extensions
* [653e8971b](https://github.com/gama-platform/gama/commit/653e8971b) - Adding headers and auto-javadoc to msi.gama.processor
* [a09e6c1a4](https://github.com/gama-platform/gama/commit/a09e6c1a4) - Adding headers and auto-javadoc to msi.gama.annotations
* [7e83ce28c](https://github.com/gama-platform/gama/commit/7e83ce28c) - A refactoring of ExperimentScheduler with the following features:
* [b2c58a381](https://github.com/gama-platform/gama/commit/b2c58a381) - change rnd_choice to make it work like in GAMA 1.8.1
* [2c141f869](https://github.com/gama-platform/gama/commit/2c141f869) - fixes some issues with batch exploration (avoid repetition of tested solutions)
* [ae4b88343](https://github.com/gama-platform/gama/commit/ae4b88343) - [Batch] remove keep simulation from Sobol, first step to deal with [#3263](https://github.com/gama-platform/gama/issues/3263)
* [f7c6f1e33](https://github.com/gama-platform/gama/commit/f7c6f1e33) - Simplification of the scheduler/controller operations for experiments
* [0f1f8b8f1](https://github.com/gama-platform/gama/commit/0f1f8b8f1) - A solution to [#2955](https://github.com/gama-platform/gama/issues/2955). Plus some additions to parameters:
* [648b3fb04](https://github.com/gama-platform/gama/commit/648b3fb04) - Fixes [#3299](https://github.com/gama-platform/gama/issues/3299)
* [0c6c8a190](https://github.com/gama-platform/gama/commit/0c6c8a190) - add menu item for [#2955](https://github.com/gama-platform/gama/issues/2955)
* [6d3331b42](https://github.com/gama-platform/gama/commit/6d3331b42) - complement for item of [#2955](https://github.com/gama-platform/gama/issues/2955)
* [c0f101653](https://github.com/gama-platform/gama/commit/c0f101653) - Cherrypick 673a0deab1b798e881edb5e0b0853f9d880fa665 ' fix for [#3230](https://github.com/gama-platform/gama/issues/3230) ' Picked to resolve breaking auto-merging following commit
* [7eeaa85ae](https://github.com/gama-platform/gama/commit/7eeaa85ae) - fix warnings in library models
* [b523b9a09](https://github.com/gama-platform/gama/commit/b523b9a09) - [COMPILE] Finish bump versions Comments / GAMA version / default project JDK
* [8550de9ca](https://github.com/gama-platform/gama/commit/8550de9ca) - [COMPILE] Finish bump GAMA version Forgot some extra pom.xml
* [61e89ee82](https://github.com/gama-platform/gama/commit/61e89ee82) - [HEADLESS] Error on batch XML GAMA will display an error message when generating an XML for a batch experiment and inform about the '-batch' flag for this purpose Fix [#2972](https://github.com/gama-platform/gama/issues/2972)
* [fe7d91523](https://github.com/gama-platform/gama/commit/fe7d91523) - [BATCH] add raw result outputs for Sobol, need to extend to all batch, plus remove Set from exploration algo
* [898ae1f7f](https://github.com/gama-platform/gama/commit/898ae1f7f) - adding support for GamaColor serialization (see [#3288](https://github.com/gama-platform/gama/issues/3288) )
* [66d774d65](https://github.com/gama-platform/gama/commit/66d774d65) - [BATCH] rebuild Saatteli sampling correctly and add proper path for automatic output batch file
* [d23ad76c9](https://github.com/gama-platform/gama/commit/d23ad76c9) - Fixes a problem where built-in variables were not correctly documented
* [0e57d04c3](https://github.com/gama-platform/gama/commit/0e57d04c3) - Adds a more meaningful documentation to 'seed' (cf. [#3300](https://github.com/gama-platform/gama/issues/3300))
* [d661d6990](https://github.com/gama-platform/gama/commit/d661d6990) - Fixes [#3279](https://github.com/gama-platform/gama/issues/3279) Issue when upVector was aligned with the lookAt vector
* [d3f14efaf](https://github.com/gama-platform/gama/commit/d3f14efaf) - Fixes [#3285](https://github.com/gama-platform/gama/issues/3285) by ensuring rotateModel() is called inside the drawing loop
* [3c16740ba](https://github.com/gama-platform/gama/commit/3c16740ba) - Avoids creating useless StringBuilder for actions with no args
* [847443e99](https://github.com/gama-platform/gama/commit/847443e99) - Computes for once the documentation of primitives and their args
* [40010c8d6](https://github.com/gama-platform/gama/commit/40010c8d6) - Moves a global list from GamlSyntacticConverter to ISymbolKind
* [e688d85fb](https://github.com/gama-platform/gama/commit/e688d85fb) - Avoids a NPE when consulting the documentation of actions / primitives
* [50d968d2f](https://github.com/gama-platform/gama/commit/50d968d2f) - Avoids a NPE when consulting the documentation of global attributes
* [4c489c558](https://github.com/gama-platform/gama/commit/4c489c558) - Fixes [#3302](https://github.com/gama-platform/gama/issues/3302) by adding information to multiple imports
* [5b2e4e6cd](https://github.com/gama-platform/gama/commit/5b2e4e6cd) - Fixes [#3121](https://github.com/gama-platform/gama/issues/3121) by adding an autosave: facet for the output section
* [f13000309](https://github.com/gama-platform/gama/commit/f13000309) - Improves the documentation and robustness of autosave in display/output
* [9f59fce33](https://github.com/gama-platform/gama/commit/9f59fce33) - Substantial change to deal with #2744, #3279, [#3221](https://github.com/gama-platform/gama/issues/3221)
* [8147c34fb](https://github.com/gama-platform/gama/commit/8147c34fb) - Fixes [#2279](https://github.com/gama-platform/gama/issues/2279) by attaching size/position to the trace elements.
* [77ed1993c](https://github.com/gama-platform/gama/commit/77ed1993c) - Fixes [#3303](https://github.com/gama-platform/gama/issues/3303) -- empty strings were not considered in a rare case
* [aaae3e669](https://github.com/gama-platform/gama/commit/aaae3e669) - uupdate  of  the product to deal with some specific tiff files.
* [dedbc28ed](https://github.com/gama-platform/gama/commit/dedbc28ed) - Update gama.product
* [4475a0d9c](https://github.com/gama-platform/gama/commit/4475a0d9c) - make network export org.eclipse.paho.client.mqttv3-1.0.2-3.jar
* [d8f307286](https://github.com/gama-platform/gama/commit/d8f307286) - move PlayMusicSkill from network to gaml.extensions.sound
* [ba2d13743](https://github.com/gama-platform/gama/commit/ba2d13743) - Minor change to grammar to accomodate for the use of camera in display
* [1ea39d14a](https://github.com/gama-platform/gama/commit/1ea39d14a) - Adds a new icon for the camera controls
* [69263d2ef](https://github.com/gama-platform/gama/commit/69263d2ef) - Allows to specify a horizontal offset for pop-up menus
* [5ec9cec47](https://github.com/gama-platform/gama/commit/5ec9cec47) - Accepts arbitrary collections for the "among" facet in "parameter"
* [bfab2b59f](https://github.com/gama-platform/gama/commit/bfab2b59f) - Adds the reference to the new icon ('display.camera2')
* [dfbb06b3d](https://github.com/gama-platform/gama/commit/dfbb06b3d) - Makes sure the search for display views happens in the right thread
* [29fd57e4b](https://github.com/gama-platform/gama/commit/29fd57e4b) - Allows to create a separator without a "width"
* [6134efc98](https://github.com/gama-platform/gama/commit/6134efc98) - Handles 'autorun' so that experiments run once the displays are ready
* [9335339b2](https://github.com/gama-platform/gama/commit/9335339b2) - Adds 'rounded' method
* [f5b9e4277](https://github.com/gama-platform/gama/commit/f5b9e4277) - Adds a default getMaxDimension() method to IShape
* [4d8eac87c](https://github.com/gama-platform/gama/commit/4d8eac87c) - Fixes for #2757, #2742, #1159, #579, #2746 and [#2640](https://github.com/gama-platform/gama/issues/2640)
* [ac8cc8039](https://github.com/gama-platform/gama/commit/ac8cc8039) - Adapts library models to the new camera declaration syntax
* [b08cc3e46](https://github.com/gama-platform/gama/commit/b08cc3e46) - Fixes a problem of camera settings in Grid DEM.gaml model
* [46500e8ae](https://github.com/gama-platform/gama/commit/46500e8ae) - Implements an explicit release of buffers in dispose() (see [#3307](https://github.com/gama-platform/gama/issues/3307))
* [c023c8c57](https://github.com/gama-platform/gama/commit/c023c8c57) - Fix for [#995](https://github.com/gama-platform/gama/issues/995). Addition of the #isometric camera
* [07abedd23](https://github.com/gama-platform/gama/commit/07abedd23) - Reduces the number of resources used to draw arrows
* [6949c48f9](https://github.com/gama-platform/gama/commit/6949c48f9) - Enforcing the "positive y" policy regarding cameras in GAML/GAMA (#2694)
* [374578a79](https://github.com/gama-platform/gama/commit/374578a79) - Reenables rotation of displays (for [#2761](https://github.com/gama-platform/gama/issues/2761)). Simplifies cameras
* [a6d88bdfe](https://github.com/gama-platform/gama/commit/a6d88bdfe) - Fixes [#2761](https://github.com/gama-platform/gama/issues/2761). Addition of the `rotation` statement.
* [e665ff7b5](https://github.com/gama-platform/gama/commit/e665ff7b5) - Refactors 'light' in 'display' to be on par with 'camera' and 'rotation'
* [d661da131](https://github.com/gama-platform/gama/commit/d661da131) - A bit of cleansing of constants and keywords
* [7a093a406](https://github.com/gama-platform/gama/commit/7a093a406) - Fixes [#3306](https://github.com/gama-platform/gama/issues/3306).
* [ba5159ab7](https://github.com/gama-platform/gama/commit/ba5159ab7) - Make deprecated 'ambient_light' facet work again in the new light system
* [9510a1c89](https://github.com/gama-platform/gama/commit/9510a1c89) - Fixes a bug where the deprecation of a facet could lead to a NPE
* [b9f113740](https://github.com/gama-platform/gama/commit/b9f113740) - Fixes a bug where inspecting in OpenGL would lead to an NPE
* [b3d199c25](https://github.com/gama-platform/gama/commit/b3d199c25) - Corrects a bug where casting a field to a matrix would return the field
* [82f67f8d7](https://github.com/gama-platform/gama/commit/82f67f8d7) - headless run as daemon, communicate through websocket
* [d600af94a](https://github.com/gama-platform/gama/commit/d600af94a) - simple web gui to communicate with gama headless daemon
* [71896e22b](https://github.com/gama-platform/gama/commit/71896e22b) - Fixes [#2176](https://github.com/gama-platform/gama/issues/2176) by adding a 'rotate:' facet to layers
* [e15a6489a](https://github.com/gama-platform/gama/commit/e15a6489a) - change classpath of the headless to fix compilation  error  introdducedd by  Websocket
* [6c4667801](https://github.com/gama-platform/gama/commit/6c4667801) - change  the classpath, so that headless uses the default Java version of the workspace
* [f27edf781](https://github.com/gama-platform/gama/commit/f27edf781) - new js ui
* [06441d5e5](https://github.com/gama-platform/gama/commit/06441d5e5) - Addresses (and fixes) [#2984](https://github.com/gama-platform/gama/issues/2984) by providing an executor based runtime
* [a667e6042](https://github.com/gama-platform/gama/commit/a667e6042) - #2984 Avoids recreating executors in case of a "listening server" mode
* [a6c30971e](https://github.com/gama-platform/gama/commit/a6c30971e) - Adds the arguments of GAMA in the product with their default value
* [897cdefa3](https://github.com/gama-platform/gama/commit/897cdefa3) - Improves the formatting of the source files
* [492cf3b3d](https://github.com/gama-platform/gama/commit/492cf3b3d) - Adding more options to guard against JVM crazyness :)
* [9a7c8ea73](https://github.com/gama-platform/gama/commit/9a7c8ea73) - #3312 test inf
* [e3ab832bd](https://github.com/gama-platform/gama/commit/e3ab832bd) - Adds an "Attributes" category to shapefiles in the navigator (see [#3305](https://github.com/gama-platform/gama/issues/3305))
* [733101632](https://github.com/gama-platform/gama/commit/733101632) - A tentative fix for [#3199](https://github.com/gama-platform/gama/issues/3199). Needs to be verified and heavily tested !
* [8d8ab30fb](https://github.com/gama-platform/gama/commit/8d8ab30fb) - A fix to the previous workaround to enable JOGL to run on Ubuntu [#3199](https://github.com/gama-platform/gama/issues/3199)
* [974822ce8](https://github.com/gama-platform/gama/commit/974822ce8) - Eliminates an error introduced in the previous commit
* [b760e0a4a](https://github.com/gama-platform/gama/commit/b760e0a4a) - Eliminates a useless condition (taken in charge already)
* [2f46735d1](https://github.com/gama-platform/gama/commit/2f46735d1) - Update README.md
* [fa7f3dc2d](https://github.com/gama-platform/gama/commit/fa7f3dc2d) - Update README.md
* [c16f29d10](https://github.com/gama-platform/gama/commit/c16f29d10) - Adds the option to print the stack trace of the current Thread
* [4b08a62c8](https://github.com/gama-platform/gama/commit/4b08a62c8) - Adds JOGL sources
* [bb20f7580](https://github.com/gama-platform/gama/commit/bb20f7580) - Removes two arguments ("use_old_sync_strategy" and "use_old_animator")
* [c267590d6](https://github.com/gama-platform/gama/commit/c267590d6) - Fixes [#3318](https://github.com/gama-platform/gama/issues/3318). Needs to be tested more seriously on Linux and Windows
* [2dd2405bb](https://github.com/gama-platform/gama/commit/2dd2405bb) - js dynamic add widget of output
* [0f781fbc6](https://github.com/gama-platform/gama/commit/0f781fbc6) - GAMA listener, try to add dynamic output
* [e9e8ca0c8](https://github.com/gama-platform/gama/commit/e9e8ca0c8) - Tests solution to [#3318](https://github.com/gama-platform/gama/issues/3318) on Linux and fixes one specific issue
* [edd183eb3](https://github.com/gama-platform/gama/commit/edd183eb3) - Fix a Windows bug (incorrect "hidden" event sent to displays w/o tabs)
* [f00d44695](https://github.com/gama-platform/gama/commit/f00d44695) - Fixes [#3321](https://github.com/gama-platform/gama/issues/3321) and reduces the pressure on memory when building textures
* [906890ffd](https://github.com/gama-platform/gama/commit/906890ffd) - Removes the fonts still residing in the opengl plugin (not used anymore)
* [3bf0bb666](https://github.com/gama-platform/gama/commit/3bf0bb666) - [PRODUCT] Fix new guard options Related to conversation on commit 492cf3b3d33bb0e398c75e1dfce2d4d5a6000e65
* [d807958e4](https://github.com/gama-platform/gama/commit/d807958e4) - [BOT] Init Slate bot Automatically close stale Issues and Pull Requests that tend to accumulate during a project. - https://github.com/marketplace/stale
* [23b52b349](https://github.com/gama-platform/gama/commit/23b52b349) - [SLATE] Extreme dry-run before real bot launch
* [2db246108](https://github.com/gama-platform/gama/commit/2db246108) - [SLATE] Fix Dry-run option Wrong copy-paste
* [b33340288](https://github.com/gama-platform/gama/commit/b33340288) - add a warning for Gamagrid file in case of problem with the CRS (#3304)
* [ebac92d32](https://github.com/gama-platform/gama/commit/ebac92d32) - change the name of a model (download spatial data)
* [94c2d2f14](https://github.com/gama-platform/gama/commit/94c2d2f14) - [SLATE] Disable bot
* [ba8fe52a8](https://github.com/gama-platform/gama/commit/ba8fe52a8) - Fixes [#3271](https://github.com/gama-platform/gama/issues/3271) by documenting the necessity to read 'end_conversation'
* [075c830c3](https://github.com/gama-platform/gama/commit/075c830c3) - Modification of some default values for attributes in these models
* [58135680c](https://github.com/gama-platform/gama/commit/58135680c) - Put smaller and better structured sources for JOGL
* [d16d81026](https://github.com/gama-platform/gama/commit/d16d81026) - Improves (by a factor of 10x !) the "smoothing" of mesh displays
* [5dcc57596](https://github.com/gama-platform/gama/commit/5dcc57596) - Update ProjectSetForGama.psf
* [892a4c47d](https://github.com/gama-platform/gama/commit/892a4c47d) - Genstar: replace genstar jar files by the code of Genstar
* [80fd6050b](https://github.com/gama-platform/gama/commit/80fd6050b) - Add 'cells_overlapping' to provide better results than the cells_in when geometry are polylines.
* [b0ddba32c](https://github.com/gama-platform/gama/commit/b0ddba32c) - Fixes [#3327](https://github.com/gama-platform/gama/issues/3327) by drawing visual affordances on foldable sections
* [6e3e9b798](https://github.com/gama-platform/gama/commit/6e3e9b798) - First step to fix Genstar errors (#3267)
* [750b85c86](https://github.com/gama-platform/gama/commit/750b85c86) - Use of black magic to fix [#3267](https://github.com/gama-platform/gama/issues/3267) (genstar)
* [a4124f0e1](https://github.com/gama-platform/gama/commit/a4124f0e1) - Fixes [#3328](https://github.com/gama-platform/gama/issues/3328). Big with smooth: true and refresh: false in mesh layers.
* [d1efcb416](https://github.com/gama-platform/gama/commit/d1efcb416) - Fixes [#3326](https://github.com/gama-platform/gama/issues/3326) & warnings for camera, light and rotation in Java2D display
* [a2bb31564](https://github.com/gama-platform/gama/commit/a2bb31564) - Adds a preference for setting the default intensity of lights in OpenGL
* [2df6e07a9](https://github.com/gama-platform/gama/commit/2df6e07a9) - Minor additions and changes in some Library models
* [a188a2525](https://github.com/gama-platform/gama/commit/a188a2525) - Sort of "fixes" [#3323](https://github.com/gama-platform/gama/issues/3323) by declaring ranges of names in menus
* [f4c21f291](https://github.com/gama-platform/gama/commit/f4c21f291) - Adds a simplified GLAnimator to better address [#3324](https://github.com/gama-platform/gama/issues/3324).
* [b89eacabd](https://github.com/gama-platform/gama/commit/b89eacabd) - gama listening mode, basically usable, need review to reorganise classes and more features
* [4571e7b1f](https://github.com/gama-platform/gama/commit/4571e7b1f) - Fixes [#3307](https://github.com/gama-platform/gama/issues/3307). Adds a timer and distinguishes between heap/non-heap memory
* [f3792e89f](https://github.com/gama-platform/gama/commit/f3792e89f) - Adds a different animator depending on the architecture and os
* [a10547458](https://github.com/gama-platform/gama/commit/a10547458) - Adds a plugin required by Guava on Eclipse 2022-03
* [bc6b72842](https://github.com/gama-platform/gama/commit/bc6b72842) - Bump SWT version from 2021-12 to 2022-03 ci release
* [939456cce](https://github.com/gama-platform/gama/commit/939456cce) - gama lisening mode, add exit command
* [cce01b70b](https://github.com/gama-platform/gama/commit/cce01b70b) - better JS display management
* [2bcdbce1e](https://github.com/gama-platform/gama/commit/2bcdbce1e) - WebUI, stepping, closing experiment
* [03f4a0355](https://github.com/gama-platform/gama/commit/03f4a0355) - Fixes [#3324](https://github.com/gama-platform/gama/issues/3324) by providing native M1 libraries to JOGL and JBullet
* [0948990aa](https://github.com/gama-platform/gama/commit/0948990aa) - headless listener, commit the example of geojson serializing
* [b1ff8a156](https://github.com/gama-platform/gama/commit/b1ff8a156) - headless listener, commit output endpoint to get geojson of species
* [f9f75d7cd](https://github.com/gama-platform/gama/commit/f9f75d7cd) - upload zip and compile from the temp unzip onserver
* [ecd888e23](https://github.com/gama-platform/gama/commit/ecd888e23) - Fixes #3313 and [#3239](https://github.com/gama-platform/gama/issues/3239). Needs to be tested carefully on fast PCs
* [5f0e824a3](https://github.com/gama-platform/gama/commit/5f0e824a3) - Fixes [#3325](https://github.com/gama-platform/gama/issues/3325). Requires further testing on fast PCs / macOS / Linux
* [d367474fb](https://github.com/gama-platform/gama/commit/d367474fb) - Adds missing SW component (#3324)
* [94d0cdeb8](https://github.com/gama-platform/gama/commit/94d0cdeb8) - Avoids a stall when having a fullscreen display on macOS
* [cb6fe2777](https://github.com/gama-platform/gama/commit/cb6fe2777) - Adds option (-Dsun.java2d.uiScale.enabled=false)for fractional scales
* [0c4f0659d](https://github.com/gama-platform/gama/commit/0c4f0659d) - Forces the activation of views on macOS.
* [1929e680d](https://github.com/gama-platform/gama/commit/1929e680d) - Generalizes the "bringToTop(...)" call in the activation of displays
* [aa94633a5](https://github.com/gama-platform/gama/commit/aa94633a5) - Removes autoscaleup in Java2D Displays
* [0a73a1b3f](https://github.com/gama-platform/gama/commit/0a73a1b3f) - Tries to circumvent the bug in SWT regarding HiDPI handling...
* [5faade08d](https://github.com/gama-platform/gama/commit/5faade08d) - add environment aarch64 forr  [#3331](https://github.com/gama-platform/gama/issues/3331)
* [4822a6220](https://github.com/gama-platform/gama/commit/4822a6220) - [MAVEN] Fix commit d367474fbdc8b10d255a52420783b1b16704360e Properly link SWT M1 fragment for Maven compilation
* [fdf60f9da](https://github.com/gama-platform/gama/commit/fdf60f9da) - [MAVEN] Clean build target Sorry, but noone is using Linux ppc64le anymore...
* [af2b66aa3](https://github.com/gama-platform/gama/commit/af2b66aa3) - [MAVEN] Move back Tycho on stable 2.6.0
* [032202cfb](https://github.com/gama-platform/gama/commit/032202cfb) - [BUILD] Add extraresource on M1 build
* [638af7860](https://github.com/gama-platform/gama/commit/638af7860) - [TRAVIS] Clean zipping script Remove dead code, still need to optimize copy-pasted parts
* [3730e24b9](https://github.com/gama-platform/gama/commit/3730e24b9) - [TRAVIS] Add M1 build in zip w/ jdk script
* [e22591225](https://github.com/gama-platform/gama/commit/e22591225) - [GHA] Add M1 build and signing
* [31fe58244](https://github.com/gama-platform/gama/commit/31fe58244) - [GHA] Publish job waits M1 build signing jobs
* [b90d5d46b](https://github.com/gama-platform/gama/commit/b90d5d46b) - [GHA] Remove maven cache Conflicts because previous run used Tycho 3.0.0-SNAPSHOT ci release
* [53e71b35c](https://github.com/gama-platform/gama/commit/53e71b35c) - [GHA] Optimize artefact move between jobs + re-add maven cache
* [b19e388f3](https://github.com/gama-platform/gama/commit/b19e388f3) - [GHA] Re apply b90d5d46b
* [774ade107](https://github.com/gama-platform/gama/commit/774ade107) - [GHA] Use self-hosted MacOS runners ci release
* [6f9b62687](https://github.com/gama-platform/gama/commit/6f9b62687) - typo in Moving 3D Object.gaml
* [c9a3629eb](https://github.com/gama-platform/gama/commit/c9a3629eb) - Adding raw tcp skill to the network plugin
* [3a640525f](https://github.com/gama-platform/gama/commit/3a640525f) - adding basic documentation to tcp skill
* [4db2bbd3a](https://github.com/gama-platform/gama/commit/4db2bbd3a) - Update TcpSkill.java
* [61eb8a02c](https://github.com/gama-platform/gama/commit/61eb8a02c) - Revert "Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama into GAMA_1.8.2"
* [2e22a931a](https://github.com/gama-platform/gama/commit/2e22a931a) - [GHA] Add M1 build in publish script ci release
* [b6da01339](https://github.com/gama-platform/gama/commit/b6da01339) - [GHA] Remove MacOS ZIP format release Only .dmg will be release now
* [93dbbfc62](https://github.com/gama-platform/gama/commit/93dbbfc62) - add raw facet to connect statement, turn the message of only TCP to raw format, no compositeMessage
* [dca10a2a9](https://github.com/gama-platform/gama/commit/dca10a2a9) - Attempts to improve the appearance of GAMA on M1 macOS (see [#3324](https://github.com/gama-platform/gama/issues/3324))
* [a33244b09](https://github.com/gama-platform/gama/commit/a33244b09) - headless listener, some manangement of stocking experiments
* [00531c7ff](https://github.com/gama-platform/gama/commit/00531c7ff) - re-add old genstar operatirs
* [1322364f5](https://github.com/gama-platform/gama/commit/1322364f5) - Fixes [#3305](https://github.com/gama-platform/gama/issues/3305) by coloring built-in attributes in shapefiles in red
* [cb9312a60](https://github.com/gama-platform/gama/commit/cb9312a60) - Fixes [#3332](https://github.com/gama-platform/gama/issues/3332) - a NPE due to a bad initialization of preferences
* [f6f53dc2f](https://github.com/gama-platform/gama/commit/f6f53dc2f) - fix wrong declaration of default model preference, mentioned in [#3332](https://github.com/gama-platform/gama/issues/3332)
* [5503a9ea6](https://github.com/gama-platform/gama/commit/5503a9ea6) - Update MessageFactory.java
* [a88e7ca21](https://github.com/gama-platform/gama/commit/a88e7ca21) - Possible fix for [#3335](https://github.com/gama-platform/gama/issues/3335).
* [32a4f40d5](https://github.com/gama-platform/gama/commit/32a4f40d5) - Darkns the red color in the navigator
* [d38b6eb9e](https://github.com/gama-platform/gama/commit/d38b6eb9e) - See [#2761](https://github.com/gama-platform/gama/issues/2761). Prevents overlays to rotate when the display rotates
* [cffcbb21d](https://github.com/gama-platform/gama/commit/cffcbb21d) - Avoids a casting problem when passing only points
* [d590dc77f](https://github.com/gama-platform/gama/commit/d590dc77f) - Simplifies some OpenGL geometrical operations
* [8d19a47c4](https://github.com/gama-platform/gama/commit/8d19a47c4) - HeadlessListener mimic processCommand of experimentController
* [cbc1239bc](https://github.com/gama-platform/gama/commit/cbc1239bc) - HeadlessListener try to use processQueue
* [c893f9716](https://github.com/gama-platform/gama/commit/c893f9716) - fix advanced social force model
* [e41f33f0b](https://github.com/gama-platform/gama/commit/e41f33f0b) - update parameter initialization
* [191e29aab](https://github.com/gama-platform/gama/commit/191e29aab) - Fixes [#3336](https://github.com/gama-platform/gama/issues/3336) by correctly handling double values in temporal expressions
* [cfeef0ffc](https://github.com/gama-platform/gama/commit/cfeef0ffc) - HeadlessListener add expression evaluate
* [4b2d5af0f](https://github.com/gama-platform/gama/commit/4b2d5af0f) - sorry, remove wrong file
* [bd4f9aaff](https://github.com/gama-platform/gama/commit/bd4f9aaff) - fix wrong declaration of startup model preference, mentioned in [#3332](https://github.com/gama-platform/gama/issues/3332)
* [5463c6770](https://github.com/gama-platform/gama/commit/5463c6770) - workaround for [#3334](https://github.com/gama-platform/gama/issues/3334)
* [1676e41ce](https://github.com/gama-platform/gama/commit/1676e41ce) - gamalistener try with styling in webgis
* [2bb1367b5](https://github.com/gama-platform/gama/commit/2bb1367b5) - fixes 3339
* [c4964aec8](https://github.com/gama-platform/gama/commit/c4964aec8) - update of scheduler models to schedule the manager
* [20ca04aea](https://github.com/gama-platform/gama/commit/20ca04aea) - fixes [#3340](https://github.com/gama-platform/gama/issues/3340)
* [a3ec486eb](https://github.com/gama-platform/gama/commit/a3ec486eb) - Fixing typos in prey-predator tutorial
* [18da57fb2](https://github.com/gama-platform/gama/commit/18da57fb2) - Update BDI tutorial 3.gaml
* [4243f84e8](https://github.com/gama-platform/gama/commit/4243f84e8) - BDI tutorial
* [028025d2a](https://github.com/gama-platform/gama/commit/028025d2a) - BoxAndWhisker charts first version
* [75aa3047a](https://github.com/gama-platform/gama/commit/75aa3047a) - Base for a workaround for [#2828](https://github.com/gama-platform/gama/issues/2828)
* [faa146194](https://github.com/gama-platform/gama/commit/faa146194) - fixes [#3347](https://github.com/gama-platform/gama/issues/3347)
* [20aecfa70](https://github.com/gama-platform/gama/commit/20aecfa70) - [TRAVIS] Init refresh doc GHA
* [99d1ebac8](https://github.com/gama-platform/gama/commit/99d1ebac8) - [GHA DOC] Regen doc on GAMA_1.8.2 branch
* [551c26732](https://github.com/gama-platform/gama/commit/551c26732) - [GHA DOC] Enable workflow
* [4d001b66f](https://github.com/gama-platform/gama/commit/4d001b66f) - [GHA DOC] Remove push trigger Needed to enable workflow present only on non-default branch
* [bf0c078d6](https://github.com/gama-platform/gama/commit/bf0c078d6) - [GHA DOC] Fix paths broken since moved from Travis to Github Actions
* [0e81712d2](https://github.com/gama-platform/gama/commit/0e81712d2) - [GHA DOC] Fix wiki update git commands
* [f19fc1e14](https://github.com/gama-platform/gama/commit/f19fc1e14) - [DOC] Remove WebsiteGeneration.md generation File removed since gama-platform/gama-platform.github.io#86 Remove one error line while generating documentation
* [57fa1a295](https://github.com/gama-platform/gama/commit/57fa1a295) - [GHA DOC] Mini optimisation Doesn't generate product, not needed for documentation workflow 🧐
* [4724b0646](https://github.com/gama-platform/gama/commit/4724b0646) - [GHA DOC] Fix publish git commands v2
* [a351c05a7](https://github.com/gama-platform/gama/commit/a351c05a7) - [DOC] Trigger website rebuild with POST request instead of empty commit
* [c0ec45085](https://github.com/gama-platform/gama/commit/c0ec45085) - [GHA] Add release in .deb archive This will allow smooth installation for every Debian based linux distribution And is a first step for the issue [#3350](https://github.com/gama-platform/gama/issues/3350)
* [ebe09227c](https://github.com/gama-platform/gama/commit/ebe09227c) - [DEB] Change default icon for linux Moving to icns like MacOS Will bring easier icon evolution (only one file) and xpm ain't much supported by linux
* [bf39a8d71](https://github.com/gama-platform/gama/commit/bf39a8d71) - [DEB] Get extra ressources from current branch
* [344933caa](https://github.com/gama-platform/gama/commit/344933caa) - [DEB] Generate 2 release for GAMA w/ and w/o JDK
* [367d6e9c1](https://github.com/gama-platform/gama/commit/367d6e9c1) - [GHA DEB] Fix missing folder ci release
* [d4120979b](https://github.com/gama-platform/gama/commit/d4120979b) - [GHA DEB] Fix wrong command ci release Promise, it's the last one...
* [91462c461](https://github.com/gama-platform/gama/commit/91462c461) - [DEB] Add EOL mark
* [8b8e56260](https://github.com/gama-platform/gama/commit/8b8e56260) - [DEB] Fix wrong copy-paste ci release
* [2e117b691](https://github.com/gama-platform/gama/commit/2e117b691) - [GHA DEB] Fix filename for post-package build check ci release
* [783111a78](https://github.com/gama-platform/gama/commit/783111a78) - [GHA DOC] Disable latest commit message trigger Use only workflow ones to trigger doc generation Prevent re-trigger release or else
* [3c1d3f587](https://github.com/gama-platform/gama/commit/3c1d3f587) - [GHA] Refactor using Matrix
* [a459a65a2](https://github.com/gama-platform/gama/commit/a459a65a2) - [GHA] Fix matrix cleanup Did remove Signing script ci release
* [f0dded012](https://github.com/gama-platform/gama/commit/f0dded012) - [GHA] Apply matrix refactor on Debian packaging
* [4580e65a2](https://github.com/gama-platform/gama/commit/4580e65a2) - [PUBLISH] Refactor renaming loop ci release
* [3ebee6152](https://github.com/gama-platform/gama/commit/3ebee6152) - [GHA] Use self-hosted MacOS Shared GH's macOS runners always loose in timeout... ci release
* [b123b2b45](https://github.com/gama-platform/gama/commit/b123b2b45) - Revert 3ebee6152 - Can't use self hosted MacOS runner
* [43232545a](https://github.com/gama-platform/gama/commit/43232545a) - [GHA MAC] Try to fix macOS hanging Send text console message every 25 seconds to not have job timeouted ci release
* [f6aaae916](https://github.com/gama-platform/gama/commit/f6aaae916) - [GHA DEB] Fix debian package preparation Forgot to change zip file name to process
* [06707de9d](https://github.com/gama-platform/gama/commit/06707de9d) - [GHA MAC] Add debug information while signing ci release
* [64f67d8cd](https://github.com/gama-platform/gama/commit/64f67d8cd) - [GHA MAC] Try to de-parallelize macos jobs ci release
* [bcf391e06](https://github.com/gama-platform/gama/commit/bcf391e06) - [GEOTOOLS] Clean jar file Remove useless native lib like for DragonBSD May help fix signature script for MacOS
* [e50e817eb](https://github.com/gama-platform/gama/commit/e50e817eb) - [GHA] Clean debug macos + Re-parallel + Reverse jar list order ci release
* [6005289b1](https://github.com/gama-platform/gama/commit/6005289b1) - [GHA] Better clean-up ci release
* [f7abf5568](https://github.com/gama-platform/gama/commit/f7abf5568) - [GHA MAC] Replace missing tac command ci release
* [1dbe17012](https://github.com/gama-platform/gama/commit/1dbe17012) - Adding windows inno-setup script + icon
* [3bfbb74b9](https://github.com/gama-platform/gama/commit/3bfbb74b9) - [GHA MAC] Apply job delay for JDK signing ci release
* [ed64a99ba](https://github.com/gama-platform/gama/commit/ed64a99ba) - [JAR] Remove useless lib from jSerialComm ci release
* [b499af34f](https://github.com/gama-platform/gama/commit/b499af34f) - [GHA MAC] Add delay between each mac VM + keep reverse list only for JDK ones   -> Try to reduce submission concurrency ci release
* [27653ff50](https://github.com/gama-platform/gama/commit/27653ff50) - [GHA MAC] Print processed file only if opened ci release
* [6e88c1eab](https://github.com/gama-platform/gama/commit/6e88c1eab) - [GHA MAC] Try to reverse list only for JDK ones ci release
* [ff131d259](https://github.com/gama-platform/gama/commit/ff131d259) - [GHA MAC] Sub-parallelize mac builds Only 2 VM at the time, should prevent signature timeout ci release
* [b07b88bd9](https://github.com/gama-platform/gama/commit/b07b88bd9) - [GHA] Fix script
* [993db9eb5](https://github.com/gama-platform/gama/commit/993db9eb5) - [JDK] Temporary link hard-coded Temurin is releasing a new stable version, so hard code link to have script still running ci release
* [fcab28e66](https://github.com/gama-platform/gama/commit/fcab28e66) - [GHA MAC] Try to reverse list on JDK ci release
* [46f4d4b48](https://github.com/gama-platform/gama/commit/46f4d4b48) - [GHA MAC] Move from matrix to composite action Will allow to more easily/prettily separate signature for 4 macOS built ci release
* [f9a7452f5](https://github.com/gama-platform/gama/commit/f9a7452f5) - [GHA MAC] Checkout composite action first + soft parts comments ci release
* [9bbc6662c](https://github.com/gama-platform/gama/commit/9bbc6662c) - [GHA MAC] Full checkout Less clean, but should work well ci release
* [022fdc1c9](https://github.com/gama-platform/gama/commit/022fdc1c9) - [GHA MAC] Explicit shell for composite Github Action ain't smart enough to know which runner to run bash commands, so it needs to be explicited for each job step ci release
* [c83950704](https://github.com/gama-platform/gama/commit/c83950704) - [GHA] Init windows.msi built ci release
* [e7054f7bd](https://github.com/gama-platform/gama/commit/e7054f7bd) - [GHA WIN] Fix msi needs + Add mendatory LICENSE file + Unzip ressources + Fix input directory ci release
* [e12e3da31](https://github.com/gama-platform/gama/commit/e12e3da31) - [GHA MAC] Signing one build at a time ci release
* [17729e0cc](https://github.com/gama-platform/gama/commit/17729e0cc) - [GHA MAC] Use default Xcode version Was hardcoded on 13.0 from before it turns default one ci release
* [9e5f0334f](https://github.com/gama-platform/gama/commit/9e5f0334f) - [GHA MAC] Bump runner to JDK 17 LTS
* [4f70217ea](https://github.com/gama-platform/gama/commit/4f70217ea) - [GHA WIN] Write sed modification in file Command was applied only in log display text, not an infile modification
* [17b62c460](https://github.com/gama-platform/gama/commit/17b62c460) - [GHA MAC] Re-parallelize 4 signing processes Error seems to come from old Xcode application usage ci release
* [c0ef62ebf](https://github.com/gama-platform/gama/commit/c0ef62ebf) - [MAC SIGN] Clear some debug log
* [4e03770a9](https://github.com/gama-platform/gama/commit/4e03770a9) - [GHA MAC] Parallelize per archi Only run 2 VM at a time, 4 seems too big :( ci release
* [aa9b3cff8](https://github.com/gama-platform/gama/commit/aa9b3cff8) - [GHA MAC] Un-parallelize signatures ci release
* [45c0b9cb5](https://github.com/gama-platform/gama/commit/45c0b9cb5) - [GHA DEB] Add postinst file Set permissions for freshly installed gama application ci release
* [b0ecbf16c](https://github.com/gama-platform/gama/commit/b0ecbf16c) - [GHA] Fix recursive parameter
* [8deb4c4b6](https://github.com/gama-platform/gama/commit/8deb4c4b6) - [GHA DEB] Fix unzip path ci release
* [14897659c](https://github.com/gama-platform/gama/commit/14897659c) - [GHA DEB] Change permission for postinst script was bad permissions 644 (must be >=0555 and <=0775) -> Is now 0775 ci release
* [97d23da34](https://github.com/gama-platform/gama/commit/97d23da34) - [JDK] Start revert 993db9eb52 Still missing aarch64 build
* [1a0a314aa](https://github.com/gama-platform/gama/commit/1a0a314aa) - [RELEASE] Add exe installer
* [70a6f1df9](https://github.com/gama-platform/gama/commit/70a6f1df9) - restructure websocket, move to network plugin (to be a protocol beside tcp, udp) and to be able to use tcp, udp in headless listener
* [d0d5fa9a4](https://github.com/gama-platform/gama/commit/d0d5fa9a4) - [GHA MAC] Remove IS_WITH_JDK reverse var
* [7734ed68f](https://github.com/gama-platform/gama/commit/7734ed68f) - [GHA MAC] Add pre-signing CI step Use Linux VM to fetch list of jar to open and sign -> Done to prevent silent hanging of heavy MacOS' Github runner
* [b0f2d7d8d](https://github.com/gama-platform/gama/commit/b0f2d7d8d) - [GHA MAC] Use result file from pre-sign job ci release
* [aa5109984](https://github.com/gama-platform/gama/commit/aa5109984) - [GHA] Remove composite workflow for MacOS sign ci release
* [a42507214](https://github.com/gama-platform/gama/commit/a42507214) - [MAC SIGN] Not deleting source file anymore ci release
* [62403e287](https://github.com/gama-platform/gama/commit/62403e287) - [MAC PRE-SIGN] Prettier logs
* [36f0a1477](https://github.com/gama-platform/gama/commit/36f0a1477) - Revert "[GEOTOOLS] Clean jar file"
* [22ba009bb](https://github.com/gama-platform/gama/commit/22ba009bb) - Revert "[JAR] Remove useless lib from jSerialComm"
* [c75bd5473](https://github.com/gama-platform/gama/commit/c75bd5473) - [GHA] ci release
* [9509a07ee](https://github.com/gama-platform/gama/commit/9509a07ee) - [DEB] Better clean-up after install Also, add 'gama-headless' in system PATH
* [b64b960ac](https://github.com/gama-platform/gama/commit/b64b960ac) - Fix color printing
* [880522a9f](https://github.com/gama-platform/gama/commit/880522a9f) - [GHA MAC] Process only files flagged in pre-sign job ci release
* [8611c6be7](https://github.com/gama-platform/gama/commit/8611c6be7) - [GHA DEB] Change postrm file permission ci release
* [0d9973e80](https://github.com/gama-platform/gama/commit/0d9973e80) - [MAC SIGN] Use absolute path for source txt file
* [167513de8](https://github.com/gama-platform/gama/commit/167513de8) - [GHA REL] Pass Github's var to bash env one ci release
* [5812716cb](https://github.com/gama-platform/gama/commit/5812716cb) - Revert "[MAC SIGN] Use absolute path for source txt file"
* [350ed40fc](https://github.com/gama-platform/gama/commit/350ed40fc) - [GHA] Fix publish string var usage ci release
* [57835d20a](https://github.com/gama-platform/gama/commit/57835d20a) - Fix some issues on unuserialize
* [ccad589fa](https://github.com/gama-platform/gama/commit/ccad589fa) - [GHA] Fix publish string var usage ci release
* [585f5ed38](https://github.com/gama-platform/gama/commit/585f5ed38) - [GHA REL] Fix echo var instead of command ci release
* [1b9794ff5](https://github.com/gama-platform/gama/commit/1b9794ff5) - [GHA REL] Add linux zip in gama-zip-builds artifact Last thing missing for publish script ci release
* [6779c531c](https://github.com/gama-platform/gama/commit/6779c531c) - [GHA] Fix publish string var usage ci release
* [ff9fb14fe](https://github.com/gama-platform/gama/commit/ff9fb14fe) - [GHA REL] Auto-scale archive upload loop ci release
* [b33f47921](https://github.com/gama-platform/gama/commit/b33f47921) - [GHA DEB] Fix post remove script Fix deadlock script from bad copy-paste
* [f2844873d](https://github.com/gama-platform/gama/commit/f2844873d) - [GHA] Add auto-test deb install/remove package ci release
* [dc7c65c22](https://github.com/gama-platform/gama/commit/dc7c65c22) - [PUB] Fix macOS loop Empty cells in array are skipped in bash, which was missing some of our builds ci release
* [71b32ae57](https://github.com/gama-platform/gama/commit/71b32ae57) - [DEB] Copy icon in product Fix missing icon in drawer and task bar
* [53ac2dae5](https://github.com/gama-platform/gama/commit/53ac2dae5) - [GHA DEB] Fix test installer job
* [4f8f307c4](https://github.com/gama-platform/gama/commit/4f8f307c4) - [DEB] Add GPL3 copyright in release ci release
* [ccc131834](https://github.com/gama-platform/gama/commit/ccc131834) - [GHA DEB] Install local deb can't be chained in command ci release
* [4c374cab3](https://github.com/gama-platform/gama/commit/4c374cab3) - address [#3360](https://github.com/gama-platform/gama/issues/3360)
* [fe6782a2d](https://github.com/gama-platform/gama/commit/fe6782a2d) - [DEB] Add Dependency and conflicts Will install JDK 17 automatically for light version and replace version w/ JDK if already present
* [fd1ea5832](https://github.com/gama-platform/gama/commit/fd1ea5832) - [GHA DEB] Apply previous commit for w/ JDK on the fly ci release
* [923f51b9e](https://github.com/gama-platform/gama/commit/923f51b9e) - [GHA DEB] Explicit update apt database Prevent current error downloading inexisting package ci release
* [4fcef7daa](https://github.com/gama-platform/gama/commit/4fcef7daa) - [GHA DEB] Fix path relative path in headless helper We know where GAMA is install, so we can hard-code it and limit future problem ci release
* [990650117](https://github.com/gama-platform/gama/commit/990650117) - fixing typos and error messages in tcp skill
* [ed975e4e4](https://github.com/gama-platform/gama/commit/ed975e4e4) - [GHA DEB] Fix fix path in headless helper for jdk build Set full path for the JDK embedded binary ci release
* [40099a5f8](https://github.com/gama-platform/gama/commit/40099a5f8) - Update TcpSkill.java
* [77638d097](https://github.com/gama-platform/gama/commit/77638d097) - [GHA DEB] Fix fix path in headless helper for jdk build v2 Forgot to remove previous command which was to fix... 🙈 ci release
* [d3da9813f](https://github.com/gama-platform/gama/commit/d3da9813f) - [HEADLESS] Add catch if not running JDK 17
* [98eaa00be](https://github.com/gama-platform/gama/commit/98eaa00be) - [GHA DEB TEST] Update Java Env before running test ci release
* [05324c17c](https://github.com/gama-platform/gama/commit/05324c17c) - [GHA DEB] Fix switching java version Do for Debian installer test job ci release
* [b47e22bd9](https://github.com/gama-platform/gama/commit/b47e22bd9) - gamalistener, try with json format standardized
* [67dd3df30](https://github.com/gama-platform/gama/commit/67dd3df30) - [1.8.1] Cherrypick new ISSUE_TEMPLATE files
* [d4750ea51](https://github.com/gama-platform/gama/commit/d4750ea51) - [GHA RELEASE] Add format for ArchLinux based ci release
* [594da79e2](https://github.com/gama-platform/gama/commit/594da79e2) - [GHA] Parallize better linux jobs No need to wait for debian installer test to start packaging for ArchLinux
* [2aa74390e](https://github.com/gama-platform/gama/commit/2aa74390e) - Fixing issue [#3288](https://github.com/gama-platform/gama/issues/3288)
* [9df63faaf](https://github.com/gama-platform/gama/commit/9df63faaf) - Revert d4750ea51
* [56fc5c3ea](https://github.com/gama-platform/gama/commit/56fc5c3ea) - Fix previous revert
* [0f456db01](https://github.com/gama-platform/gama/commit/0f456db01) - fixes [#3357](https://github.com/gama-platform/gama/issues/3357) - propose a rename_file and a copy_file operators
* [4996d15f2](https://github.com/gama-platform/gama/commit/4996d15f2) - [GHA] Finish removing ArchLinux packages ci release
* [0b3ab4333](https://github.com/gama-platform/gama/commit/0b3ab4333) - [HEAD] Port ummisco.gama.product wrapper to w/jdk version + Check JDK version + catch -write-xmi option + Update copyright year everywhere
* [313ae572b](https://github.com/gama-platform/gama/commit/313ae572b) - Fixes [#3366](https://github.com/gama-platform/gama/issues/3366) by providing a correct copy of function calls
* [456b96840](https://github.com/gama-platform/gama/commit/456b96840) - add a warning for the projection of grids (related to issue [#3345](https://github.com/gama-platform/gama/issues/3345))
* [6e78ecd57](https://github.com/gama-platform/gama/commit/6e78ecd57) - Address  issue  [#90](https://github.com/gama-platform/gama/issues/90) of the GAMA  website: generation of the documentation of skills' actions
* [dd33b001e](https://github.com/gama-platform/gama/commit/dd33b001e) - Fix the restoration of simulations from files
* [acda6dbe1](https://github.com/gama-platform/gama/commit/acda6dbe1) - complement for [#3366](https://github.com/gama-platform/gama/issues/3366)
* [eeb3d7f9f](https://github.com/gama-platform/gama/commit/eeb3d7f9f) - Reinstiates the -Duse_native_opengl_window flag (false by default)
* [29219efd1](https://github.com/gama-platform/gama/commit/29219efd1) - updated documentation for copy/rename
* [c3a8f544c](https://github.com/gama-platform/gama/commit/c3a8f544c) - should fix issue [#102](https://github.com/gama-platform/gama/issues/102) (of the documentation) : improve the paring of files constructors to avoid displaying empty example block
* [ee2732065](https://github.com/gama-platform/gama/commit/ee2732065) - fixes [#3355](https://github.com/gama-platform/gama/issues/3355): keep the order of the experiments in a file
* [baabbd002](https://github.com/gama-platform/gama/commit/baabbd002) - updated file operators and examples
* [f49e3680e](https://github.com/gama-platform/gama/commit/f49e3680e) - More trials to make GLCanvas and NEWTCanvas coexist...
* [c86d2a6e1](https://github.com/gama-platform/gama/commit/c86d2a6e1) - Update Copyright year in Info.plist
* [cb38badf5](https://github.com/gama-platform/gama/commit/cb38badf5) - Working on GamaWeb HelloWorld
* [0af9ed4c3](https://github.com/gama-platform/gama/commit/0af9ed4c3) - Fixes [#3370](https://github.com/gama-platform/gama/issues/3370) by setting a default workspace name
* [bd8dc664f](https://github.com/gama-platform/gama/commit/bd8dc664f) - fixes [#3342](https://github.com/gama-platform/gama/issues/3342) for opengl
* [2f23142be](https://github.com/gama-platform/gama/commit/2f23142be) - Fix for [#3371](https://github.com/gama-platform/gama/issues/3371)
* [9cf7ecac4](https://github.com/gama-platform/gama/commit/9cf7ecac4) - [GHA JDK] Remove jdk check on gama-headless.sh w/ JDK build
* [d581b4e9c](https://github.com/gama-platform/gama/commit/d581b4e9c) - Fixed headless wrapper for windows [#3367](https://github.com/gama-platform/gama/issues/3367)
* [059fddae3](https://github.com/gama-platform/gama/commit/059fddae3) - [LIN] Apply workaround and fix [#3373](https://github.com/gama-platform/gama/issues/3373)
* [ecb0b0c98](https://github.com/gama-platform/gama/commit/ecb0b0c98) - address [#3372](https://github.com/gama-platform/gama/issues/3372)
* [7a3eee23a](https://github.com/gama-platform/gama/commit/7a3eee23a) - add more possibilities (and examples) for pie charts (related to issue [#3343](https://github.com/gama-platform/gama/issues/3343))
* [dad367de1](https://github.com/gama-platform/gama/commit/dad367de1) - [HEADLESS] More permissive JDK check Was very strict on the name format, but it can create some issues like for AlpineLinux which is used as based for GAMA Dockers ci release
* [22c941cbb](https://github.com/gama-platform/gama/commit/22c941cbb) - Adresses #3337, #3353, [#3358](https://github.com/gama-platform/gama/issues/3358). Please test and close issues if ok
* [93ccdf7b6](https://github.com/gama-platform/gama/commit/93ccdf7b6) - Adds native Apple Silicon launcher
* [cbe2ec283](https://github.com/gama-platform/gama/commit/cbe2ec283) - Fixes [#3338](https://github.com/gama-platform/gama/issues/3338). Better display of editor buttons on Windows
* [9fd1124ca](https://github.com/gama-platform/gama/commit/9fd1124ca) - Fixes [#2984](https://github.com/gama-platform/gama/issues/2984).
* [3621175a2](https://github.com/gama-platform/gama/commit/3621175a2) - complement for [#2984](https://github.com/gama-platform/gama/issues/2984)
* [7d50289d7](https://github.com/gama-platform/gama/commit/7d50289d7) - fixes a problem with pie chart and background color
* [4ddf06ceb](https://github.com/gama-platform/gama/commit/4ddf06ceb) - Documenting [#3342](https://github.com/gama-platform/gama/issues/3342)
* [30f266ef1](https://github.com/gama-platform/gama/commit/30f266ef1) - Working on GAMAWeb Client (WIP)
* [f2a9baf4c](https://github.com/gama-platform/gama/commit/f2a9baf4c) - clean gis data of road traffic tuto
* [2b46fa03e](https://github.com/gama-platform/gama/commit/2b46fa03e) - update of the processor to manage  better some exotic data type returned by  operators
* [ac91e928a](https://github.com/gama-platform/gama/commit/ac91e928a) - fixes data for traffic tutorial
* [14dee4ea6](https://github.com/gama-platform/gama/commit/14dee4ea6) - Addresses the continuation of [#3337](https://github.com/gama-platform/gama/issues/3337)
* [e2585a287](https://github.com/gama-platform/gama/commit/e2585a287) - New feature : capability  to send HTTP request (e.g. to  Web service)
* [a15a507ad](https://github.com/gama-platform/gama/commit/a15a507ad) - Improves the handling of NEWT Windows when going fullscreen
* [3f4aa1e10](https://github.com/gama-platform/gama/commit/3f4aa1e10) - gama listener launch experiment without parameter input from xml of headless
* [c34e95e64](https://github.com/gama-platform/gama/commit/c34e95e64) - MapBox Client WIP (Code cleaning)
* [8d5a571dc](https://github.com/gama-platform/gama/commit/8d5a571dc) - Update doc / processor to generate pdf
* [cdb2394eb](https://github.com/gama-platform/gama/commit/cdb2394eb) - Reorganizes the display views:
* [89a1811b9](https://github.com/gama-platform/gama/commit/89a1811b9) - Remove RFile and the RCaller lib from GAMA The access to R is delegated to the external plugin (cF. experimental)
* [11b2a5f3d](https://github.com/gama-platform/gama/commit/11b2a5f3d) - MapBox v1.0 Proof of concept
* [74d1aaf04](https://github.com/gama-platform/gama/commit/74d1aaf04) - Fixes [#3365](https://github.com/gama-platform/gama/issues/3365).
* [2eff8d5b3](https://github.com/gama-platform/gama/commit/2eff8d5b3) - Remove rotation in ants
* [8680a1822](https://github.com/gama-platform/gama/commit/8680a1822) - Fixes [#3383](https://github.com/gama-platform/gama/issues/3383)
* [8c0ba94ad](https://github.com/gama-platform/gama/commit/8c0ba94ad) - Hides some very little used preferences from the prefs view
* [27d562bed](https://github.com/gama-platform/gama/commit/27d562bed) - Add a simple example of usage of the driving skill
* [e24264186](https://github.com/gama-platform/gama/commit/e24264186) - Suppresses some harmless warnings.
* [77cc9e6ef](https://github.com/gama-platform/gama/commit/77cc9e6ef) - improve visual aspect of genstar example model
* [6c365bf68](https://github.com/gama-platform/gama/commit/6c365bf68) - Improve the visual aspect of pedestrian models
* [bbba98d88](https://github.com/gama-platform/gama/commit/bbba98d88) - [CLEAN] Remove unsused package
* [834b9c5d5](https://github.com/gama-platform/gama/commit/834b9c5d5) - Documentation fixing [#3002](https://github.com/gama-platform/gama/issues/3002)
* [af94d59e2](https://github.com/gama-platform/gama/commit/af94d59e2) - #3384 please test
* [dd0d054b1](https://github.com/gama-platform/gama/commit/dd0d054b1) - #3384 missing file, sorry benoit
* [9d5b9aee6](https://github.com/gama-platform/gama/commit/9d5b9aee6) - Fixing Table Of Content  (https://github.com/gama-platform/gama/wiki/BuiltInArchitectures)
* [c7047abef](https://github.com/gama-platform/gama/commit/c7047abef) - Documentation fixing [#3002](https://github.com/gama-platform/gama/issues/3002)
* [715569f7a](https://github.com/gama-platform/gama/commit/715569f7a) - Fixes [#3385](https://github.com/gama-platform/gama/issues/3385) (keeping a cache of the built-in doc)
* [f243a1092](https://github.com/gama-platform/gama/commit/f243a1092) - fix [#3387](https://github.com/gama-platform/gama/issues/3387)
* [37fe21e21](https://github.com/gama-platform/gama/commit/37fe21e21) - Fixes [#3386](https://github.com/gama-platform/gama/issues/3386) by removing the "classical" built-in equations
* [0cafd2c08](https://github.com/gama-platform/gama/commit/0cafd2c08) - Fixes [#3346](https://github.com/gama-platform/gama/issues/3346) -- but not the "frontmost display" part.
* [ab92bc74f](https://github.com/gama-platform/gama/commit/ab92bc74f) - remove the parallel computation in the hydrological model (issue [#3380](https://github.com/gama-platform/gama/issues/3380))
* [dd2504b18](https://github.com/gama-platform/gama/commit/dd2504b18) - Modified ODE models
* [44f2476c3](https://github.com/gama-platform/gama/commit/44f2476c3) - Fixes [#3388](https://github.com/gama-platform/gama/issues/3388)
* [e99eb13e2](https://github.com/gama-platform/gama/commit/e99eb13e2) - Fixes [#3389](https://github.com/gama-platform/gama/issues/3389).
* [4a43bc61d](https://github.com/gama-platform/gama/commit/4a43bc61d) - Remove one of the Websocket used to get the simulation output
* [42da666f8](https://github.com/gama-platform/gama/commit/42da666f8) - Prevents native physics models to hang on quitting on macOS and Linux
* [3797afd1c](https://github.com/gama-platform/gama/commit/3797afd1c) - Fix Incremental Model lightning
* [221dd3a3d](https://github.com/gama-platform/gama/commit/221dd3a3d) - [GEN*] Clean javadoc Change from bad HTML to full MarkDown
* [b0470d18a](https://github.com/gama-platform/gama/commit/b0470d18a) - Update Serializer to add the possibility to export into JSON
* [c73edd053](https://github.com/gama-platform/gama/commit/c73edd053) - Add lib in the META-INF for JSON export
* [0a140cdf1](https://github.com/gama-platform/gama/commit/0a140cdf1) - updated ODE test models
* [c8fac62a0](https://github.com/gama-platform/gama/commit/c8fac62a0) - [MAC SIGN] Clear *.tmp jar files - Fix [#3377](https://github.com/gama-platform/gama/issues/3377) ci release
* [dcc3bf6af](https://github.com/gama-platform/gama/commit/dcc3bf6af) - [MAC SIGN] Clear *.tmp jar files - Fix [#3377](https://github.com/gama-platform/gama/issues/3377) v2 ci release
* [1a1440f40](https://github.com/gama-platform/gama/commit/1a1440f40) - Fixes #3397. Fixes [#3391](https://github.com/gama-platform/gama/issues/3391).
* [c2cd82f6d](https://github.com/gama-platform/gama/commit/c2cd82f6d) - Fixes [#3399](https://github.com/gama-platform/gama/issues/3399).
* [da7efad7f](https://github.com/gama-platform/gama/commit/da7efad7f) - Follow-up previous commit
* [f9d8fdaf1](https://github.com/gama-platform/gama/commit/f9d8fdaf1) - improve the visual aspect of OBj file loading model (size of the world)
* [04c966784](https://github.com/gama-platform/gama/commit/04c966784) - fixes the path to the file used for the download data model
* [16b998ef6](https://github.com/gama-platform/gama/commit/16b998ef6) - Update l-tri light
* [960332aa5](https://github.com/gama-platform/gama/commit/960332aa5) - update mapquest appkey
* [a374890ca](https://github.com/gama-platform/gama/commit/a374890ca) - [DOC] Fix html tag for documentation ci docs
* [c570b227d](https://github.com/gama-platform/gama/commit/c570b227d) - fix [#3402](https://github.com/gama-platform/gama/issues/3402)
* [96d937f1c](https://github.com/gama-platform/gama/commit/96d937f1c) - MInor visuale change
* [7a70ab9fa](https://github.com/gama-platform/gama/commit/7a70ab9fa) - Add a link between core and serialize to use xstream to Jsonify some objects
* [8c3623108](https://github.com/gama-platform/gama/commit/8c3623108) - Fixes [#3404](https://github.com/gama-platform/gama/issues/3404) by using 'invokeLater' rather than 'invokeAndWait' in AWT
* [f8a3dce85](https://github.com/gama-platform/gama/commit/f8a3dce85) - Updater Jsoner for colors
* [a5409dda7](https://github.com/gama-platform/gama/commit/a5409dda7) - Minor visual change and setting of camera for Toy Model library
* [583877ca5](https://github.com/gama-platform/gama/commit/583877ca5) - improve the visual aspect of model Ant foraging in charts
* [071a2fd0e](https://github.com/gama-platform/gama/commit/071a2fd0e) - Fixing headless wrapper for windows without JDK
* [e8132d269](https://github.com/gama-platform/gama/commit/e8132d269) - Add a new operator (and model) to test the reachability of a web address
* [3023f3eb9](https://github.com/gama-platform/gama/commit/3023f3eb9) - Fixed headless wrapper again
* [b92aef002](https://github.com/gama-platform/gama/commit/b92aef002) - Moves GamaObjFile to core (from opengl)
* [657b9648d](https://github.com/gama-platform/gama/commit/657b9648d) - Follow up to the last commit
* [9b7d99b0f](https://github.com/gama-platform/gama/commit/9b7d99b0f) - Fix [#3403](https://github.com/gama-platform/gama/issues/3403) by initializing the torus in the Field DiffusionContext
* [927cacde1](https://github.com/gama-platform/gama/commit/927cacde1) - fix [#3407](https://github.com/gama-platform/gama/issues/3407) , change error meesage of unavailable display type to warning
* [8b0489e05](https://github.com/gama-platform/gama/commit/8b0489e05) - enables to define the maximal y value for radar chart (chart.... y_range: 100) - related to: [#3408](https://github.com/gama-platform/gama/issues/3408)
* [df186ccc7](https://github.com/gama-platform/gama/commit/df186ccc7) - typos in library models
* [b9f590c02](https://github.com/gama-platform/gama/commit/b9f590c02) - clean data of Buildings of Montpellier
* [306251231](https://github.com/gama-platform/gama/commit/306251231) - Remove client server code from GAMA source (now in
* [34ec62fc6](https://github.com/gama-platform/gama/commit/34ec62fc6) - for [#3410](https://github.com/gama-platform/gama/issues/3410)
* [e02fb9a7c](https://github.com/gama-platform/gama/commit/e02fb9a7c) - Fixes [#3400](https://github.com/gama-platform/gama/issues/3400) by introducing the new 'text' statement in parameters
* [478c5fe97](https://github.com/gama-platform/gama/commit/478c5fe97) - Update  doc and  processor to display some missing statements: address issue  [#92](https://github.com/gama-platform/gama/issues/92) of the website
* [aabf346c7](https://github.com/gama-platform/gama/commit/aabf346c7) - for [#3410](https://github.com/gama-platform/gama/issues/3410)
* [43c47995e](https://github.com/gama-platform/gama/commit/43c47995e) - [FIX] Remove need of removed HTML page for Headless
* [dac13ed7e](https://github.com/gama-platform/gama/commit/dac13ed7e) - Fix [#3410](https://github.com/gama-platform/gama/issues/3410)
* [02602bd36](https://github.com/gama-platform/gama/commit/02602bd36) - fixing [#3379](https://github.com/gama-platform/gama/issues/3379)
* [1c8d6d008](https://github.com/gama-platform/gama/commit/1c8d6d008) - Improves the TextDisplayer for parameters. Adds a new splash screen.
* [0a9c772f6](https://github.com/gama-platform/gama/commit/0a9c772f6) - updated ODE library models
* [4291b6b52](https://github.com/gama-platform/gama/commit/4291b6b52) - Update  doc of the  Rules architecture
* [d6d8646c8](https://github.com/gama-platform/gama/commit/d6d8646c8) - Fixes [#3392](https://github.com/gama-platform/gama/issues/3392) by adding a small delay to static layers
* [1aac29cf4](https://github.com/gama-platform/gama/commit/1aac29cf4) - fixing broken is_reachable + model
* [b3d7d12cb](https://github.com/gama-platform/gama/commit/b3d7d12cb) - Update TestWebAddress.gaml
* [bcffa2910](https://github.com/gama-platform/gama/commit/bcffa2910) - Update Comodel Example (Populations Mutated).gaml
* [15960462d](https://github.com/gama-platform/gama/commit/15960462d) - Add dynamic: true to camera in order that it can be moved from  process
* [0b00905a9](https://github.com/gama-platform/gama/commit/0b00905a9) - Addresses [#3376](https://github.com/gama-platform/gama/issues/3376). Please test !
* [577dfb5c0](https://github.com/gama-platform/gama/commit/577dfb5c0) - Added example for Stochastic Differential Equations
* [f61b9c37f](https://github.com/gama-platform/gama/commit/f61b9c37f) - Follow up on [#3376](https://github.com/gama-platform/gama/issues/3376)
* [46c311354](https://github.com/gama-platform/gama/commit/46c311354) - Repair the  connection with MYSQL
* [1eeb44956](https://github.com/gama-platform/gama/commit/1eeb44956) - Prevents problems in non-NEWT Windows
* [0a7366954](https://github.com/gama-platform/gama/commit/0a7366954) - [HEADLESS] Finish fix [#3376](https://github.com/gama-platform/gama/issues/3376) Link to 0b00905a9317ac03f68a1839e04762d3a9138f54
* [7fcbb1562](https://github.com/gama-platform/gama/commit/7fcbb1562) - [HEADLESS] Fix batch simulations not starting Link to 1eeb4495690e10eb57b07643fb1fa601eae870df - HeadlessExperimentController.java
* [db74a08ba](https://github.com/gama-platform/gama/commit/db74a08ba) - update database model for Postresql/postgis
* [7cfc8a08e](https://github.com/gama-platform/gama/commit/7cfc8a08e) - Fixes [#3411](https://github.com/gama-platform/gama/issues/3411).
* [a602503c2](https://github.com/gama-platform/gama/commit/a602503c2) - Removes some useless preferences + improves slider presentation
* [f6aae1234](https://github.com/gama-platform/gama/commit/f6aae1234) - fix [#3413](https://github.com/gama-platform/gama/issues/3413)
* [a6dba9fc3](https://github.com/gama-platform/gama/commit/a6dba9fc3) - Fixes an incorrect snapshot operation in opengl
* [ad7ff429d](https://github.com/gama-platform/gama/commit/ad7ff429d) - real fix for [#3407](https://github.com/gama-platform/gama/issues/3407) and some other toy comodel which has myself computation issue in creation of micro experiment
* [c6d8366b1](https://github.com/gama-platform/gama/commit/c6d8366b1) - update tree and season toy model
* [2c8ec9cb0](https://github.com/gama-platform/gama/commit/2c8ec9cb0) - Update Databases : remove Oracle  and SQL Server support from GAMA core The support has been moved in a dedicated experimental plugin
* [c15417eee](https://github.com/gama-platform/gama/commit/c15417eee) - update databasr project
* [3422b50da](https://github.com/gama-platform/gama/commit/3422b50da) - gamalistener: add reload, paramset
* [365cc80ab](https://github.com/gama-platform/gama/commit/365cc80ab) - [DOC] Generate doc every Saturday midnight
* [5ad72a9e6](https://github.com/gama-platform/gama/commit/5ad72a9e6) - Simple changes for debugging and improving toolbar behavior
* [3c1af2dc9](https://github.com/gama-platform/gama/commit/3c1af2dc9) - gamalistener: add params when launch, interactive mode
* [4d3af63e2](https://github.com/gama-platform/gama/commit/4d3af63e2) - [DOC] Rename exhaustive index md filename ci docs
* [0fea79018](https://github.com/gama-platform/gama/commit/0fea79018) - Fixes a type problem on `all_indexes_of`
* [c76d955db](https://github.com/gama-platform/gama/commit/c76d955db) - gamalistener some minorr cleanup
* [4a0bd1ce9](https://github.com/gama-platform/gama/commit/4a0bd1ce9) - [JDK] Move release M1 on new JDK 17.0.3-7 LTS Same as every other release
* [26fc422c2](https://github.com/gama-platform/gama/commit/26fc422c2) - Refactor of  the databases : rely on Geotools for MySQL and POSTGRES/POSTGIS connection - remove the external library for mysql
* [0ecdf213e](https://github.com/gama-platform/gama/commit/0ecdf213e) - Remove the "support" of spatialite... sqlite is kept,  but  not its spatial component
* [44accb3e6](https://github.com/gama-platform/gama/commit/44accb3e6) - remove MySQL connector lib from  build.properties  as it  is not used anymore
* [ff3b41127](https://github.com/gama-platform/gama/commit/ff3b41127) - Clean database code
* [4b98046fd](https://github.com/gama-platform/gama/commit/4b98046fd) - Remove preferences about spacialite in the preferences model
* [4b5a826e9](https://github.com/gama-platform/gama/commit/4b5a826e9) - [HEADLESS] Make wrapper executable file Remove the need to launch it with 'bash ./gama-headless.sh'
* [a40087a78](https://github.com/gama-platform/gama/commit/a40087a78) - [REALEASE] Update predatorPrey xml sample More coherent with new documentation
* [0d5cae104](https://github.com/gama-platform/gama/commit/0d5cae104) - [HEADLESS] Remove '-write-xmi' from help message Don't know how to use it, what it is for, nor anything
* [3d39a5390](https://github.com/gama-platform/gama/commit/3d39a5390) - Fix bat headless script [#3393](https://github.com/gama-platform/gama/issues/3393)
* [017238a1e](https://github.com/gama-platform/gama/commit/017238a1e) - add a test in the driving skill to avoid an error
* [a505ed678](https://github.com/gama-platform/gama/commit/a505ed678) - gamalistener add param when reload, add crs in output
* [7f5f1a5a8](https://github.com/gama-platform/gama/commit/7f5f1a5a8) - fixes [#3419](https://github.com/gama-platform/gama/issues/3419)
* [bbd38c85b](https://github.com/gama-platform/gama/commit/bbd38c85b) - [Headless Batch] Doesn't encode URI - Related [#3417](https://github.com/gama-platform/gama/issues/3417)
* [a2114b807](https://github.com/gama-platform/gama/commit/a2114b807) - raw message for tcp server
* [cb23c9213](https://github.com/gama-platform/gama/commit/cb23c9213) - Update GIS Data with .prj file
* [670addd83](https://github.com/gama-platform/gama/commit/670addd83) - allows to load color from OSM data
* [a67b137d6](https://github.com/gama-platform/gama/commit/a67b137d6) - Update ImageUtils.java
* [6800661db](https://github.com/gama-platform/gama/commit/6800661db) - Fixes [#3232](https://github.com/gama-platform/gama/issues/3232) and simplifies some layer operations in OpenGL
* [4128c8462](https://github.com/gama-platform/gama/commit/4128c8462) - Makes sure all flags are logged when they are loaded.
* [b22584674](https://github.com/gama-platform/gama/commit/b22584674) - Avoids an SWT error at the end of experiments
* [96a911186](https://github.com/gama-platform/gama/commit/96a911186) - Reestablishes mouselistener in the SWT-implementation of JOGL displays.
* [19daec602](https://github.com/gama-platform/gama/commit/19daec602) - Adresses an issue of "sticky CTRL key" on macOS
* [3651574bd](https://github.com/gama-platform/gama/commit/3651574bd) - Corrects various issues introduced in the previous commit on NEWT
* [1f2a3f0fa](https://github.com/gama-platform/gama/commit/1f2a3f0fa) - Fixes [#3238](https://github.com/gama-platform/gama/issues/3238).
* [ad4d1d614](https://github.com/gama-platform/gama/commit/ad4d1d614) - try to fix [#3224](https://github.com/gama-platform/gama/issues/3224)
* [eac9f2cf1](https://github.com/gama-platform/gama/commit/eac9f2cf1) - Updates the icon on macOS to adhere to the new standards
* [7855a8c84](https://github.com/gama-platform/gama/commit/7855a8c84) - Complete new implementation of OpenGL displays using NEWT Windows
* [859136f6f](https://github.com/gama-platform/gama/commit/859136f6f) - Fixes [#3236](https://github.com/gama-platform/gama/issues/3236)
* [bb03ec4ef](https://github.com/gama-platform/gama/commit/bb03ec4ef) - fixes [#3236](https://github.com/gama-platform/gama/issues/3236)
* [e904f1773](https://github.com/gama-platform/gama/commit/e904f1773) - fixes [#3035](https://github.com/gama-platform/gama/issues/3035)
* [c6f72a46e](https://github.com/gama-platform/gama/commit/c6f72a46e) - Fixes a blocking bug when opening chart editors (left side properties)
* [88e2146ac](https://github.com/gama-platform/gama/commit/88e2146ac) - Addresses [#3061](https://github.com/gama-platform/gama/issues/3061) by allowing to change the background color of titles
* [7ecd61f91](https://github.com/gama-platform/gama/commit/7ecd61f91) - fixes [#3224](https://github.com/gama-platform/gama/issues/3224)
* [01d96fab2](https://github.com/gama-platform/gama/commit/01d96fab2) - Fixes [#3228](https://github.com/gama-platform/gama/issues/3228)
* [bf803ced0](https://github.com/gama-platform/gama/commit/bf803ced0) - [MAC] Upgrade to XCode 13 Didn't saw that it was installed, but not used...
* [9e9c08416](https://github.com/gama-platform/gama/commit/9e9c08416) - [MAC] Optimisation of mac-sign algo Check .jar file to see if needed to be open to sign files. If not, skip jar
* [a397af0dc](https://github.com/gama-platform/gama/commit/a397af0dc) - [GHA] Small artefact transfert optimization MacOS actions doesn't download every zip made, but just the MacOS' ones. Should save more or less 30 seconds, but make the pipeline cleaner
* [558073abc](https://github.com/gama-platform/gama/commit/558073abc) - [MAC] Fix signing actions upload Forgot the working dir... Sorry
* [a3f2151b7](https://github.com/gama-platform/gama/commit/a3f2151b7) - [MAC] Fix w/ JDK packaging I forgot a crappy little tiny dash.. 🙃🙃🙃
* [f300a357a](https://github.com/gama-platform/gama/commit/f300a357a) - [MAC] Validate plist before signing app
* [caaf9e8c0](https://github.com/gama-platform/gama/commit/caaf9e8c0) - [GHA] Re-Add release command when manually triggered
* [fee008e59](https://github.com/gama-platform/gama/commit/fee008e59) - [GHA] Fix 'ci' build detection
* [17a82fcf7](https://github.com/gama-platform/gama/commit/17a82fcf7) - [TRAVIS] Update release scripts 'thePath' variable is managed outside the script mac releases are .dmg file
* [9bc18a9bd](https://github.com/gama-platform/gama/commit/9bc18a9bd) - [GHA] Exchange artefacts from 'signed' to 'publish' job
* [407c8ae5a](https://github.com/gama-platform/gama/commit/407c8ae5a) - [GHA] Clean mac zip after being extracted
* [0ff7ec595](https://github.com/gama-platform/gama/commit/0ff7ec595) - [RELEASE] Fix script for new Mac dmg
* [5063cb090](https://github.com/gama-platform/gama/commit/5063cb090) - [GHA] Fix missing signing script Missing from build job to sign job
* [547859b64](https://github.com/gama-platform/gama/commit/547859b64) - [GHA] Use variable path in action scripts Not relative broken path anymore
* [44c1c058e](https://github.com/gama-platform/gama/commit/44c1c058e) - [GHA] Clean workspace between two signing
* [dff9a4c26](https://github.com/gama-platform/gama/commit/dff9a4c26) - [MAC] Fix missing entitlements file
* [1a5e810f0](https://github.com/gama-platform/gama/commit/1a5e810f0) - [GHA] Better use secrets And start remove debug splitting
* [225234562](https://github.com/gama-platform/gama/commit/225234562) - [GHA] Split macos certificats steps - debug purpose
* [047c034c9](https://github.com/gama-platform/gama/commit/047c034c9) - Reverts the developments made for #3210 and [#3193](https://github.com/gama-platform/gama/issues/3193)
* [2c9c042c5](https://github.com/gama-platform/gama/commit/2c9c042c5) - Simplifies the creation of fullscreen shells
* [0057f151d](https://github.com/gama-platform/gama/commit/0057f151d) - [GHA] Bring back double dashes probably eaten by macos ;)
* [f759a459c](https://github.com/gama-platform/gama/commit/f759a459c) - [GHA] Doesnt use 'working-directory' cf. https://github.com/actions/upload-artifact/issues/246
* [a654a8ffa](https://github.com/gama-platform/gama/commit/a654a8ffa) - [GHA] Debug display files I make this commit on a terminal from my phone :3
* [865e313e9](https://github.com/gama-platform/gama/commit/865e313e9) - [GHA] Detect build artefacts - n2
* [643c93c51](https://github.com/gama-platform/gama/commit/643c93c51) - [GHA] Detect build artefacts
* [917c6fcef](https://github.com/gama-platform/gama/commit/917c6fcef) - [GHA] Update upload archive env path
* [0d6b74a9f](https://github.com/gama-platform/gama/commit/0d6b74a9f) - [GHA] Manual check bool condition If true == true...
* [3630bca8f](https://github.com/gama-platform/gama/commit/3630bca8f) - [GHA] No encapsulation in steps' if Seems to prevent correct boolean execution
* [062c31a13](https://github.com/gama-platform/gama/commit/062c31a13) - [GHA] Add some verbose debug
* [879566d79](https://github.com/gama-platform/gama/commit/879566d79) - [GHA] Fix if condition syntax
* [4c95046ba](https://github.com/gama-platform/gama/commit/4c95046ba) - [GHA] Fix YAML file indentation
* [66a3a3ced](https://github.com/gama-platform/gama/commit/66a3a3ced) - [GHA] Implement MacOS signing middle job First launch, will probably fail
* [99ef9bcd6](https://github.com/gama-platform/gama/commit/99ef9bcd6) - [GHA] Make zip archive outside publish.sh withJDK is needed to sign with MacOS, so we generate it before
* [3648883f1](https://github.com/gama-platform/gama/commit/3648883f1) - [DEL] Remove useless workflow Accendently added for MacBook
* [00f408b84](https://github.com/gama-platform/gama/commit/00f408b84) - [GHA] Use JDK maven cache option Remove one action, and it'll be maintained
* [b94b7bbe9](https://github.com/gama-platform/gama/commit/b94b7bbe9) - [MacSIGN] Push inactivated apple sign tools I prefer to setup everything from my Linux ;)
* [e9b2d1af5](https://github.com/gama-platform/gama/commit/e9b2d1af5) - [ECLIPSE] Reapply 8013f865f (removed by merge)
* [c8811dc6a](https://github.com/gama-platform/gama/commit/c8811dc6a) - [Eclipse] Fix endline format Switch to standard UTF-8 line the rest of the repo
* [8013f865f](https://github.com/gama-platform/gama/commit/8013f865f) - [ECLIPSE] Remove per os RAM args - Fix [#3220](https://github.com/gama-platform/gama/issues/3220)
* [98e1e9181](https://github.com/gama-platform/gama/commit/98e1e9181) - Prevents views from being asked to close two or more times
* [d05036c75](https://github.com/gama-platform/gama/commit/d05036c75) - Enhancements to remove hidden exceptions in experiments lifecycles
* [f313a033e](https://github.com/gama-platform/gama/commit/f313a033e) - minor fixes
* [dabbb53f5](https://github.com/gama-platform/gama/commit/dabbb53f5) - Fixes [#3210](https://github.com/gama-platform/gama/issues/3210)
* [c1326ba29](https://github.com/gama-platform/gama/commit/c1326ba29) - [traffic] Avoid an exception in `ready_to_cross`
* [7b7d89800](https://github.com/gama-platform/gama/commit/7b7d89800) - [traffic] Remove overridden `die` action as it doesn't work
* [380968c3c](https://github.com/gama-platform/gama/commit/380968c3c) - fixes [#3094](https://github.com/gama-platform/gama/issues/3094)
* [651cac239](https://github.com/gama-platform/gama/commit/651cac239) - verify the 1.8.2 update site ci deploy missed a file
* [7a06ec4e1](https://github.com/gama-platform/gama/commit/7a06ec4e1) - verify the 1.8.2 update site ci deploy
* [08b89d65f](https://github.com/gama-platform/gama/commit/08b89d65f) - Fixes [#3198](https://github.com/gama-platform/gama/issues/3198) by rewiring createAgents() in ExperimentPopulation
* [157f4a5ab](https://github.com/gama-platform/gama/commit/157f4a5ab) - Add a tentative entitlements.plist file
* [fa20941c2](https://github.com/gama-platform/gama/commit/fa20941c2) - Workaround and fix for [#3195](https://github.com/gama-platform/gama/issues/3195).
* [48825ba05](https://github.com/gama-platform/gama/commit/48825ba05) - Resizes ExpandBar+Items asynchronously
* [421afc3d0](https://github.com/gama-platform/gama/commit/421afc3d0) - Removes useless variable
* [f3694a70f](https://github.com/gama-platform/gama/commit/f3694a70f) - Removes useless workaround (for [#2745](https://github.com/gama-platform/gama/issues/2745), not relevant anymore)
* [dd4808059](https://github.com/gama-platform/gama/commit/dd4808059) - Remove further DEBUG messages
* [04c5df346](https://github.com/gama-platform/gama/commit/04c5df346) - Small change in "building heatmap.gaml"
* [a5e57c827](https://github.com/gama-platform/gama/commit/a5e57c827) - Removing debug instructions
* [ac8242313](https://github.com/gama-platform/gama/commit/ac8242313) - Fixes [#3127](https://github.com/gama-platform/gama/issues/3127). gradient now behaves like LinearGradient in Java.
* [ea1527013](https://github.com/gama-platform/gama/commit/ea1527013) - Avoids an NPE when validating literal maps
* [f2f5a12be](https://github.com/gama-platform/gama/commit/f2f5a12be) - [traffic] Re-enable the safety check when crossing intersections
* [2cd38bc72](https://github.com/gama-platform/gama/commit/2cd38bc72) - [BUILD] Downgrade Eclipse base to 2021-03 - Fix [#3199](https://github.com/gama-platform/gama/issues/3199) JOGL doesn't seems to support latest 2021-06 version. Very likely that it'll never do and we will have to change the opengl stack inside GAMA soon
* [e1725d15b](https://github.com/gama-platform/gama/commit/e1725d15b) - Fixes [#3203](https://github.com/gama-platform/gama/issues/3203) by using the ManagementFactory class to retrieve max memory
* [db9e55258](https://github.com/gama-platform/gama/commit/db9e55258) - Fixes [#3204](https://github.com/gama-platform/gama/issues/3204)
* [369d94e32](https://github.com/gama-platform/gama/commit/369d94e32) - [traffic] Remove duplicate geometries in example shapefiles
* [a12551f48](https://github.com/gama-platform/gama/commit/a12551f48) - remove warnings in 2 models of the lib
* [8a3afe7df](https://github.com/gama-platform/gama/commit/8a3afe7df) - [traffic] Rework example models
* [55763ac75](https://github.com/gama-platform/gama/commit/55763ac75) - Fixes [#2980](https://github.com/gama-platform/gama/issues/2980). Tested on two different models.
* [e7488b3fb](https://github.com/gama-platform/gama/commit/e7488b3fb) - Fixes [#2300](https://github.com/gama-platform/gama/issues/2300) by allowing attributes to be specified in inspectors
* [768598f5d](https://github.com/gama-platform/gama/commit/768598f5d) - Completely fixes [#3017](https://github.com/gama-platform/gama/issues/3017). Please test.
* [41d3e9100](https://github.com/gama-platform/gama/commit/41d3e9100) - Completely closes [#3141](https://github.com/gama-platform/gama/issues/3141) by removing the non-existing var `messages`
* [3a7dd81de](https://github.com/gama-platform/gama/commit/3a7dd81de) - Fixes [#3194](https://github.com/gama-platform/gama/issues/3194). Please test.
* [4a68ba22a](https://github.com/gama-platform/gama/commit/4a68ba22a) - Fixes [#3190](https://github.com/gama-platform/gama/issues/3190) (again) by hiding meshes when inspecting
* [c8b479173](https://github.com/gama-platform/gama/commit/c8b479173) - Moves PlatformHelper to core and DPIHelper to ui.shared
* [1ef4cc4b7](https://github.com/gama-platform/gama/commit/1ef4cc4b7) - Gets rid of the blind usage of WorkbenchHelper.getSheet();
* [b970549da](https://github.com/gama-platform/gama/commit/b970549da) - Add a run(Callable<T>) to WorkbenchHelper
* [387593746](https://github.com/gama-platform/gama/commit/387593746) - Gets rid of the blind usage of WorkbenchHelper.getSheet();
* [dc2db7ba9](https://github.com/gama-platform/gama/commit/dc2db7ba9) - Gets rid of the blind usage of WorkbenchHelper.getSheet();
* [eccc90cf5](https://github.com/gama-platform/gama/commit/eccc90cf5) - Gets rid of the blind usage of WorkbenchHelper.getSheet();
* [7741c686a](https://github.com/gama-platform/gama/commit/7741c686a) - Gets rid of the blind usage of WorkbenchHelper.getSheet();
* [1eb390fb6](https://github.com/gama-platform/gama/commit/1eb390fb6) - Gets rid of the blind usage of WorkbenchHelper.getSheet();
* [cfccfe7c6](https://github.com/gama-platform/gama/commit/cfccfe7c6) - Revert "Moves DPIHelper and ViewsHelper to ui.shared, PlatformHelper to core."
* [5b6d4c686](https://github.com/gama-platform/gama/commit/5b6d4c686) - Removes the shared target platform
* [89d50e2b7](https://github.com/gama-platform/gama/commit/89d50e2b7) - Moves DPIHelper and ViewsHelper to ui.shared, PlatformHelper to core.
* [2917630db](https://github.com/gama-platform/gama/commit/2917630db) - Changes the default update site
* [d16d3842f](https://github.com/gama-platform/gama/commit/d16d3842f) - [traffic] Fix inconsitencies when updating vars
* [9b0140de9](https://github.com/gama-platform/gama/commit/9b0140de9) - [traffic] Revert "add info on the fact that there is still a road in random drive"
* [d1221151c](https://github.com/gama-platform/gama/commit/d1221151c) - [Genstar] fix generate validator with genstar_pop_generator
* [ed622574e](https://github.com/gama-platform/gama/commit/ed622574e) - [HL] Fix XML generation Don't turn output file.xml into a folder anymore
* [c1b3c5f32](https://github.com/gama-platform/gama/commit/c1b3c5f32) - [DEPENDENCIES] Remove useless included features Revert most of ba71ec4152e8f61c9a7a668a98c1d8c588627ab4
* [78f9e9b3b](https://github.com/gama-platform/gama/commit/78f9e9b3b) - [HL-wrap] Update headless wrapper flags
* [64e2f9a38](https://github.com/gama-platform/gama/commit/64e2f9a38) - [HL] Remove usused/useless 'ext' folder
* [44a8a94fa](https://github.com/gama-platform/gama/commit/44a8a94fa) - [GHA] Use same JDK-OpenJ9
* [ba71ec415](https://github.com/gama-platform/gama/commit/ba71ec415) - [GHA] Add plugin in feature dependencies Revert 6aa07d576e66c0e726dca6335f992559da84c6c5
* [ed668d43a](https://github.com/gama-platform/gama/commit/ed668d43a) - [FIX GHA] Configuration version not 1.8.2 yet neither...
* [b348f55c9](https://github.com/gama-platform/gama/commit/b348f55c9) - [FIX GHA] GamaApplication not 1.8.2 yet
* [30b64d355](https://github.com/gama-platform/gama/commit/30b64d355) - [GHA] Fix product for linux start
* [4637e48f0](https://github.com/gama-platform/gama/commit/4637e48f0) - [GHA] Validate use gama-headless.sh helper Should prevent missing libraries and other problems
* [6fa757c02](https://github.com/gama-platform/gama/commit/6fa757c02) - [BUILD] Upgrade base eclipse version Bump from 2021-03 to 2021-06
* [d003fc5af](https://github.com/gama-platform/gama/commit/d003fc5af) - [BUILD] Upgrade Tycho version Bump from 2.2.0 to 2.4.0
* [147c1051d](https://github.com/gama-platform/gama/commit/147c1051d) - [GHA] Display full compilation log ci clean
* [7e087573f](https://github.com/gama-platform/gama/commit/7e087573f) - Removes useless (?) features from the gama.dependencies feature
* [6e2a723a6](https://github.com/gama-platform/gama/commit/6e2a723a6) - Fix [#3107](https://github.com/gama-platform/gama/issues/3107) adding more documentation on pedestrian_network_generation operator
* [a3e25491e](https://github.com/gama-platform/gama/commit/a3e25491e) - [GHA] Raise bash error after cat log
* [b15763d59](https://github.com/gama-platform/gama/commit/b15763d59) - [GHA] Display logs when validate fail
* [bfffd0ae0](https://github.com/gama-platform/gama/commit/bfffd0ae0) - Simplifies separators in toolbars. Corrects memory setting in product
* [430c8100c](https://github.com/gama-platform/gama/commit/430c8100c) - Second fix for [#3189](https://github.com/gama-platform/gama/issues/3189) (regarding separators in other toolbars)
* [93b1e0ea0](https://github.com/gama-platform/gama/commit/93b1e0ea0) - Fixes [#3184](https://github.com/gama-platform/gama/issues/3184). Temporary solution, which does the job.
* [a93560409](https://github.com/gama-platform/gama/commit/a93560409) - Let display toolbars adopt the color of the background by default
* [bbded0b7d](https://github.com/gama-platform/gama/commit/bbded0b7d) - Fixes [#3191](https://github.com/gama-platform/gama/issues/3191) since nobody seems to be willing to ...
* [b0e7d5111](https://github.com/gama-platform/gama/commit/b0e7d5111) - Fixes [#3186](https://github.com/gama-platform/gama/issues/3186)
* [6e0de1b20](https://github.com/gama-platform/gama/commit/6e0de1b20) - Bumps ummisco.gama.annotions to JDK 11
* [2da8d796e](https://github.com/gama-platform/gama/commit/2da8d796e) - Corrects wrong size of buttons when clicked and exited
* [35a2fd3db](https://github.com/gama-platform/gama/commit/35a2fd3db) - Improves toolbar appearance for Windows
* [a029a4936](https://github.com/gama-platform/gama/commit/a029a4936) - More work on dark/light themes and toolbars
* [0ee44821d](https://github.com/gama-platform/gama/commit/0ee44821d) - Tries to get rid of an annoying error regarding the version of ANTLR
* [5df7f4853](https://github.com/gama-platform/gama/commit/5df7f4853) - Improves  the display of icons on Windows
* [8b5061d2a](https://github.com/gama-platform/gama/commit/8b5061d2a) - Fixes [#3189](https://github.com/gama-platform/gama/issues/3189) and the issue of different heights of buttons in editor
* [21416fd74](https://github.com/gama-platform/gama/commit/21416fd74) - Trying to fix Github Actions and Tycho
* [e10048d7d](https://github.com/gama-platform/gama/commit/e10048d7d) - Tries to fix Travis compilation
* [50bdbf056](https://github.com/gama-platform/gama/commit/50bdbf056) - Addresses [#3190](https://github.com/gama-platform/gama/issues/3190). Please test !
* [6aa07d576](https://github.com/gama-platform/gama/commit/6aa07d576) - Correctly labels the swt fragment for macOS in the feature
* [767e2aa91](https://github.com/gama-platform/gama/commit/767e2aa91) - Various enhancements:
* [913ea6249](https://github.com/gama-platform/gama/commit/913ea6249) - Fixes [#3187](https://github.com/gama-platform/gama/issues/3187) with an explicit flag to turn off the "new style" tabs
* [3aa8de677](https://github.com/gama-platform/gama/commit/3aa8de677) - Addresses #3180, #3138, #3184 and [#2990](https://github.com/gama-platform/gama/issues/2990)
* [67740f876](https://github.com/gama-platform/gama/commit/67740f876) - [HL] Update wrapper script for linux \& mac
* [f9f09e1bc](https://github.com/gama-platform/gama/commit/f9f09e1bc) - [HL Batch] Add throws exception for new Batch Runner
* [acee76530](https://github.com/gama-platform/gama/commit/acee76530) - [HL Batch] Remove doubled function Probably caused by a the [#3171](https://github.com/gama-platform/gama/issues/3171) PR merge
* [ead98a2ae](https://github.com/gama-platform/gama/commit/ead98a2ae) - Merge pull request [#3188](https://github.com/gama-platform/gama/issues/3188) from ndgnuh/write-xmi
* [f59ae1bca](https://github.com/gama-platform/gama/commit/f59ae1bca) - Addresses [#3187](https://github.com/gama-platform/gama/issues/3187) by putting back separations between tabs using CSS
* [9ae088dd0](https://github.com/gama-platform/gama/commit/9ae088dd0) - Forces showing the memory monitor.
* [fe73001b9](https://github.com/gama-platform/gama/commit/fe73001b9) - improve the robustness in shapefile reading while testing geom validity
* [03a68d490](https://github.com/gama-platform/gama/commit/03a68d490) - Fixes [#2313](https://github.com/gama-platform/gama/issues/2313)
* [46af3c878](https://github.com/gama-platform/gama/commit/46af3c878) - Extends fix to [#3180](https://github.com/gama-platform/gama/issues/3180) to other environments
* [179c525cf](https://github.com/gama-platform/gama/commit/179c525cf) - A first attempt to solve [#3180](https://github.com/gama-platform/gama/issues/3180). Needs more thorough testing.
* [4681192ec](https://github.com/gama-platform/gama/commit/4681192ec) - add info on the fact that there is still a road in random drive
* [96a63c5dd](https://github.com/gama-platform/gama/commit/96a63c5dd) - Addresses [#3180](https://github.com/gama-platform/gama/issues/3180) by synchronizing SWT and AWT threads when opening a menu
* [a9fe99b12](https://github.com/gama-platform/gama/commit/a9fe99b12) - Forgets about the /doc/ local folder
* [0451ffe33](https://github.com/gama-platform/gama/commit/0451ffe33) - Gets rid of local files that should not be committed
* [e79a7b516](https://github.com/gama-platform/gama/commit/e79a7b516) - Fixes [#2987](https://github.com/gama-platform/gama/issues/2987) and simplifies the management of layers
* [d52f0a8bf](https://github.com/gama-platform/gama/commit/d52f0a8bf) - fixes [#3175](https://github.com/gama-platform/gama/issues/3175)
* [99e2611c7](https://github.com/gama-platform/gama/commit/99e2611c7) - Adds a short life CRS cache to solve issue [#3020](https://github.com/gama-platform/gama/issues/3020).
* [581987acf](https://github.com/gama-platform/gama/commit/581987acf) - Hopefully fixes [#2915](https://github.com/gama-platform/gama/issues/2915) by harmonizing the access to actions documentation
* [c7d51264a](https://github.com/gama-platform/gama/commit/c7d51264a) - Removes temporarily the compression/uncompression of documentation
* [011506daf](https://github.com/gama-platform/gama/commit/011506daf) - Cosmetic changes related to [#2915](https://github.com/gama-platform/gama/issues/2915)
* [4e06fdf5c](https://github.com/gama-platform/gama/commit/4e06fdf5c) - Makes sure that all actions are returned by AbstractGamlAdditions
* [0dad5aa15](https://github.com/gama-platform/gama/commit/0dad5aa15) - Tries to fix [#3141](https://github.com/gama-platform/gama/issues/3141). "mailbox" and "messages" are actually synonyms.
* [2bed20aa9](https://github.com/gama-platform/gama/commit/2bed20aa9) - Reinforces the guarding against exceptions in parameters
* [3129e4975](https://github.com/gama-platform/gama/commit/3129e4975) - Helps understanding [#3016](https://github.com/gama-platform/gama/issues/3016) by reporting the faulty file names
* [de7cde620](https://github.com/gama-platform/gama/commit/de7cde620) - Fixes #3043 (old bug linked to [#2367](https://github.com/gama-platform/gama/issues/2367))
* [39aea54e7](https://github.com/gama-platform/gama/commit/39aea54e7) - Fixes Issue [#3114](https://github.com/gama-platform/gama/issues/3114) by adding a platform wide menu for "New ... "
* [871086cc3](https://github.com/gama-platform/gama/commit/871086cc3) - fixes an issue in the driving skill
* [5ea4eaabf](https://github.com/gama-platform/gama/commit/5ea4eaabf) - fixes an issue with randomdrive and road without any following roads
* [7a576c4d0](https://github.com/gama-platform/gama/commit/7a576c4d0) - fixes several issue related to batch and explicit explo method
* [bae27549f](https://github.com/gama-platform/gama/commit/bae27549f) - Update ExperimentPlan.java
* [124d730a1](https://github.com/gama-platform/gama/commit/124d730a1) - Merge pull request [#3171](https://github.com/gama-platform/gama/issues/3171) from gama-platform/GAMA_1.8.2_headless
* [0c64cc945](https://github.com/gama-platform/gama/commit/0c64cc945) - improve robustness of pedestrian path construction
* [f6c412a66](https://github.com/gama-platform/gama/commit/f6c412a66) - fixes an issue with ColorBrewer
* [d7481becf](https://github.com/gama-platform/gama/commit/d7481becf) - offer the possibility to start a local search from a given init sol
* [a2c2f0490](https://github.com/gama-platform/gama/commit/a2c2f0490) - fixes an error with batch (exhaustive exploration)
* [d2724589f](https://github.com/gama-platform/gama/commit/d2724589f) - improve batch mode in free mode
* [ff7a8c428](https://github.com/gama-platform/gama/commit/ff7a8c428) - fixes a minor issue with genetic algorithm
* [d9984a1d6](https://github.com/gama-platform/gama/commit/d9984a1d6) - fixes an issue with genetic algorithms
* [54c740079](https://github.com/gama-platform/gama/commit/54c740079) - [HL-Batch] Remove headless parallel simulation Allow to have same batch parallel simulations as in gui + Function never check by the 'classical' headless mode (with XML files)
* [f0717acff](https://github.com/gama-platform/gama/commit/f0717acff) - Update GamaExecutorService.java
* [8ed7959e3](https://github.com/gama-platform/gama/commit/8ed7959e3) - first step to parallelize simulations with different parameter set in batch mode
* [615c796e9](https://github.com/gama-platform/gama/commit/615c796e9) - try to improve the robustness of shapefile read
* [19fd59e92](https://github.com/gama-platform/gama/commit/19fd59e92) - fixes an issue with genetic algorithm
* [5d08e9c7e](https://github.com/gama-platform/gama/commit/5d08e9c7e) - [HL] set 'workspaceCreate' for new batch command
* [2af799f8c](https://github.com/gama-platform/gama/commit/2af799f8c) - Fixes [#3169](https://github.com/gama-platform/gama/issues/3169). Emits warnings for parameters with the same display name
* [09bd85c79](https://github.com/gama-platform/gama/commit/09bd85c79) - Handles (silences) harmless exceptions in the main app loop.
* [5483686c0](https://github.com/gama-platform/gama/commit/5483686c0) - Add "tutorial" to the keywords
* [71eabbb0f](https://github.com/gama-platform/gama/commit/71eabbb0f) - Avoids a warning because of the deprecation of JApplet
* [906d45ae4](https://github.com/gama-platform/gama/commit/906d45ae4) - Add an error msg when a road is too narrow
* [26a6d2d24](https://github.com/gama-platform/gama/commit/26a6d2d24) - update model about  spatial queries  to cover all the added  operators
* [36606060f](https://github.com/gama-platform/gama/commit/36606060f) - Fixes an issue in the executor
* [d21446a33](https://github.com/gama-platform/gama/commit/d21446a33) - Cleans the code of simulation Executors and makes it easier to be reused
* [382589b32](https://github.com/gama-platform/gama/commit/382589b32) - Allow moving across > 2 road segments in 1 step
* [8790a8000](https://github.com/gama-platform/gama/commit/8790a8000) - Removes the dependency to SimulationPopulation in SimulationRunner
* [9c3db49d6](https://github.com/gama-platform/gama/commit/9c3db49d6) - [HL-Batch] Use max concurrency
* [a4da4f346](https://github.com/gama-platform/gama/commit/a4da4f346) - Fix for [#3156](https://github.com/gama-platform/gama/issues/3156); freezes the GL animator when in modeling perspective
* [9a72a9b48](https://github.com/gama-platform/gama/commit/9a72a9b48) - Corrects a bug where a variable would be incorrectly updated
* [5f29cd34d](https://github.com/gama-platform/gama/commit/5f29cd34d) - Uses a Directed Acyclic Graph for the hierarchy of species
* [bc9348455](https://github.com/gama-platform/gama/commit/bc9348455) - Improves the behavior of the single-threaded animator when paused.
* [8d0cbe631](https://github.com/gama-platform/gama/commit/8d0cbe631) - Should completely fix [#3068](https://github.com/gama-platform/gama/issues/3068).
* [e0db9efef](https://github.com/gama-platform/gama/commit/e0db9efef) - Adds the source code of JGraphT
* [d23511d54](https://github.com/gama-platform/gama/commit/d23511d54) - add an action in the driving skill to force a move
* [09cc6c315](https://github.com/gama-platform/gama/commit/09cc6c315) - Optimizes and improves the detection of cycles between variables
* [318daa345](https://github.com/gama-platform/gama/commit/318daa345) - In the scope of [#3068](https://github.com/gama-platform/gama/issues/3068): moves ordering of variables to GamaPopulation
* [0d4f304f6](https://github.com/gama-platform/gama/commit/0d4f304f6) - Improves the handling of points and dates in batch explorations (#3019)
* [20cb96099](https://github.com/gama-platform/gama/commit/20cb96099) - Adds a method to RandomUtils to draw a random point
* [a32acc56f](https://github.com/gama-platform/gama/commit/a32acc56f) - Reenables the editing of models
* [87a84b8ef](https://github.com/gama-platform/gama/commit/87a84b8ef) - Adds a flag allowing to block the editing of model files in GAML editor
* [a31ae4d72](https://github.com/gama-platform/gama/commit/a31ae4d72) - #2946. Addition of regex_matches/match_regex
* [0e09e8fce](https://github.com/gama-platform/gama/commit/0e09e8fce) - Fixes [#2313](https://github.com/gama-platform/gama/issues/2313) by allowing composed rename operations
* [9d4054772](https://github.com/gama-platform/gama/commit/9d4054772) - Adjust IDM formula
* [459548b1c](https://github.com/gama-platform/gama/commit/459548b1c) - Fixes [#3047](https://github.com/gama-platform/gama/issues/3047) by supporting saving consoles to log files
* [b8cfde451](https://github.com/gama-platform/gama/commit/b8cfde451) - Fixes a stack overflow error in reading gama (agent) attributes
* [95689dc82](https://github.com/gama-platform/gama/commit/95689dc82) - Corrects an issue where adding species would not return a IPopulationSet
* [dc1c6439a](https://github.com/gama-platform/gama/commit/dc1c6439a) - Produces initial doc template as a .md file (not .html anymore)
* [e40257d35](https://github.com/gama-platform/gama/commit/e40257d35) - Allow users to choose lanes manualy on new road
* [bff81c112](https://github.com/gama-platform/gama/commit/bff81c112) - Amend 8aaf8dd4d8f1b3989180bcbfc0fdd50e33658ede
* [73301554f](https://github.com/gama-platform/gama/commit/73301554f) - Follow up of ef2afea006a48695b6bd089c414a0f4a9797f666
* [43b0f674e](https://github.com/gama-platform/gama/commit/43b0f674e) - Follow up
* [ef2afea00](https://github.com/gama-platform/gama/commit/ef2afea00) - Adds new verifications to the processor
* [5f2a301fe](https://github.com/gama-platform/gama/commit/5f2a301fe) - Several additions to the new display sync mechanism
* [9b3df8fc3](https://github.com/gama-platform/gama/commit/9b3df8fc3) - Removes misleading message when cloning workspace
* [89ce978ad](https://github.com/gama-platform/gama/commit/89ce978ad) - Correctly applies new preferences to the last workspace(s); see [#3115](https://github.com/gama-platform/gama/issues/3115)
* [b48823283](https://github.com/gama-platform/gama/commit/b48823283) - Better handles number format issues in preferences passed as parameters
* [3aebaeb57](https://github.com/gama-platform/gama/commit/3aebaeb57) - Allows preferences to be overriden if passed as VM arguments to GAMA
* [ca55bd325](https://github.com/gama-platform/gama/commit/ca55bd325) - Remove extra brace
* [8aaf8dd4d](https://github.com/gama-platform/gama/commit/8aaf8dd4d) - Fix a bug when finding leaders
* [01f3d3383](https://github.com/gama-platform/gama/commit/01f3d3383) - Reverses the logic by replacing "no_logging" with "enable_logging"
* [b7a89d83f](https://github.com/gama-platform/gama/commit/b7a89d83f) - Adds the "no_logging" flag (formerly GLOBAL_OFF flag in DEBUG)
* [18455e0a3](https://github.com/gama-platform/gama/commit/18455e0a3) - Allows to read flags from vm args / system properties
* [c869860cf](https://github.com/gama-platform/gama/commit/c869860cf) - Refactor traffic plugin
* [886a9fa6d](https://github.com/gama-platform/gama/commit/886a9fa6d) - Several bits of additions (see warning below):
* [7c7693da7](https://github.com/gama-platform/gama/commit/7c7693da7) - Fix another linked road issue
* [43eb9aa1d](https://github.com/gama-platform/gama/commit/43eb9aa1d) - Make `unregister` an action in driving skill
* [38041245b](https://github.com/gama-platform/gama/commit/38041245b) - [CI] Manual workflow trigger deploy new release test 2 - Setting a custom commit-message variable (TRAVIS_MSG) and setting it with a conditional step
* [8345987a7](https://github.com/gama-platform/gama/commit/8345987a7) - [CI] Manual workflow trigger deploy new release test 2 - Change script parameter value
* [090a12444](https://github.com/gama-platform/gama/commit/090a12444) - [CI] Manual workflow trigger deploy new release test 1
* [09351f25b](https://github.com/gama-platform/gama/commit/09351f25b) - Fix a bug relating to IDM
* [7d224fb0a](https://github.com/gama-platform/gama/commit/7d224fb0a) - Fix some issues with `findLeader`
* [77b6fa736](https://github.com/gama-platform/gama/commit/77b6fa736) - Initialize `vehicle_ordering` in its getter
* [8d8d8eb92](https://github.com/gama-platform/gama/commit/8d8d8eb92) - Amend 52f5c9b1cdc8b4a85b927fa411bf686036f27d4d
* [8d9a66ab1](https://github.com/gama-platform/gama/commit/8d9a66ab1) - Refactor `findLeader` and `findFollower`
* [fd2d4b47f](https://github.com/gama-platform/gama/commit/fd2d4b47f) - Solve an issue where 2 threads would get locked at startup
* [1e5d50d8b](https://github.com/gama-platform/gama/commit/1e5d50d8b) - Simplifies the "old" sync strategy and prevents an error in the "new"
* [8e31eaae3](https://github.com/gama-platform/gama/commit/8e31eaae3) - Fix vehicles using linked road when proba=0.0
* [6419f1486](https://github.com/gama-platform/gama/commit/6419f1486) - Bumps LibBulletJME to 11.0.0
* [7954606ed](https://github.com/gama-platform/gama/commit/7954606ed) - Simplifies the synchronization of displays.
* [52f5c9b1c](https://github.com/gama-platform/gama/commit/52f5c9b1c) - change a bit the behavior of external_factor action (driving skill)
* [db141c1b5](https://github.com/gama-platform/gama/commit/db141c1b5) - remove arraylist and hashset for driving skill
* [ab69639c0](https://github.com/gama-platform/gama/commit/ab69639c0) - Removes debug code
* [a8a15eac3](https://github.com/gama-platform/gama/commit/a8a15eac3) - First tentative to fix [#3161](https://github.com/gama-platform/gama/issues/3161).
* [3ce225a87](https://github.com/gama-platform/gama/commit/3ce225a87) - Temp fix for `findFollower`
* [7ddb9ebbc](https://github.com/gama-platform/gama/commit/7ddb9ebbc) - add a new parameter for buffer: single sided
* [1b7fa3abc](https://github.com/gama-platform/gama/commit/1b7fa3abc) - Sets the default FPS to 60
* [f55cd9ef7](https://github.com/gama-platform/gama/commit/f55cd9ef7) - Change how leaders/followers are found in `advanced_driving` skill (#3160)
* [dd43c11af](https://github.com/gama-platform/gama/commit/dd43c11af) - fixes [#3151](https://github.com/gama-platform/gama/issues/3151)
* [e23da0893](https://github.com/gama-platform/gama/commit/e23da0893) - modification to avoid stuck vehicles (overlapping case)
* [f9a5c9223](https://github.com/gama-platform/gama/commit/f9a5c9223) - Fixes issue [#3103](https://github.com/gama-platform/gama/issues/3103).
* [8f3103b96](https://github.com/gama-platform/gama/commit/8f3103b96) - fixes an error in a pedestrian model
* [2a86ae6b6](https://github.com/gama-platform/gama/commit/2a86ae6b6) - change name of some attributes in pedestrian skill
* [60cfb66a1](https://github.com/gama-platform/gama/commit/60cfb66a1) - [LIB] Fix  [#3159](https://github.com/gama-platform/gama/issues/3159) Rename 'Mondiran' to 'Mondrian'
* [8bc1df146](https://github.com/gama-platform/gama/commit/8bc1df146) - Casting a matrix<int> into matrix<float> wrongfully returned a field
* [5ed78e875](https://github.com/gama-platform/gama/commit/5ed78e875) - The serialization of matrices wrongfully displayed the list of rows
* [c7cc59fb6](https://github.com/gama-platform/gama/commit/c7cc59fb6) - Fixes a bug in the computation of lazy arguments
* [1737aa206](https://github.com/gama-platform/gama/commit/1737aa206) - Wrong compilation error when no arguments were provided to an operator
* [ca440a908](https://github.com/gama-platform/gama/commit/ca440a908) - Fixes [#3157](https://github.com/gama-platform/gama/issues/3157). listValu() was using the wrong field (dayOfWeek())
* [84f57b29a](https://github.com/gama-platform/gama/commit/84f57b29a) - Improves the computation time of spatial indexes
* [40a90a6ae](https://github.com/gama-platform/gama/commit/40a90a6ae) - fixes an issue with overlapping vehicles.
* [9cb7dda71](https://github.com/gama-platform/gama/commit/9cb7dda71) - Adjust the error msg in 1930973
* [193097314](https://github.com/gama-platform/gama/commit/193097314) - Fix vertex issue in `compute_path`
* [1d0243c36](https://github.com/gama-platform/gama/commit/1d0243c36) - fixes failed tests with touches and partiallyOverlapping
* [0a08e0b2d](https://github.com/gama-platform/gama/commit/0a08e0b2d) - fixes an issue with point and partiallyOverlapping and touches
* [090f730ce](https://github.com/gama-platform/gama/commit/090f730ce) - add a test to avoid a nullpointerException
* [af39e4043](https://github.com/gama-platform/gama/commit/af39e4043) - try to fix gha, remove ecf specific repo
* [73eaf38c6](https://github.com/gama-platform/gama/commit/73eaf38c6) - fixes [#3153](https://github.com/gama-platform/gama/issues/3153)
* [c2bbfe511](https://github.com/gama-platform/gama/commit/c2bbfe511) - Introduces the visitor pattern in spatial indices.
* [7a717ec52](https://github.com/gama-platform/gama/commit/7a717ec52) - Adds a common IIntersectable interface to GamaPoint and Envelope3D
* [e40f2cb7e](https://github.com/gama-platform/gama/commit/e40f2cb7e) - Cuts release of ICollector instances from the pool when pooling is off
* [11ed4cbc5](https://github.com/gama-platform/gama/commit/11ed4cbc5) - Prevents a possible NPE in RandomUtils
* [048d899af](https://github.com/gama-platform/gama/commit/048d899af) - Fixes [#3154](https://github.com/gama-platform/gama/issues/3154). '<' and '<=' shared the same algorithm.
* [ac354799b](https://github.com/gama-platform/gama/commit/ac354799b) - Add a new batch algorithm (PSO)
* [26955355f](https://github.com/gama-platform/gama/commit/26955355f) - fixes [#3152](https://github.com/gama-platform/gama/issues/3152)
* [e17b52cc1](https://github.com/gama-platform/gama/commit/e17b52cc1) - [LIB] Fix warning library models Remove explicit 'nil' init value
* [5fdeae9f9](https://github.com/gama-platform/gama/commit/5fdeae9f9) - Deprecates ILocation and removes all of its uses (replace by GamaPoint)
* [330679ee9](https://github.com/gama-platform/gama/commit/330679ee9) - #3150
* [f6da3ef76](https://github.com/gama-platform/gama/commit/f6da3ef76) - Allows certain global variables to be declared as const
* [7b8e680b1](https://github.com/gama-platform/gama/commit/7b8e680b1) - Removes warning produced by point and data variables
* [6c4230328](https://github.com/gama-platform/gama/commit/6c4230328) - Removes further indivual project preferences
* [eb300e5bd](https://github.com/gama-platform/gama/commit/eb300e5bd) - Removes specific preferences for project compilation
* [76dc9af7e](https://github.com/gama-platform/gama/commit/76dc9af7e) - Removes specific project settings
* [f766f0d20](https://github.com/gama-platform/gama/commit/f766f0d20) - Tries to pass all plugins to a Java SE-11 compliance.
* [8349a3c14](https://github.com/gama-platform/gama/commit/8349a3c14) - Removes warnings about unused variables
* [a9937a985](https://github.com/gama-platform/gama/commit/a9937a985) - Simplifies the superclass call when no parameter in editors
* [71907c449](https://github.com/gama-platform/gama/commit/71907c449) - Replaces an == comparison between Strings by equals
* [d57d08b67](https://github.com/gama-platform/gama/commit/d57d08b67) - Removes a useless call to Math.round(...)
* [d21d537a4](https://github.com/gama-platform/gama/commit/d21d537a4) - Makes sure GAML Xtext poolSet can be accessed by several threads
* [fcb59f09f](https://github.com/gama-platform/gama/commit/fcb59f09f) - Tunes parameters for performance (30% gain on GAML compilation)
* [a950a8ec4](https://github.com/gama-platform/gama/commit/a950a8ec4) - Improves the access to JBox2D (still not functional) instead of Bullet
* [d0e39d90e](https://github.com/gama-platform/gama/commit/d0e39d90e) - Workarounds some issues on HiDPI screens
* [e673be383](https://github.com/gama-platform/gama/commit/e673be383) - Should address most (if not all) of the issues in [#3146](https://github.com/gama-platform/gama/issues/3146)
* [ca45425da](https://github.com/gama-platform/gama/commit/ca45425da) - Some changes to the OpenGL displays:
* [200469836](https://github.com/gama-platform/gama/commit/200469836) - propose 2 implementations of SFM
* [1ed2722f4](https://github.com/gama-platform/gama/commit/1ed2722f4) - First step into the transformation of value "editors": speed
* [90bcf02d8](https://github.com/gama-platform/gama/commit/90bcf02d8) - Fix another division by zero, related to [#3112](https://github.com/gama-platform/gama/issues/3112)
* [b44ebffec](https://github.com/gama-platform/gama/commit/b44ebffec) - Simplification of the parameters / preferences views
* [6ed464047](https://github.com/gama-platform/gama/commit/6ed464047) - Corrects glitches in slides, point editors and backgrounds of expression
* [1979d87eb](https://github.com/gama-platform/gama/commit/1979d87eb) - Work on the positioning/ of sliders and toolbars in parameters
* [63592ea6e](https://github.com/gama-platform/gama/commit/63592ea6e) - fixes [#3140](https://github.com/gama-platform/gama/issues/3140)
* [fdf07733a](https://github.com/gama-platform/gama/commit/fdf07733a) - Reorganization of the value editors (addition of EditorToolbar)
* [6e8ece36a](https://github.com/gama-platform/gama/commit/6e8ece36a) - More improvements to the management of fonts and colors
* [856753187](https://github.com/gama-platform/gama/commit/856753187) - Generalizes the toggles for expandable items
* [711efca5c](https://github.com/gama-platform/gama/commit/711efca5c) - More simplifications of the drawing of flat buttons
* [ffa059b72](https://github.com/gama-platform/gama/commit/ffa059b72) - Works around the problem of missing text in buttons on Windows
* [331b7b942](https://github.com/gama-platform/gama/commit/331b7b942) - More experiments with fonts, sizes, bounds and buttons
* [0ce1fb67c](https://github.com/gama-platform/gama/commit/0ce1fb67c) - More experiments with default button heights
* [049ee01ea](https://github.com/gama-platform/gama/commit/049ee01ea) - More changes related to button heights
* [1906c95e8](https://github.com/gama-platform/gama/commit/1906c95e8) - More changes related to the removal of custom fonts.
* [5d617d1db](https://github.com/gama-platform/gama/commit/5d617d1db) - Various simplifications related to fonts in the UI
* [7a2d5b678](https://github.com/gama-platform/gama/commit/7a2d5b678) - Removes custom fonts from all the places they have been used
* [ee81d0844](https://github.com/gama-platform/gama/commit/ee81d0844) - A first simplification of the navigator: removal of custom font sizes
* [995a6bac1](https://github.com/gama-platform/gama/commit/995a6bac1) - Fixes [#3132](https://github.com/gama-platform/gama/issues/3132) (considering torus environment in field).
* [c048a9987](https://github.com/gama-platform/gama/commit/c048a9987) - Multiple changes in variables, parameters, UI & UI themes:
* [bc95a9593](https://github.com/gama-platform/gama/commit/bc95a9593) - Fixes [#3134](https://github.com/gama-platform/gama/issues/3134) by restoring the SVGSalamander library.
* [f4aa55ef2](https://github.com/gama-platform/gama/commit/f4aa55ef2) - [Genstar] add more doc details
* [feb95e056](https://github.com/gama-platform/gama/commit/feb95e056) - [Operator] add cartesian_product operator to combine a list of lists
* [335f921d5](https://github.com/gama-platform/gama/commit/335f921d5) - [Genstar] add generator from matrix - still need to understand how to make reference to specise attributes in facets, rather than string
* [72bb45c8c](https://github.com/gama-platform/gama/commit/72bb45c8c) - [model lib] add minimal fields examples in data type and structure model folder
* [c96b5577f](https://github.com/gama-platform/gama/commit/c96b5577f) - A rudimentary untested color provider using RGB bands to display fields.
* [9f366ce8b](https://github.com/gama-platform/gama/commit/9f366ce8b) - Adds a number of options and functions to 'field' and 'mesh'
* [982b0af0a](https://github.com/gama-platform/gama/commit/982b0af0a) - Fixes a bug with color statistics
* [95777eb80](https://github.com/gama-platform/gama/commit/95777eb80) - Removal of the (unused) plugin graphanalysis
* [0ff4ed9fe](https://github.com/gama-platform/gama/commit/0ff4ed9fe) - Add graph clustering operators (and an example model).
* [f15a0a854](https://github.com/gama-platform/gama/commit/f15a0a854) - remove useless file (false commited)
* [ea8783e2a](https://github.com/gama-platform/gama/commit/ea8783e2a) - Add a new model to generate an environment
* [75f780031](https://github.com/gama-platform/gama/commit/75f780031) - [GITIGNORE] Clean up useless doublon Ping kévin ;)
* [36167f40e](https://github.com/gama-platform/gama/commit/36167f40e) - [Genstar] add .* files of the native genstar plugin
* [b9f6d79e6](https://github.com/gama-platform/gama/commit/b9f6d79e6) - git pushMerge branch 'GAMA_1.8.2' of github.com:gama-platform/gama into GAMA_1.8.2
* [8f9d65778](https://github.com/gama-platform/gama/commit/8f9d65778) - [GHA] Try to fix compilation Unpacking 'simtools.gaml.extensions.physics' plugin
* [e80151bb4](https://github.com/gama-platform/gama/commit/e80151bb4) - remove useless jar (jgrapht)
* [1e4a47a68](https://github.com/gama-platform/gama/commit/1e4a47a68) - add a new model example for exporting graph
* [f92e8a5bf](https://github.com/gama-platform/gama/commit/f92e8a5bf) - new possibility in the save statement: possibility to export graphs
* [bc4e8c72d](https://github.com/gama-platform/gama/commit/bc4e8c72d) - [Genstar] extension prototype that provide new generate statement
* [75a889940](https://github.com/gama-platform/gama/commit/75a889940) - fixes an warning un a model (Agent movement)
* [74c0d5638](https://github.com/gama-platform/gama/commit/74c0d5638) - New layout algorithms
* [cf587fa95](https://github.com/gama-platform/gama/commit/cf587fa95) - improve shortest path computation (new algorithms)
* [48db2b9d4](https://github.com/gama-platform/gama/commit/48db2b9d4) - Fixes an annoying bug where GAMA would not remember the workspace
* [5a124fbb1](https://github.com/gama-platform/gama/commit/5a124fbb1) - Should allow loading native libraries more easily.
* [ed7d144b9](https://github.com/gama-platform/gama/commit/ed7d144b9) - minor change
* [dbd1af2a1](https://github.com/gama-platform/gama/commit/dbd1af2a1) - fixes a test on graph
* [5b29ea000](https://github.com/gama-platform/gama/commit/5b29ea000) - fixes graph model
* [e9504f392](https://github.com/gama-platform/gama/commit/e9504f392) - reintroduce graph generation
* [59554e37a](https://github.com/gama-platform/gama/commit/59554e37a) - add the possibility to indicate a list of strength and a list of lifetime values when adding a list of desries, beliefs, uncertainties and ideals
* [07ed179d3](https://github.com/gama-platform/gama/commit/07ed179d3) - for Arthur
* [1b2d1734e](https://github.com/gama-platform/gama/commit/1b2d1734e) - Adds a new type to GAMA: field;
* [a50648816](https://github.com/gama-platform/gama/commit/a50648816) - Simplifies the display of ants in the "Classic" model
* [3ffa904dd](https://github.com/gama-platform/gama/commit/3ffa904dd) - Small correction regarding the "old" syntax
* [287af1d8e](https://github.com/gama-platform/gama/commit/287af1d8e) - Simplifies the VMArgs and puts 4096Mb as the min+max heap memory
* [64128eedb](https://github.com/gama-platform/gama/commit/64128eedb) - Simple correction of the copyright year
* [ff3033bba](https://github.com/gama-platform/gama/commit/ff3033bba) - Removes a small debug mark
* [ca4071234](https://github.com/gama-platform/gama/commit/ca4071234) - First addition of the JBox2D physics engine alongside Bullet (3D).
* [eb5db6c2d](https://github.com/gama-platform/gama/commit/eb5db6c2d) - Speeds up the initial opening of the PreferencesView.
* [f9215c24e](https://github.com/gama-platform/gama/commit/f9215c24e) - Rewriting of the "Text Display" to demonstrate some of the new features
* [4115400d6](https://github.com/gama-platform/gama/commit/4115400d6) - Rewriting of the StringDrawer with a gain in speed and memory used
* [5cc2139a3](https://github.com/gama-platform/gama/commit/5cc2139a3) - Small additions to ICoordinates (allowing to set an offset for adding
* [55222e832](https://github.com/gama-platform/gama/commit/55222e832) - Provides access to the enablement / disablement of OpenGL states
* [80d19e27b](https://github.com/gama-platform/gama/commit/80d19e27b) - Pass the border to all polygons (not only the ones with holes)
* [c5fdc6663](https://github.com/gama-platform/gama/commit/c5fdc6663) - Adds a utility method to know if an OpenGL object has a border
* [a712192d9](https://github.com/gama-platform/gama/commit/a712192d9) - Deprecates the 'warnings' attribute of experiments (never really used)
* [2ab03ee31](https://github.com/gama-platform/gama/commit/2ab03ee31) - Improves and harmonizes the console messages at the launch
* [20f59fc21](https://github.com/gama-platform/gama/commit/20f59fc21) - Fixes a leak (listener) that was polluting the metamodel of GAMA
* [a9c882ca7](https://github.com/gama-platform/gama/commit/a9c882ca7) - Fixes a small glitch where normals were not computed correctly
* [ec8add593](https://github.com/gama-platform/gama/commit/ec8add593) - Corrects a wrong path in the model
* [1e0d15cdf](https://github.com/gama-platform/gama/commit/1e0d15cdf) - Trying to deal with Maven's strange requirements...
* [7f911135d](https://github.com/gama-platform/gama/commit/7f911135d) - A number of updates and additions, around three main tasks:
* [cda878d43](https://github.com/gama-platform/gama/commit/cda878d43) - Adds the native libs for Libbulletjme library and the Java wrapper
* [70b1f0540](https://github.com/gama-platform/gama/commit/70b1f0540) - fixes [#3109](https://github.com/gama-platform/gama/issues/3109)
* [440a254d9](https://github.com/gama-platform/gama/commit/440a254d9) - Fixes Issue [#3108](https://github.com/gama-platform/gama/issues/3108).
* [11a48daad](https://github.com/gama-platform/gama/commit/11a48daad) - Allow built-in models to inherit correcty from skills
* [f00194144](https://github.com/gama-platform/gama/commit/f00194144) - Notify the population listeners after their initialization
* [ca85946f0](https://github.com/gama-platform/gama/commit/ca85946f0) - Corrects a wrong build directive.
* [ba78e15de](https://github.com/gama-platform/gama/commit/ba78e15de) - Better distinction between fields and variables within the processor
* [5da024045](https://github.com/gama-platform/gama/commit/5da024045) - Directly adds the sources of vecmath 1.5.2 (not maintained anymore)
* [6ef738469](https://github.com/gama-platform/gama/commit/6ef738469) - Adds a constructor to easily build arguments (caller,map(string, value))
* [5b0f1e169](https://github.com/gama-platform/gama/commit/5b0f1e169) - Adds a function to get the largest dimension of an Envelope3D
* [b010c3ad6](https://github.com/gama-platform/gama/commit/b010c3ad6) - add possiblity to autosave facet to specify the path, file name
* [b6444cae5](https://github.com/gama-platform/gama/commit/b6444cae5) - Allows models to inherit from parent models (experimental)
* [ae03f636b](https://github.com/gama-platform/gama/commit/ae03f636b) - some improvment of the pedestrian skill
* [3c3767ff8](https://github.com/gama-platform/gama/commit/3c3767ff8) - CSV Reader should read stream with UTF-8 standard
* [9a4eb98b4](https://github.com/gama-platform/gama/commit/9a4eb98b4) - Incorporates JBullet's code (lib too old to be maintained)
* [61e851b05](https://github.com/gama-platform/gama/commit/61e851b05) - Addition of an "init/copy" mechanism in object pools
* [aef68cedb](https://github.com/gama-platform/gama/commit/aef68cedb) - Small time optimization for the rendering in Java2D
* [b9a24ca36](https://github.com/gama-platform/gama/commit/b9a24ca36) - Bumps JBullet to 1.0.1 and adds the sources
* [4e1d9e0cc](https://github.com/gama-platform/gama/commit/4e1d9e0cc) - remove the empty project (pedestrian plugin)
* [6c3240dd7](https://github.com/gama-platform/gama/commit/6c3240dd7) - build new plugin
* [a8c79b5e6](https://github.com/gama-platform/gama/commit/a8c79b5e6) - fixes a issue with pedestrian skill
* [fb050ad3f](https://github.com/gama-platform/gama/commit/fb050ad3f) - new plugin pedestrian
* [1d5e72c5a](https://github.com/gama-platform/gama/commit/1d5e72c5a) - avoid a floating point error in the computation of angles (operator angle_betweeen)
* [68a8ac7d1](https://github.com/gama-platform/gama/commit/68a8ac7d1) - Addresses [#3099](https://github.com/gama-platform/gama/issues/3099): new syntax for accessing sublists
* [4292ff43d](https://github.com/gama-platform/gama/commit/4292ff43d) - Addresses [#3099](https://github.com/gama-platform/gama/issues/3099) by proposing 'between' in addition to 'copy_between'
* [6ca9973c4](https://github.com/gama-platform/gama/commit/6ca9973c4) - Addresses [#3095](https://github.com/gama-platform/gama/issues/3095). Needs to be tested, though, with ill formed strings
* [0ece8c755](https://github.com/gama-platform/gama/commit/0ece8c755) - Simplifies usage of DataType in headless classes
* [f3fc1930a](https://github.com/gama-platform/gama/commit/f3fc1930a) - Simplifies headless further by removing useless classes/methods
* [651dc06aa](https://github.com/gama-platform/gama/commit/651dc06aa) - Simplifies again the headless classes in order to facilitate debugging
* [d07c657e2](https://github.com/gama-platform/gama/commit/d07c657e2) - Continue addressing [#3096](https://github.com/gama-platform/gama/issues/3096). Simmplification of some headless operations.
* [9924772b0](https://github.com/gama-platform/gama/commit/9924772b0) - Corrects a bug introduced in the previous commit on GamaShapeFile
* [1b6c6375a](https://github.com/gama-platform/gama/commit/1b6c6375a) - #3096 again. A stupid commit error.
* [ffcb1b8e8](https://github.com/gama-platform/gama/commit/ffcb1b8e8) - Addresses [#3096](https://github.com/gama-platform/gama/issues/3096). Needs to be tested thoroughly in headless mode !
* [a27f72004](https://github.com/gama-platform/gama/commit/a27f72004) - Adding sources for JOGL and GeoTools.
* [db786f8e3](https://github.com/gama-platform/gama/commit/db786f8e3) - Simplification of the "imported" SVGSalamander library
* [f98459f76](https://github.com/gama-platform/gama/commit/f98459f76) - Factorisation of some operations in GIS files.
* [59dd46b35](https://github.com/gama-platform/gama/commit/59dd46b35) - More work on [#2967](https://github.com/gama-platform/gama/issues/2967). Previous solution was actually not working.
* [93941a999](https://github.com/gama-platform/gama/commit/93941a999) - Modernizes the progress listener for shapefiles
* [d1ba5bd6d](https://github.com/gama-platform/gama/commit/d1ba5bd6d) - Workarounds [#2967](https://github.com/gama-platform/gama/issues/2967) by adjusting the size of Windows submenus on the fly
* [4f580e685](https://github.com/gama-platform/gama/commit/4f580e685) - placeholder for websocket and web display in experimental repo
* [d673eb79b](https://github.com/gama-platform/gama/commit/d673eb79b) - missed pushing
* [14fd8033c](https://github.com/gama-platform/gama/commit/14fd8033c) - use jdk 11 ci release
* [c148508eb](https://github.com/gama-platform/gama/commit/c148508eb) - re compare with master continuous
* [0a7a201fd](https://github.com/gama-platform/gama/commit/0a7a201fd) - Fixes [#3062](https://github.com/gama-platform/gama/issues/3062) by deprecating user_input in favor of user_input_dialog
* [c8f5833c5](https://github.com/gama-platform/gama/commit/c8f5833c5) - Addresses [#3091](https://github.com/gama-platform/gama/issues/3091). Please test !
* [3563c37c3](https://github.com/gama-platform/gama/commit/3563c37c3) - Adresses [#3090](https://github.com/gama-platform/gama/issues/3090). Should not block if OpenGL cannot be initialized
* [653ea2e04](https://github.com/gama-platform/gama/commit/653ea2e04) - Fixes [#3036](https://github.com/gama-platform/gama/issues/3036) by correctly incrementing userSize when a header is present
* [1f4dc8b59](https://github.com/gama-platform/gama/commit/1f4dc8b59) - [README] Update badges with GH Actions
* [72e13378b](https://github.com/gama-platform/gama/commit/72e13378b) - Fixes [#3071](https://github.com/gama-platform/gama/issues/3071) by adding the desired preferences
* [282e6b1e0](https://github.com/gama-platform/gama/commit/282e6b1e0) - Fixes [#3059](https://github.com/gama-platform/gama/issues/3059) by casting the returned value of actions in int/float cases
* [7f0e2ee1a](https://github.com/gama-platform/gama/commit/7f0e2ee1a) - Fix [#3078](https://github.com/gama-platform/gama/issues/3078). Emits a warning when @inside a missing from a symbol.
* [b29f9fe15](https://github.com/gama-platform/gama/commit/b29f9fe15) - Adresses [#3085](https://github.com/gama-platform/gama/issues/3085) by reporting an error (instead of a warning)
* [2924b552a](https://github.com/gama-platform/gama/commit/2924b552a) - Updates the doc of GAML extension points
* [fbf3a6284](https://github.com/gama-platform/gama/commit/fbf3a6284) - New version of Wizards (with documentation)
* [b795192c1](https://github.com/gama-platform/gama/commit/b795192c1) - Addd rewrite: false in Tutorial Luneray flu, as default behavior of save statement is now to rewrite data in the file.
* [6ee43ac49](https://github.com/gama-platform/gama/commit/6ee43ac49) - some minor fix
* [6934a17b5](https://github.com/gama-platform/gama/commit/6934a17b5) - Fixes a compilation/linking error
* [f03b10f44](https://github.com/gama-platform/gama/commit/f03b10f44) - Reorganizes maths/stats operators and types in their plugins
* [f58e05755](https://github.com/gama-platform/gama/commit/f58e05755) - Add a method to compute a distance between 2 points along a polyline
* [121be67e9](https://github.com/gama-platform/gama/commit/121be67e9) - try to fix deployment to ovh
* [47598b1b0](https://github.com/gama-platform/gama/commit/47598b1b0) - fix seg fault of embeddedJDK version
* [968a790ec](https://github.com/gama-platform/gama/commit/968a790ec) - Moves some types (Regression) and operators in the maths plugin
* [8c4e0292b](https://github.com/gama-platform/gama/commit/8c4e0292b) - fixes issue with folder type
* [6515e0bc7](https://github.com/gama-platform/gama/commit/6515e0bc7) - work on wizards. Add folder type and foldereditor
* [5634b6e0a](https://github.com/gama-platform/gama/commit/5634b6e0a) - Moves the models related to databases to the database plugin
* [0b82d9b3c](https://github.com/gama-platform/gama/commit/0b82d9b3c) - Dispatches libraries in physics and database plugins
* [22cd9fdcb](https://github.com/gama-platform/gama/commit/22cd9fdcb) - revert some effort to resolve the zip corrupt on macos
* [887441a48](https://github.com/gama-platform/gama/commit/887441a48) - Add Wizard operator
* [8926448c7](https://github.com/gama-platform/gama/commit/8926448c7) - return to default zip ci release
* [416a5764f](https://github.com/gama-platform/gama/commit/416a5764f) - add the possibility to define a "confirm dialog box"
* [25819c857](https://github.com/gama-platform/gama/commit/25819c857) - misreplace script
* [455b366f1](https://github.com/gama-platform/gama/commit/455b366f1) - try with 7zip ci release
* [436227bcd](https://github.com/gama-platform/gama/commit/436227bcd) - Temporarily solves a strange problem with javax.xml
* [79c641d1a](https://github.com/gama-platform/gama/commit/79c641d1a) - remove some trash of experimental in exported Sets
* [bebb3b9a3](https://github.com/gama-platform/gama/commit/bebb3b9a3) - Removes Experimental projects from the Working/Project set
* [6b76005d7](https://github.com/gama-platform/gama/commit/6b76005d7) - Tries to solve the guava libraries conflict
* [648555c68](https://github.com/gama-platform/gama/commit/648555c68) - Bumping to version 25.0 of Geotools together with additional libraries
* [83f0652f8](https://github.com/gama-platform/gama/commit/83f0652f8) - Removes old version of StreamEx
* [b77d66207](https://github.com/gama-platform/gama/commit/b77d66207) - Bumped JFreeChart to 1.5.3
* [156e29f27](https://github.com/gama-platform/gama/commit/156e29f27) - Bumped Streamex to version 0.7.3
* [2fcaf2df2](https://github.com/gama-platform/gama/commit/2fcaf2df2) - Removes older version of JTS
* [2ff25afcc](https://github.com/gama-platform/gama/commit/2ff25afcc) - Removes kabeja lib files
* [7c5c2f0d0](https://github.com/gama-platform/gama/commit/7c5c2f0d0) - See [#3082](https://github.com/gama-platform/gama/issues/3082). CleanUp, Formatter, WorkingSet & Prefs
* [47d1c3f9d](https://github.com/gama-platform/gama/commit/47d1c3f9d) - [tmp]cat the log
* [4d1d51209](https://github.com/gama-platform/gama/commit/4d1d51209) - [temp] view log error
* [655b64cfa](https://github.com/gama-platform/gama/commit/655b64cfa) - Exports the new kabeja packages and JTS leftovers
* [ae74166ff](https://github.com/gama-platform/gama/commit/ae74166ff) - Bumped JTS to 1.18.1 and moved Kabeja to sources
* [f738e8bd3](https://github.com/gama-platform/gama/commit/f738e8bd3) - Avoids creating a new dependency to Apache Collections
* [2cb5bc5bc](https://github.com/gama-platform/gama/commit/2cb5bc5bc) - Temporary workaround for issue [#3068](https://github.com/gama-platform/gama/issues/3068)
* [ec9bb7cb7](https://github.com/gama-platform/gama/commit/ec9bb7cb7) - return to jdk 15 ci release
* [8f46d397a](https://github.com/gama-platform/gama/commit/8f46d397a) - addresses [#3061](https://github.com/gama-platform/gama/issues/3061)
* [c5d33b9eb](https://github.com/gama-platform/gama/commit/c5d33b9eb) - fix a bug of shp viewer did not display the file content
* [1badc145f](https://github.com/gama-platform/gama/commit/1badc145f) - port from master the travis scripts
* [5695cbe64](https://github.com/gama-platform/gama/commit/5695cbe64) - test gha
* [5b167c546](https://github.com/gama-platform/gama/commit/5b167c546) - make sure it use jdk 15
* [f069938df](https://github.com/gama-platform/gama/commit/f069938df) - Changes the splash screen for 1.8.2
* [49c1a4449](https://github.com/gama-platform/gama/commit/49c1a4449) - Allows to wipe preferences
* [6b3aeb574](https://github.com/gama-platform/gama/commit/6b3aeb574) - use eclipse 2020-12 and xtext 24
* [d83f20da0](https://github.com/gama-platform/gama/commit/d83f20da0) - Update msi.gama.processor_1.4.0.jar
* [652f6fb36](https://github.com/gama-platform/gama/commit/652f6fb36) - test github action
* [f27701460](https://github.com/gama-platform/gama/commit/f27701460) - use jdk 14
* [e717e3417](https://github.com/gama-platform/gama/commit/e717e3417) - mvn chain fixed with the port of processor 2.0
* [ab8f0de14](https://github.com/gama-platform/gama/commit/ab8f0de14) - More theme handling
* [0796872df](https://github.com/gama-platform/gama/commit/0796872df) - Improves the SWT look and feel on macOS
* [1b73278dc](https://github.com/gama-platform/gama/commit/1b73278dc) - Removes useless dependencies
* [f47edf883](https://github.com/gama-platform/gama/commit/f47edf883) - Removes useless dependencies
* [38bda0b4e](https://github.com/gama-platform/gama/commit/38bda0b4e) - Gets rid of syntax errors in GML files using the new version of GeoTools
* [03ce79370](https://github.com/gama-platform/gama/commit/03ce79370) - More improvements to theme handling
* [8061520e4](https://github.com/gama-platform/gama/commit/8061520e4) - More improvements in the handling of light/dark themes for GAMA 1.8.2
* [62b139ce4](https://github.com/gama-platform/gama/commit/62b139ce4) - Improves the handling of light/dark UI themes by GAMA.
* [003d576c9](https://github.com/gama-platform/gama/commit/003d576c9) - Addition of some methods to prepare for the light/dark theme
* [a86080cbd](https://github.com/gama-platform/gama/commit/a86080cbd) - some change to make gama launch on win, should review for consistency
* [f763bc7fc](https://github.com/gama-platform/gama/commit/f763bc7fc) - update some pom for maven build with jdk 11
* [391c8e4a9](https://github.com/gama-platform/gama/commit/391c8e4a9) - Adds the SWT theme plugin to begin working on OS theme compliance
* [47defcb59](https://github.com/gama-platform/gama/commit/47defcb59) - I Needed to change the java used in some plugin from 1.8 to 11
* [b503c8ce5](https://github.com/gama-platform/gama/commit/b503c8ce5) - New additions to adjust the correct library set to JDK 15/Eclipse 4.17
* [84a8e87e6](https://github.com/gama-platform/gama/commit/84a8e87e6) - Addition of several libraries to satisfy the dependencies of GeoTools
* [4d1dddf72](https://github.com/gama-platform/gama/commit/4d1dddf72) - First addition of GeoTools 21.4 and JTS 1.17.
* [209884eef](https://github.com/gama-platform/gama/commit/209884eef) - Remove useless librairies that introduce compilation errors due to diplacation of packages to import
* [c2f4e8f4d](https://github.com/gama-platform/gama/commit/c2f4e8f4d) - First commit to this branch. Main goals are:
* [0bb5694a2](https://github.com/gama-platform/gama/commit/0bb5694a2) - git pushMerge branch 'master' of github.com:gama-platform/gama
* [5184eb935](https://github.com/gama-platform/gama/commit/5184eb935) - [HEADLESS] Remove workspace creation when not launching simulations - [#3049](https://github.com/gama-platform/gama/issues/3049)
* [7a9a2aeca](https://github.com/gama-platform/gama/commit/7a9a2aeca) - [HEADLESS] Fix workspace creation on first run
* [b8e32ae2e](https://github.com/gama-platform/gama/commit/b8e32ae2e) - [HEADLESS] Script create workspace in output folder + fix display if error
* [07550d125](https://github.com/gama-platform/gama/commit/07550d125) - [HEADLESS] Script create defined unique workspace folder
* [6c97bc57f](https://github.com/gama-platform/gama/commit/6c97bc57f) - first try for comodeling when using different gis in micromodel
* [6a2108402](https://github.com/gama-platform/gama/commit/6a2108402) - fix example model of network TCP protocool: 1. server and client in 1 single model 2. fix real teleport base on TCP (instead of MQTT public server)
* [337d714c1](https://github.com/gama-platform/gama/commit/337d714c1) - improve the example model of ODE
* [0c6a2e2b8](https://github.com/gama-platform/gama/commit/0c6a2e2b8) - fix a NPE of comodel when merging non-grid species
* [d9f69dc53](https://github.com/gama-platform/gama/commit/d9f69dc53) - improve management of multi-files for grids
* [dc9335534](https://github.com/gama-platform/gama/commit/dc9335534) - where are you now, Travis? and commit for [#3033](https://github.com/gama-platform/gama/issues/3033)
* [1b3deff6e](https://github.com/gama-platform/gama/commit/1b3deff6e) - fixing bugs about law enforcement
* [d496589ed](https://github.com/gama-platform/gama/commit/d496589ed) - Some simplifications  in  the documentation of some operators
* [03f3aabc2](https://github.com/gama-platform/gama/commit/03f3aabc2) - new toc.xml for  GAMA 1.8.1
* [d261e49ea](https://github.com/gama-platform/gama/commit/d261e49ea) - update of  XSL files to reduce the side of the operator blocks
* [f8d7ef874](https://github.com/gama-platform/gama/commit/f8d7ef874) - update toc related file: the toc xml can now be created  from the sidebar.md file
* [073c25c0a](https://github.com/gama-platform/gama/commit/073c25c0a) - update constants for 1.8.1 pdfd generation on my laptop
* [524c3181a](https://github.com/gama-platform/gama/commit/524c3181a) - update Type converter to manage some missing types
* [d7035a8a1](https://github.com/gama-platform/gama/commit/d7035a8a1) - update documentation of the various operators
* [faa0684ac](https://github.com/gama-platform/gama/commit/faa0684ac) - update processor (to add documentation to type generated operators)
* [95e06ad24](https://github.com/gama-platform/gama/commit/95e06ad24) - [ENHANCEMENT] Force apply ImgBot on wiki
* [d81fcb858](https://github.com/gama-platform/gama/commit/d81fcb858) - add a null pointer exception in split_lines operator
* [507895f61](https://github.com/gama-platform/gama/commit/507895f61) - Addresses [#3006](https://github.com/gama-platform/gama/issues/3006) by implementing a different "check in among" for floats
* [b3d34edf1](https://github.com/gama-platform/gama/commit/b3d34edf1) - Starts to update some application icons (several still pending)
* [004256617](https://github.com/gama-platform/gama/commit/004256617) - In order to address [#2996](https://github.com/gama-platform/gama/issues/2996), simplifies the management of logs in headless
* [ad6dbdf61](https://github.com/gama-platform/gama/commit/ad6dbdf61) - Fixes [#2985](https://github.com/gama-platform/gama/issues/2985) by adding a possible index to `add` operations to containers
* [a933f5188](https://github.com/gama-platform/gama/commit/a933f5188) - Adds a missing mention to version 1.8.1
* [ac3c8ca48](https://github.com/gama-platform/gama/commit/ac3c8ca48) - More explicit error message when an experiment is not correctly named
* [71b86341a](https://github.com/gama-platform/gama/commit/71b86341a) - Fixes [#3003](https://github.com/gama-platform/gama/issues/3003). Avoids empty error messages.
* [959c6b48d](https://github.com/gama-platform/gama/commit/959c6b48d) - Update README.md
* [740b48d99](https://github.com/gama-platform/gama/commit/740b48d99) - Fixes [#3000](https://github.com/gama-platform/gama/issues/3000) by memorizing the species context of the "super" calls
* [33fc3d970](https://github.com/gama-platform/gama/commit/33fc3d970) - Merge pull request [#2999](https://github.com/gama-platform/gama/issues/2999) from gama-platform/imgbot
* [1a29564bb](https://github.com/gama-platform/gama/commit/1a29564bb) - Replace a "do halt" by a "do pause" in an example model for headless for OSX
* [54c0e7bd1](https://github.com/gama-platform/gama/commit/54c0e7bd1) - AgentDB: remove the fact that AgentDB does not support the connection to a SQLite database. Note that: when having several AgentDB trying to update the same file, there will be an exception as the DB file is locked. We should advice to have a single agentDB connected to a single file.
* [d384e0618](https://github.com/gama-platform/gama/commit/d384e0618) - Database bug fix on the testConnection actions of agentDB species. Update of library model to test all connections
* [e342f0344](https://github.com/gama-platform/gama/commit/e342f0344) - Addresses [#2997](https://github.com/gama-platform/gama/issues/2997). Please test.

## Deleted models

msi.gama.headless/ext/unix/samples/predatorPrey/predatorPrey.gaml                                                                         |  125 -------
msi.gama.headless/ext/unix/samples/roadTraffic/models/model7.gaml                                                                         |  142 --------
msi.gama.headless/ext/windows/samples/predatorPrey/predatorPrey.gaml                                                                      |  125 -------
msi.gama.headless/ext/windows/samples/roadTraffic/models/model7.gaml                                                                      |  142 --------
msi.gama.models/models/Data/Database Usage/models/Database/Connection Test.gaml                                                           |   73 -----
msi.gama.models/models/Data/Database Usage/models/Database/Simple SQLSKILL tests in SQLite.gaml                                           |   75 -----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents from Database in MSSQL.gaml                                     |   53 ---
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents from Database in MySQL.gaml                                     |   60 ----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents from Database in PostGIS.gaml                                   |   60 ----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents from Database in SQLite.gaml                                    |   52 ---
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents from Database in SQLite_QGis.gaml                               |   53 ---
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents to Database in MSSQL.gaml                                       |   80 -----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents to Database in MySQL.gaml                                       |   90 -----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents to Database in PostGIS.gaml                                     |   89 -----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents to Database in PostGIS2D.gaml                                   |   65 ----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents to Database in PostGIS3D.gaml                                   |   66 ----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Agents to Database in SQLite.gaml                                      |   90 -----
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Create Spatial Table in MSSQL.gaml                                     |   47 ---
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Create Spatial Table in MySQL.gaml                                     |   47 ---
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Create Spatial Table in PostGIS.gaml                                   |   48 ---
msi.gama.models/models/Data/Database Usage/models/Spatial Database/Create Spatial Table in SQLite.gaml                                    |   42 ---
msi.gama.models/models/GAML Syntax/System/Syntax (1.6).gaml                                                                               |  355 --------------------
msi.gama.models/models/Model Exploration/Batch Simulation/Batch.gaml                                                                      |  144 --------
msi.gama.models/models/Modeling/Specific Operators/Noise Generation.gaml                                                                  |   61 ----
msi.gama.models/models/Toy Models/Art/Mondrian City/models/Mondiran Generator.gaml                                                        |  118 -------
msi.gama.models/models/Toy Models/Comodels/Plant Growth and Weather/Comodel 0.gaml                                                        |   37 ---
msi.gama.models/models/Toy Models/Comodels/Plant Growth and Weather/Plant Growth Adapter.gaml                                             |   29 --
msi.gama.models/models/Toy Models/Epidemiology/models/SIR (Built-In).gaml                                                                 |   54 ---
msi.gama.models/models/Toy Models/Segregation (Schelling)/models/Segregation (Google Map).gaml                                            |   96 ------
msi.gama.models/models/Toy Models/Traffic/models/Simple Traffic Model.gaml                                                                |  133 --------
msi.gama.models/models/Visualization and User Interaction/GUI Design/Interactive Elements.gaml                                            |   94 ------
msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Camera_Position.gaml                      |   62 ----
msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Moving 3D object.gaml                     |   49 ---
msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Specular effects.gaml                     |  132 --------
simtools.gaml.extensions.physics/models/Physics Engine/models/Perfect Gas.gaml                                                            |  149 ---------
simtools.gaml.extensions.physics/models/Physics Engine/models/Pool.gaml                                                                   |  229 -------------
simtools.gaml.extensions.physics/models/Physics Engine/models/Water Tank.gaml                                                             |  141 --------
simtools.gaml.extensions.traffic/models/Driving Skill/models/Driving skill.gaml                                                           |  298 -----------------
ummisco.gama.network/models/Network/2 Available protocols/TCP protocol/TCP Client Example.gaml                                            |   40 ---
ummisco.gama.network/models/Network/2 Available protocols/TCP protocol/TCP Server Example .gaml                                           |   62 ----
ummisco.gama.product/extraresources/headless/osx/samples/predatorPrey/predatorPrey.gaml                                                   |  125 -------
ummisco.gama.product/extraresources/headless/osx/samples/roadTraffic/models/model7.gaml                                                   |  142 --------
ummisco.gama.product/extraresources/headless/unix/samples/predatorPrey/predatorPrey.gaml                                                  |  125 -------
ummisco.gama.product/extraresources/headless/unix/samples/roadTraffic/models/model7.gaml                                                  |  142 --------
ummisco.gama.product/extraresources/headless/windows/samples/predatorPrey/predatorPrey.gaml                                               |  125 -------
ummisco.gama.product/extraresources/headless/windows/samples/roadTraffic/models/model7.gaml                                               |  142 --------
ummisco.gama.serialize/models/Serialization/models/Serialize Operators - Save simulation in file.gaml                                     |   31 --
ummisco.gama.serialize/models/Serialization/models/Serialize Operators - Serialize simulation.gaml                                        |   33 --
ummisco.gama.serialize/models/Serialization/models/test/Test - Create Simu From File - Container types.gaml                               |   71 ----
ummisco.gama.serialize/models/Serialization/models/test/Test - Create Simu From File - Crossreference in agents.gaml                      |   82 -----
ummisco.gama.serialize/models/Serialization/models/test/Test - Create Simu From File - Graph.gaml                                         |   53 ---
ummisco.gama.serialize/models/Serialization/models/test/Test - Create Simu from File - Topology - Grid.gaml                               |   58 ----
ummisco.gama.serialize/models/Serialization/models/test/Test - Memorize Experiment - Topology - Graph.gaml                                |  100 ------
ummisco.gama.serialize/models/Serialization/models/test/Test - Memorize Experiment - Topology - Grid.gaml                                 |   51 ---
ummisco.gama.serialize/models/Serialization/models/test/Test - Memorize Experiment - keep_seed.gaml                                       |   75 -----
ummisco.gaml.extensions.maths/models/Diffusion Statement/models/Anisotropic Diffusion (Simple).gaml                                       |   55 ----
ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Built-In Equations.gaml                                       |  395 ----------------------
ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Examples/GeneralizedLotkaVolterra.gaml                        |  261 ---------------
ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/For Advanced Users/ContinuousCurves.gaml                      |   58 ----
ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/For Advanced Users/SIR (Simple with advanced charts).gaml     |   94 ------
ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/SIR (Simple).gaml                                             |   53 ---
ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Technical Details/Solve statement options.gaml                |   62 ----
ummisco.gaml.extensions.maths/tests/ODE Tests/models/ConsistencyTest.gaml                                                                 |  137 --------
ummisco.gaml.extensions.maths/tests/ODE Tests/models/Split SystemTest.gaml                                                                |  210 ------------

## Added models

[irit.gaml.extensions.database/models/Databases/Regular Database/Connection Test.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Regular Database/Connection Test.gaml)                                                      |   64 ++++
[irit.gaml.extensions.database/models/Databases/Regular Database/Simple SQLSKILL tests in SQLite.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Regular Database/Simple SQLSKILL tests in SQLite.gaml)                                      |   83 +++++
[irit.gaml.extensions.database/models/Databases/Spatial Database/MySQL/1. Create Spatial Table in MySQL.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Spatial Database/MySQL/1. Create Spatial Table in MySQL.gaml)                               |   40 +++
[irit.gaml.extensions.database/models/Databases/Spatial Database/MySQL/2. Agents to Database in MySQL.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Spatial Database/MySQL/2. Agents to Database in MySQL.gaml)                                 |   90 +++++
[irit.gaml.extensions.database/models/Databases/Spatial Database/MySQL/3. Agents from Database in MySQL.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Spatial Database/MySQL/3. Agents from Database in MySQL.gaml)                               |   60 ++++
[irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/1. Create Spatial Table in PostGIS.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/1. Create Spatial Table in PostGIS.gaml)                           |   49 +++
[irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/2. Agents to Database in PostGIS.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/2. Agents to Database in PostGIS.gaml)                             |   89 +++++
[irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/2. Agents to Database in PostGIS2D.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/2. Agents to Database in PostGIS2D.gaml)                           |   66 ++++
[irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/2. Agents to Database in PostGIS3D.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/2. Agents to Database in PostGIS3D.gaml)                           |   66 ++++
[irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/3. Agents from Database in PostGIS.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/irit.gaml.extensions.database/models/Databases/Spatial Database/PostGIS/3. Agents from Database in PostGIS.gaml)                           |   60 ++++
[miat.gaml.extensions.pedestrian/models/Pedestrian Skill/models/Complex environment - walk.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/miat.gaml.extensions.pedestrian/models/Pedestrian Skill/models/Complex environment - walk.gaml)                                            |  192 +++++++++++
[miat.gaml.extensions.pedestrian/models/Pedestrian Skill/models/Generate pedestrian paths.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/miat.gaml.extensions.pedestrian/models/Pedestrian Skill/models/Generate pedestrian paths.gaml)                                             |   78 +++++
[miat.gaml.extensions.pedestrian/models/Pedestrian Skill/models/Simple environment - walk_to.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/miat.gaml.extensions.pedestrian/models/Pedestrian Skill/models/Simple environment - walk_to.gaml)                                          |  215 ++++++++++++
[msi.gama.core/tests/Basic Tests/issues/Issue 3624.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.core/tests/Basic Tests/issues/Issue 3624.gaml)                                                                                    |   20 ++
[msi.gama.core/tests/Basic Tests/issues/Issue 3649.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.core/tests/Basic Tests/issues/Issue 3649.gaml)                                                                                    |   29 ++
[msi.gama.core/tests/Basic Tests/issues/Issue 3685.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.core/tests/Basic Tests/issues/Issue 3685.gaml)                                                                                    |   21 ++
[msi.gama.core/tests/Basic Tests/issues/Issue3570.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.core/tests/Basic Tests/issues/Issue3570.gaml)                                                                                     |   25 ++
[msi.gama.core/tests/Basic Tests/issues/Issue3579.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.core/tests/Basic Tests/issues/Issue3579.gaml)                                                                                     |   25 ++
[msi.gama.core/tests/Basic Tests/issues/Issue3660.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.core/tests/Basic Tests/issues/Issue3660.gaml)                                                                                     |   20 ++
[msi.gama.models/models/Data/Data Exportation/models/Save Graphs.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Data/Data Exportation/models/Save Graphs.gaml)                                                                      |   46 +++
[msi.gama.models/models/Data/Data Importation/models/Graph Agents Importation.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Data/Data Importation/models/Graph Agents Importation.gaml)                                                         |   79 +++++
[msi.gama.models/models/Data/Data Importation/models/Graph Importation.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Data/Data Importation/models/Graph Importation.gaml)                                                                |   72 ++++
[msi.gama.models/models/Data/Download Spatial Data/models/Download Data (OSM-images).gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Data/Download Spatial Data/models/Download Data (OSM-images).gaml)                                                  |  497 ++++++++++++++++++++++++++++
[msi.gama.models/models/Data/Utils/models/FileUtils.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Data/Utils/models/FileUtils.gaml)                                                                                   |   49 +++
[msi.gama.models/models/Data/Utils/models/TestWebAddress.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Data/Utils/models/TestWebAddress.gaml)                                                                              |   19 ++
[msi.gama.models/models/Data/Utils/models/ZipUnzip.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Data/Utils/models/ZipUnzip.gaml)                                                                                    |   23 ++
[msi.gama.models/models/GAML Syntax/Abort statement/Abort.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/GAML Syntax/Abort statement/Abort.gaml)                                                                             |   60 ++++
[msi.gama.models/models/GAML Syntax/Data Types And Structures/Fields.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/GAML Syntax/Data Types And Structures/Fields.gaml)                                                                  |   98 ++++++
[msi.gama.models/models/GAML Syntax/Loop And Iterations/Break and Continue.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/GAML Syntax/Loop And Iterations/Break and Continue.gaml)                                                            |  107 ++++++
[msi.gama.models/models/GAML Syntax/System/Clipboard.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/GAML Syntax/System/Clipboard.gaml)                                                                                  |   30 ++
[msi.gama.models/models/GAML Syntax/System/Elements of Syntax.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/GAML Syntax/System/Elements of Syntax.gaml)                                                                         |  356 ++++++++++++++++++++
[msi.gama.models/models/GAML Syntax/System/RunThread.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/GAML Syntax/System/RunThread.gaml)                                                                                  |   54 +++
[msi.gama.models/models/GAML Syntax/Variables/Declaration of Parameters.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/GAML Syntax/Variables/Declaration of Parameters.gaml)                                                               |   39 +++
[msi.gama.models/models/GAML Syntax/Variables/Notifying Variables.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/GAML Syntax/Variables/Notifying Variables.gaml)                                                                     |   69 ++++
[msi.gama.models/models/Model Exploration/Batch Simulation/Calibration.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Model Exploration/Batch Simulation/Calibration.gaml)                                                                |  141 ++++++++
[msi.gama.models/models/Model Exploration/Batch Simulation/Exploration.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Model Exploration/Batch Simulation/Exploration.gaml)                                                                |  135 ++++++++
[msi.gama.models/models/Modeling/Spatial Topology/Fields/Accessing Fields.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Modeling/Spatial Topology/Fields/Accessing Fields.gaml)                                                             |   55 ++++
[msi.gama.models/models/Modeling/Spatial Topology/Graphs/models/Clustering.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Modeling/Spatial Topology/Graphs/models/Clustering.gaml)                                                            |   94 ++++++
[msi.gama.models/models/Modeling/Spatial Topology/Spatial Operators/models/Spatial Queries.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Modeling/Spatial Topology/Spatial Operators/models/Spatial Queries.gaml)                                            |  128 ++++++++
[msi.gama.models/models/Toy Models/Art/Gama 1.9/models/GAMA 1.9.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Toy Models/Art/Gama 1.9/models/GAMA 1.9.gaml)                                                                       |  209 ++++++++++++
[msi.gama.models/models/Toy Models/Art/Mondrian City/models/Mondrian Generator.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Toy Models/Art/Mondrian City/models/Mondrian Generator.gaml)                                                        |  119 +++++++
[msi.gama.models/models/Toy Models/Games/Snake.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Toy Models/Games/Snake.gaml)                                                                                        |  242 ++++++++++++++
[msi.gama.models/models/Toy Models/K Nearest Neighbours/models/knn.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Toy Models/K Nearest Neighbours/models/knn.gaml)                                                                    |   84 +++++
[msi.gama.models/models/Toy Models/Segregation (Schelling)/models/Segregation (Map Background).gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Toy Models/Segregation (Schelling)/models/Segregation (Map Background).gaml)                                        |   96 ++++++
[msi.gama.models/models/Toy Models/Traffic/models/Traffic and Pollution.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Toy Models/Traffic/models/Traffic and Pollution.gaml)                                                               |  165 ++++++++++
[msi.gama.models/models/Toy Models/Waterflow/models/Waterflow Field Elevation.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Toy Models/Waterflow/models/Waterflow Field Elevation.gaml)                                                         |  116 +++++++
[msi.gama.models/models/Visualization and User Interaction/GUI Design/Parameters and Commands.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/GUI Design/Parameters and Commands.gaml)                                         |  128 ++++++++
[msi.gama.models/models/Visualization and User Interaction/User Interaction/models/Confirm Dialog.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/User Interaction/models/Confirm Dialog.gaml)                                     |   17 +
[msi.gama.models/models/Visualization and User Interaction/User Interaction/models/User input.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/User Interaction/models/User input.gaml)                                         |   19 ++
[msi.gama.models/models/Visualization and User Interaction/User Interaction/models/Wizard.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/User Interaction/models/Wizard.gaml)                                             |   26 ++
[msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Camera Definitions.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Camera Definitions.gaml)                   |   69 ++++
[msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Camera Shared Zoom.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Camera Shared Zoom.gaml)                   |   46 +++
[msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Depth Attribute.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Depth Attribute.gaml)                      |   36 ++
[msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Moving 3D Object.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Moving 3D Object.gaml)                     |   50 +++
[msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Specular Effects.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/3D Visualization/models/Specular Effects.gaml)                     |  122 +++++++
[msi.gama.models/models/Visualization and User Interaction/Visualization/Building Heatmap.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/Building Heatmap.gaml)                                             |   40 +++
[msi.gama.models/models/Visualization and User Interaction/Visualization/DEM Generator.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/DEM Generator.gaml)                                                |   96 ++++++
[msi.gama.models/models/Visualization and User Interaction/Visualization/Palettes and Gradients.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/Palettes and Gradients.gaml)                                       |   51 +++
[msi.gama.models/models/Visualization and User Interaction/Visualization/Worm Heatmap.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/msi.gama.models/models/Visualization and User Interaction/Visualization/Worm Heatmap.gaml)                                                 |   50 +++
[simtools.gaml.extensions.physics/models/Physics Engine/models/Eroding Vulcano.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.physics/models/Physics Engine/models/Eroding Vulcano.gaml)                                                        |  121 +++++++
[simtools.gaml.extensions.physics/models/Physics Engine/models/Flow on Terrain.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.physics/models/Physics Engine/models/Flow on Terrain.gaml)                                                        |   92 ++++++
[simtools.gaml.extensions.physics/models/Physics Engine/models/Perfect Gas Chamber.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.physics/models/Physics Engine/models/Perfect Gas Chamber.gaml)                                                    |   97 ++++++
[simtools.gaml.extensions.physics/models/Physics Engine/models/Play Pool.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.physics/models/Physics Engine/models/Play Pool.gaml)                                                              |  219 +++++++++++++
[simtools.gaml.extensions.physics/models/Physics Engine/models/Stairs.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.physics/models/Physics Engine/models/Stairs.gaml)                                                                 |  106 ++++++
[simtools.gaml.extensions.physics/models/Physics Engine/models/Testing Restitution.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.physics/models/Physics Engine/models/Testing Restitution.gaml)                                                    |  173 ++++++++++
[simtools.gaml.extensions.physics/models/Physics Engine/models/Testing Steps.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.physics/models/Physics Engine/models/Testing Steps.gaml)                                                          |  158 +++++++++
[simtools.gaml.extensions.physics/models/Physics Engine/models/Tricky Fountain.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.physics/models/Physics Engine/models/Tricky Fountain.gaml)                                                        |  118 +++++++
[simtools.gaml.extensions.traffic/models/Driving Skill/models/Advanced models/Drive Random.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.traffic/models/Driving Skill/models/Advanced models/Drive Random.gaml)                                            |  149 +++++++++
[simtools.gaml.extensions.traffic/models/Driving Skill/models/Advanced models/Following Paths.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.traffic/models/Driving Skill/models/Advanced models/Following Paths.gaml)                                         |   80 +++++
[simtools.gaml.extensions.traffic/models/Driving Skill/models/Advanced models/Simple Intersection.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.traffic/models/Driving Skill/models/Advanced models/Simple Intersection.gaml)                                     |  227 +++++++++++++
[simtools.gaml.extensions.traffic/models/Driving Skill/models/Advanced models/Traffic.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.traffic/models/Driving Skill/models/Advanced models/Traffic.gaml)                                                 |  133 ++++++++
[simtools.gaml.extensions.traffic/models/Driving Skill/models/Simple model/Simple Traffic Model.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/simtools.gaml.extensions.traffic/models/Driving Skill/models/Simple model/Simple Traffic Model.gaml)                                       |   75 +++++
[ummisco.gama.network/models/Network/2 Available protocols/HTTP Request/HTTP GET.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.network/models/Network/2 Available protocols/HTTP Request/HTTP GET.gaml)                                                      |   57 ++++
[ummisco.gama.network/models/Network/2 Available protocols/HTTP Request/HTTP POST.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.network/models/Network/2 Available protocols/HTTP Request/HTTP POST.gaml)                                                     |   67 ++++
[ummisco.gama.network/models/Network/2 Available protocols/TCP protocol/TCP Server And Client Example .gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.network/models/Network/2 Available protocols/TCP protocol/TCP Server And Client Example .gaml)                                |  103 ++++++
[ummisco.gama.network/models/Network/2 Available protocols/TCP protocol/TCP Server Example.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.network/models/Network/2 Available protocols/TCP protocol/TCP Server Example.gaml)                                            |   40 +++
[ummisco.gama.network/models/Network/2 Available protocols/WebSocket protocol/WebSocket Server And Client Example .gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.network/models/Network/2 Available protocols/WebSocket protocol/WebSocket Server And Client Example .gaml)                    |  103 ++++++
[ummisco.gama.network/models/Network/2 Available protocols/WebSocket protocol/WebSocket Server Example.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.network/models/Network/2 Available protocols/WebSocket protocol/WebSocket Server Example.gaml)                                |   38 +++
[ummisco.gama.product/extraresources/headless/samples/predatorPrey/predatorPrey.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.product/extraresources/headless/samples/predatorPrey/predatorPrey.gaml)                                                       |  178 ++++++++++
[ummisco.gama.product/extraresources/headless/samples/roadTraffic/models/model7.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.product/extraresources/headless/samples/roadTraffic/models/model7.gaml)                                                       |  139 ++++++++
[ummisco.gama.serialize/models/Serialization/models/Memorize Experiment - Keep Seed.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.serialize/models/Serialization/models/Memorize Experiment - Keep Seed.gaml)                                                   |   70 ++++
[ummisco.gama.serialize/models/Serialization/models/Serialize Operators - Save simulation in file and serialize.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gama.serialize/models/Serialization/models/Serialize Operators - Save simulation in file and serialize.gaml)                       |   39 +++
[ummisco.gaml.extensions.image/models/Images/models/Casting Images.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.image/models/Images/models/Casting Images.gaml)                                                                    |   40 +++
[ummisco.gaml.extensions.image/models/Images/models/Declaring Images.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.image/models/Images/models/Declaring Images.gaml)                                                                  |   59 ++++
[ummisco.gaml.extensions.image/models/Images/models/Image Manipulation.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.image/models/Images/models/Image Manipulation.gaml)                                                                |   95 ++++++
[ummisco.gaml.extensions.image/models/Images/models/Manual Snapshot.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.image/models/Images/models/Manual Snapshot.gaml)                                                                   |   84 +++++
[ummisco.gaml.extensions.maths/models/Diffusion Statement/models/Anisotropic Diffusion (Simple, Field).gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/models/Diffusion Statement/models/Anisotropic Diffusion (Simple, Field).gaml)                                |   75 +++++
[ummisco.gaml.extensions.maths/models/Diffusion Statement/models/Anisotropic Diffusion (Simple, Grid).gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/models/Diffusion Statement/models/Anisotropic Diffusion (Simple, Grid).gaml)                                 |   55 ++++
[ummisco.gaml.extensions.maths/models/Diffusion Statement/models/Uniform Diffusion (Field).gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/models/Diffusion Statement/models/Uniform Diffusion (Field).gaml)                                            |   32 ++
[ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Examples/Generalized Lotka-Volterra (Toy model).gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Examples/Generalized Lotka-Volterra (Toy model).gaml)          |  271 +++++++++++++++
[ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Examples/SIR (Simple).gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Examples/SIR (Simple).gaml)                                    |   60 ++++
[ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Examples/Stochastic Differential Equation.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/Examples/Stochastic Differential Equation.gaml)                |  116 +++++++
[ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/For Advanced Users/Displays (Continuous, Phase Portrait).gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/models/Ordinary Differential Equations/models/For Advanced Users/Displays (Continuous, Phase Portrait).gaml) |   75 +++++
[ummisco.gaml.extensions.maths/tests/ODE Tests/models/Consistency Test.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/tests/ODE Tests/models/Consistency Test.gaml)                                                                |  137 ++++++++
[ummisco.gaml.extensions.maths/tests/ODE Tests/models/Events Test.gaml](https://github.com/gama-platform/gama/tree/GAMA_1.9.1/ummisco.gaml.extensions.maths/tests/ODE Tests/models/Events Test.gaml)                                                                     |  216 ++++++++++++

