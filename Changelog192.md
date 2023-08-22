# Major changes from 1.9.1 to 1.9.2

**The GAMA development team is pleased to announce the release of GAMA 1.9.2**. This is a maintenance release, aiming at fixing bugs observed in 1.9.1 and clarifying some of its concepts. No new features have been added, except the possibility to define `#mouse_drag` `event`s. 

# Detailed changes.

This release of GAMA contains new features and fixes, including:

* 2D displays can now also be locked
* A new event has been introduced: `mouse_drag`, an example is available in the library model: [msi.gama.models/models/Visualization and User Interaction/User Interaction/models/Mouse Drag.gaml](https://github.com/gama-platform/gama/blob/GAMA_1.9.2/msi.gama.models/models/Visualization%20and%20User%20Interaction/User%20Interaction/models/Mouse%20Drag.gaml)
* Fixes potential issues with `user_location` on touch screens
* Fixes many issues on keyboard events ([#3770](https://github.com/gama-platform/gama/issues/3770), []())
* Fixes control buttons not updating while in fullscreen ([#3769](https://github.com/gama-platform/gama/issues/3769))
* Fixes the saving of matrices using the `save` statement that was faulty for non-square matrices
* Fixes the casting from `matrix` to `string` that was faulty for non-square matrices
* Adds the operator `exp_rnd` to generate a random number following an exponential distribution (example in [msi.gama.models/models/Visualization and User Interaction/Visualization/Charts/models/Distribution.gaml](https://github.com/gama-platform/gama/blob/bc6dd960f608af2a61b358cfbb1eba0d89329d05/msi.gama.models/models/Visualization%20and%20User%20Interaction/Visualization/Charts/models/Distribution.gaml))
* Various fixes and improvements for the reading/writing of `csv` files (see this [commit](https://github.com/gama-platform/gama/commit/ead1fd816bf55b1f6838127122750959fc33b999) and [this one](https://github.com/gama-platform/gama/commit/fbe60ca9a72f5b2be322d5bfe1b7ac179079ffcd))
* Fixes bugs in the gaml editor when a display didn't contain any code



***

## 

***

## Changes that can impact models
### 🔴 Errors 🔴: concepts that cannot be used anymore 

* All skills belonging to the "driving" skill have been renamed for more intuitive names, the skill `advanced_driving` has been replaced by `driving`, the skill `skill_road` is replaced by `road` and `skill_road_node` is replaced by `intersection`

### 🔴 Errors 🔴: concepts that need to be written differently
* `event` + `action:` followed by the name of an action is **discouraged**. The tolerance that existed towards the use of actions defined in `global` in events is now removed. To execute an action in the scope of the simulation, the correct syntax is now: 
`event #mouse_down {ask simulation {do the_action;}}` (or any other sequence of statements). 
* `parameter` + `on_change:` followed by the name of an action is **discouraged**. The tolerance that existed towards the use of actions defined in `global` in events is now removed. To execute an action in the scope of the simulation, the correct syntax is now: 
`event #mouse_down {ask simulation {do the_action;}}` (or any other sequence of statements). 

### 🟠 Warnings 🟠: 


***

## Preferences
The description of all preferences can be found at this [page](https://gama-platform.org/wiki/next/Preferences). A number of new preferences have been added to cover existing or new aspects of the platform. They are summarised below.
### New preferences

***

## Bug fixes
You can also check the complete list of the closed issues on the [github repository](https://github.com/gama-platform/gama/issues?q=created%3A%3E%3D2023-04-13+is%3Aclosed). Keep in mind that this list is incomplete as a lot of problems where solved without being linked to any issue on github (via the mailing list or internally for example).

***

## Added models
The library of models has undergone some changes. Besides making sure all the models compile and run fine under the new version of GAMA, it also brings some new models, which are listed below:

### --- 