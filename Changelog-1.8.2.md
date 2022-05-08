# Changelog 1.8.2

e342f0344 - Addresses #2997. Please test.

d384e0618 - Database bug fix on the testConnection actions of agentDB species. Update of library model to test all connections

54c0e7bd1 - AgentDB: remove the fact that AgentDB does not support the connection to a SQLite database. Note that: when having several AgentDB trying to update the same file, there will be an exception as the DB file is locked. We should advice to have a single agentDB connected to a single file.

1a29564bb - Replace a "do halt" by a "do pause" in an example model for headless for OSX

5d7b14fdb - [RELEASE] Merge branch 1.8.1 in master

33fc3d970 - Merge pull request #2999 from gama-platform/imgbot

740b48d99 - Fixes #3000 by memorizing the species context of the "super" calls

959c6b48d - Update README.md

368f93c45 - revert wrong from the merging 1.8.1

71b86341a - Fixes #3003. Avoids empty error messages.

ac3c8ca48 - More explicit error message when an experiment is not correctly named

a933f5188 - Adds a missing mention to version 1.8.1

d5359c0eb - Merge branch 'master' of https://github.com/gama-platform/gama.git

ad6dbdf61 - Fixes #2985 by adding a possible index to `add` operations to containers

004256617 - In order to address #2996, simplifies the management of logs in headless

b3d34edf1 - Starts to update some application icons (several still pending)

507895f61 - Addresses #3006 by implementing a different "check in among" for floats

1b46adefb - Merge branch 'master' of https://github.com/gama-platform/gama.git

d81fcb858 - add a null pointer exception in split_lines operator

95e06ad24 - [ENHANCEMENT] Force apply ImgBot on wiki

74ce348b2 - Merge branch 'master' of github.com:gama-platform/gama into master

faa0684ac - update processor (to add documentation to type generated operators)

d7035a8a1 - update documentation of the various operators

524c3181a - update Type converter to manage some missing types

073c25c0a - update constants for 1.8.1 pdfd generation on my laptop

f8d7ef874 - update toc related file: the toc xml can now be created  from the sidebar.md file

d261e49ea - update of  XSL files to reduce the side of the operator blocks

03f3aabc2 - new toc.xml for  GAMA 1.8.1

d496589ed - Some simplifications  in  the documentation of some operators

1b3deff6e - fixing bugs about law enforcement

dc9335534 - where are you now, Travis? and commit for #3033

d9f69dc53 - improve management of multi-files for grids

0c6a2e2b8 - fix a NPE of comodel when merging non-grid species

337d714c1 - improve the example model of ODE

6a2108402 - fix example model of network TCP protocool: 1. server and client in 1 single model 2. fix real teleport base on TCP (instead of MQTT public server)

6c97bc57f - first try for comodeling when using different gis in micromodel

07550d125 - [HEADLESS] Script create defined unique workspace folder

b8e32ae2e - [HEADLESS] Script create workspace in output folder + fix display if error

7a9a2aeca - [HEADLESS] Fix workspace creation on first run

5184eb935 - [HEADLESS] Remove workspace creation when not launching simulations - #3049

0bb5694a2 - git pushMerge branch 'master' of github.com:gama-platform/gama

c2f4e8f4d - First commit to this branch. Main goals are:

209884eef - Remove useless librairies that introduce compilation errors due to diplacation of packages to import

4d1dddf72 - First addition of GeoTools 21.4 and JTS 1.17.

84a8e87e6 - Addition of several libraries to satisfy the dependencies of GeoTools

b503c8ce5 - New additions to adjust the correct library set to JDK 15/Eclipse 4.17

47defcb59 - I Needed to change the java used in some plugin from 1.8 to 11

391c8e4a9 - Adds the SWT theme plugin to begin working on OS theme compliance

f763bc7fc - update some pom for maven build with jdk 11

a86080cbd - some change to make gama launch on win, should review for consistency

003d576c9 - Addition of some methods to prepare for the light/dark theme

62b139ce4 - Improves the handling of light/dark UI themes by GAMA.

8061520e4 - More improvements in the handling of light/dark themes for GAMA 1.8.2

03ce79370 - More improvements to theme handling

38bda0b4e - Gets rid of syntax errors in GML files using the new version of GeoTools

f47edf883 - Removes useless dependencies

1b73278dc - Removes useless dependencies

0796872df - Improves the SWT look and feel on macOS

ab8f0de14 - More theme handling

e717e3417 - mvn chain fixed with the port of processor 2.0

f27701460 - use jdk 14

652f6fb36 - test github action

d83f20da0 - Update msi.gama.processor_1.4.0.jar

6b3aeb574 - use eclipse 2020-12 and xtext 24

49c1a4449 - Allows to wipe preferences

f069938df - Changes the splash screen for 1.8.2

5b167c546 - make sure it use jdk 15

5695cbe64 - test gha

1badc145f - port from master the travis scripts

0d5d234e5 - ci release alpha

d0c6f29e9 - ci release alpha

c5d33b9eb - fix a bug of shp viewer did not display the file content

ebd3edd2a - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama into GAMA_1.8.2

700527484 - ci release fix #2588 totally

8f46d397a - addresses #3061

e71f3454f - ci release

ec9bb7cb7 - return to jdk 15 ci release

2cb5bc5bc - Temporary workaround for issue #3068

f738e8bd3 - Avoids creating a new dependency to Apache Collections

ae74166ff - Bumped JTS to 1.18.1 and moved Kabeja to sources

655b64cfa - Exports the new kabeja packages and JTS leftovers

4d1d51209 - [temp] view log error

47d1c3f9d - [tmp]cat the log

7c5c2f0d0 - See #3082. CleanUp, Formatter, WorkingSet & Prefs

2ff25afcc - Removes kabeja lib files

2fcaf2df2 - Removes older version of JTS

156e29f27 - Bumped Streamex to version 0.7.3

b77d66207 - Bumped JFreeChart to 1.5.3

83f0652f8 - Removes old version of StreamEx

648555c68 - Bumping to version 25.0 of Geotools together with additional libraries

6b76005d7 - Tries to solve the guava libraries conflict

bebb3b9a3 - Removes Experimental projects from the Working/Project set

79c641d1a - remove some trash of experimental in exported Sets

436227bcd - Temporarily solves a strange problem with javax.xml

455b366f1 - try with 7zip ci release

9b0279b42 - ci release comparing with the pom of CI master

25819c857 - misreplace script

c0e8a3167 - ci release try to change version in product

92bbe3409 - ci release try to change version in product

02585d7bf - ci release try to change version in product

416a5764f - add the possibility to define a "confirm dialog box"

8926448c7 - return to default zip ci release

887441a48 - Add Wizard operator

22cd9fdcb - revert some effort to resolve the zip corrupt on macos

1e987e4aa - ci release ci deploy

98f1c2052 - ci deploy

b85f8cf52 - ci deploy

7a470ee2d - ci release

0b82d9b3c - Dispatches libraries in physics and database plugins

5634b6e0a - Moves the models related to databases to the database plugin

6515e0bc7 - work on wizards. Add folder type and foldereditor

8c4e0292b - fixes issue with folder type

968a790ec - Moves some types (Regression) and operators in the maths plugin

47598b1b0 - fix seg fault of embeddedJDK version

149eec845 - ci release

121be67e9 - try to fix deployment to ovh

e1521bb4e - ci release

f58e05755 - Add a method to compute a distance between 2 points along a polyline

f03b10f44 - Reorganizes maths/stats operators and types in their plugins

6934a17b5 - Fixes a compilation/linking error

6ee43ac49 - some minor fix

b795192c1 - Addd rewrite: false in Tutorial Luneray flu, as default behavior of save statement is now to rewrite data in the file.

5d4b28ab8 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

fbf3a6284 - New version of Wizards (with documentation)

2924b552a - Updates the doc of GAML extension points

b29f9fe15 - Adresses #3085 by reporting an error (instead of a warning)

7f0e2ee1a - Fix #3078. Emits a warning when @inside a missing from a symbol.

282e6b1e0 - Fixes #3059 by casting the returned value of actions in int/float cases

72e13378b - Fixes #3071 by adding the desired preferences

1f4dc8b59 - [README] Update badges with GH Actions

22098e444 - ci release

653ea2e04 - Fixes #3036 by correctly incrementing userSize when a header is present

3563c37c3 - Adresses #3090. Should not block if OpenGL cannot be initialized

914ed37df - ci release

c8f5833c5 - Addresses #3091. Please test !

0a7a201fd - Fixes #3062 by deprecating user_input in favor of user_input_dialog

c148508eb - re compare with master continuous

085351567 - ci release

9298fede4 - ci release

df8061181 - ci release

14fd8033c - use jdk 11 ci release

061956371 - ci release

9be3af899 - ci release

a7c1aa793 - ci release

a3169d0d4 - ci release jdk 15

d673eb79b - missed pushing

4f580e685 - placeholder for websocket and web display in experimental repo

d1ba5bd6d - Workarounds #2967 by adjusting the size of Windows submenus on the fly

93941a999 - Modernizes the progress listener for shapefiles

59dd46b35 - More work on #2967. Previous solution was actually not working.

f98459f76 - Factorisation of some operations in GIS files.

db786f8e3 - Simplification of the "imported" SVGSalamander library

a27f72004 - Adding sources for JOGL and GeoTools.

ffcb1b8e8 - Addresses #3096. Needs to be tested thoroughly in headless mode !

1b6c6375a - #3096 again. A stupid commit error.

9924772b0 - Corrects a bug introduced in the previous commit on GamaShapeFile

d07c657e2 - Continue addressing #3096. Simmplification of some headless operations.

651dc06aa - Simplifies again the headless classes in order to facilitate debugging

f3fc1930a - Simplifies headless further by removing useless classes/methods

0ece8c755 - Simplifies usage of DataType in headless classes

6ca9973c4 - Addresses #3095. Needs to be tested, though, with ill formed strings

4292ff43d - Addresses #3099 by proposing 'between' in addition to 'copy_between'

68a8ac7d1 - Addresses #3099: new syntax for accessing sublists

1d5e72c5a - avoid a floating point error in the computation of angles (operator angle_betweeen)

fb050ad3f - new plugin pedestrian

a8c79b5e6 - fixes a issue with pedestrian skill

6c3240dd7 - build new plugin

4e1d9e0cc - remove the empty project (pedestrian plugin)

7f00435c1 - ci release

b9a24ca36 - Bumps JBullet to 1.0.1 and adds the sources

aef68cedb - Small time optimization for the rendering in Java2D

61e851b05 - Addition of an "init/copy" mechanism in object pools

9a4eb98b4 - Incorporates JBullet's code (lib too old to be maintained)

3c3767ff8 - CSV Reader should read stream with UTF-8 standard

ae03f636b - some improvment of the pedestrian skill

b6444cae5 - Allows models to inherit from parent models (experimental)

b010c3ad6 - add possiblity to autosave facet to specify the path, file name

5b0f1e169 - Adds a function to get the largest dimension of an Envelope3D

6ef738469 - Adds a constructor to easily build arguments (caller,map(string, value))

5da024045 - Directly adds the sources of vecmath 1.5.2 (not maintained anymore)

ba78e15de - Better distinction between fields and variables within the processor

ca85946f0 - Corrects a wrong build directive.

f00194144 - Notify the population listeners after their initialization

11a48daad - Allow built-in models to inherit correcty from skills

4a74913f7 - ci release

440a254d9 - Fixes Issue #3108.

70b1f0540 - fixes #3109

cda878d43 - Adds the native libs for Libbulletjme library and the Java wrapper

7f911135d - A number of updates and additions, around three main tasks:

459be8d7e - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama into GAMA_1.8.2

1e0d15cdf - Trying to deal with Maven's strange requirements...

ec8add593 - Corrects a wrong path in the model

a9c882ca7 - Fixes a small glitch where normals were not computed correctly

20f59fc21 - Fixes a leak (listener) that was polluting the metamodel of GAMA

2ab03ee31 - Improves and harmonizes the console messages at the launch

a712192d9 - Deprecates the 'warnings' attribute of experiments (never really used)

c5fdc6663 - Adds a utility method to know if an OpenGL object has a border

80d19e27b - Pass the border to all polygons (not only the ones with holes)

55222e832 - Provides access to the enablement / disablement of OpenGL states

5cc2139a3 - Small additions to ICoordinates (allowing to set an offset for adding

4115400d6 - Rewriting of the StringDrawer with a gain in speed and memory used

f9215c24e - Rewriting of the "Text Display" to demonstrate some of the new features

eb5db6c2d - Speeds up the initial opening of the PreferencesView.

36c0f9e34 - ci release alpha Include opengl fix for linux (issue #3090 )

9dd1ddebe - ci deploy

ca4071234 - First addition of the JBox2D physics engine alongside Bullet (3D).

ff3033bba - Removes a small debug mark

64128eedb - Simple correction of the copyright year

a42de6924 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

287af1d8e - Simplifies the VMArgs and puts 4096Mb as the min+max heap memory

3ffa904dd - Small correction regarding the "old" syntax

a50648816 - Simplifies the display of ants in the "Classic" model

1b2d1734e - Adds a new type to GAMA: field;

56e095291 - ci deploy Merge pull request #3120 from hqnghi88/GAMA_1.8.2

07ed179d3 - for Arthur

59554e37a - add the possibility to indicate a list of strength and a list of lifetime values when adding a list of desries, beliefs, uncertainties and ideals

4b1660e96 - Merge branch 'GAMA_1.8.2' of github.com:gama-platform/gama into GAMA_1.8.2

e9504f392 - reintroduce graph generation

5b29ea000 - fixes graph model

dbd1af2a1 - fixes a test on graph

ed7d144b9 - minor change

5a124fbb1 - Should allow loading native libraries more easily.

48db2b9d4 - Fixes an annoying bug where GAMA would not remember the workspace

cf587fa95 - improve shortest path computation (new algorithms)

74c0d5638 - New layout algorithms

75a889940 - fixes an warning un a model (Agent movement)

bc4e8c72d - [Genstar] extension prototype that provide new generate statement

f92e8a5bf - new possibility in the save statement: possibility to export graphs

1e4a47a68 - add a new model example for exporting graph

e80151bb4 - remove useless jar (jgrapht)

8f9d65778 - [GHA] Try to fix compilation Unpacking 'simtools.gaml.extensions.physics' plugin

b9f6d79e6 - git pushMerge branch 'GAMA_1.8.2' of github.com:gama-platform/gama into GAMA_1.8.2

36167f40e - [Genstar] add .* files of the native genstar plugin

75f780031 - [GITIGNORE] Clean up useless doublon Ping kévin ;)

5adaab6ee - Merge branch 'GAMA_1.8.2' of github.com:gama-platform/gama into GAMA_1.8.2

ea8783e2a - Add a new model to generate an environment

f15a0a854 - remove useless file (false commited)

0ff4ed9fe - Add graph clustering operators (and an example model).

95777eb80 - Removal of the (unused) plugin graphanalysis

982b0af0a - Fixes a bug with color statistics

9f366ce8b - Adds a number of options and functions to 'field' and 'mesh'

c96b5577f - A rudimentary untested color provider using RGB bands to display fields.

72bb45c8c - [model lib] add minimal fields examples in data type and structure model folder

179bd7418 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama into GAMA_1.8.2

335f921d5 - [Genstar] add generator from matrix - still need to understand how to make reference to specise attributes in facets, rather than string

feb95e056 - [Operator] add cartesian_product operator to combine a list of lists

f4aa55ef2 - [Genstar] add more doc details

69ba6738a - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama into GAMA_1.8.2

bc95a9593 - Fixes #3134 by restoring the SVGSalamander library.

c048a9987 - Multiple changes in variables, parameters, UI & UI themes:

995a6bac1 - Fixes #3132 (considering torus environment in field).

ee81d0844 - A first simplification of the navigator: removal of custom font sizes

7a2d5b678 - Removes custom fonts from all the places they have been used

73a7f419b - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama into GAMA_1.8.2

5d617d1db - Various simplifications related to fonts in the UI

1906c95e8 - More changes related to the removal of custom fonts.

049ee01ea - More changes related to button heights

0ce1fb67c - More experiments with default button heights

331b7b942 - More experiments with fonts, sizes, bounds and buttons

ffa059b72 - Works around the problem of missing text in buttons on Windows

711efca5c - More simplifications of the drawing of flat buttons

856753187 - Generalizes the toggles for expandable items

6e8ece36a - More improvements to the management of fonts and colors

fdf07733a - Reorganization of the value editors (addition of EditorToolbar)

63592ea6e - fixes #3140

1979d87eb - Work on the positioning/ of sliders and toolbars in parameters

6ed464047 - Corrects glitches in slides, point editors and backgrounds of expression

b44ebffec - Simplification of the parameters / preferences views

90bcf02d8 - Fix another division by zero, related to #3112

1dfe2b6c6 - ci release

1ed2722f4 - First step into the transformation of value "editors": speed

200469836 - propose 2 implementations of SFM

871d530c3 - ci release

ca45425da - Some changes to the OpenGL displays:

e673be383 - Should address most (if not all) of the issues in #3146

d0e39d90e - Workarounds some issues on HiDPI screens

a950a8ec4 - Improves the access to JBox2D (still not functional) instead of Bullet

fcb59f09f - Tunes parameters for performance (30% gain on GAML compilation)

d21d537a4 - Makes sure GAML Xtext poolSet can be accessed by several threads

d57d08b67 - Removes a useless call to Math.round(...)

71907c449 - Replaces an == comparison between Strings by equals

a9937a985 - Simplifies the superclass call when no parameter in editors

8349a3c14 - Removes warnings about unused variables

f766f0d20 - Tries to pass all plugins to a Java SE-11 compliance.

76dc9af7e - Removes specific project settings

eb300e5bd - Removes specific preferences for project compilation

6c4230328 - Removes further indivual project preferences

7b8e680b1 - Removes warning produced by point and data variables

f6da3ef76 - Allows certain global variables to be declared as const

330679ee9 - #3150

5fdeae9f9 - Deprecates ILocation and removes all of its uses (replace by GamaPoint)

e17b52cc1 - [LIB] Fix warning library models Remove explicit 'nil' init value

26955355f - fixes #3152

ac354799b - Add a new batch algorithm (PSO)

048d899af - Fixes #3154. '<' and '<=' shared the same algorithm.

11ed4cbc5 - Prevents a possible NPE in RandomUtils

e40f2cb7e - Cuts release of ICollector instances from the pool when pooling is off

7a717ec52 - Adds a common IIntersectable interface to GamaPoint and Envelope3D

c2bbfe511 - Introduces the visitor pattern in spatial indices.

73eaf38c6 - fixes #3153

af39e4043 - try to fix gha, remove ecf specific repo

090f730ce - add a test to avoid a nullpointerException

0a08e0b2d - fixes an issue with point and partiallyOverlapping and touches

1d0243c36 - fixes failed tests with touches and partiallyOverlapping

193097314 - Fix vertex issue in `compute_path`

9cb7dda71 - Adjust the error msg in 1930973

40a90a6ae - fixes an issue with overlapping vehicles.

84f57b29a - Improves the computation time of spatial indexes

ca440a908 - Fixes #3157. listValu() was using the wrong field (dayOfWeek())

1737aa206 - Wrong compilation error when no arguments were provided to an operator

c7cc59fb6 - Fixes a bug in the computation of lazy arguments

5ed78e875 - The serialization of matrices wrongfully displayed the list of rows

8bc1df146 - Casting a matrix<int> into matrix<float> wrongfully returned a field

60cfb66a1 - [LIB] Fix  #3159 Rename 'Mondiran' to 'Mondrian'

2a86ae6b6 - change name of some attributes in pedestrian skill

8f3103b96 - fixes an error in a pedestrian model

7978fd8a3 - ci release

f9a5c9223 - Fixes issue #3103.

e23da0893 - modification to avoid stuck vehicles (overlapping case)

dd43c11af - fixes #3151

f55cd9ef7 - Change how leaders/followers are found in `advanced_driving` skill (#3160)

84358e8dc - ci release

1b7fa3abc - Sets the default FPS to 60

7ddb9ebbc - add a new parameter for buffer: single sided

3ce225a87 - Temp fix for `findFollower`

a8a15eac3 - First tentative to fix #3161.

ab69639c0 - Removes debug code

db141c1b5 - remove arraylist and hashset for driving skill

52f5c9b1c - change a bit the behavior of external_factor action (driving skill)

7954606ed - Simplifies the synchronization of displays.

6419f1486 - Bumps LibBulletJME to 11.0.0

8e31eaae3 - Fix vehicles using linked road when proba=0.0

1e5d50d8b - Simplifies the "old" sync strategy and prevents an error in the "new"

1ed867bee - ci release

fd2d4b47f - Solve an issue where 2 threads would get locked at startup

8d9a66ab1 - Refactor `findLeader` and `findFollower`

8d8d8eb92 - Amend 52f5c9b1cdc8b4a85b927fa411bf686036f27d4d

77b6fa736 - Initialize `vehicle_ordering` in its getter

7d224fb0a - Fix some issues with `findLeader`

5ef081ef7 - ci release

09351f25b - Fix a bug relating to IDM

090a12444 - [CI] Manual workflow trigger deploy new release test 1

8345987a7 - [CI] Manual workflow trigger deploy new release test 2 - Change script parameter value

38041245b - [CI] Manual workflow trigger deploy new release test 2 - Setting a custom commit-message variable (TRAVIS_MSG) and setting it with a conditional step

43eb9aa1d - Make `unregister` an action in driving skill

7c7693da7 - Fix another linked road issue

886a9fa6d - Several bits of additions (see warning below):

c869860cf - Refactor traffic plugin

18455e0a3 - Allows to read flags from vm args / system properties

b7a89d83f - Adds the "no_logging" flag (formerly GLOBAL_OFF flag in DEBUG)

01f3d3383 - Reverses the logic by replacing "no_logging" with "enable_logging"

8aaf8dd4d - Fix a bug when finding leaders

ca55bd325 - Remove extra brace

3aebaeb57 - Allows preferences to be overriden if passed as VM arguments to GAMA

b48823283 - Better handles number format issues in preferences passed as parameters

89ce978ad - Correctly applies new preferences to the last workspace(s); see #3115

9b3df8fc3 - Removes misleading message when cloning workspace

5f2a301fe - Several additions to the new display sync mechanism

ef2afea00 - Adds new verifications to the processor

43b0f674e - Follow up

73301554f - Follow up of ef2afea006a48695b6bd089c414a0f4a9797f666

bff81c112 - Amend 8aaf8dd4d8f1b3989180bcbfc0fdd50e33658ede

e40257d35 - Allow users to choose lanes manualy on new road

dc1c6439a - Produces initial doc template as a .md file (not .html anymore)

95689dc82 - Corrects an issue where adding species would not return a IPopulationSet

b8cfde451 - Fixes a stack overflow error in reading gama (agent) attributes

459548b1c - Fixes #3047 by supporting saving consoles to log files

9d4054772 - Adjust IDM formula

0e09e8fce - Fixes #2313 by allowing composed rename operations

5f1dd5f05 - Merge branch 'headless-batch' into GAMA_1.8.2

a31ae4d72 - #2946. Addition of regex_matches/match_regex

87a84b8ef - Adds a flag allowing to block the editing of model files in GAML editor

a32acc56f - Reenables the editing of models

20cb96099 - Adds a method to RandomUtils to draw a random point

0d4f304f6 - Improves the handling of points and dates in batch explorations (#3019)

318daa345 - In the scope of #3068: moves ordering of variables to GamaPopulation

09cc6c315 - Optimizes and improves the detection of cycles between variables

d23511d54 - add an action in the driving skill to force a move

e0db9efef - Adds the source code of JGraphT

8d0cbe631 - Should completely fix #3068.

bc9348455 - Improves the behavior of the single-threaded animator when paused.

5f29cd34d - Uses a Directed Acyclic Graph for the hierarchy of species

9a72a9b48 - Corrects a bug where a variable would be incorrectly updated

a4da4f346 - Fix for #3156; freezes the GL animator when in modeling perspective

9c3db49d6 - [HL-Batch] Use max concurrency

8790a8000 - Removes the dependency to SimulationPopulation in SimulationRunner

382589b32 - Allow moving across > 2 road segments in 1 step

d21446a33 - Cleans the code of simulation Executors and makes it easier to be reused

36606060f - Fixes an issue in the executor

26a6d2d24 - update model about  spatial queries  to cover all the added  operators

906d45ae4 - Add an error msg when a road is too narrow

71eabbb0f - Avoids a warning because of the deprecation of JApplet

5483686c0 - Add "tutorial" to the keywords

09bd85c79 - Handles (silences) harmless exceptions in the main app loop.

2af799f8c - Fixes #3169. Emits warnings for parameters with the same display name

5d08e9c7e - [HL] set 'workspaceCreate' for new batch command

19fd59e92 - fixes an issue with genetic algorithm

615c796e9 - try to improve the robustness of shapefile read

8ed7959e3 - first step to parallelize simulations with different parameter set in batch mode

f0717acff - Update GamaExecutorService.java

54c740079 - [HL-Batch] Remove headless parallel simulation Allow to have same batch parallel simulations as in gui + Function never check by the 'classical' headless mode (with XML files)

d9984a1d6 - fixes an issue with genetic algorithms

ff7a8c428 - fixes a minor issue with genetic algorithm

d2724589f - improve batch mode in free mode

a2c2f0490 - fixes an error with batch (exhaustive exploration)

d7481becf - offer the possibility to start a local search from a given init sol

f6c412a66 - fixes an issue with ColorBrewer

0c64cc945 - improve robustness of pedestrian path construction

124d730a1 - Merge pull request #3171 from gama-platform/GAMA_1.8.2_headless

bae27549f - Update ExperimentPlan.java

7a576c4d0 - fixes several issue related to batch and explicit explo method

5ea4eaabf - fixes an issue with randomdrive and road without any following roads

5d7108d4b - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

871086cc3 - fixes an issue in the driving skill

39aea54e7 - Fixes Issue #3114 by adding a platform wide menu for "New ... "

de7cde620 - Fixes #3043 (old bug linked to #2367)

3129e4975 - Helps understanding #3016 by reporting the faulty file names

2bed20aa9 - Reinforces the guarding against exceptions in parameters

b4a9e5970 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

0dad5aa15 - Tries to fix #3141. "mailbox" and "messages" are actually synonyms.

fd4cfe787 - ci deploy

4e06fdf5c - Makes sure that all actions are returned by AbstractGamlAdditions

011506daf - Cosmetic changes related to #2915

c7d51264a - Removes temporarily the compression/uncompression of documentation

581987acf - Hopefully fixes #2915 by harmonizing the access to actions documentation

99e2611c7 - Adds a short life CRS cache to solve issue #3020.

d52f0a8bf - fixes #3175

31375f6c8 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama into GAMA_1.8.2

e79a7b516 - Fixes #2987 and simplifies the management of layers

0451ffe33 - Gets rid of local files that should not be committed

a9fe99b12 - Forgets about the /doc/ local folder

96a63c5dd - Addresses #3180 by synchronizing SWT and AWT threads when opening a menu

4681192ec - add info on the fact that there is still a road in random drive

179c525cf - A first attempt to solve #3180. Needs more thorough testing.

46af3c878 - Extends fix to #3180 to other environments

03a68d490 - Fixes #2313

fe73001b9 - improve the robustness in shapefile reading while testing geom validity

9ae088dd0 - Forces showing the memory monitor.

f59ae1bca - Addresses #3187 by putting back separations between tabs using CSS

ead98a2ae - Merge pull request #3188 from ndgnuh/write-xmi

acee76530 - [HL Batch] Remove doubled function Probably caused by a the #3171 PR merge

f9f09e1bc - [HL Batch] Add throws exception for new Batch Runner

67740f876 - [HL] Update wrapper script for linux \& mac

3aa8de677 - Addresses #3180, #3138, #3184 and #2990

913ea6249 - Fixes #3187 with an explicit flag to turn off the "new style" tabs

767e2aa91 - Various enhancements:

6aa07d576 - Correctly labels the swt fragment for macOS in the feature

50bdbf056 - Addresses #3190. Please test !

e10048d7d - Tries to fix Travis compilation

21416fd74 - Trying to fix Github Actions and Tycho

8b5061d2a - Fixes #3189 and the issue of different heights of buttons in editor

5df7f4853 - Improves  the display of icons on Windows

0ee44821d - Tries to get rid of an annoying error regarding the version of ANTLR

a029a4936 - More work on dark/light themes and toolbars

35a2fd3db - Improves toolbar appearance for Windows

2da8d796e - Corrects wrong size of buttons when clicked and exited

6e0de1b20 - Bumps ummisco.gama.annotions to JDK 11

b0e7d5111 - Fixes #3186

bbded0b7d - Fixes #3191 since nobody seems to be willing to ...

a93560409 - Let display toolbars adopt the color of the background by default

93b1e0ea0 - Fixes #3184. Temporary solution, which does the job.

430c8100c - Second fix for #3189 (regarding separators in other toolbars)

bfffd0ae0 - Simplifies separators in toolbars. Corrects memory setting in product

b15763d59 - [GHA] Display logs when validate fail

a3e25491e - [GHA] Raise bash error after cat log

6e2a723a6 - Fix #3107 adding more documentation on pedestrian_network_generation operator

7e087573f - Removes useless (?) features from the gama.dependencies feature

147c1051d - [GHA] Display full compilation log ci clean

d36408815 -
 ( - 1;33mtag: latest -
 ) - Merge branch 'GAMA_1.8.2' of github.com:gama-platform/gama into GAMA_1.8.2 ci clean

d003fc5af - [BUILD] Upgrade Tycho version Bump from 2.2.0 to 2.4.0

6fa757c02 - [BUILD] Upgrade base eclipse version Bump from 2021-03 to 2021-06

4637e48f0 - [GHA] Validate use gama-headless.sh helper Should prevent missing libraries and other problems

30b64d355 - [GHA] Fix product for linux start

b348f55c9 - [FIX GHA] GamaApplication not 1.8.2 yet

ed668d43a - [FIX GHA] Configuration version not 1.8.2 yet neither...

bdae15cd2 - Merge branch 'GAMA_1.8.2' of github.com:gama-platform/gama into GAMA_1.8.2

ba71ec415 - [GHA] Add plugin in feature dependencies Revert 6aa07d576e66c0e726dca6335f992559da84c6c5

44a8a94fa - [GHA] Use same JDK-OpenJ9

b0bacc39a - Merge branch 'GAMA_1.8.2' of github.com:gama-platform/gama into GAMA_1.8.2

64e2f9a38 - [HL] Remove usused/useless 'ext' folder

78f9e9b3b - [HL-wrap] Update headless wrapper flags

c1b3c5f32 - [DEPENDENCIES] Remove useless included features Revert most of ba71ec4152e8f61c9a7a668a98c1d8c588627ab4

ed622574e - [HL] Fix XML generation Don't turn output file.xml into a folder anymore

d1221151c - [Genstar] fix generate validator with genstar_pop_generator

9b0140de9 - [traffic] Revert "add info on the fact that there is still a road in random drive"

d16d3842f - [traffic] Fix inconsitencies when updating vars

2917630db - Changes the default update site

89d50e2b7 - Moves DPIHelper and ViewsHelper to ui.shared, PlatformHelper to core.

5b6d4c686 - Removes the shared target platform

cfccfe7c6 - Revert "Moves DPIHelper and ViewsHelper to ui.shared, PlatformHelper to core."

1eb390fb6 - Gets rid of the blind usage of WorkbenchHelper.getSheet();

7741c686a - Gets rid of the blind usage of WorkbenchHelper.getSheet();

eccc90cf5 - Gets rid of the blind usage of WorkbenchHelper.getSheet();

dc2db7ba9 - Gets rid of the blind usage of WorkbenchHelper.getSheet();

387593746 - Gets rid of the blind usage of WorkbenchHelper.getSheet();

b970549da - Add a run(Callable<T>) to WorkbenchHelper

1ef4cc4b7 - Gets rid of the blind usage of WorkbenchHelper.getSheet();

c8b479173 - Moves PlatformHelper to core and DPIHelper to ui.shared

4a68ba22a - Fixes #3190 (again) by hiding meshes when inspecting

3a7dd81de - Fixes #3194. Please test.

41d3e9100 - Completely closes #3141 by removing the non-existing var `messages`

768598f5d - Completely fixes #3017. Please test.

e7488b3fb - Fixes #2300 by allowing attributes to be specified in inspectors

55763ac75 - Fixes #2980. Tested on two different models.

8a3afe7df - [traffic] Rework example models

a12551f48 - remove warnings in 2 models of the lib

369d94e32 - [traffic] Remove duplicate geometries in example shapefiles

db9e55258 - Fixes #3204

e1725d15b - Fixes #3203 by using the ManagementFactory class to retrieve max memory

2cd38bc72 - [BUILD] Downgrade Eclipse base to 2021-03 - Fix #3199 JOGL doesn't seems to support latest 2021-06 version. Very likely that it'll never do and we will have to change the opengl stack inside GAMA soon

f2f5a12be - [traffic] Re-enable the safety check when crossing intersections

ea1527013 - Avoids an NPE when validating literal maps

ac8242313 - Fixes #3127. gradient now behaves like LinearGradient in Java.

a5e57c827 - Removing debug instructions

04c5df346 - Small change in "building heatmap.gaml"

dd4808059 - Remove further DEBUG messages

f3694a70f - Removes useless workaround (for #2745, not relevant anymore)

421afc3d0 - Removes useless variable

48825ba05 - Resizes ExpandBar+Items asynchronously

fa20941c2 - Workaround and fix for #3195.

68052eaa2 - ci release

157f4a5ab - Add a tentative entitlements.plist file

08b89d65f - Fixes #3198 by rewiring createAgents() in ExperimentPopulation

7a06ec4e1 - verify the 1.8.2 update site ci deploy

651cac239 - verify the 1.8.2 update site ci deploy missed a file

056eab6ff - ci deploy ci release Verify that the version is 1.8.2 everywhere

380968c3c - fixes #3094

7b7d89800 - [traffic] Remove overridden `die` action as it doesn't work

c1326ba29 - [traffic] Avoid an exception in `ready_to_cross`

a5567c3b6 - ci deploy 1.8.2

dabbb53f5 - Fixes #3210

f313a033e - minor fixes

d05036c75 - Enhancements to remove hidden exceptions in experiments lifecycles

98e1e9181 - Prevents views from being asked to close two or more times

8013f865f - [ECLIPSE] Remove per os RAM args - Fix #3220

4a9e89b33 - Merge branch 'GAMA_1.8.2' of github.com:gama-platform/gama into GAMA_1.8.2

c8811dc6a - [Eclipse] Fix endline format Switch to standard UTF-8 line the rest of the repo

e9b2d1af5 - [ECLIPSE] Reapply 8013f865f (removed by merge)

b94b7bbe9 - [MacSIGN] Push inactivated apple sign tools I prefer to setup everything from my Linux ;)

00f408b84 - [GHA] Use JDK maven cache option Remove one action, and it'll be maintained

3648883f1 - [DEL] Remove useless workflow Accendently added for MacBook

99ef9bcd6 - [GHA] Make zip archive outside publish.sh withJDK is needed to sign with MacOS, so we generate it before

66a3a3ced - [GHA] Implement MacOS signing middle job First launch, will probably fail

4c95046ba - [GHA] Fix YAML file indentation

879566d79 - [GHA] Fix if condition syntax

062c31a13 - [GHA] Add some verbose debug

3630bca8f - [GHA] No encapsulation in steps' if Seems to prevent correct boolean execution

0d6b74a9f - [GHA] Manual check bool condition If true == true...

917c6fcef - [GHA] Update upload archive env path

643c93c51 - [GHA] Detect build artefacts

865e313e9 - [GHA] Detect build artefacts - n2

a654a8ffa - [GHA] Debug display files I make this commit on a terminal from my phone :3

f759a459c - [GHA] Doesnt use 'working-directory' cf. https://github.com/actions/upload-artifact/issues/246

0057f151d - [GHA] Bring back double dashes probably eaten by macos ;)

2c9c042c5 - Simplifies the creation of fullscreen shells

047c034c9 - Reverts the developments made for #3210 and #3193

225234562 - [GHA] Split macos certificats steps - debug purpose

1a5e810f0 - [GHA] Better use secrets And start remove debug splitting

dff9a4c26 - [MAC] Fix missing entitlements file

44c1c058e - [GHA] Clean workspace between two signing

547859b64 - [GHA] Use variable path in action scripts Not relative broken path anymore

5063cb090 - [GHA] Fix missing signing script Missing from build job to sign job

0ff7ec595 - [RELEASE] Fix script for new Mac dmg

407c8ae5a - [GHA] Clean mac zip after being extracted

9bc18a9bd - [GHA] Exchange artefacts from 'signed' to 'publish' job

17a82fcf7 - [TRAVIS] Update release scripts 'thePath' variable is managed outside the script mac releases are .dmg file

1fe08f005 - [MAC] Give full file permission - ci release Try to fix error 'cannot read entitlement data'

fee008e59 - [GHA] Fix 'ci' build detection

caaf9e8c0 - [GHA] Re-Add release command when manually triggered

eff2b186e - [MAC] Sign binary outside script - ci release  Maybe will have entitlements permission... Few hopes...

bc3b48f67 - [MAC] Try to not alter plist in pipeline - ci release Linux remain better than MacOS, sorry not sorry 😁😁😁

f300a357a - [MAC] Validate plist before signing app

abce943b8 - [MAC] Try to use macos-latest - ci release Actually, now, the latest is MacOS 10, so we make a version regression now... 🤷

30e5cf388 - [MAC] Better use workspaces - ci release plist was not unreadable but simply erased by my signing script... Very bad error message...

37d094f4f - [MAC] Download needed plist just before using it - ci release Dirty, but will work great for sure !

7b5c099bd - [MAC] Fix path entitlements - ci release I don't have any ideas for commits name...

96a49c712 - [MAC] Simplify every paths - ci release Stop working with long path, make everything in working one and move signed dmg file at the end of the pipeline for being released

8a1708e6f - [MAC] Split build and add verbose - ci release Split between signing inside Gama.app and making the .dmg file And add verbose on every command to have bug details

7ce2ce825 - [MAC] Move back to macos11 - ci release 11 have access to 'xcrun notarytool' but not the macos10/latest

94e0fe51c - [MAC] Parallelize signing w/ and w/o JDK - ci release Should speed up pipeline and prevent middle-cleaning errors

a3f2151b7 - [MAC] Fix w/ JDK packaging I forgot a crappy little tiny dash.. 🙃🙃🙃

558073abc - [MAC] Fix signing actions upload Forgot the working dir... Sorry

a397af0dc - [GHA] Small artefact transfert optimization MacOS actions doesn't download every zip made, but just the MacOS' ones. Should save more or less 30 seconds, but make the pipeline cleaner

51ef3ba35 - [GHA] Final test 1 - ci release

718f91660 - [GHA] Add missing travis scripts to last publish job - ci release I'm stupid, but this time it should all works and be released :DD

ce2322cc0 - [GHA] Get usable travis scripts - ci release

74f964cb1 - [MAC] Try to lightup dmg size - ci release '--remove-signature' insanely increase file size -> https://stackoverflow.com/questions/7500381/bug-in-codesign-remove-signature-feature But on OSX 10, '-force' is enough to replace signature 🤞🤞🤞

bd61b4a96 - [GHA] Real git checkout before publish - ci release Gathering only travis/ isn't enough, travis/publish.sh needs .git/ metadata infos

9e9c08416 - [MAC] Optimisation of mac-sign algo Check .jar file to see if needed to be open to sign files. If not, skip jar

970aea4af - [GHA] Try to fix strange 'ls' error - ci release

535afbf13 - [GHA] Try to fix strange 'ls' error 2 - ci release

bf803ced0 - [MAC] Upgrade to XCode 13 Didn't saw that it was installed, but not used...

20580e2c0 - [GHA] Try to fix strange 'ls' error 3 - ci release Finally find out that the variable was strangely written in the bash script...

01d96fab2 - Fixes #3228

3183ccdd3 - [MAC] Fix #3231 - ci release Clean jar temp files to prevent archive size increasing

3e827bc0e - Revert "[MAC] Optimisation of mac-sign algo" - ci release

423635db0 - [MAC] Bump to AOJDK 15 OpenJ9 - ci release

1d8df142d - [MAC] Use preinstall JDK 17 - ci release

b28611bb7 - [MAC] Move to JDK 11 - ci release And remove 'META-INF' folder to sign

54ceb8e85 - [MAC] Fix error messages while signing - ci release

7ecd61f91 - fixes #3224

b2cae38f5 - Addresses #3226 - ci release

88e2146ac - Addresses #3061 by allowing to change the background color of titles

c6f72a46e - Fixes a blocking bug when opening chart editors (left side properties)

c2c9b9efd - For Srirama - ci docs

e904f1773 - fixes #3035

bb03ec4ef - fixes #3236

859136f6f - Fixes #3236

7855a8c84 - Complete new implementation of OpenGL displays using NEWT Windows

eac9f2cf1 - Updates the icon on macOS to adhere to the new standards

ad4d1d614 - try to fix #3224

1f2a3f0fa - Fixes #3238.

3651574bd - Corrects various issues introduced in the previous commit on NEWT

19daec602 - Adresses an issue of "sticky CTRL key" on macOS

96a911186 - Reestablishes mouselistener in the SWT-implementation of JOGL displays.

b22584674 - Avoids an SWT error at the end of experiments

4128c8462 - Makes sure all flags are logged when they are loaded.

6800661db - Fixes #3232 and simplifies some layer operations in OpenGL

a72c69ef6 - ci deploy

aae184ee4 - ci deploy

b9031d633 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

7e60f6b94 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

8458984bb - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

574068858 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

a9e221586 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

17df13883 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

c9f9f53e0 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

c3721d89a - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama.git into GAMA_1.8.2

78f8f1079 - Merge branch 'GAMA_1.8.2' of https://github.com/gama-platform/gama into GAMA_1.8.2

a67b137d6 - Update ImageUtils.java

670addd83 - allows to load color from OSM data