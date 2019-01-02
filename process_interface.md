The file process_interface.js is common to all labs. It defines JS object interface, whose methods handle the run/pause and reset buttons, and get data from input fields. 

The method copyData is called by buttons next to plots on the web page. This method writes data displayed in the plot to a table in a popup window. Users may select and copy this table, then paste into a data analysis program of their choice.

The lab-specific file process_plot_info.js defines the plots that appear on a web page. Some variables associated with a plot may have the 'show' property value of 'tabled' which means that the variable does not appear on the plot nor the plot legend but will appear the the table associated with the plot. 

Below is a list of the methods of object interface.

```javascript
interface (object)
	methods:
		runThisLab()
		resetThisLab()
		getInputValue(pUnitIndex,pVar)
		updateUIparams()
		copyData(plotIndex)
````
Methods runThisLab, resetThisLab, and copyData are called by user clicks on UI buttons. Method updateUIparams can be called by user clicks on UI buttons or entries in UI fields. It calls the updateUIparams methods of all units. Unit updateUIparams methods may also be called by UI controls specific to a unit. 

Method getInputValue is called from the updateUIparams methods of individual units. Its input arguments are the unitIndex value of the calling unit and the unit's variable to which the input value is assigned by the unit. 

