This wiki page describes the elements in a prototypical process unit object definition. 

See the wiki page process_units for a list of the methods of registering a unit object with the simulation. Unit objects may be written directly as JS objects, or they may be created from a JS constructor function. 

This file lists the top-level variables and the methods which must be included in a unit object. For an individual unit, other variables and methods may be added.

```javascript
unit object
	top-level variables:
		unitIndex - used by this.updateUIparams method
		name
		unitStepRepeats - used by this.updateState method
		unitTimeStep - used by this.updateState method
		ssCheckSum - used by this.checkForSteadyState method
		residenceTime - used by controller.checkForSteadyState method
		* other variables that are shared by two or more methods
			or need to be accessed by other units *
	arrays which hold input parameter info:
		dataHeaders[] - variable name as used in data tables
		dataInputs[] - HTML ID of input field
		dataUnits[]
		dataMin[]
		dataMax[]
		dataInitial[] - initial value of input parameter
		dataValues[] - current value of input parameter for use in data table
	arrays which hold plot data,
	  only required are those used to display this unit's info:
		profileData[] - for plot type 'profile'
		stripData[] - for plot type 'strip'
		colorCanvasData[] - for plot type 'canvas'
```

```javascript
unit object
	optional methods:
		getInputs() - when present, used by updateUIparams
	required methods:
		initialize() - load arrays which hold input parameter info
		reset()
		updateUIparams() - get info from inputs on web page
		updateInputs() - get info from zero or more other units
		updateState()
		updateDisplay()
		checkForSteadyState()
```

