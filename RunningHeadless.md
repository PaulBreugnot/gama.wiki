# Running Headless

## What is GAMA Headless

The headless mode gives the possibility run one or multiple instances of GAMA without any user interface so that models and experiments can be launched on a grid or a cluster. Without GUI, the memory footprint, as well as the speed of the simulations, are usually greatly improved.

In this mode, GAMA can only be used to run experiments. Editing or managing models is not possible. In order to launch experiments and still benefit from a user interface (which can be used to prepare headless experiments), launch GAMA normally (see [here](Launching)) and refer to this [page](RunningExperiments) for instructions.

## Different headless modes
  
1. The first and oldest way, called _**Legacy mode**_ and detailed [here](HeadlessLegacy), consists in explicitly writing your full experiment plan (i.e each simulation you want to run, with each parameter sets) in an XML file. This way of using the Headless was the first implementation of the headless inside GAMA.
1. The second way, called _**Headless Batch**_ and detailed on this [page](HeadlessBatch), allows launching a [GAML batch experiment](BatchExperiments) in headless mode (i.e. without having to open GAMA's interface). This way is the most natural way to use the headless as it works exactly like in GUI Batch mode.
1. The last way, called _**Headless Server**_ and described [there](HeadlessServer), let you open an interactive GAMA headless server on which you can dynamically send experiments to run. This last mode is interesting for using GAMA as back-end of other project like web projects.
