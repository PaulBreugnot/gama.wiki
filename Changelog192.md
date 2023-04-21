# Major changes from 1.9.1 to 1.9.2

**The GAMA development team is pleased to announce the release of GAMA 1.9.2**. This is a maintenance release, aiming at fixing bugs observed in 1.9.1 and clarifying some of its concepts. No new features have been added, except the possibility to define `#mouse_drag` `event`s. 

# Detailed changes.

This release of GAMA contains new features and fixes, including:

***

## 

***

## Changes that can impact models
### 🔴 Errors 🔴: concepts that cannot be used anymore 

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