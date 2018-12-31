The file process_controller.js is common to all labs. It defines JS object controller. Methods of teh controller object initialize the simulation and repeats the time-stepping loop.

Time-stepping is accomplished by method updateProcess executing and finishing by calling itself again after a specified wait. Method updateProcess is a subfunction of controller.runSimulation. The wait time is computed in order to cause all updates of the web page display to occur periodically in real time, as long as computations finish within the specified real time period, simParams.updateDisplayTimingMs.

Method updateProcess updates the simulation time, updates the process units, then updates the web page display. 

During an update of the process units, method controller.updateProcessUnits first causes all process units to update their inputs from other units, then causes all units to update their states. During one execution of method updateProcess, method updateProcessUnits may be executed one or more times, as specified by the value of simParams.simStepRepeats. For each execution of updateProcess, simulation time is updated by the product of simParams.simStepRepeats times simParams.simTimeStep.

The web page display is updated by method controller.updateDisplay. This method updates all data plots on the web page, which can include profile plots (x-y plots), strip chart plots (x-y plots that scroll with simulation time), and HTML CANVAS plots. Independent of this file, unit objects may write directly to output fields or other elements.

Finally, updateDisplay calls method controller.checkForSteadyState. That method determines when displays on the web page stop changing because all units have reached a steady state and then sets a flag so that main computations cease until the user changes an input, thus reducing CPU load. 

Below is a list of the methods of object controller. Method updateProcess runs the main time-stepping repeat by ending with a JS setTimeout call to execute itself after a specified wait time. The wait time is computed by updateProcess in order to update the state of the simulation and the display at regular real-time intervals.

```javascript
controller (object)
	methods:
		openThisLab
		runSimulation
			updateProcess
		updateProcessUnits
		updateDisplay
		toggleRunningFlag
		stopRunningFlag
		resetSimTime
		updateSimTime
		changeSimTimeStep
		resetSSflagsFalse
		getStripPlotSpan
		checkForSteadyState
````

The main action of updateProcess is to call method updateSimTime, then call method updateProcessUnits, then call method updateDisplay. Method updateProcessUnits calls all process units to update their inputs from other units (updateInputs), then calls all process units to update their states (updateState). Method updateDisplay calls all process units to update their display (updateDisplay), then calls methods in object plotter to generate the data plots on the web page. 

The main action of each unit's updateDisplay method is to update the data arrays for the plots but not to generate the plots. This is in order to allow a plot to display data from more than one unit. Additionally, a unit's updateDisplay method may update elements on the web page that are specific to that unit, such as changing the color of the contents of a reactor or heat exchanger.
