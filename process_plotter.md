The file process_plotter_flot.js is common to all labs. It defines JS object plotter, whose methods generate plots of simulation data on the web page.

This particular file name contains the suffix ```_flot```, since it contains a method specific to the FLOT plotting library: plotter.plotPlotData(). Other plotter methods are independent of FLOT. 

Our intention, on future use of another plotting library, is to duplicate this file and create versions for the other libraries. There are many other plotting libraries for data visualization available for use with javascript. 

The plotter methods are called by the method controller.updateDisplay() in file process_controller.js.

The types of plots which can be generated are profile plots (x-y plots), strip chart plots (x-y plots that scroll with simulation time), single pt plots (x-y plots), and HTML color canvas plots. The type of each plot is set by the plotInfo.initialize() method in the file process_plot_info.js.

These labs have examples of three types of plots: Lab 2 – Dynamic diffusion and reaction in a porous solid catalyst, and Lab 8 – Dynamic simulation of an adiabatic packed-bed reactor with feed-product heat exchange.

Once the data is accessed, a single, static x-y plot is displayed the each updateDisplay call from the controller object. The difference is that profile and single plot types display the variation of a variable over a static field of the independent variable, such as space within a process unit. In contrast, a strip chart plot displays the variation of a variable over a scrolling window of simulation time. All types of plots will change at each updateState as long as at least one variable in the display has not reached steady state.

The method plotter.getPlotData() gets profile plot data from unit arrays which must be named profileData, gets strip chart data from unit arrays which must be named stripData, and single plot type data from unit arrays which must be named singleData. The structure of the two data arrays is the same but different names are used because data is loaded into each array differently during a process unit's updateDisplay() method. For a profile plot, all y values are changed over a series of constant x values (or vice versa). For plot type single, a new x,y point is added at each update. For a strip chart plot, a new x,y value pair is pushed into the array and the oldest pair dropped off.

HTML color canvas plots display the color-coded variation of a variable over a two-dimensional field, either a 2D space or a space-time field. Note that the size of HTML canvas elements must be specified by size attributes in the HTML canvas tag and not by CSS.

Object plotter has one child object:

```javascript
plotter (object)
	child objects:
		plotArrays
```
Object plotter.plotArrays holds plot definitions between display updates in its array plot[]. Its array plotFlag[] holds flag values that determine whether a profile or strip plot only has its x-y data points and lines updated, or is generated completely including axes, legends, etc. Updating only data points and lines saves execution time.

Below is a list of the methods of object plotter:

```javascript
plotter (object)
	methods:
		getPlotData(plotInfoNum)
		plotPlotData(pData, pNumber)
		initPlotData(numVars, numPlotPoints)
		plotColorCanvasPlot(pNumber)
		jetColorMap(n)
		initColorCanvasArray(numVars, numXpts, numYpts)
		plotColorCanvasPixelList(pNumber, xLocArray, yLocArray, small)
```
The first three methods are associated with profile, strip and single x-y plots. The remaining methods are associated with generating color canvas element plots.

For profile, strip and single plot types, object plotter gets the number of points for a plot from the length of the data array for the first variable on the plot. The data arrays are filled in process unit updateDisplay methods. Object plotter does NOT use info in ```plotInfo[pnum]['numberPoints']``` for profile and strip plots. 

Plots involving only one process unit do not need units to access ```plotInfo[pnum]['numberPoints']``` in order to initialize their data arrays, although that can be done if desired. The goal is to have the numeric literal specifying the number of points appear in only one place, either the unit reset() method or plotInfo, with the other place getting the value by reference. 

Plots involving more than one process unit should access unit data arrays of the same length in order to avoid errors (arrays too short) and to have all data appear on the plot (arrays too long). This can be does by setting the plot length in ```plotInfo[pnum]['numberPoints']``` and having all unit reset() methods access that number in order to initialize their data arrays. 

For color canvas plots, object plotter gets the number of x (horizontal, 'time') and y (vertical, 'space') locations from the plotInfo data for the plot:
``` 
let numTimePts = plotInfo[pIndex]['varTimePts'];
let numSpacePts = plotInfo[pIndex]['varSpacePts'];
```
The goal is to have the numeric literals specifying the number of time and space points appear in only one place, either the unit reset() method or plotInfo, with the other place getting the value by reference.
