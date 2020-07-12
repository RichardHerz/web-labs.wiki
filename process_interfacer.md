The file process_interfacer.js is common to all labs. It defines JS object interfacer, whose methods handle the run/pause and reset buttons, and get data from input fields. Note, "interface" is a reserved word in JavaScript, thus, "interfacer."

The method copyData is called by buttons next to plots on the web page. This method writes data displayed in the plot to a table in a popup window. Users may select and copy this table, then paste into a data analysis program of their choice.

The lab-specific file process_plot_info.js defines the plots that appear on a web page. Some variables associated with a plot may have the 'show' property value of 'tabled' which means that the variable does not appear on the plot nor the plot legend but will appear the the table associated with the plot.

Below is a list of the methods of object interfacer.

```javascript
interfacer (object)
	methods:
		runThisLab()
		resetThisLab()
		getInputValue(pUnitIndex,pVar)
		updateUIparams()
		initializeQuizArrays()
		initializeQuizVars(pUnitIndex,pVarArray)
		checkQuizAnswer(pUnitIndex,pVar)
		copyData(plotIndex)
````
Methods runThisLab, resetThisLab, and copyData are called by user clicks on UI buttons. Method updateUIparams can be called by user clicks on UI buttons or entries in UI fields. It calls the updateUIparams methods of all units. Unit updateUIparams methods may also be called by UI controls specific to a unit.

Some of labs are not dynamic but provide one set of outputs. This is accomplished in the runThisLab method by only commanding the controller object to update the process one time. The tyoe of lab is specified by the object simParams.labType property, whose default is "Dynamic" and whose options include "Single" (point) and "Profile" (data plot).

Method getInputValue is called from the updateUIparams methods of individual units. Its input arguments are the index of the calling unit and the index of the unit's variable to which the input value is assigned.

Method interfacer.initializeQuizVars is called at the end of the initialize method of units which have quiz input variables.

Method checkQuizAnswer is called when the user clicks a ??? button in a quiz lab. The ??? buttons cover input fields whose values are to be hidden to the user until they supply a correct value.
