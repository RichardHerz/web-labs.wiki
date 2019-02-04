Each lab is specified by an HTML file, a CSS file specific to the lab, one or more common CSS files, and two sets of Javascript (JS) files. One set of JS files is common to all labs. Another set is specific to one lab.

For page layout, we use our GitHub project [*lcCardLayoutToWeb*](https://github.com/RichardHerz/lcCardLayoutToWeb) to generate the HTML and lab-specific CSS files.

In order to design a new web lab, only the files specific to the new lab need to be written. The common JS files are meant to be the same for all web labs.

On loading, these files define five global JS objects: controller, interfacer, plotter, simParams, and processUnits. These objects contain all the data and methods for a lab.

The set of common JS files are:
* process_controller.js >> initializes and updates the lab
* process_interfacer.js >> processes user inputs from the web page, starts and stop time stepping
* one or more plotter files, currently process_plotter_flot.js >> plots data on the web page
* a set of common jQuery files >> used by the plotting scripts

The set of JS files specific to one lab are:
* process_plot_info.js >> defines the plots on the web page
* process_sim_params.js >> specifies general simulation parameters
* process_units.js >> registers the process unit objects in the simulation, may define some or all of the unit objects
* one or more unit object definition files

Each type of file is described by a page in this Wiki.
