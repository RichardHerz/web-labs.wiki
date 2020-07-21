The file process_plotter_info.js is specific to one lab. It defines JS object plotInfo, which contains definitions of the plots which are to appear on the web page. These definitions are read and processed by the methods of JS object plotter which is defined in file process_plotter_flot.js or other common process_plotter files.

JS object plotInfo contains one method, initialize. This method is called by method controller.openThisLab. It defines one child object of plotInfo for each plot. Each child object defines one plot.

Method controller.updateDisplay uses the length of object plotInfo after subtracting one for method initialize, in order to plot all the plots.

Variables from one or more process units can appear on one plot. This is an example of how variables are placed on a plot in object plotInfo:

```javascript
    // ADD SETTINGS FOR EACH VARIABLE
    //
    let vnum = 0; // 1st variable
    plotInfo[pnum]['varUnitIndex'][vnum] = 1; // value is index of unit in processUnits object
    plotInfo[pnum]['var'][vnum] = 1; // value is variable index in plot data array

```

Index pnum is the index of the plot in the lab, starting at index 0 for the first plot. Index vnum is the order of the variable in the list of variables for the plot, starting at index 0. The order in which variables are placed on the plot is not important.

The value of ```plotInfo[pnum]['varUnitIndex'][vnum]``` is the index in object processUnits of the process unit that contains this variable.

The value of ```plotInfo[pnum]['var'][vnum]``` is the index of that variable in its unit's plot data array. The types of data arrays which may be involved in a unit are:

```javascript
    arrays which hold plot data,
	  those required are only those used to display info of this unit:
		profileData[] // for plot type 'profile'
		stripData[] // for plot type 'strip'
		colorCanvasData[] // for plot type 'canvas'
```

Examples of labs with a plot that shows variables from more than one unit include labs 3, 5 and 9.

Each variable listed in plotInfo has a varShow option. A value of 'show' displays the variable on the plot and in the plot legend. A value of 'tabled' does not show the variable on the plot nor in the legend. A value of 'hide' or other value shows the variable in the legend but not on the plot. All variables listed in plotInfo show in the popup table produced by the Copy Data buttons, which call the interfacer.copyData() method in file process_interfacer.js. Variables not listed in plotInfo will not appear in the plot, legend nor table.

Checkboxes can be placed next to a plot to allow the user to show or hide variables on the plot. This is useful for plots with many variables. Clicking the check box would be handled by JS code that changes the varShow option for the variable.

The legend for a plot can be shown or hidden by setting the plotLegendShow option of the variable to true (1) or false (0).  

For plots with a fixed number of points at constant x locations filled initially and kept constant, set numberPoints <= than width of plot in HTML pixels for fast plotting.

For labs with x,y pairs added together in unit updateDisplay methods at arbitrary locations, the plotInfo numberPoints statement is optional or value = "" or 0 and, usually, plotDataPoints = 1 (true) and plotDataLines = 0 (false).

__*Info previously in process_plot_info.js file comments*__

WARNING: in process units, local data array names for plotting must be
         'profileData' for ['type'] = 'profile'
         'stripData' for ['type'] = 'strip'
         'colorCanvasData' for ['type'] = 'canvas'

Plotting is called by the controller object and not individual process units in order that a plot may contain data from more than one process unit.

Some options may be optional for some plotting packages, such as plotDataSeriesColors for flot.js package, in which case default values will be used by the plotting package, e.g.,
* plotDataLines default is true (= 1)
* plotDataPoints default is false (= 0)

More than one plot can be put one one web page by defining multiple object children, where the first index plotInfo[0] is the plot number index (starting at 0).

For plots with fixed number of points at constant x locations filled initially and kept constant, then plot has plotInfo[pnum]['numberPoints'] + 1 pts and set numberPoints < = than width of plot in HTML pixels for fast plotting.

WARNING: All unit variable data arrays on same plot with fixed number of points must have same length of data arrays for that plot.

WARNING: Some labs require plotInfo[pnum]['numberPoints'] value to be set here for some plots because the units use it to set number of integration nodes or other values - in those units, set numberPoints <= than width of plot in HTML pixels for fast plotting, whereas, for other labs and plots, plotInfo[pnum]['numberPoints'] is optional.

For plots with x,y pairs added together in unit updateDisplay methods at arbitrary locations, numberPoints statement is optional or value = "" or 0 and, usually, plotDataPoints = 1 (true) and plotDataLines = 0 (false).

Method interfacer.copyData() uses length of first data array on plot, not plotInfo[pnum]['numberPoints']. The plotter object does not use plotInfo[pnum]['numberPoints'].

After the controller.openThisLab() function in process_controller.js calls method initialize() here, this object will contain a child object for each plot.

In process_controller.js, the function controller.updateDisplay() uses the length of plotInfo after subtracting 1 for method initialize, in order to plot all the plots. If you add another method, you need to update the length correction in updateDisplay().

Method plotInfo.initialize() is run after all process units' initialize() methods have been run by controller.openThisLab() so that it can use values from the units, e.g., processUnits[unum]['dataMin'][1].

All units' reset() methods are then called after all initialize calls so units' reset methods can use all info in plotInfo.

WARNING: some of these object properties may be changed during operation of the program, e.g., show, scale.

For profile and strip chart plots, object plotter gets the number of points for a plot from the length of the data array for the first variable on the plot. The data arrays are filled in process unit updateDisplay methods. Object plotter does NOT use info in ```plotInfo[pnum]['numberPoints']``` for profile and strip plots. 

Plots involving only one process unit do not need units to access ```plotInfo[pnum]['numberPoints']``` in order to initialize their data arrays, although that can be done if desired. The goal is to have the numeric literal specifying the number of points appear in only one place, either the unit reset() method or plotInfo, with the other place getting the value by reference. 

Plots involving more than one process unit should access unit data arrays of the same length in order to avoid errors (arrays too short) and to have all data appear on the plot (arrays too long). This can be does by setting the plot length in ```plotInfo[pnum]['numberPoints']``` and having all units' reset() methods access that number in order to initialize their data arrays. 

For color canvas plots, object plotter gets the number of x (horizontal, 'time') and y (vertical, 'space') locations from the plotInfo data for the plot:
``` 
let numTimePts = plotInfo[pIndex]['varTimePts'];
let numSpacePts = plotInfo[pIndex]['varSpacePts'];
```
The goal is to have the numeric literals specifying the number of time and space points appear in only one place, either the unit reset() method or plotInfo, with the other place getting the value by reference.
