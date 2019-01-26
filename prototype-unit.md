This wiki page describes the elements in a prototypical process unit object definition. 

See the wiki page process_units for a list of the methods of registering a unit object with the simulation. Unit objects may be written directly as JS objects, or they may be created from a JS constructor function. 

This page lists the top-level variables and the methods which must be included in a unit object. For an individual unit, other variables and methods may be added.

```javascript
process unit (object)
	top-level variables:
		unitIndex // used by this.updateUIparams() method
		name // used by interfacer.copyData()
		unitStepRepeats // used by this.updateState()
		unitTimeStep // used by this.updateState()
		ssCheckSum // used by this.checkForSteadyState()
		residenceTime // used by controller.checkForSteadyState()
		**other variables that are shared by two or more methods
			or need to be accessed by other units**
	arrays which hold input parameter info:
		dataHeaders[] // variable name as used in data tables
		dataInputs[] // HTML ID of input field
		dataUnits[] // dimensional units of variable (e.g., kg, m, s)
		dataMin[]
		dataMax[]
		dataInitial[] // initial value of input parameter
		dataValues[] // current value of input parameter for use in data table
	arrays which hold plot data,
	  those required are only those used to display info of this unit:
		profileData[] // for plot type 'profile'
		stripData[] // for plot type 'strip'
		colorCanvasData[] // for plot type 'canvas'
```

```javascript
process unit (object)
	required methods:
		initialize() // called by controller.openThisLab()
		reset() // called by interfacer.resetThisLab() 
		updateUIparams() // called by interfacer.updateUIparams() or HTML inputs 
		updateInputs() // called by controller.updateProcessUnits()
		updateState() // called by controller.updateProcessUnits()
		updateDisplay() // called by controller.updateDisplay() 
		checkForSteadyState() // called by controller.checkForSteadyState() 
```
Method initialize will have references to HTML ID's assigned to the dataInputs array. 

Any other references to HTML elements should also be placed at the top of this unit's object definition in order to keep all external references in a noticeable location and not buried down in the body of the object definition. 





