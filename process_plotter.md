The file process_plotter_flot.js is common to all labs. It defines JS object plotter, whose methods generate plots of simulation data on the web page. 

This particular file name contains the suffix _flot, since it contains a method specific to the FLOT plotting library. The method plotter.plotPlotData, in particular, is specific to FLOT. Other plotter methods are independent of FLOT. Our intention, on future use of another plotting library, is to duplicate this file and create versions for the other libraries. 

The plotter methods are called by the method controller.updateDisplay in file process_controller.js. 

The types of plots which can be generated are profile plots (x-y plots), strip chart plots (x-y plots that scroll with simulation time), and HTML CANVAS plots.

These labs have examples of all three types of plots: Lab 2 – Dynamic diffusion and reaction in a porous solid catalyst, and Lab 8 – Dynamic simulation of an adiabatic packed-bed reactor with feed-product heat exchange.

Profile and strip chart plots are both x-y plots. The method plotter.getPlotData gets profile plot data from unit arrays which must be named profileData, and gets strip chart data from unit arrays which must be named stripData. Once the data is accessed, a single, static x-y plot is displayed the each updateDisplay call from the controller object. The difference is that profile plots display the variation of a variable over a static field of the independent variable, such as space within a process unit. In contrast, a strip chart plot displays the variation of a variable over a scrolling window of simulation time. Both types of plots will change at each updateState as long as at least one variable in the display has not reached steady state.

HTML canvas element plots display the color-coded variation of a variable over a two-dimensional field, either a 2D space or a space-time field. Note that the size of HTML canvas elements must be specified by size attributes in the canvas tag and not by CSS. 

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
The first three methods are associated with profile and strip x-y plots. The remaining methods are associated with generating color canvas element plots. 

