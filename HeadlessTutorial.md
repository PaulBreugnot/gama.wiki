# Tutorials with Headless

This tutorial presents an example for using Headless. The tutorial shows how to use Headless Legacy mode, Headless batch and Headless server.
All the files related to this tutorial (images and models) are available in the Headless folder (headless/samples/predatorPrey).

## Example using python with Headless legacy

```
import os

# GAMA Folder is the full path to you GAMA headless folder. 
GAMA_folder_with_SDK = r"D:\software\GAMA_1.9.0_Windows_with_JDK\headless"

# The example model can be found in the sample model.
Model_file = GAMA_folder_with_SDK + r"\samples\predatorPrey\predatorPrey.gaml"
ExperimentName = "prey_predator"
XML_file = GAMA_folder_with_SDK + r"\samples\predatorPrey.xml"
Output_folder = GAMA_folder_with_SDK + r"\samples\predatorPrey"

# We need to go to the folder of GAMA headless
os.chdir(GAMA_folder_with_SDK)
os.system("gama-headless.bat -xml " + ExperimentName + " " + Model_file + " " + XML_file)
os.system("gama-headless.bat " + XML_file + " "+ Output_folder)
print("Results of the model is in the folder:" + Output_folder)
print("Snapshot is store in the folder:" + Output_folder + r"\snapshot")
```
The results of the experiment is stored in the set folder. In which the snapshot for every step is also saved in the snapshot folder.
![Editors pane in Preferences.](https://user-images.githubusercontent.com/11825516/232184826-53d83320-6cc2-4025-b619-632eb10739d2.png)
<img width="590" alt="predatorPreSnapshot" src="https://user-images.githubusercontent.com/11825516/232184826-53d83320-6cc2-4025-b619-632eb10739d2.png">

## Example on using Headless batch


## Example on using Headless server 