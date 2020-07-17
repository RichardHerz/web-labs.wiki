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

For plots with a fixed number of points at constant x locations filled initially and kept constant, then plot has numberPoints + 1 pts and set numberPoints <= than width of plot in HTML pixels for fast plotting.

For labs with x,y pairs added together in unit updateDisplay methods at arbitrary locations, the plotInfo numberPoints statement is optional or value = "" or 0 and, usually, plotDataPoints = 1 (true) and plotDataLines = 0 (false)

A value of ```plotInfo[plotIndex]['numberPoints']``` is required to copy plot data to table by interfacer.copyData() method.
